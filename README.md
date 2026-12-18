# native-assets

Prebuilt native binaries for Noqaro, built via GitHub Actions and published as GitHub Releases with SHA-256 checksums.

## resvg

Tagging `resvg-v<version>` builds `crates/c-api` from [`linebender/resvg`](https://github.com/linebender/resvg) into a single `resvg-<version>-native.zip`:

| RID | Binary |
| :--- | :--- |
| `win-x64` / `win-arm64` | `runtimes/<rid>/native/resvg.dll` |
| `linux-x64` / `linux-arm64` | `runtimes/<rid>/native/libresvg.so` (glibc ≥ 2.28) |
| `osx-x64` / `osx-arm64` | `runtimes/<rid>/native/libresvg.dylib` |

Also includes `include/resvg.h`, `LICENSE-APACHE`, and `LICENSE-MIT`.

## Release

```bash
git tag resvg-v0.51.0
git push origin resvg-v0.51.0
```

Manual builds are available under **Actions → Build resvg Native Assets**.

## License

`resvg` is dual-licensed under `Apache-2.0 OR MIT`.
