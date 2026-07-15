# Shipping High-Blast-Radius Features Safely

How to build features that touch shared, cross-cutting state — org switching, calendar rendering, analytics — without them exploding after release.

Companion to `mapping-playbook.md` and `diagnose-before-dispatch-loop.md`.

---

## The mindset shift: hold less in your head, trust the system more

The real pain: "everything I touch has 100 things behind it that break. I spend my time trying to hold the whole system in my head."

That strategy does not scale. Your head has a fixed limit; the system keeps growing. Every new feature built on shared state (org switch, calendar rendering, analytics) adds another layer of "100 invisible things" you have to remember. Sooner or later one slips, and it breaks in production with 121 orgs watching.

The way out is not a better memory. It is moving the weight from your head into the system:

- **The 100 hidden things do not disappear. They become cheap instead of invisible.**
- A written invariant replaces "remember to send the header" with "grep tells me who does not."
- A flag replaces "I hope I did not break anything" with "broken for 3 test orgs only."
- A test at the right layer replaces "I checked all 8 call sites" with "there is one truth and it is covered."
- Green CI replaces "I think it compiles and passes" with "CI tells me."
- A blast-radius note replaces "nobody knew" with "I said it before it broke."

Master rule: **your job is not zero bugs — it is zero surprise bugs.** The bug that sinks you is the one that shipped without anyone knowing it was there. The five techniques below exist to turn invisible bugs into visible, cheap ones.

---

## 1. Feature flags / gradual rollout

**Principle.** A high-blast-radius feature should not go to 100% of users at once. It ships behind a remote boolean, on for N trusted orgs first, and only then for everyone. If something breaks, it breaks for 3 and you turn it off — not for 121 and an emergency revert.

**Real example (what exists today).**
- **iOS (`mobile-flyra`): no flag infra at all.** No remote config, no env gate. Everything merged ships to everyone in the next build.
- **Web (`CRM`): flags exist, but they are global, not per-org.** `crm-admin/lib/feature-flags.ts` exposes env booleans (`process.env.ENABLE_SMS === 'true'`, etc.) via `/api/feature-flags`. There is even a good kill-switch precedent: `VOICE_GLOBAL_KILL_SWITCH`. But these are deploy-time global toggles: on/off for *everyone*, not for "these 3 orgs." They do not support gradual rollout.

The case this would have prevented: **#262 (org switcher) shipped straight to 121 orgs.** The #280-#290 bug cluster (caches retaining the previous org's data) surfaced in production. With a per-org flag turned on for 3 internal test orgs first, those same cache bugs show up with 3 internal users, not 121 real clients. Same bug, 40x smaller blast radius.

**Concrete next action.** It is now nearly free: the PostHog SDK was integrated into the app with #238, and PostHog ships native feature flags with per-group targeting. `Analytics.track` already attaches `groups: ["organization": orgId]`. Minimum viable:
- Wrap `PostHogSDK.shared.isFeatureEnabled("flag_name")` in an `Analytics.isEnabled(_:)` helper that respects the org group already set.
- Debut it on the next cross-cutting feature (immediate candidates: #245 session replay, or the #238 root-cause). On for pilot orgs; expand once clean.

No new dependency, no new service. Reuse what is already wired.

---

## 2. Written invariants

**Principle.** A rule that lives only in your head ("every request carries the active org in the header") is a silent bug class: every new call site can violate it and nobody notices until one tenant sees another's data. Writing it as a verifiable invariant turns it into something you can audit with grep, not remember.

**Real example (one you already wrote).**
`docs/maps/INVARIANT-x-flyra-org-id-web-backend.md` (verified @ e467f40). It states:

> every request to web-backend carries the active org in `x-flyra-org-id`; the server resolves the tenant from that header, or falls back to `memberships[0]` (the most recent one, NOT the active org).

Why it works: it does not describe code, it describes a **rule with complete surface coverage**. The table lists every group-A (web-backend) call site and marks each `holds` / `violates`. That exposed the invisible part: there are two transport paths, and path B (`sendWithAuthRetry` in `SupabaseClient.swift`) **does not inject the header** — each caller has to set it by hand. Zero occurrences of `x-flyra-org-id` in the entire `SupabaseClient.swift`. The unheadered requests the map found were cross-org-bleed bugs **caught before they happened**, not after. That is exactly "make the 100 things cheap": the rule plus the table make violating it a grep, not a surprise. This is the invariant-map pattern from `mapping-playbook.md` applied to a real tenant-isolation rule.

> **Caveat — the flagship example is itself an invisible invariant right now.** This doc lives on the **unmerged** branch `feat/org-switcher-membership-data` (commit `1f91cfb`), not on `main`. An invariant nobody can find is an invariant nobody enforces. **Next action: move it to a permanent location (`main` / a durable `docs/` path) so it does not become the very thing it warns against.**

**Concrete next action: the missing invariant.**
`docs/maps/INVARIANT-org-switch-cache-clear.md`. This is the absent rule behind the #280-#290 cluster. It should state:

> **Invariant:** in `AuthenticationManager.switchOrganization`, EVERY org-scoped cache or state is invalidated before the new org's UI renders. No cache retains the previous org's data.

With a surface table just like the header one:
- Confirmed switch point: `AuthenticationManager.switchOrganization` already sets `activeOrgId` (:1306) and invalidates the org cache (:1307). That is *one* cache.
- The missing column: **every other org-scoped cache** — whatever #280-#290 showed retaining stale data. Each one: file:line, cleared on switch yes/no.

Just as the header map exposed path B, this table exposes which caches nobody clears.

---

## 3. Tests at the right layer

**Principle.** A green test does not prove the feature works. It proves the layer you tested works. If the bug lives one layer up, the test passes and the bug ships anyway. **When a bug comes back 3+ times, your test is at the wrong layer — move it to where the truth is decided once.**

**Real example: the six-round bug in #238.**
The symptom "confirm paid when it was not persisted" came back SIX times in review. There were tests, and they passed: `InvoicePaidEventResolverTests` covered the string resolver (`sync_error` -> `invoice_payment_captured`, etc.). Correct. But the bug did not live in the resolver — it lived one layer up, in the UI message:

```
(a) syncStatus  -> resolver              [tested, correct]
(b) Analytics.track(event)               [derived from resolver, correct]
(c) paymentSuccessMessage = "...paid"    [assigned by hand, UNCONDITIONAL, untested]
```

Each round fixed (a)/(b) for one path; (c) kept saying "paid" across all three paths (saved-card, tap-to-pay, zero-dollar). The test was on the resolver; the truth was decided in three loose message assignments.

The real fix is not another message test. It is moving the truth to a single place: a `PaidOutcome { paid, capturedUnsynced, failed }` enum, computed once from the persisted result, governing event + message + status together. When there is one source, the test of that source covers all three layers. Round 7 does not exist.

General rule: **if you have patched the same symptom 3 times, stop patching paths and find where it should be decided once.** That is where the test belongs.

**Concrete next action.** Two:
1. Implement `PaidOutcome` (1 file, 3 sites) and test the outcome -> event/message/status mapping on the enum, not per path.
2. The org-switch analog: a test asserting that **no cache retains previous-org data after `switchOrganization`**. That test is the executable form of the technique-2 invariant. If the invariant is the rule, this test is its contract.

---

## 4. CI safety net

**Principle.** Green CI turns "I hope I did not break anything" into "CI tells me I did not." Without it, every PR depends on you remembering to run Cmd-U locally and on the suite being healthy — two more things that depend on your head.

**Real example: the current state of mobile-flyra.**
- `.github/workflows/` has only two jobs: `auto-merge.yml` (automatic squash-merge + Discord notification) and `pullfrog.yml` (the review bot, advisory).
- **There is no job running the test suite on PRs.** Pullfrog reviews; nobody compiles or runs Cmd-U in CI. PRs auto-merge on approval, with no test gate.
- And even if you added the job today, **the suite does not pass end-to-end.** `OrganizationTimeZone.current` in `CalendarView.swift:10` calls `MainActor.assumeIsolated({ ... currentOrganization?.timezone })`. `assumeIsolated` traps when called off the main actor. In a full Cmd-U run, a calendar path that hits it off the main queue **crashes the whole test process** and takes the entire run down with it. One crash tears the net.
  - **Note:** the calendar test itself is healthy. `crowdedEventsShrinkToAvoidOverlappingNextJobInSameColumn` (`CalendarTimeLayoutTests.swift:162`) is pure layout logic and passes fine. What detonates the suite is the `MainActor.assumeIsolated` call in `CalendarView.swift:10`, not the test.

The trap: having no CI *feels* the same as having CI, as long as nothing breaks. The difference only shows up the day you break something — and that day is too late.

**Concrete next action. To reach a green suite:**
1. Fix `OrganizationTimeZone.current`: do not assume isolation off-main. Resolve the timezone safely outside the main actor (pass the value in, or hop to main explicitly), so the suite stops self-destructing.
2. Run a full local Cmd-U and list whatever stays red (the `assumeIsolated` crash was likely masking other failures).
3. Add a `test.yml` workflow (`xcodebuild test`) as a **required check** on the protected branch, before auto-merge. Make auto-merge depend on green tests, not just approval.

---

## 5. Make risk visible

**Principle.** The bug that sinks you is not the most severe one. It is the one that shipped without anyone knowing it was there. Your job is not zero bugs — it is zero surprise bugs. Everything you know is risky and did not say is surprise debt.

**Real example: your own moves today already ARE this technique.**
- **The two-repo sweep** (mobile + CRM) for the header invariant: you did not assume the sender complied; you looked at the consumer and mapped the whole surface. That made path B (no header) visible.
- **The PostHog state map** (#238/#245/#277): instead of "PostHog is ready," you produced what ships today, what does not, and why — with the UI-message gap, the runtime-unverified masking gate, and the public key as a product decision. Nobody is surprised later because it is all said up front.
- **The heads-up to a teammate:** flag it before, not explain it after.

These are not extras. They are the technique: moving risk out of your head (private) into the record (shared), where the team can see it and decide.

**Concrete next action.** Make it the default, not the heroic case:
- Every high-blast-radius PR carries a "blast radius" section: what shared state it touches, what could break, what you verified and what you did not.
- The "what I did not verify" field is the most important one. It is the list of potential surprises, said out loud. A masking gate that was not exercised at runtime, written in the PR, is not a surprise — it is a known task.

---

## When to reach for which: solo vs team

Two techniques you switch on yourself, today, without anyone's permission. Start there — they depend most on your head and least on coordination:

| Technique | Solo / Team | Why |
|---|---|---|
| **Written invariants** | **Solo** | A `.md` with a table. You need nobody. Highest immediate return: turns a silent bug class into a grep. Start with the cache-clear invariant. |
| **Tests at the right layer** | **Solo** | A design decision of yours (where the truth lives). `PaidOutcome` and the cache test need no coordination. |
| **Make risk visible** | **Solo (but for the team)** | You write it; the value is the team reading it. Cheap, and you already do it. Formalize it as a PR section. |
| **CI safety net** | **Team** | Touches protected branches, required checks, and the shared auto-merge. Fixing the crash is solo; making it a gate needs agreement. |
| **Feature flags / rollout** | **Team** | Gradual rollout means coordinating pilot orgs, and web already has flag conventions worth not diverging from. The base (PostHog helper) is solo; the rollout process is the team's. |

Suggested order: cache invariant (solo) -> cache test (solo) -> fix the CalendarView crash and get a green suite (solo) -> CI as a gate (team) -> flags helper (solo) -> gradual rollout as practice (team). Each step takes weight off your head and puts it somewhere you will not forget.

---

*The goal is not to understand the whole system. It is to build a system that does not require you to understand the whole of it to avoid breaking it.*
