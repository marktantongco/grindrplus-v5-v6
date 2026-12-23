# Release assets

Two files exceed GitHub's 100 MB per-file git limit and are attached to the release
instead of tracked in the tree.

## v5

| File | SHA-256 | Size |
|---|---|---:|
| `base.apk` | `225354e6ec285c771ea0ed9917adf255e70014b7aec66f501b47ce69cbb60e68` | 182.0 MB |
| `grindrplus-working-install-v5.zip` | `069d6dccaa847cb1f01833741a21d04481b1799883546f4887c27afa54f5f791` | 268.6 MB |

`base.apk` is the patched clone base. It is required for a v5 install and pairs with the
two splits that stay in the tree (`v5/splits/`).

`grindrplus-working-install-v5.zip` is the earlier full package: installer script,
checksums, tool survey, logs, screenshots. Optional — the commands in
[`../v5/INSTALL.md`](../v5/INSTALL.md) do the same job.

## Everything else

Stays in the repository because it is under the limit: both splits, the v5 module APK,
the v6 module APK, both config templates, diagrams, docs.

Verify any download against [`../SHA256SUMS.txt`](../SHA256SUMS.txt).
