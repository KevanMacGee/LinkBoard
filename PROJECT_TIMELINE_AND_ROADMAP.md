# LinkBoard: project timeline and working roadmap

Updated: September 8, 2026 (paid SaaS scope clarified). Code inspection baseline: September 7, 2026, `67ef2a1` on `master`.

This is the working sequence for moving LinkBoard from a personal cloud-backed tool to a hosted, paid SaaS product with login, user accounts, pricing, and billing. Use it to choose the next task, define what finished means, and record progress. The two July summaries provide background; this document supplies the order of work and incorporates the owner's September decisions.

## 1. Product direction: decisions already made

- **The current app is in real personal use.** Protect the owner's existing links and everyday workflow throughout development.
- **Cloud storage is the chosen direction.** The local-only privacy concept has been abandoned. The owner found localStorage unreliable and judged the setup inconvenience of a private local-only bookmark organizer to outweigh its value.
- **Retire the standalone local version and its conversion process.** Remove the inline builder, its generated HTML, npm commands, and obsolete usage instructions. This is scheduled work, not an open product decision or an invitation to complete the builder.
- **Local browser storage has a smaller, supporting role.** Theme preferences and recoverable unsaved changes can still use it. Removing the standalone product does not require abruptly deleting local user data or every localStorage call.
- **The landing page is a sketch.** The owner spent roughly 30 minutes making a hero. It has no completed onboarding or account integration and is not an approved marketing design. Its presence does not make finishing it an immediate priority.
- **Another repository contains early visual prototypes.** Those barely explore look and feel; user integration was not designed. That repository was not inspected for this roadmap. Evaluate those ideas when design work becomes relevant rather than assuming they define the product.
- **Paid SaaS is the intended destination.** Hosting, login, user accounts, and at least one paid level are required product work. The number of paid levels, regular prices, and whether there is a permanent free tier are undecided. A dependable personal app and a small beta are intermediate milestones, not the final destination.
- **Launch promotions are possibilities, not pricing commitments.** The owner is brainstorming offers such as $0.99 for a limited bookmark allowance, $0.99 lifetime access capped at 100 bookmarks for the first 20 users, or $0.99 for three months of unlimited bookmarks. These examples may change or never launch. They are acquisition/publicity ideas around launch, distinct from regular pricing.

Terminology: “remove the static version” means retire the downloadable, inline, local-only distribution. The cloud-backed app can still consist of HTML, CSS, and JavaScript served by static hosting. This decision does not itself require a framework rewrite or a custom server.

## 2. How we got here

Dates below come from local Git history unless marked as owner context. They describe recorded changes, not proof of a deployment or a complete test pass.

| When             | Milestone                                                                                         | Evidence / significance                                                                                                                                           |
| ---------------- | ------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Original concept | Personal link organizer with a local-only privacy angle                                           | Owner context. Explains localStorage and the standalone distribution.                                                                                             |
| Nov. 3–4, 2025   | Application split into separate source files; follow-up fixes                                     | `777c946`, `6459902`. Current `app/` structure grew from this work.                                                                                               |
| Nov. 13, 2025    | Inline builder and npm build/watch commands added and repaired                                    | `3714954`, `8988d0d`, `485ae94`. Supported the now-retired product idea.                                                                                          |
| Nov.–Dec. 2025   | Import/reset confirmations, bookmarklet behavior, remembered column, and card ordering refined    | Examples: `6222674`, `9c51268`, `a56e92b`. Personal-use workflow matured.                                                                                         |
| Apr. 14–23, 2026 | Dialog refinements, dated exports, migration planning, and layout work                            | `13b701e`, `37f6fb1`, `97e4771`, `edc4e40`. Planning preceded database integration.                                                                               |
| Apr. 24, 2026    | Supabase client and persistence integration added; load-path logging added                        | `039443a`, `1851ab9`, `6c51882`. Cloud reads/writes with local fallback entered the app.                                                                          |
| Apr. 25, 2026    | Delete-card dialog styling refined                                                                | `d85734b`. Continued personal-tool polish.                                                                                                                        |
| July 12–13, 2026 | Housekeeping and two project summaries added                                                      | `d7fd12d`, `0e06e64`. Summaries are snapshots of this period.                                                                                                     |
| July 13, 2026    | Bookmarklet dialog moved after asynchronous storage loading                                       | Actual code change: `0dedfc8`; explanatory follow-up: `67ef2a1`. Prevents filling its column selector from temporary blank state. Keep this fix during refactors. |
| Sept. 7, 2026    | Cloud direction reaffirmed; removal of standalone version requested; landing-page scope clarified | Owner context and this roadmap. Implementation tasks below remain open.                                                                                           |
| Sept. 8, 2026    | Paid SaaS confirmed as the destination; possible introductory offers discussed                    | Owner context. Expanded commercial milestones below replace the earlier suggestion to decide later whether paid plans are justified.                              |

## 3. Starting point and evidence limits

The core app contains card editing, column management, drag-and-drop, filtering, themes, JSON import/export/reset, and bookmarklet support. Supabase access goes through `app/storage.supabase.js`; startup and save coordination remain in `app/app.js`. `app/supabaseClient.js` still supplies one fixed development owner and board. Account UI and billing are absent.

This roadmap was prepared from current source, local history, and the July summaries. It does not certify the hosted database, current access policies, deployed app, or every UI flow. No live database changes or writes were performed while preparing it.

Three qualifications matter when reusing the earlier summaries:

- **No application login does not prove that RLS is absent.** Row Level Security (RLS) is the database's control over which rows a caller can access. Inspect the live schema, grants, and policies. Neither security nor insecurity should be inferred solely from missing local migration files.
- **Fallback is not a complete backup/sync system.** On a successful remote load, `bootstrapState()` replaces in-memory state and writes it to localStorage. Changes saved only locally during an outage can therefore be overwritten on the next successful cloud load. Remote save failures currently appear in the console and disable subsequent remote saves for that session.
- **Code presence is not runtime verification.** The older report's broad “all working” labels and claims of graceful synchronization need targeted checks. The July bookmarklet sequencing repair is already in the source and should be tested as a regression, not listed as an unimplemented fix.

## 4. Sequence at a glance

Use milestones rather than calendar deadlines: the owner's available time and the live database findings are unknown. Work on one task at a time; finish its acceptance checks before opening several others.

| Order                                         | Milestone                                | Tasks    | Exit condition                                                                                                                  |
| --------------------------------------------- | ---------------------------------------- | -------- | ------------------------------------------------------------------------------------------------------------------------------- |
| Start                                         | Establish recovery and access facts      | LB-01–02 | Existing data is recoverable; database access is understood and any confirmed exposure is addressed.                            |
| Next                                          | Retire the obsolete distribution         | LB-03–05 | One supported application entry point, clean setup instructions, and no active standalone conversion path.                      |
| Then                                          | Make personal cloud use dependable       | LB-06–09 | Save status is honest; failed/offline edits survive reload; conflicting and partial saves are handled.                          |
| Then                                          | Introduce private accounts               | LB-10–12 | Existing data belongs to the owner; two test accounts cannot access each other's data.                                          |
| Then                                          | Prepare a small hosted beta              | LB-13–15 | Stable URL, usable onboarding, tested core flows, and basic operational readiness.                                              |
| Plan early; deliver after account foundations | Define the paid product and access model | LB-16–17 | Regular plan rules, payment architecture, and enforceable account limits are defined.                                           |
| Then                                          | Implement payments and account billing   | LB-18–20 | Checkout, verified payment events, renewals, cancellation, and recovery work end to end.                                        |
| Before paid launch                            | Validate and release the paid service    | LB-22    | Pricing/onboarding and operating procedures are ready; the paid lifecycle is tested.                                            |
| Optional, around launch                       | Run a bounded introductory offer         | LB-21    | Chosen offer is enforced, clearly explained, measured, and can stop accepting new customers without breaking existing promises. |
| Later                                         | Expand the product                       | LB-23    | Further features are selected from user needs.                                                                                  |

LB-02 can move a minimal owner login/access fix to the front if it reveals exposed personal data. Otherwise, complete the straightforward retirement work while tackling storage reliability. Landing-page design never blocks these early milestones.

Start the decisions in LB-16 and the design portion of LB-17 before finalizing the account schema and hosted architecture in LB-10–13. Their implementation does not depend on waiting for beta feedback. LB-15 can be an explicitly non-paying test group; if the beta charges money, LB-18–20 and LB-22 become prerequisites to taking those payments. LB-21 is optional and is not a prerequisite to regular paid launch.

### What the promotional ideas mean for technology choices now

Use one account identity and keep these concepts separate:

| Concept               | What it means                                                                                                            | Why keep it separate?                                                                                                     |
| --------------------- | ------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------- |
| Plan / entitlement    | What the account may do: bookmark cap, features, and access expiry. An entitlement is a recorded right to use something. | A discount does not necessarily change features; a capped lifetime offer does.                                            |
| Price / payment terms | Amount, currency, one-time versus recurring payment, and billing interval.                                               | Several prices or offers can grant the same access. Avoid baking `$0.99` or a provider price ID into card-creation logic. |
| Promotion             | Eligibility, redemption window, cohort size, and special terms.                                                          | Closing a “first 20 customers” campaign must not cancel access already granted.                                           |
| Billing state         | Provider-confirmed payment/subscription status and relevant dates.                                                       | A completed browser redirect is not proof that a payment succeeded.                                                       |

These are logical responsibilities, not a requirement to create four specific tables or a general-purpose pricing engine. A small explicit model can support one regular paid plan plus a named promotional offer.

Choose early: a trusted place to run billing operations and receive payment events; server/database enforcement of limits; stable account-to-customer mapping; explicit access expiry; and versioned offer terms so old customers retain what they bought. A static frontend remains possible, with trusted backend functions for these operations. Hosting selection must account for that backend, but billing alone does not require rewriting the UI.

Choose before charging: regular pricing/interval, free access or trial policy, what happens after expiry/nonpayment, and any actual promotional terms. Choose later: exact launch discounts, cohort sizes, extra paid tiers, and campaign dates. Design extension points now; implement only the offers selected for release.

An introductory paid period needs an explicit end: does it expire, or renew at a stated regular price? A lifetime grant needs a defined product scope and bookmark cap; it should not be represented as a fictitious recurring subscription. “Unlimited” bookmarks also needs an intentional abuse policy and cost evaluation. None of those offer details is settled by this document.

## 5. Work queue and completion criteria

All tasks start **open**. Sizes are relative: **S** is a focused edit/check, **M** spans several related changes, and **L** should be split into smaller implementation tasks when started. They are not time promises.

### LB-01 — Establish a recoverable personal-data baseline

~~**Order:** first. **Size:** S/M. **Depends on:** nothing.~~ Completed

The app contains real links. Before changing storage, ownership, or the supported entry point, identify where the owner currently opens it and which copy contains the latest data.

- [x] Record the current app URL/origin, source entry point, and configured Supabase project without recording secrets.
- [x] Export the current browser board and back up the relevant remote board; preserve both if they differ. Keep personal exports outside version control.
- [x] Verify a restore with disposable data/environment, including card counts, notes, IDs, and order.
- [x] Record where the backup is and how to recover it. Do not assume a same-browser localStorage copy is an independent backup.
1. **App URL/origin:** http://localhost:3000 This is the repository’s documented local launch URL, opened by [app/start-app.bat (line 2)](C:/Users/User/Development/linkboard/app/start-app.bat:2) but it is not used except for demo and building purposes.
    **Current app URL/origin:** `https://linkboard.pages.dev/`
    **Source entry point:** the Cloudflare Pages deployment serving the LinkBoard app; the local `app/index.html` is the source entry file.
    **Configured Supabase project:**  
    Project reference: `pcwighpffrqvvqlxcpru`  
    Project URL: `https://pcwighpffrqvvqlxcpru.supabase.co`
    **Publishable key:** sb_publishable_9qvYVR9ElVK9p28eAC8vOg_FA5S7fTW
2. Both exported
3. Both verified
4. In the ignore/ folder

### LB-02 — Verify database access and capture the schema

**Order:** first, alongside baseline work. **Size:** M. **Depends on:** LB-01 before any mutation.
N.B. The below was edited by user.

Inspect the configured hosted project's tables, foreign keys, grants, RLS policies, and ownership values. Local source does not establish those facts. A publishable browser key alone is not a leaked server secret.

- [x] Confirm that the live Supabase setup matches what the current Linkboard code expects.

- [x] Use the connected Supabase plugin to inspect the existing Linkboard project. Capture the current database schema in the repository so the project has an authoritative record of its tables, columns, relationships, and relevant existing RLS/auth configuration.

- [x] Use Supabase's schema export/pull capability where appropriate rather than manually recreating the schema from the application code.



1. Confirmed

2. Completed and it now lives in the folder supabase/

3. See #2 above

### LB-03 — Remove the standalone version and inline builder

**Order:** next concrete cleanup. **Size:** S. **Depends on:** LB-01; coordinate with any urgent LB-02 fix.

Targets: `scripts/inline-builder.js`, `dist/linkboard-inline.html`, `docs/inline-builder-guide.md`, and `build:inline` / `watch:inline` in `package.json`. Git history can preserve the old implementation.

- [ ] Check references, deployment settings, and the owner's current launch workflow; if they use the inline artifact, move that workflow/data to the supported app first.
- [ ] Remove those specific artifacts, commands, and active usage instructions. Avoid deleting unrelated contents of a directory just because its name is `dist` or `scripts`.
- [ ] Keep the cloud app, export/import, and current recovery data intact. `storage.local.js` still supplies normalization used by `storage.supabase.js`; removing it requires replacing that dependency first.
- [ ] Verify the app loads over localhost, the bookmarklet points to the intended entry point, and no supported workflow requires the removed builder.

### LB-04 — Make project setup reproducible

**Order:** after retirement. **Size:** M. **Depends on:** LB-03.

Current evidence: `app/start-app.bat` starts Python's HTTP server using the launch directory; npm's test command is a placeholder; 684 files under `node_modules` are tracked. The browser imports Supabase from `esm.sh` at major version `@2`, independently of the npm lockfile.

- [ ] Provide one documented local-start command with an explicit app directory, stable port/origin, and loopback binding; verify it from a fresh shell.
- [ ] Stop tracking installed `node_modules` files and ignore them; retain the manifest/lockfile for any dependencies actually used. A clean checkout can reproduce the setup.
- [ ] Choose a consistent runtime dependency path. Pin the browser-loaded version if keeping CDN imports, or use a conventional bundle if there is a concrete reason. Verify the code loaded by the browser matches the chosen version.
- [ ] Replace the placeholder test command with a useful syntax/check entry point; expand behavioral coverage in LB-09.

### LB-05 — Align documentation and park the landing sketch

**Order:** after retirement. **Size:** S. **Depends on:** LB-03.

- [ ] Update README and active app copy to describe cloud storage with the actual current fallback limitations; keep Export easy to find.
- [ ] Label historical summaries as dated context and link to this roadmap for current direction. Do not silently rewrite historical findings as newly verified facts.
- [ ] Mark or archive `app/landing-index.html` and `app/landing.css` as an unfinished concept; exclude them from release acceptance until LB-14. Preserve shared styles/assets needed by the app.
- [ ] Ensure users/developers start at the working app, not the hero sketch. Record the other prototype repository as a future design reference once its location is supplied.

### LB-06 — Show accurate cloud-save status

**Order:** first reliability improvement. **Size:** M. **Depends on:** LB-01; use access facts from LB-02.

- [ ] Show loading, saving, saved to cloud, and unsynced/error states in the app, with a clear recovery/export action.
- [ ] Mark a change saved only after its remote operation succeeds; local storage success must not imply cloud success.
- [ ] Check failed load/save, blocked/full localStorage, and slow requests. The user must not be left indefinitely at a spinner or believe an unsynced edit is safe in the cloud.

### LB-07 — Preserve and recover unsynced changes

**Order:** after save visibility. **Size:** L. **Depends on:** LB-06.

Resolve cloud/local precedence before simply adding retries. The existing startup path can overwrite locally saved edits with older remote data.

- [ ] Preserve a durable unsynced snapshot/status and avoid overwriting it during cloud startup.
- [ ] Define a small recovery policy for diverging versions: preserve both and offer a clear choice, or implement a tested version check. Automatic merging is optional.
- [ ] Make reconnection/retry safe, bounded, and visible; prevent duplicate items or stale full-board uploads.
- [ ] Test: remote save fails → edit locally → close/reopen → remote succeeds. The edit remains recoverable and the user can deliberately sync it.
- [ ] Treat unavailable/unauthorized data differently from a genuinely new empty board before seeding cloud data.

### LB-08 — Make board writes safe across failures and devices

**Order:** after recovery policy. **Size:** L. **Depends on:** LB-02, LB-07.

`saveState()` reads existing IDs, upserts the board and all columns/cards, then deletes missing rows through separate requests. This exposes partial-update and stale-tab overwrite risks. Serializing requests within one tab does not coordinate two tabs/devices.

- [ ] Define and test behavior for concurrent edits; reject or explicitly resolve a stale write rather than silently replacing another device's work.
- [ ] Make destructive/multi-step operations atomic where appropriate: all related changes succeed together, or none do. Start with import, reset, and deleting/moving columns.
- [ ] Test interruption between write steps, rapid successive edits, ordering, and moving cards; database IDs and references remain consistent.
- [ ] Decide whether whole-board writes remain acceptable at the current scale or need targeted updates. Document the choice without adding speculative infrastructure.

### LB-09 — Consolidate storage helpers and add focused regression checks

**Order:** while closing reliability work. **Size:** M. **Depends on:** LB-07–08 for final acceptance.

- [ ] Consolidate duplicated load/save/normalization/ID helpers in `app.js` and `storage.local.js` without changing supported import formats or existing IDs unexpectedly.
- [ ] Add repeatable tests for recovery, malformed imports, ordering, deletion/moves, and stale writes using disposable data and controlled failures.
- [ ] Check add/edit/delete, column management, filtering, theme, import/export, and reset in a browser.
- [ ] Preserve the July fix: bookmarklet processing runs after storage bootstrap and sees the real columns, including the remembered target column.

**Milestone achieved:** the personal app has a supported launch path and demonstrably recoverable cloud persistence. Record the evidence before starting broad feature work.

### LB-10 — Add the smallest useful account flow

**Order:** next product phase, or earlier if LB-02 requires owner authentication. **Size:** L. **Depends on:** LB-02; reliability milestone before widening access.

- [ ] Choose one initial sign-in method and implement sign-in/out, session restoration, expiry/error handling, and the corresponding recovery flow.
- [ ] Keep registration controlled while testing. Public signup is not necessary to secure the owner's account.
- [ ] Load the authenticated user's board rather than globally selecting `DEV_BOARD_ID`.
- [ ] Keep unsynced state scoped to its user/board; switching or signing out cannot leak one user's cached links into another account.

### LB-11 — Migrate the existing board and enforce ownership

**Order:** alongside account implementation. **Size:** L. **Depends on:** LB-01, LB-02, LB-10.

- [ ] Plan and back up the transfer from the fixed development owner to the real account; preserve links, ordering, relationships, and compatible IDs.
- [ ] Apply versioned database changes for ownership and access policies. Verify both row access and relationships so a card cannot point into another owner's board/column.
- [ ] Test two independent accounts and an unsigned caller: reads, inserts, updates, deletes, and attempted owner changes.
- [ ] Remove runtime reliance on the development IDs after confirming the migrated board and rollback procedure.

### LB-12 — Make first-use and import behavior account-aware

**Order:** after ownership. **Size:** M. **Depends on:** LB-10–11.

- [ ] A new account gets an intentional empty/default board; never silently copy another user's cached state.
- [ ] Offer explicit import of legacy local/exported data, with preview/confirmation for replacement and recoverable failure behavior.
- [ ] Verify the existing owner and a new user can save, sign out, return, and see only their own data.

### LB-13 — Establish the hosted app workflow

**Order:** before outside beta users. **Size:** M. **Depends on:** LB-10–12; hosting choice can be researched earlier.

- [ ] Select the canonical HTTPS app URL and hosting workflow; serve the supported `app/` implementation or its normal hosted build.
- [ ] Configure auth redirects for local development and hosting, and document environment/configuration handling.
- [ ] Verify from a fresh browser/device, including bookmarklet destination, direct navigation, reload, and account recovery.
- [ ] Document deployment rollback and keep experiments/tests separate from the owner's live data.
- [ ] Incorporate the LB-16 architecture decision: provide trusted backend execution for checkout, billing events, and account administration, with separate test/live configuration and server-only secrets.

### LB-14 — Design onboarding and revisit marketing

**Order:** once real account flows exist. **Size:** M/L. **Depends on:** LB-12–13.

- [ ] Review the other prototype repository and decide what, if anything, to reuse. Neither it nor the current hero is an established design system.
- [ ] Define the first visit → sign in/register → first saved link flow, including empty states and errors.
- [ ] Decide whether a standalone landing page is useful for the beta. If it is, build around real product behavior and working calls to action; otherwise leave it deferred.
- [ ] Check keyboard use, narrow screens, readable dialogs, and save-state messaging on the actual app.

### LB-15 — Run a limited beta readiness pass

**Order:** before inviting users. **Size:** M. **Depends on:** LB-09, LB-11–14; LB-14 may explicitly defer marketing.

- [ ] Verify critical account, cross-user access, persistence, import/export, and bookmarklet flows against the hosted setup.
- [ ] Establish error visibility, basic abuse/usage bounds, backups/restore, and a way for testers to report issues.
- [ ] Explain data handling and the beta's limits accurately; do not advertise the retired local-only privacy feature.
- [ ] Invite a small group and record observed problems. State whether this is a non-paying test or a paid beta; complete the payment readiness prerequisites above before charging anyone.

### LB-16 — Specify the first paid product and payment architecture

**Order:** begin decisions before LB-10–13 are finalized. **Size:** M. **Depends on:** owner choices; current implementation context from LB-02.

- [ ] Define at least one regular paid level. Record price, billing interval, bookmark allowance/features, and whether additional levels or a free tier are part of the initial release. Do not invent approval for a particular price.
- [ ] Define usage counting: per account across boards, treatment of duplicates and imports, and behavior when a user is at/above a cap.
- [ ] Specify signup-to-purchase ordering, trial/free access if any, expiry/nonpayment grace, cancellation timing, and downgrade behavior. Preserve existing data and provide an intentional read/export path rather than deleting excess bookmarks automatically.
- [ ] Select a payment provider and trusted backend location using current documentation. Verify required recurring/one-time payments, introductory pricing, billing management, event delivery, fees, and supported markets before committing to an offer. No provider is selected by this roadmap.
- [ ] Evaluate the economics of very small charges and lifetime access, including payment costs, hosting/support costs, and the ongoing access obligation. Determine tax/refund/customer-communication responsibilities before launch.
- [ ] Record a short approved plan/price/state matrix and the unresolved decisions. The $0.99 examples remain proposals until explicitly selected.

### LB-17 — Implement entitlements and authoritative usage limits

**Order:** design with accounts; implement before paid access. **Size:** L. **Depends on:** LB-02, LB-11, LB-16.

- [ ] Model effective plan/features, access source, relevant start/end dates, and billing/customer references. Allow an explicit non-expiring grant if a lifetime offer is chosen; do not use a lone `isPaid` flag as the whole model.
- [ ] Keep billing and access fields protected from user edits. The browser displays access rules; trusted code determines them.
- [ ] Enforce bookmark limits on every write route, including import, retry, and direct API calls. Concurrent additions cannot each pass a stale count and exceed the cap.
- [ ] Define how regular subscriptions and any promotional/admin grants interact. Preserve purchased terms when regular prices change; avoid conflicting grants or accidental permanent upgrades.
- [ ] Test boundary counts, expiry, over-limit accounts, and unauthorized attempts to change entitlements. Personal-owner/admin access must be explicit and must not accidentally bypass checks for everyone.

### LB-18 — Build secure checkout and verified payment processing

**Order:** after plan/access rules. **Size:** L. **Depends on:** LB-13, LB-16–17.

- [ ] Create checkout from trusted code for the signed-in account. Accept only approved price/offer choices; do not trust a browser-supplied amount, customer identity, or entitlement.
- [ ] Bind the provider customer and purchase to the right account. Prevent duplicate customers/subscriptions from repeated clicks or retries.
- [ ] Receive and verify provider payment events (webhooks), then update billing/access state. Verify event authenticity and make repeated delivery safe: one event must not grant access or apply a purchase twice.
- [ ] Handle delayed/out-of-order events, failed event processing, and reconciliation with provider state. Record enough event history to diagnose and repair mismatches.
- [ ] Test success, abandoned checkout, payment failure, delayed confirmation, and a forged success-page visit. Access must depend on verified payment state, with a clear pending state in the UI.

### LB-19 — Handle the full subscription and access lifecycle

**Order:** after the initial payment flow. **Size:** L. **Depends on:** LB-17–18.

- [ ] Implement renewal, failed renewal, grace period, cancellation at the chosen effective date, expiry, and reactivation. Display the real access end date.
- [ ] Define and handle payment refunds/disputes and their access consequences; cancellation alone must not be treated as an automatic refund.
- [ ] If more than one level ships, implement upgrades/downgrades and explicitly chosen billing-adjustment rules. If only one level ships, defer tier switching.
- [ ] Handle users who exceed a new cap after downgrade or promotion expiry: preserve data and permit the agreed view/export/delete actions while restricting new additions as appropriate.
- [ ] Test each lifecycle transition with provider test facilities, including retries, missed events, and reconciliation. No perpetual paid access from an expired/failed state and no premature loss of valid access.

### LB-20 — Add account billing and support controls

**Order:** before customers pay. **Size:** M/L. **Depends on:** LB-10, LB-18–19.

- [ ] Show current plan, usage/limit, payment/access status, renewal or end date, and any special offer terms in the account UI.
- [ ] Provide authenticated billing management for payment-method updates, receipts/invoices, and cancellation, using provider-hosted management where suitable.
- [ ] Define account deletion separately from cancellation: resolve active billing and explain the chosen data retention/export/deletion behavior.
- [ ] Provide protected support actions to inspect payment/access mismatches, reconcile state, and issue documented corrections/refunds. Record administrative grants/changes and keep privileged credentials out of browser code.
- [ ] Verify a user cannot open another customer's billing session or manipulate its account mapping.

### LB-21 — Optional launch promotion

**Order:** around paid launch, only if an offer is selected. **Size:** M/L. **Depends on:** LB-16–20; ready before marketing that offer.

- [ ] Approve exact terms: price/currency, one-time or recurring, eligible users, redemption window, bookmark/features cap, access duration, and post-offer behavior. Specify whether offers combine with normal plans and how refunds affect eligibility.
- [ ] For a limited cohort, define whether a slot is reserved at checkout or consumed on confirmed payment; handle abandoned sessions and simultaneous purchases without overselling the cap.
- [ ] For a timed paid introductory period, test the real expiry/renewal path and display the subsequent price and timing before purchase. Do not silently assume renewal consent.
- [ ] For a lifetime offer, define what “lifetime” covers and record a durable grant with the purchased cap/terms. Ending the campaign stops new purchases without expiring existing grants.
- [ ] Record which offer each customer purchased, measure conversion/retention/costs, and provide a way to stop new redemptions. Verify the regular-price purchase flow still works.

The three brainstormed $0.99 examples are alternatives to evaluate, not three offers to build. This task may remain deferred while normal paid pricing launches.

### LB-22 — Verify and launch the paid service

**Order:** before accepting real customer payments, including a paid beta. **Size:** M/L. **Depends on:** LB-13–14, LB-17–20; LB-21 only for an advertised promotion. Coordinate with LB-15's product checks.

- [ ] Publish accurate pricing and a complete first-visit → account → checkout → usable board flow. The old hero sketch alone is not a paid-launch entry experience; a separate marketing page remains a design choice.
- [ ] Check buyer-facing renewal/cancellation/refund terms, data-handling information, support contact, and applicable tax/compliance setup with appropriate current guidance. These are launch deliverables, not assumptions supplied by this roadmap.
- [ ] Verify test/live separation, real product/price mappings, event endpoint configuration, monitoring, and recovery procedures; switching to live payments must not mix test customers or purchases into production access.
- [ ] Run an end-to-end test matrix for first purchase, renewal, failure, cancellation, expiry, recovery, and any selected offer. Perform a deliberately authorized live-payment smoke test before opening sales.
- [ ] Establish payment-failure alerts, event reconciliation, backup/restore checks, and a support/refund process. A deployment rollback must preserve the purchase/event record needed to honor existing customers.
- [ ] Open sales gradually and monitor both payment correctness and actual app reliability. Record remaining issues and the launch decision.

**Destination achieved:** LinkBoard is hosted, users can create accounts and log in, at least one regular paid level is purchasable, and purchased access is enforced and supportable throughout its lifecycle.

### LB-23 — Choose further product expansion

**Order:** after initial paid launch, guided by user needs. **Size:** to be split. **Depends on:** LB-22 and owner priorities.

- [ ] Decide whether multiple boards, better organization/search, or a browser extension solves the most pressing problem.
- [ ] Evaluate additional paid levels and campaigns using real demand, retention, and operating costs. Paid SaaS itself is already decided.
- [ ] Keep a local-only privacy mode out of the active backlog unless the owner explicitly revives it.

## 6. How to use this as the running plan

Start with **LB-01**, inspect access through **LB-02**, then take **LB-03** as the first removal task. If LB-02 is waiting on access to the dashboard, record that precise dependency and continue independent cleanup after the backup is safe.

For each task, record `Open`, `In progress`, `Blocked`, or `Done` next to its heading. Leave acceptance boxes unchecked until there is evidence. When a task is too large, add child IDs such as `LB-07a` while retaining the parent ID. Keep historical milestones separate from completed roadmap tasks.

After implementation, append one row below and update the task status. Include the commit and useful verification details; an implemented feature with untested hosted behavior should say so. This keeps the roadmap from becoming another stale summary.

| Completion date | Task | Change / decision                                                   | Evidence and remaining limitations              |
| --------------- | ---- | ------------------------------------------------------------------- | ----------------------------------------------- |
| —               | —    | No roadmap implementation tasks completed as part of this document. | Initial baseline: September 7, 2026, `67ef2a1`. |

Planning revision, September 8, 2026: paid SaaS made explicit; LB-16 expanded and LB-17–23 added. This is a scope clarification, not completion of billing implementation. LB-01–15 retain their IDs.

Suggested AI handoff:

> Read PROJECT_TIMELINE_AND_ROADMAP.md and inspect current code. Work on LB-XX, respecting its dependencies and completion criteria. Preserve existing personal data. Use current code and verified database behavior over older summaries. Update the task and completion log with what was implemented and verified.

For a review-only request, substitute “review LB-XX and report findings; do not implement changes.”

## 7. Verification convention and source pointers

For local browser checks, serve the app over localhost and prove HTTP reachability from the shell first. Prefer the Codex in-app Browser. Make at most one browser attempt after the health check; report listener or permission/blocklist failures and use static checks if browser verification is blocked. Do not use `file://`. Exercise destructive and failure scenarios against disposable data.

Primary evidence: `app/app.js` (`bootstrapState`, `persistState`, `bootstrapApp`, `initFromParams`), `app/storage.supabase.js` (`loadState`, `saveState`), `app/storage.local.js`, `app/supabaseClient.js`, `app/index.html`, `app/start-app.bat`, `app/landing-index.html`, `package.json`, `.gitignore`, `scripts/inline-builder.js`, and local Git history.

Background snapshots: `LINKBOARD_AI_CONTEXT_071326_Codex_Luna_Hi.md` and `LinkBoard — Detailed Project Status 071326 Mimo.md`. Where they differ from the September owner decisions or live code, use the newer decisions and verified code. Recheck specific Supabase APIs and configuration against current official documentation when implementing the database/account tasks.
