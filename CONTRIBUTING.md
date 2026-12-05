# Contributing to fdf

Read [AGENTS.md](AGENTS.md), [ARCHITECTURE.md](ARCHITECTURE.md) and [BUILD.md](BUILD.md). fdf remains in practical use; maintain compatibility with report-only and explicit destructive CLI modes.

Describe the affected traversal, identity, comparison or action behavior, filesystem and Windows/toolchain. Preserve exact selected-range comparison, same-size filtering, error propagation, cancellation and existing CLI contracts unless a deliberate change is approved. A hash/checksum collision must not establish equality. Document metadata and skipped-prefix limitations.

Supply independent expected contents and focused fixtures, including unequal same-size files and controlled failures. Verify non-destructive reports first and use disposable trees for destructive action tests. Check actual retained/deleted names and hard-link identities, not merely success text or exit status. Never test destructive operations on production data.

Follow existing style and warning settings, cite relevant API contracts and distinguish observed behavior from assumptions. Record commands, revisions, results and unavailable configurations. Do not imply that the POSIX port is complete. Preserve MIT and existing attribution; coordinate shared changes separately. Maintainers authorize release and merge decisions.
