# NES 2 v2.0 · Release checks

**Unofficial Fan-Made Concept**

## Verification scope

- The Windows x86-64 DLL was built on Debian 13 with MinGW-w64 GCC 14.2.0 POSIX using `make PLATFORM=windows CXX=x86_64-w64-mingw32-g++-posix`. The build uses C++17 and GNU Make. The DLL exports the 25 Libretro functions and imports KERNEL32 and msvcrt.
- The Windows build of RetroArch 1.20.0 (6412f4feef) running under Wine 10.0 cold-booted the packaged DLL. Its VFS read the separate BIOS. The boot animation, contentless library and all eight direct cartridge titles produced ten distinct captured frames. Headless tests used a null video driver and SDL2 dummy audio. Missing BIOS and invalid cartridge loads produced specific log errors.
- RetroArch 1.20.0 on Linux also opened the library with a native test build. A second test frontend linked against each compiled core and drove 10 recorded controller sequences to completion, checking a state restore in each run. Both soccer and maze racing finished with Player 2 winning in the two-player tests.
- The native source tests compare all pixels and sampled audio for 25 frames after a state restore in each of the eight games. They exercise four RetroPad ports, changing the player count, port disconnects, face-label calibration, pause, mute, mono, stereo, single-sample fallback, 1× through 3× video scaling, and invalid or truncated state data.
- Media tests cover missing firmware, file size, CRC, invalid boot instructions, short VFS reads, game metadata, sprite and rule rejection, a modified boot schedule, and a custom soccer cartridge that wins after one goal. A state saved with that cartridge was rejected when the standard game was loaded.
- A native build of the single-player suite passed AddressSanitizer and UndefinedBehaviorSanitizer checks. The games are short arcade challenges. A playthrough proves a winning route for each supplied image.
- Native Windows hardware, physical controllers, sound from speakers, Microsoft Defender detection status and cross-version save compatibility were not tested. The simulated hardware diagnostics cover the core’s own memory and media, not the host machine. No network permission is required by the core.

## Reproduce the Linux tests

From a clean extraction with GCC, GNU Make and Python 3 installed, use the following commands.

```sh
sha256sum -c SHA256SUMS
make images
make
mkdir -p captures
N2_FRAMES=captures make check
g++ -std=c++17 -Iinclude -Isrc tests/binary.cpp ./nes2_libretro.so -o tests/binary
./tests/binary captures
```

The negative tests deliberately print error messages. The expected last line from the source suite is `All checks passed.` The second frontend prints `All binary playthroughs and state round trips passed.`

`tests/check.cpp` inspects simulation data for navigation but controls games through Libretro inputs. `tests/binary.cpp` links against the actual library and replays those inputs without compiling the game logic into the test program. To test the DLL with a Windows cross-toolchain, link the same test source with `nes2_libretro.dll` using the MinGW-w64 compiler and `-static`. Keep the DLL next to the test executable and run the executable from the project root with the capture directory as its only argument.

## Reference hashes

| File | SHA-256 |
| --- | --- |
| Windows DLL | `7795db876d89b46ee61b0df4c6ebbca0cba2959f4387050f8679ec2de1e85a76` |
| BIOS image | `103b61364ba8814c883934500d217e950e9b05df780f4c6030b29c589c8a9451` |

In PowerShell use `Get-FileHash .\cores\nes2_libretro.dll -Algorithm SHA256` to compare the DLL with this release. A matching hash verifies the bytes only. It cannot certify that a file is safe.
