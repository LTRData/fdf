# Building and verifying fdf

## Windows

The checked-in fdf.sln uses solution platforms `x86` and `x64`, mapping `x86` to `Win32` in fdf.vcxproj. Use `/p:Platform=x86` for 32-bit solution builds. The project selects v120 and Windows SDK 10.0. Install the matching Visual C++ and Windows resource/link tools. The project imports ../winstrct.props and maintainer-specific absolute paths for WDK 7 and Visual Studio 2013 compatibility sheets. Arrange the actual imports and historical dependencies or document a permitted local adaptation.

Use [include](https://github.com/LTRData/include) for WinStructured/native headers, matching support libraries (related source in [libsrc](https://github.com/LTRData/libsrc)) and [props](https://github.com/LTRData/props) for shared settings. These repositories do not supply all historical compiled libraries or toolchains. See their BUILD.md files.

Example checked-in solution configuration, from an appropriate Developer Command Prompt:

```bat
msbuild fdf.sln /m /p:Configuration=Debug /p:Platform=x64
```

The root Makefile is a separate NMAKE recipe for fdf.exe and xorsum.exe. It supports i386, AMD64, ARM and ARM64, using CPU from _BUILDARCH or i386 when not otherwise specified. Prepare the compiler target separately and create the output directory. With matching x64 tools and include/library paths, including ../lib/winstrct.lib:

```bat
mkdir AMD64
nmake CPU=AMD64
```

Outputs are under the CPU directory; the resource compiler generates fdf.res as needed. The x86 DLL-runtime configuration also uses minwcrt.lib. Legacy options and SDK/CRT dependencies may need the historical environment. Rebuild relevant outputs from sources; a checked-in resource is not evidence that current sources have been built. Do not copy legacy security-check exceptions into modern configurations.

## POSIX

posix/ has separate sources and a makefile but retains Windows-specific traversal/types and an unimplemented copy operation returning ENOSYS. It is not a supported equivalent of the Windows tool. Do not run destructive POSIX modes based on the Windows documentation.

## Verification

There is no checked-in automated test suite. Begin with report-only scans of disposable files. Verify independently equal/unequal same-size contents, short and empty files, differences near boundaries and EOF, large-file offsets, optional skipped prefixes and checksum collisions. Check traversal, Unicode paths, exclusion patterns, hard-link identity, offline/reparse handling, cancellation and controlled read failures as appropriate.

Test delete/link/split separately on copies of fixtures, inspecting file contents, identities, surviving paths and partial-failure results. Do not assume which candidate is kept or that metadata/alternate streams are equal. Hard-link checks require a filesystem supporting them. Never use real data or production directories for destructive tests.

Report commands, revisions, toolchain, filesystem and actual outcomes; distinguish compile/link, comparison and filesystem action coverage. State unverified architectures and environments.
