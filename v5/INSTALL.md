# v5 install (patched clone — the recommended path)

v5 ships as a **self-contained, pre-patched LSPatch clone of Grindr 26.0.1** with the
GrindrPlus 5.0.1 module already embedded at
`assets/lspatch/modules/com.grindrplus.apk`. No LSPatch manager, no re-patching step.

## Requirements

- Android 9+ arm64 device
- ~365 MB free storage
- `adb` on the computer

## Get `base.apk` first

`base.apk` is 182 MB, above GitHub's 100 MB file limit, so it is a **release asset**,
not a file in this folder. Download it from the Releases page:

<https://github.com/marktantongco/grindrplus-v5-v6/releases/tag/v5-v6-builds>

Check it against `SHA256SUMS.txt` before installing:

```bash
sha256sum base.apk   # expect 225354e6ec285c771ea0ed9917adf255e70014b7aec66f501b47ce69cbb60e68
```

## Install (base + splits, in one command)

The APK set is **split**: one base plus the arm64 ABI split and the xxhdpi density
split (both in `splits/`). Installing `base.apk` alone fails with
`INSTALL_FAILED_MISSING_SPLIT`.

```bash
adb install-multiple -r base.apk splits/split_config.arm64_v8a.apk splits/split_config.xxhdpi.apk
adb push grindrplus.json.template /sdcard/Android/data/com.grindrplus/files/grindrplus.json
adb shell am force-stop com.grindrapp.android
adb shell am start -n com.grindrapp.android/.HomeActivityOriginal
```

Launch **once, ignore the first crash** (`ExceptionInInitializerError` in
`LSPAppComponentFactoryStub.bootstrap`), then launch again. That first-run failure is
an LSPatch bootstrap quirk, not a broken build.

## Updating the module inside an installed base

LSPatch serves the module from
`/data/user/0/com.grindrapp.android/cache/lspatch/com.grindrplus/<id>.apk`, unpacked from
the base's `assets/lspatch/modules/`. Reinstalling the `com.grindrplus` manager does **not**
refresh it. After swapping the module:

```bash
adb root
adb push module-grindrplus-5.0.1-patched.apk /data/local/tmp/mod.apk
adb shell 'cp /data/local/tmp/mod.apk /data/user/0/com.grindrapp.android/cache/lspatch/com.grindrplus/*.apk'
adb shell 'chown u0_a216:u0_a216_cache /data/user/0/com.grindrapp.android/cache/lspatch/com.grindrplus/*.apk'
adb shell 'chmod 600 /data/user/0/com.grindrapp.android/cache/lspatch/com.grindrplus/*.apk'
```

## Config

`grindrplus.json.template` is the tested baseline (all 28 hooks enabled, location spoof
set to Manila). Push it **before** first launch: the module reads config at init and
refuses to write later if the initial load failed.

## Also on the release page

`grindrplus-working-install-v5.zip` (269 MB) is the earlier full package: installer
script, checksums, tool survey, logs, screenshots. Also a release asset. Use it if you
want the scripted flow instead of the commands above.

## Files in this folder

- `splits/` — the two split APKs
- `module-grindrplus-5.0.1-patched.apk` — the patched module, for updating an install
- `grindrplus.json.template` — tested config baseline
