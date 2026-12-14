# NES 2 3.0 release checks

**Unofficial Fan-Made Concept**

The native headless frontend completed all eight original games and all three stages of each of the eight new games. Additional two-player runs covered soccer, maze racing, cooperative mining and split-screen kart racing. The tests drove the core through RetroPad callbacks. They also tested all 16 direct launches, menu navigation, stage selection, preview playback after state restore, pause, audio and pixel replay, invalid media, controller prompts and scale options.

The native suite also passed with AddressSanitizer and UndefinedBehaviorSanitizer enabled.

The Windows x64 DLL was cross-compiled using MinGW-w64 GCC 14.2.0 POSIX. RetroArch 1.20.0 for Windows under Wine 10.0 captured 18 distinct frames covering boot, library and 16 titles. The host used headless video and dummy audio. A separate Windows test frontend linked to the actual DLL replayed all 20 input traces, including save and restore. Testing did not cover a physical Windows PC or physical Xbox devices.

The earlier Windows antivirus alert remains unresolved. Gameplay tests do not establish file safety. The reference DLL is for security review only.

## Reproduce native checks

Run from the extracted source directory with GNU Make, Python 3 and a C++17 compiler.

```sh
sha256sum -c SHA256SUMS
make images
mkdir -p frames
N2_FRAMES=frames make check
python3 tools/previews.py frames
```

The last command regenerates the four-second input recordings in src/previews.inc from the solo traces. Rebuild after changing preview inputs. Custom cartridges use the demonstration for their engine slot. A modified layout may require different inputs.

## Reference hashes

| File | SHA-256 |
| --- | --- |
| Review DLL | `b60000b22a4fb78aa4e5383230f7dbaa9a94fe1e01f63a8cac11d1e58f8646a0` |
| BIOS | `220fe7fc04f01f92468df2069cbbd48ff97bb742557219a20039901ecce39487` |
