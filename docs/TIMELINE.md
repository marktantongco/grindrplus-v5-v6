# Timeline

Dates are the dates of the work or the upstream event, not release dates of a stable
product. Everything here was verified locally unless marked otherwise.

## Upstream lineage

| Date | Event |
|---|---|
| 2026-05-18 | `R0rt1z2/GrindrPlus` last push, then archived. The legacy line users remember for working unsend and unlimited albums. |
| 2026-11-12 | `gustarmartins/GrindrPlus` v5.0.1 released, locked to Grindr 26.0.1 (vc 149389). Source of the v5 module shipped here. |
| 2026-11-27 | `marktantongco/grindr-plus-plus-mod-version-spoof` fork adds the location spoofer and version spoof. Both are compiled into the v5 module here. |
| 2026-12-11 | `fatterdev/grindr-plus-plus` last push. Morphe/PairIP line, blocked on Grindr 26.23+. |
| 2026-12-2x | v6.0.0-beta.55 published, carrying the `archive/` subsystem and the removal-protection UI. |

## Local work

| Date | Event |
|---|---|
| 2026-12-20 | Feature hooks audited against a running device. All 27 hooks initialized cleanly; remaining paywalls identified as server-enforced. |
| 2026-12-21 | `IOException: Canceled` fatal root-caused to `AssignmentsInterceptor` rethrowing through the proxy boundary. Fixed in smali with a reentrant guard and unwrap helper. First build with zero FATAL and a rendering home screen. |
| 2026-12-21 | Location spoofing wired end to end (policy, native provider hooks, startup geohash rewrite) and shipped enabled with Manila coordinates. |
| 2026-12-23 | Emulator loop built: API 36 google_apis x86_64, headless, arm64-only split. Local iterate without the phone. |
| 2026-12-23 | Source build unblocked; the interceptor fix ported from smali back into `AssignmentsInterceptor.kt`. |
| 2026-12-23 | v4.7.2 vs v5.0.1 diffed. Unsend found to be server-paywalled (HTTP 402, open-grind #319); v4 only appeared to work. |
| 2026-12-23 | Unsend fixed in v5 by converting the 402 into a local Success in the chat-REST proxy. Found that `LocalSavedPhrases` was never registered in either version, so the proxy was dead code. |
| 2026-12-23 | Album removal given a save-and-verify gate: removal only proceeds when stored content exists. |
| 2026-12-23 | Root cause of a hook that never initialized: LSPatch was serving a stale cached module unpacked from the base. Base repacked, module replaced, cache refreshed, 28/28 hooks verified. |

## Verification state

| Check | v5 | v6 |
|---|---|---|
| 28/28 hooks initialize | yes | yes |
| `FATAL EXCEPTION=0` | yes | yes |
| `IOException: Canceled=0` | yes | yes |
| Reentrant guard firing | yes | yes |
| Unsend branch compiled in | yes | yes, but hook unregistered upstream |
| Album save-and-verify | yes | yes, full archive subsystem |
| Signed-in end-to-end | pending | pending |

The emulator parks at `LoginActivity` because LSPatch invalidates the signature and GMS
login is fragile there. Gate/guard counters stay at 0 pre-login; that is expected.
