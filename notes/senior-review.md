# Senior review: CARE IM Wrapper (backend + frontend)

**Date:** 24 August 2026
**Trees:** `care_im_wrapper` @ `develop` (`fa770c5`), `care_im_wrapper_fe` @ `develop` (`adcd62f`)
**Reviewer stance:** whole-plug audit, not a PR diff. Claims below were checked against the current source. The backend repo has a prior audit (`CODE_REVIEW.md`); several of its P0s have already been fixed. This document is the current picture for both halves of the plug.

This environment does not have CARE core, so the backend test suite was not re-run here. Behavioural claims are from reading the code paths, not from a live `make test`.

---

## 0. How this review was planned

The plug is two repositories that only make sense together. The plan was to understand the product first, then walk the two runtime paths a real message takes, then look at the staff UI that operates the second path, then judge security / operations / tests.

| Step | What | Why |
|---|---|---|
| 1. Product and docs | README, `docs/`, FE `docs/explanation/` | Learn the intended contract before arguing with the code |
| 2. Entry points | `apps.py`, `urls.py`, `manifest.tsx`, `routes.tsx` | See what actually boots, and what is dead surface |
| 3. Conversation path | webhook → Celery → state machine → WhatsApp | This is the PHI-on-a-phone half |
| 4. Notification path | signals → event/recipient → claim → template send | This is the “CARE did something, tell the patient” half |
| 5. AuthZ | `security/`, viewsets, FE `permissions.ts` | Healthcare: a wrong check is a bug, not a style note |
| 6. FE/BE contract | specs vs pages vs Playwright | Find the places the two repos disagree |
| 7. Tests and ops | `tests/`, Playwright, settings, beat tasks | What will fail in a hospital, not in a linter |
| 8. Write notes | this file | How it works, bugs, good, bad — ranked |

Nits that do not change behaviour (truncated historical comments in an older audit, unused typecheck noise from CARE itself) are omitted unless they hide a real contract.

---

## 1. What this plug is

A CARE plugin, not an app. The backend is a Django app loaded through CARE’s `plug_config.py`. The frontend is a Vite module-federation remote that CARE FE loads at runtime. Neither repository is useful on its own.

It does two jobs that share a WhatsApp client:

1. **Conversation** — a patient or staff member texts the business number, proves they know a year of birth, and reads their (or, for staff, a looked-up patient’s) clinical records as WhatsApp lists and buttons.
2. **Notifications** — a CARE signal (appointment booked, invoice issued, lab ready, …) or a staff member creates a `NotificationEvent`. A Celery worker renders an approved Meta template and sends it.

That split is the right one. The conversation half is a state machine over a session row. The notification half is a small workflow engine (trigger → template → event → recipients → status log). Mixing them would have been worse.

---

## 2. How it works

### 2.1 Conversation (inbound)

```
Meta POST /webhook/meta/
  → HMAC (raw body, WHATSAPP_APP_SECRET)
  → inbound_message_received signal
  → debounce 2s (revoke previous Celery id for this phone)
  → process_inbound_message
       optional cache dedup on Meta message id
       run_state_machine
         SELECT FOR UPDATE session (phone, provider)
         idle logout / cooldown
         state handler builds an outbox
         _flush sends via registry.send_message  ← still inside the transaction
```

Session states: `NEW` → `AWAITING_YOB` → maybe `AMBIGUOUS` → `AUTHENTICATED`, plus picker states (encounter, prescription, patient search, document). One row per `(phone_number, provider)`.

Identity: every Patient and active User with that exact phone number, then a 4-digit year-of-birth challenge. Staff get a fourth menu item, Patient lookup, which is authorization-filtered through CARE’s `get_filtered_patients`. Clinical fetches go through `resolve_target_patient` / `resolve_target_encounter` so a forged encounter id cannot jump patients.

Replies are composed against `ChannelLimits` (row caps, body chars, grapheme-safe clamp) and sent as interactive lists/buttons with a plain-text fallback.

Documents are not attached. The plugin mints a `DocumentLink` (32-byte urlsafe token, 7-day TTL) and sends a CTA URL. `GET /documents/<token>/` is unauthenticated by design; the token *is* the capability. Each hit mints a fresh 5-minute presigned URL.

### 2.2 Notifications (outbound)

Ten seeded triggers. Nine are `post_save` signals (patient, encounter, booking, token, invoice, payment, service request). One (`appointment_reminder`) is a 15-minute beat sweep.

```
signal / reminder sweep
  → fire_notification_event
       active trigger? phone present? matching approved template?
       create Event + Recipient
       transaction.on_commit → dispatch_notification_recipient.delay
  → claim via dispatch_started_at
  → send_template_message (Jinja mapping → Meta template)
  → write tracking_id + SENT
  → status webhooks advance sent → delivered → read (or failed)

Safety net: every 120s, beat re-queues any recipient still at latest_status=NULL
            (unclaimed, or claimed longer than DISPATCH_CLAIM_STALE_SECONDS).
```

Manual events are created by staff via REST (`POST notification-events/`) and are **not** dispatched in `perform_create`. They still sit at `latest_status=NULL`, so the 120-second sweep will send them whether or not anyone pressed Dispatch. That is load-bearing behaviour, not an accident — the Playwright setup refuses to run while a Celery worker is up for exactly this reason.

Facility: signal events resolve `facility_id` from the related object through a per-model resolver registered by the handler modules. Manual events require the FE to send `facility`. Authorization is facility-wide (`check_permission_in_facility_organization(..., facility=)`), which is the same idiom core uses for invoices — department-org staff are not locked out.

### 2.3 Frontend

A federation remote exposing `./manifest`. Routes are **static imports only** (a `import()` inside a federated module resolves chunks against the host origin and 404s). Shared React / Query / i18n / raviger / sonner come from care_fe.

| Route | Job |
|---|---|
| `/facility/:id/settings/notifications` | Event list, filter, row dispatch |
| `.../new` | Manual event + recipient pickers |
| `.../:eventId` | Detail, recipient table, poll, dispatch |
| `/admin/notification-templates` | Sync, activate |
| `.../:id/variables` | Mapping editor, field picker, preview |

Facility screens read `facility.permissions`. Admin screens read `auth.user.permissions`. That split matches the backend’s GENERIC vs FACILITY `PermissionContext`.

---

## 3. Verdict

This is a serious piece of work. It is not a cookiecutter stub with a webhook glued on. The conversation layer understands WhatsApp’s real constraints (10 rows, 3 buttons, 1024-char interactive body, graphemes). The notification layer has a claim protocol, stale reclaim, `on_commit` dispatch, per-placeholder validation, and an honest document-token design. Comments mostly explain decisions. Tests cover the state machine in a way most plugins never bother to.

It is also, today, a **WhatsApp product wearing a provider-agnostic coat**. Boot requires four Meta secrets. There is one client. `REQUIRED_SETTINGS` will not let a second-provider deployment start. That is fine if the honest README said “WhatsApp for CARE”; it is a problem if the next person is asked to “just add Telegram.”

For a hospital go-live I would ship the notification half with the sweep/dispatch semantics made explicit in the UI, and I would not ship the conversation half without a written threat model that the operators accept: **possession of the SIM plus a guessable year of birth is full chart access over WhatsApp.**

---

## 4. What’s good

These are not courtesy points. They are the reasons this plug is ahead of typical healthcare side-projects.

**The hard problems were actually solved.**

- Dispatch claim (`dispatch_started_at`) separate from `latest_status`, with stale reclaim on both the beat sweep and the manual Dispatch action. The comment at `viewsets.py:423-425` shows someone already got the duplicate-send case wrong once and fixed it properly.
- `transaction.on_commit` before Celery, because `ATOMIC_REQUESTS` will otherwise let the worker race the commit. Diagnostic-report PDF generation is pushed to a worker for the same reason.
- Inbound `_flush` lives **inside** the `atomic()` + `select_for_update` block, and re-raises on the first undelivered message so a rate-limited retry does not walk a session that already moved. (An earlier version committed first. That bug is gone.)
- Provider-neutral `TransientSendError` / `PermanentSendError` / `PairRateLimitError`, with WhatsApp subclasses. Tasks classify on semantics, not on `WhatsApp*` names.
- `ChannelLimits` + grapheme-aware `clamp`. Picker construction reserves a row for Back so the provider’s send-time cap cannot silently drop the only way out.
- Document redirect: identical 404 for missing/expired/invalid, rate-limited **per token** not per IP (the comment explains why a proxy would make an IP limit global). Presigns are short; the token is the durable capability.
- Phone numbers masked on the REST surface (`NotificationRecipientReadSpec`) and in task logs. Live Meta calls from the test suite are intercepted in `tests/__init__.py` by patching `httpx` against provider hosts — the suite itself documents that `PLUGIN_CONFIGS` otherwise carries real credentials into tests.
- Staff patient lookup and encounter resolution go through CARE’s authorization, not a homemade “same facility” guess. Generated reports use core’s `write_report_authorizer`. A patient actor cannot read another patient’s row.
- FE federation constraints are written down and enforced (static routes, CSS container, lazy plugin config, types copied not imported). Create sends `facility` explicitly. Confirm dialogs sit in front of Dispatch. Playwright aborts if a Celery worker is running rather than “hoping” a test does not send WhatsApp to a fixture number.
- Documentation is Diátaxis-shaped and matches the code on the things that usually drift (why `schema`/`dispatch` cannot be action names; why list scoping is query-param and detail is per-object).

**Craft.**

- Session mutation goes through `_assign` so `update_fields` cannot drift from what was set. `offer`/`select` freeze both the row id and the printed number, so paging cannot re-number a choice out from under a tap.
- Variable-mapping validation is real: Jinja syntax, provider formatting, then field existence against the template’s linked contexts. A half-filled mapping is refused because Meta would refuse it at send.
- Settings are one `DEFAULTS` dict with env/`PLUGIN_CONFIGS` overlay and a reload on `setting_changed`. Keys are referenced, not left as dead configuration.

---

## 5. Bugs and risks

Ranked by what they do to a patient or an operator, not by how clever the code is.

### P0 — will hurt in production

**5.1 The 120-second sweep sends manual notifications nobody dispatched.**

`dispatch_pending_notification_recipients` selects every recipient with `latest_status IS NULL`. Manual create (`perform_create`) writes recipients and does **not** queue a send. The UI has a Dispatch button and a confirmation dialog, which reads as “send now / send when I say.” Beat will send them anyway within `NOTIFICATION_DISPATCH_INTERVAL_SECONDS` (default 120).

This is documented in the FE architecture page and in Playwright’s `assertNoCeleryWorker`. It is still a product bug: the confirmation dialog is lying. An operator who creates a draft and walks away has two minutes to recant.

Fix: either auto-dispatch on create (and drop the button for the create-and-send case), or exclude `trigger_type=manual` from the sweep until Dispatch is pressed. Do not leave both.

**5.2 Chat “login” is SIM possession + year of birth.**

`resolve_phone_number` + `_handle_awaiting_yob`. Five wrong years lock the session for 30 minutes. That stops online guessing; it does not stop a stolen phone, a shared family number, or a WhatsApp takeover. After that, the patient menu is medications, procedures, lab PDFs, discharge summary.

This may be an accepted constraint of WhatsApp as a channel. It is not authentication in any sense CARE’s web login would recognise. It needs to be an explicit, named decision in the threat model, not an implication of the happy-path docs.

Related: all candidate identities (name, YOB, user id) sit in `ConversationSession.candidates` JSON until the year is entered.

**5.3 Clinical PDFs behind a 7-day unauthenticated URL.**

By design (`documents/views.py`). Token entropy is fine (`secrets.token_urlsafe(32)`). Forwarding the WhatsApp message forwards the chart. TTL is `DOCUMENT_LINK_TTL_SECONDS` = 7 days. Rate limiting caps reuse of one leaked token; it does not revoke it.

Acceptable if operators know. Dangerous if someone assumes “WhatsApp is private.” Consider shorter TTL, one-time tokens for the most sensitive reports, or an extra in-chat confirm before minting.

**5.4 HTTP and PDF generation inside `select_for_update`.**

`run_state_machine` holds the session row, then `_flush` does `httpx.post` to Meta (up to `WHATSAPP_HTTP_TIMEOUT_SECONDS`). Discharge summary / lab pull can also `generate_and_upload_report` on that same turn (`get_or_create_document_link` at `handlers.py:695` and `:1147`).

Consequences: a second inbound from the same number blocks on the row lock; the DB connection stays busy for network and report time; a 60s Celery time limit can kill the task after Meta already accepted a message, and the retry (dedup skipped when `retries != 0`) will send again.

The first-message rollback is the right *session* invariant. It is the wrong *I/O* invariant. Outbox should be built under the lock, committed, then sent; or sent after commit with an idempotency key.

### P1 — wrong message, wrong person, or silent failure

**5.5 Phone match is exact E.164; CARE may not store that.**

Meta `from` is normalized by prefixing `+` (`whatsapp.py:53`). Lookup is `Patient.objects.filter(phone_number=phone_number)` (`resolver.py:37`). The comment at `resolver.py:34` cites `tasks._extract_phone`, which does not exist. If CARE rows are stored as `98765…` or `9198765…`, a real patient is “not found” and the session stays at `NEW`. Staff search uses `icontains` and is more forgiving — inbound auth is the strict one.

**5.6 A lab “document ready” with no uploaded file sends an encounter PDF.**

`documents/service.py:219-241`: no `FileUpload` → generate `ENCOUNTER_REPORT_TYPE`, still labelled `document_type=diagnostic_report`. The patient is told their lab result is ready and handed a visit report. Tests treat this as accepted behaviour. It is clinically the wrong artifact.

**5.7 Appointment “confirmed” only fires on create.**

`handlers/booking.py:64-82`: `created and status==booked`. Cancel/reschedule fire on **transition**. Putting a booking back to `booked` after cancel is silent. There are **no tests** that import `on_booking_post_save` (billing, patient, token, diagnostic-report handlers all have tests).

**5.8 Discharge event facility can be the wrong encounter’s facility.**

`on_encounter_post_save` fires with `related_object=patient`, not the encounter that just discharged. `_resolve_patient_facility` then takes `Encounter.objects.filter(patient=…).order_by("-created_date").first()` — latest **created** encounter, not the one whose status just changed. Two facilities, or a newer open visit, and the event is scoped (and listed) under the wrong site. New registrations with no encounter fall back to the creator’s first `FacilityOrganizationUser` row, which is arbitrary for multi-facility staff.

**5.9 Reminder sweep is not idempotent under concurrency.**

`send_appointment_reminders` loads bookings, builds an `already_reminded` set, then fires with no unique constraint on `(trigger, related_object)`. Two overlapping beat runs can both create a reminder. A unique constraint, or `get_or_create` on that pair, is the actual fix.

**5.10 `latest_status` can walk backwards into failure.**

`_STATE_ORDER` ranks `FAILED` above `READ` (`tasks.py:49-54`). A late failure webhook after a read overwrites a successful read. History still has both rows; the badge the UI shows is failed. Rank failure as terminal-but-not-greater-than-read, or never let a later event decrease a success rank.

**5.11 Event list serialises every recipient and their full status history.**

`NotificationEventReadSpec` nests `NotificationRecipientReadSpec` for `obj.recipients.all()`. The list page uses that for badge counts. A broadcast to 500 people makes one list row a 500-recipient JSON blob, prefetch included. Needs a summary (`pending/sent/delivered/read/failed` counts) on the list spec; keep the nested list on retrieve.

### P2 — FE/BE contract and operator UX

**5.12 Failed event retrieve is an infinite skeleton.**

`NotificationEventDetailPage.tsx:237`: `if (isFacilityLoading || isEventLoading || !event)` — on 403/404, `isEventLoading` is false and `event` is undefined, forever. There is no `isError` on this query (or on the list/templates queries). A permission failure on the list looks like “no notifications.” Docs admit reads are not FE-gated.

**5.13 Dispatch error body is the wrong shape.**

Backend 400: `{errors: [{type, msg}]}` (`viewsets.py:418-420`). FE reads `err.cause?.detail` (`NotificationEventsPage.tsx:176-181`, detail page `:227-231`). The operator always gets the generic toast. Same class of bug on create.

**5.14 Preview `errors` are ignored.**

Backend can 200 with `rendered` *and* `errors`. FE only substitutes `rendered`. A broken expression looks like a successful sparse preview.

**5.15 Recipient search is global; authorization is facility-scoped.**

Create page queries `/api/v1/patient/?name=` and `/api/v1/users/?search=` with no facility. Backend then 403s in `_authorized_recipient_patients` / `_authorized_recipient_users`. The picker offers people the submit will reject.

**5.16 Catalogs are hard-capped at 100.**

`catalogFetchLimit` feeds triggers and templates. Create form and badge lookups silently omit page 2. Fine for a demo; wrong the day a deployment has 101 templates.

**5.17 Detail polling never treats `delivered` as settled.**

`TERMINAL_STATUSES = ["read", "failed"]`. A message that stays delivered (user never opens it) refetches every 5s until the tab is closed or auto-refresh is toggled off.

**5.18 Create form renders before permission resolves.**

`if (facility && !canCreate)` — while `facility` is loading, the full form is on screen. Submit is not disabled for missing create permission. Backend will 403; the user already filled it in.

**5.19 Playwright Chromium on CI has no `setup` dependency.**

`playwright.config.ts:82`: `dependencies: process.env.CI ? [] : ["setup"]`. Locally, auth/plugin/facility setup must finish first. In CI, Chromium can race it. That is backwards unless something out of repo is guaranteeing order.

**5.20 Stale comments that describe safety properties the code does not have.**

- `conversation/messages.py:77` — Outbound is “held back until the transaction commits.” Sends happen inside the transaction, before commit.
- `messaging/registry.py:135-138` — mid-turn throttle “rolls the session back as though they weren’t [delivered].” True only for message 0; `_flush` swallows index > 0.
- `auth/resolver.py:34` — `tasks._extract_phone` does not exist.
- `api/viewsets.py:76` — `_authorized_facility_root_org_id` was renamed to `_authorized_facility_id`.

A comment that asserts a rollback you do not have is worse than no comment.

### P3 — smaller, still real

- Chat copy is a single English `_MESSAGES` table. Templates can be `en_US` / `ml_IN` / whatever Meta approved; the bot itself cannot.
- Nav labels in `manifest.tsx` are hardcoded English; screen copy is i18n.
- `formatRelativeTime` is `"now"` / `"m"` / `"h"`, not translated.
- `PERMISSION_READ_*` constants exist and are unused; read failures become empty/skeleton UX.
- `hmac.compare_digest` on a wrong-length signature raises `ValueError` in current Python, caught by the webhook’s bare `except Exception` as a 500 instead of 401.
- `fire_notification_event` does not wrap event+recipient create in its own `atomic()`; under Celery (reminders) that is two statements, not one transaction.
- Booking returning to `booked` is the highest-value untested signal path in the repo.
- Debounce/revoke (`handlers/meta.py`) has no direct test. A message that arrives after the task has started (debounce key already deleted) will not cancel in-flight work — last-write-wins is then false.
- FE `unimported` is declared in `package.json`; whether it is installed is an environment question. There is no `.unimportedrc.json`.

---

## 6. What’s bad (design, not a one-line fix)

**WhatsApp-shaped “agnostic” layer.** `_PROVIDERS` has one entry. `REQUIRED_SETTINGS` is four Meta keys; import fails without them. `default_limits()` still reads WhatsApp-named settings for most fields. Telegram appears only as a commented dict key in `normalize.py`. If the goal is WhatsApp, say so and delete the theatre. If the goal is two providers, the boot contract, settings, and template sync have to be per-provider optional.

**`conversation/handlers.py` is ~1200 lines of state machine.** The session helpers (`offer`, `open_encounter`, paging) are good. The file still does auth, menus, paging, documents, and every picker. The next feature will land in the wrong `elif`. Splitting by state (or by “auth / menu / data / documents”) is the maintainability work; do not rewrite it as a generic workflow engine.

**Two sources of truth for mapping rules.** FE zod (`notificationTemplateValidation.ts`) copies WhatsApp’s newline/space/`{{…}}` rules. Backend also validates Jinja and field existence. They agree today. The FE already calls `…/schema/`; serving the provider’s expression rules from that endpoint would stop the next drift.

**Signal fan-out with no backpressure.** `patient_registered` fires on every Patient insert, including fixture loads (docs warn you; the code does not have a bulk guard). Wait-time fires on every token create that has a patient. A busy OPD will text a lot. Triggers being deactivatable is the right lever — it needs to be obvious in the admin UI, which currently has no trigger editor (triggers are read-only API + migrations).

**Integer IDs instead of FKs** (`user_id`, `facility_id`, `created_by_id`) to stay out of CARE’s migration graph. Correct plugin hygiene. It also means `on_delete` is “hope the row is still there,” which `resolve_actor` already handles by logging out. Live with it; do not “fix” it by adding cross-app FKs.

**FE types are hand-copied.** Inevitable for a federated plugin. `context_slug` is already on the backend trigger spec and absent on the FE type. Drift will be silent. A generated types step, even a crude one from spectacular, would pay for itself the first time a field is renamed.

---

## 7. Tests

**Backend is strong where the author felt pain, and silent where they did not.**

Present and useful: YOB / ambiguous / authenticated menus / paging / encounter scope / patient search; Meta webhook HMAC + challenge; notification API auth, facility scoping, dispatch claims; recipient dispatch + sweep; document redirect; billing / patient / token / diagnostic-report *signal* handlers (with `fire_notification_event` mocked); WhatsApp blank parameters and URL buttons; live-call guard; rate limit / normalize / replies.

Missing, in order of importance:

1. `handlers/booking.py` `on_booking_post_save` (confirm / cancel / reschedule / re-book).
2. Reminder concurrency / duplicate reminder.
3. `on_meta_message` debounce + revoke.
4. Phone-format mismatch on inbound lookup.
5. Manual event + sweep actually sending (the product bug in 5.1).
6. Lab-report fallback generating an encounter PDF — currently encoded as a *success* test.

**Frontend Playwright covers the admin happy path** (create, dispatch disabled when nothing pending, activate template, save variable mapping) under `admin`/`admin` and a seeded facility, with Celery forced down. It does not cover permission roles, 403 UX, sync, preview, filters, staff recipients, or mobile. That is a reasonable first suite; it is not a safety net for 5.12–5.18.

---

## 8. What I would do next (priority, not a backlog dump)

1. **Make Dispatch mean something.** Exclude manual events from the beat sweep until Dispatch, *or* auto-send on create and say so on the button. Change the confirm copy to match. Add a test that a newly created manual recipient is still unsent after a sweep tick — or is sent, if you chose auto-send.
2. **Write the chat threat model in one page** and put it in `docs/`. SIM + YOB + 7-day document URLs. Get an operator to sign it. Until then, do not call the YOB step “sign in” in user-facing copy without that context.
3. **Move I/O off the session lock.** Build the outbox, commit, send. Idempotency key = inbound `raw_id` (already on the message). Same change makes report generation a worker job on the pull path, as it already is on the push path.
4. **Stop sending the wrong PDF.** If there is no diagnostic `FileUpload`, do not notify; do not substitute an encounter report.
5. **Normalize phones in one function** used by webhook, resolver, and staff search. Delete the ghost `tasks._extract_phone` comment.
6. **Fix the three FE error holes:** detail `isError`, list/templates `isError`, dispatch/create toast reading `errors[].msg`. These are small diffs and they are what a nurse will hit.
7. **Test the booking signal.** It is the most user-visible trigger and the only major handler without a test module.
8. **Decide if this is a WhatsApp plugin.** If yes: drop the fake second provider, make Meta settings required without apology. If no: make Meta settings optional, register providers from config, stop reading `WHATSAPP_*` in `default_limits()`.

Items 1, 4, 5, 6, 7 are a few focused diffs. Items 2 and 3 are the actual production-readiness work. Item 8 is an honesty pass.

---

## 9. File map (for the next reader)

| Path | Role |
|---|---|
| `care_im_wrapper/apps.py` | Imports handlers (so `@receiver` registers), permissions, beat tasks |
| `urls.py` | Four viewsets + Meta webhook + document redirect |
| `conversation/handlers.py` | State machine |
| `conversation/replies.py` | Menus / pickers / paging against `ChannelLimits` |
| `messaging/registry.py` | Provider dispatch |
| `messaging/whatsapp.py` | Meta client, template send, inbound normalize |
| `handlers/dispatch.py` | `fire_notification_event` |
| `handlers/{booking,patient,billing,token,diagnostic_report,meta}.py` | Signals |
| `tasks.py` | Inbound, status, dispatch, reminders, sweep, template sync |
| `security/` | Permission slugs + facility-wide auth |
| `api/viewsets.py` + `api/spec.py` | REST |
| `documents/` | Token links, generate-or-fetch, public redirect |
| `care_im_wrapper_fe/src/manifest.tsx` | Federation contract |
| `src/pages/Notifications/*` | The five screens |
| `src/lib/request.ts` | Bearer-from-localStorage client (mirrors care_fe) |
| `tests/globalSetup.ts` | Why Celery must be down |
