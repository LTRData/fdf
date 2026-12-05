# fdf architecture

fdf is a Windows duplicate-content and hard-link utility. The normal scan reports findings; optional actions change the filesystem during traversal.

| Component | Responsibility |
| --- | --- |
| fdf.cpp | CLI, traversal, selection, report and action orchestration |
| fdftable.hpp | Candidate record table, identity, size and checksum filtering, comparison |
| chkfile.cpp / chkfile.h | Selected-region checksum and actual byte comparison |
| lnk.c / lnk.h | Native hard-link support |
| xorsum.cpp | Companion internal-checksum utility |
| posix/ | Incomplete separate portability effort, not feature parity |

The candidate table uses same full size and volume serial number, with file identity distinguishing existing hard links. Small files proceed to byte comparison; larger files use a checksum prefilter followed by byte comparison when checksums match. The optional skip prefix limits the compared range; it does not make different prefixes equal. Empty files are skipped. The checksum is neither a cryptographic integrity hash nor sufficient evidence for deletion.

Comparison is of the ordinary data stream, not every filesystem property. Preserve Unicode paths and large-file accounting. A read error, concurrent modification or cancellation is not a positive comparison result.

The action layer is separate conceptually from detection. Delete and link replacement occur immediately; linking may reverse direction on failure, and splitting deletes a link name before copying. There is no transactional rollback, preferred survivor selection or guarantee that metadata is retained. The retained path depends on traversal and action results. Changes should keep those limitations explicit and avoid destructive actions on uncertain results.

Windows APIs and shared WinStructured helpers underpin the Windows implementation. Keep application-specific matching and policy here; coordinate shared helper/build changes in their own repositories. The incomplete POSIX sources must not be presented as a verified alternative.
