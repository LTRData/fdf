# fdf agent instructions

Read [README.md](README.md), [ARCHITECTURE.md](ARCHITECTURE.md), [BUILD.md](BUILD.md) and [CONTRIBUTING.md](CONTRIBUTING.md). The Windows utility remains in practical use; posix/ is an incomplete separate port.

- Preserve report-only defaults, CLI switches, output/error behavior and file-selection rules. Destructive delete, hard-link and split modes must remain explicit.
- A checksum match is only a candidate, not proof of duplicate contents. Preserve full byte comparison of the selected range, size checks, 64-bit lengths, short-read/error handling and cancellation. The optional prefix skip intentionally changes what equality means; do not silently broaden it.
- Distinguish same file identity (volume and file index) from equal contents. Preserve hard-link and traversal semantics, reparse-point/offline options and existing error handling. Do not equate ordinary-stream equality with metadata or alternate-stream equality.
- For destructive paths, review file changes between comparison and action, attributes, link direction, same-volume constraints, failure and partial completion. Never act on uncertain comparison results. Use disposable files and isolated test volumes; no production data.
- Keep shared Win32 helpers in [include](https://github.com/LTRData/include)/[libsrc](https://github.com/LTRData/libsrc), build settings in [props](https://github.com/LTRData/props), and fdf-specific logic here. Preserve historical toolchain compatibility, local style and warning policy.
- Verify with independent expected byte contents, collision/error cases and actual Windows filesystem behavior; report exact commands and untested configurations. Do not claim POSIX support from source presence or a partial compile.
- Preserve MIT and attribution. Do not change release/signing/publishing settings or merge without authorization.
