# v6 install (standalone module, no base patch)

v6 ships as a single APK. It is a **GrindrPlus manager + module** — not a Grindr clone.
It patches Grindr 26.0.1 (versionCode 149389) through LSPatch at runtime, so the
Grindr APK itself stays stock and can be updated independently of this module.

## Requirements

- Android 9+ arm64 device
- LSPatch manager (`org.lsposed.lspatch`) installed on the phone
- Stock Grindr **26.0.1** (vc 149389) installed
- ~120 MB free storage

## Install

```bash
adb install -r GrindrPlus-6.0.0-beta.55-patched.apk
```

Then on the phone:

1. Open **LSPatch**, choose **Manage** → **+** → pick Grindr from the app list.
2. Set *Embed module* to the `com.grindrplus` entry, patch mode **Local**.
3. Wait for the repack, then launch the patched Grindr.
4. Open the `com.grindrplus` manager, enable the hooks you want, save.
5. Force-stop Grindr and launch it again so the module reloads with the config.

Config lives at `/sdcard/Android/data/com.grindrplus/files/grindrplus.json`.
`grindrplus.json.template` in this folder is the shipped default: copy it over the
config path to start from the same baseline used in testing.

## Notes

- The APK is signed with the same key as the v5 package (`cafb0888…`). Installing it
  over a v5 manager works; uninstalling first is cleaner and resets the hook registry.
- Because Grindr stays stock, a Grindr update only needs a re-patch in LSPatch, not a
  new clone download.
- Hooks that need a native library (`lib/arm64-v8a/*.so`) are bundled in all ABIs; no
  split install is required.
