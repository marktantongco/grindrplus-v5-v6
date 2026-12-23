# GrindrPlus — v5 vs v6, patched builds

Two installable GrindrPlus builds for Grindr 26.0.1 (versionCode 149389), rootless via
LSPatch, both carrying the same crash fix and the same three feature repairs.

They differ in **packaging**, and that difference decides which one you want.

| | **v5** (`v5/`) | **v6** (`v6/`) |
|---|---|---|
| What it is | Pre-patched LSPatch **clone** of Grindr, module embedded | Standalone **module APK**, you patch stock Grindr yourself |
| Install steps | one `install-multiple` + config push | install APK, then re-patch Grindr in LSPatch |
| Needs LSPatch manager | no | yes |
| Needs stock Grindr | no | yes, 26.0.1 exactly |
| Download size | 182 MB base + 69 MB splits + 268 MB optional zip | 34 MB |
| Module version | 5.0.1 | 6.0.0-beta.55 |
| Album handling | save-and-verify gate on removal | full `archive/` subsystem, 547 files |
| Unsend | fixed and registered | branch present, hook unregistered upstream |
| Verified on emulator | 28/28 hooks, 0 fatal | 27/27 hooks, 0 fatal |

Read the rest before picking. Neither is "better" in the abstract.

## What both share

Same pipeline after init: signature spoof, SSL unpinning, bridge, config load, version
gate, hook registration, per-hook enable check. Same 28 hooks. Same location spoofer
shipped enabled (Manila). Same crash fix.

## The crash fix

Upstream `AssignmentsInterceptor` unwrapped and rethrew the caught cause across the
`Proxy.invoke` boundary, so any cancelled OkHttp call surfaced as
`FATAL EXCEPTION: OkHttp Dispatcher`. Fixed with a `@Volatile` reentrant flag, an
`unwrap()` helper, a guarded fast path, and flag clearing on both catch paths.

Without this the app dies within minutes on a real account. Both builds include it.

## Unsend

Unsend is server-paywalled: `POST v4/chat/message/unsend` returns HTTP 402 (documented
as open-grind #319). v4.7.2 only *appeared* to work.

The repair intercepts that call in the chat-REST proxy, issues it anyway, and turns a
Fail into a fabricated `g10.a$b` Success. The server still drops the message.

**v5 is the only build where this runs.** The proxy carrier, `LocalSavedPhrases`, was
never registered in `HookManager.registerHooks()` — not in v5, not in v6. v5 registers
it. In v6 the branch is compiled in but dead.

## Albums

**v5** — removal reads `dao.getAlbumContent(albumId)` first and only calls
`deleteAlbum` when at least one content row exists. Empty content keeps the album so
the removal can be retried instead of destroying the last local copy.

**v6** — a real archive store: content is saved, verified, and only then released for
server removal, with `AlbumRemovalProtection`, `AlbumRemovalFallbackDialog` and a
failure-reason enum for the cases the gate refuses. Strictly more capable.

## Pros and cons

### v5

Pros

- One command. No LSPatch UI work, no re-patch after every Grindr update.
- Unsend actually works — the hook is registered.
- Self-contained: no dependency on what LSPatch's patcher does on your device.
- Shipped, signed, split-correct, and the exact artifact verified here.

Cons

- 251 MB of downloads, ~365 MB installed.
- Locked to Grindr 26.0.1. A Grindr update means a new clone, not a re-patch.
- Two first-run quirks: the first launch dies and needs a relaunch; the module is served
  from a cache copy, so swapping it means repacking the base.
- Stock package name `com.grindrapp.android`, so it replaces your Grindr.

### v6

Pros

- 34 MB, installs in seconds, keeps Grindr stock.
- Grindr updates only need a re-patch in LSPatch.
- Archive subsystem: real save-verify-release instead of a content-exists check.
- Newer module line with the removal UI, cascade privacy and native location guards.

Cons

- Beta. `.two` variants crash with `ly.img.android.AuthorizationException`.
- Unsend is dead code as shipped — you must register `LocalSavedPhrases` yourself.
- Multi-step install with a real failure surface in the LSPatch repack.
- Version-locked to 26.0.1 anyway, so the "survives updates" benefit is theoretical.

## Pick v5 if

You want it working today: unsend, unlimited albums, no LSPatch fiddling, and you are
fine reinstalling when Grindr updates.

## Pick v6 if

You want the archive-grade album protection, are comfortable driving LSPatch yourself,
and will register `LocalSavedPhrases` before judging unsend.

## Install

- [`v5/INSTALL.md`](v5/INSTALL.md) — base + splits, one command
- [`v6/INSTALL.md`](v6/INSTALL.md) — APK, then re-patch in LSPatch

**The v5 base APK (182 MB) and the v5 full package zip (268 MB) are release assets**, not
tracked files — GitHub rejects anything over 100 MB. Get them from the Releases page;
see [`docs/RELEASE-NOTES.md`](docs/RELEASE-NOTES.md). Everything else is in the tree.

Verify every download against [`SHA256SUMS.txt`](SHA256SUMS.txt).

## Diagrams

End-to-end flow of both, install through running app. They converge at
`GrindrPlus.init`; the divergence is install packaging only.

### v5 — self-contained clone

![v5 end-to-end flow](diagrams/v5-flow.svg)

### v6 — standalone module, patched on device

![v6 end-to-end flow](diagrams/v6-flow.svg)

Sources: [`diagrams/`](diagrams/).

## Timeline

[`docs/TIMELINE.md`](docs/TIMELINE.md) — upstream lineage and the local work, with the
verification matrix.

## Credits

[`docs/CREDITS.md`](docs/CREDITS.md). Module code is GPL-3.0 by inheritance; the patches
here are released under the same terms.

## Known gaps

Signed-in end-to-end is unverified for both: the emulator stops at `LoginActivity`
because LSPatch invalidates the signature and GMS auth is fragile there. Still
server-enforced with no client fix: read receipts, expiring-photo send quota, true
incognito, age verification.

Grindr is a trademark of Grindr LLC. Nothing here is official.
