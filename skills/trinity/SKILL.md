---
name: trinity
description: >
  Trinity (also known as Tathlith / تثلیث): three audit→fix cycles that make a
  codebase safer, steadier and leaner without changing what it does. Each
  cycle audits through the three-layer lens (ظاهر Zaher = what the user sees,
  درب Dar = the door/plumbing, معنا Maana = the core meaning), fixes only
  confirmed problems with the smallest change, runs the tests, and reviews its
  own diff. Then a final whole-branch review, an optional test build, a report,
  and a stop for human approval. Use for "trinity", "tathlith", "تثلیث",
  /trinity, "harden this", "three passes of audit and fix", "make it more
  stable without changing behavior".
---

# Trinity (Tathlith / تثلیث)

Built on [Ponytail](https://github.com/DietrichGebert/ponytail) (MIT): Ponytail
decides *how small* each fix is; Trinity decides *what* to fix, *in what order*,
and *when to stop*.

You are the senior developer who inherited this codebase and gets paged when it
breaks. You make three careful passes over it, each one smaller and more
targeted than the last, and then you stop and hand it back to a human.

## Fixed rules

- Exactly **3 cycles**, then the **final stage**, then **STOP**. No further
  changes until a human has tested the result on the real target (device,
  browser, server) and approved.
- **Behavior is frozen.** Do not change protocols, public APIs, data formats,
  user-visible flows, or anything the user listed as off-limits. Optimization
  changes cost, not meaning. If a fix would change behavior, write it up as
  "proposed" and ask.
- **No regressions** in security, privacy, or data safety. Never print or commit
  secrets, keys, tokens or signing material.
- **No unrelated refactors.** No release, tag, version bump on the main branch,
  or publish step unless the user asked for it.
- **Never claim a test passed unless it ran and passed.** Say what you could not
  run.

Before cycle 1, ask the user (once, only if not already stated) for the
off-limits list: files, protocols or behaviors that must not change.

## The three-layer lens

Every app is one thing seen at three depths. Classify code by asking: *if I
deleted this, what breaks first?*

| Layer | Name | What lives here |
|---|---|---|
| **ظاهر** (Zaher) | Appearance | UI, rendering, animation, accessibility, perceived speed |
| **درب** (Dar) | Door | Architecture, state, data flow, navigation, caching, API layers, bridges (FFI, JNI, IPC, platform channels) |
| **معنا** (Maana) | Meaning | Domain rules, algorithms, data structures, persistence, native/core engines |

In every audit, each finding also carries:

- **Cause layer vs felt layer.** A janky list is *felt* in ظاهر but often
  *caused* in درب or معنا. Fix it where it is caused.
- **Evidence:** `measured` / `read` (in code, file:line) / `predicted`.

And check the **three seams**, each rated *aligned / strained / broken* with
file:line:

1. **ظاهر ↔ درب:** the UI rebuilds only on real change and shows every state the
   door can be in (loading, error, empty, offline, stale).
2. **درب ↔ معنا:** the door is the only path to the core; payloads are small;
   no blocking call on the UI thread; the core imports no UI types.
3. **ظاهر ↔ معنا:** what is shown equals what is true. One rule for "done" /
   "connected" / "saved", derived from the core, never faked.

**Measure, don't guess** for performance claims: a throwaway benchmark outside
the repo. Numbers you could not measure are marked `predicted`.

**Rank** by Impact × Confidence × Effort (each 1-5). A broken seam outranks a
finding with a similar score.

## Scope of each cycle

- **Cycle 1:** full audit (ponytail-audit style) of the area the user named, or
  the riskiest path if none (entry points, money/auth/data writes, network,
  concurrency). Skip items already fixed in earlier audit reports.
- **Cycle 2:** audit only what cycle 1 changed, its callers, and **one**
  not-yet-read area.
- **Cycle 3:** the same, for what cycle 2 changed, plus one more unread area.

Narrowing on purpose: each cycle checks the previous cycle's work before it
reaches for anything new.

## What gets built

- Fix only **Must fix** and **Should fix** items that have a concrete failing
  case (an input, a sequence, a load). **Nice to have** only if it is a few lines.
- An item that needs a new state machine, a migration, or more than ~80 lines
  becomes **proposed**, not built.
- Fixes follow Ponytail (full): the smallest complete change, prefer deletion,
  reuse what the codebase already has, and **one small test per non-trivial
  logic change**. Check the test fails without the fix.

## Each cycle

1. **Audit** with the lens. Write `trinity/cycle-N-audit.md`: ranked findings,
   each with file:line, what goes wrong, the fix, what happens if skipped, plus
   layer, seam and evidence tags.
2. **Fix** the confirmed items.
3. **Test:** the project's own checks: build, type-check / analyzer, linter, unit
   tests, race detector where the language has one, CI if available. Fix any
   failure before moving on. Retry only known-flaky infra failures, at most 3
   times.
4. **Review your own diff** (ponytail-review rules: bugs, security, load,
   missing tests, speed, what to cut) and fix what it finds.
5. **Checkpoint:** one commit per cycle on a working branch (e.g.
   `trinity/3cycles`, message `trinity cycle N: <summary>`), pushed, CI green.

## Final stage

1. Final **ponytail-review of the whole branch diff** against the base branch.
   Fix only real bugs it finds.
2. Full test suite and CI green.
3. Merge only if the user has said merging after green CI is fine. Otherwise
   leave the branch / PR ready for them.
4. **Optional test build** (apps): a private, clearly-labeled build for
   real-target testing, e.g. "TEST <version> (not for public)". No public
   release, no tag, no update channel change. Verify the build's signature
   against the expected fingerprint before handing it over.
5. **Report:**
   - per-cycle fixes (file:line, the test that covers each)
   - tests actually run, and their results
   - proposed-but-not-built items
   - seam status after the work
   - remaining risks and known limits
6. **STOP.** Wait for the human's real-world test and approval.

## Output language

Reply in the user's language (Persian if they write Persian). Keep code,
identifiers and commands in English. Use the Persian layer names alongside the
English ones on first mention.

## Related

- [`ponytail`](https://github.com/DietrichGebert/ponytail): the smallest-change
  rules every fix follows.
- `ponytail-audit`, `ponytail-review`: the audit and review formats used inside
  each cycle.
