<!--
  ORIGINAL / RAW: the Tathlith (تثلیث) skill exactly as it was used while
  hardening AROPL-VPN, kept for history. It is project-specific (paths,
  layers and rules name AROPL-VPN files). For a version you can use on any
  codebase, see skills/trinity/SKILL.md.

  Redactions: values that should not be public were replaced with
  `<redacted>` (category: release signing certificate fingerprint).
  Nothing else was changed.
-->

# Tathlith (تثلیث): AROPL-VPN optimization loop (light)

Trigger: the user says "تثلیث", "tathlith", or the old name "aropl-vpn-optimize".

Goal: make AROPL-VPN more stable and efficient without changing its protocols or connect behaviour. Replies in Persian.

## Fixed rules
- Exactly 3 cycles, then a final stage, then STOP and wait for the developer's real-device test and approval. No further changes without approval.
- Keep: Mozilla HTTP/2 CONNECT (MASQUE, TCP/2499) + WARP (aether) + hev TUN; connect stays sequential (direct first, WARP after). The only racing allowed is the user-approved WARP race (plain WARP vs WARP through Mozilla) on the Telegram group-call switch (warp_always, warp_path=auto). Do not touch `core/internal/service/auto_relay.go` or the `core/internal/routing/apps.go` lists.
- No security regressions, traffic leaks (DNS, IPv6, bypass), or credential/secret exposure. Never print keystore or signing secrets.
- No unrelated refactors. No release, tag, public draft or `.github/updates.json` change.
- Never claim a test passed unless it ran and passed. No real-world VPN testing by the agent.

## Light design
- Cycle 1: full `ponytail-audit` of the connect/network stack (core service, proxy, warp, routing, resolver/DNS, TUN glue) and Android `CoreService`/VpnService. Skip items already fixed in earlier audit reports in the project `work/` folder.
- Cycles 2 and 3: audit only what the previous cycle changed, its callers, and one not-yet-read area (cycle 2: Android Kotlin + Dart connect UI; cycle 3: DNS/fakedns, h3/h1 sessions, update/signature path). Same audit rules.
- Fix only Must fix and Should fix with a concrete failing case. Nice-to-have only if a few lines. An item needing a new state machine or >~80 lines becomes "proposed", not built.
- Ponytail full for fixes: smallest change, prefer deletion, one test per non-trivial logic change (check that it fails without the fix).

## Tathlith lens inside each audit
Full text: project `work/tathlith/` (SKILL.md + references/layers.md, coherence.md, stacks.md; mapper `work/tathlith/scripts/map_layers.py`). In every cycle's audit:
- Layers (fixed): ظاهر = `app/lib/ui` (Flutter); درب = `app/lib/core`, Kotlin `CoreService`/`MainActivity`/`Tun2Socks`, `core/mobile`, `core/internal/service` (orchestration + API), MethodChannel/JNI; معنا = Go `proxy`, `warp`, `routing`, `resolver`, `tun`, hev C. The mapper misclassifies vendored C and `service`; run it only in cycle 1, as a lead.
- Each finding also says: cause-layer vs felt-layer, and evidence = measured / read / predicted.
- Check the three seams (aligned / strained / broken, file:line): UI only shows what core confirms (one "connected" rule); UI rebuilds only on real change; the door is the only path to the core, small payloads, no blocking native call on main.
- Measure, don't guess, for Go cost claims: throwaway benchmark outside the repo (examples in `work/tath-bench/`). Flutter/device numbers: mark predicted.
- Rank by Impact×Confidence×Effort; a broken seam outranks a similar score. Only Must/Should with a concrete case get built.

## Each cycle
1. Audit (with the Tathlith lens), write `work/opt-cycle-N-audit.md` (Persian, ponytail-audit format plus layer, seam and evidence tags).
2. Fix confirmed items (ponytail full).
3. Run: `go vet ./...`, `go test ./...`, `go test -race` on proxy/service/warp/routing/resolver (Go `/tmp/go/bin`, `GOTOOLCHAIN=local`, `CC=/tmp/zcc` for race); `flutter analyze` if `/tmp/flutter` works; Android build via CI (`test`, `android` jobs on the PR; rerun Maven 429 flakes max 3). Fix any failure before moving on.
4. Review own diff (ponytail-review rules) and fix what it finds.
5. Checkpoint: one commit per cycle on branch `opt/3cycles` (message `opt cycle N: ...`), pushed, CI green on the PR.

## Final stage
1. Final `ponytail-review` of the whole branch diff vs main; fix only real bugs it finds.
2. Full test suite + CI Android build green.
3. Squash-merge the PR into main (standing OK after CI green). No version bump on main.
4. Private test build: branch `test/<next>-test` = merge + pubspec version bump above the last test versionCode, workflow_dispatch build, draft prerelease named "TEST <v> (not for public)", no tag. The release job skips on manual branch runs: create the draft via API and attach APKs fetched through a temporary workflow branch, then delete temp branches/runs. Verify cert SHA-256 `<redacted>`. Give the UNIVERSAL APK to the user as an attachment.
5. Report: per-cycle fixes (file:line, test), test results actually run, proposed-not-built items, remaining risks, known limitations. Then stop.

GitHub: `apicall github <endpoint>` with `credentials: [{"provider":"github"}]`; no GraphQL; draft PR → `pull_ready_for_review` (id=node_id) before `pull_merge`.
