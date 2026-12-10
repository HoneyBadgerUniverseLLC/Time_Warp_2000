# Time Warp 2000

An alternate-history edition of Time Warp IDE, intended for Windows 2000 Professional.

A native Win32 editor and small C++98 interpreters for BASIC, PILOT and Logo, inspired by the recovered Time Warp IDE v1.1. No Python, .NET or browser runtime.

## Development and qualification

Active Windows 2000 development and qualification records are maintained in [HB Windows 2000 — Time Warp 2000](https://github.com/HoneyBadgerUniverseLLC/HB_Windows_2000/tree/main/apps/Time_Warp_2000).

On December 8, 2026, the maintained edition compiled with Visual C++ 6.0 on Windows 2000, passed all 14 engine checks on Windows and macOS, and its GUI launch command returned success. Interactive GUI testing is pending. These results apply to the maintained edition, including its VC6 compatibility fixes, not independently to this standalone initial source snapshot.

For the maintained edition, use the [native build and qualification instructions](https://github.com/HoneyBadgerUniverseLLC/HB_Windows_2000/blob/main/apps/Time_Warp_2000/docs/WINDOWS2000.md). For this snapshot, run make test for portable engine tests; the original VC6 build scripts have not been synchronized.

See [language support](docs/LANGUAGES.md) for current commands and limitations in this snapshot.

MIT licensed.

[Windows 2000 development setup](docs/WINDOWS2000.md).
