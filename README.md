# NES 2 · Libretro core 3.0

**Unofficial Fan-Made Concept**

> [!WARNING]
> **Security review only. Do not run this Windows DLL.** See the [reported alert and checksums](review/README.md).

Sixteen original arcade games for a fictional Nintendo Entertainment System 2. The separate BIOS, games, pixel art and music were created for this project. No Nintendo firmware or commercial game ROMs are needed or supported. Nintendo has no affiliation with this project. NES 2 here is unrelated to the NES 2.0 ROM header standard.

## Downloads

> [!WARNING]
> The earlier Windows antivirus report is unresolved. Keep flagged files quarantined. The public downloads below contain no prebuilt Windows core.

- [Source, BIOS, 16 cartridges and tests](https://github.com/JellyHappy/NES2/raw/refs/heads/main/NES2-3.0-Source.zip)
- [16 cartridges only](https://github.com/JellyHappy/NES2/raw/refs/heads/main/NES2-3.0-Games.zip)
- [Original BIOS](https://github.com/JellyHappy/NES2/raw/refs/heads/main/nes2_bios.bin)
- [Gameplay video with audio · 1m 35s](https://github.com/JellyHappy/NES2/raw/refs/heads/main/NES2-3.0-Preview.mp4)
- [Title screens](NES2-3.0-Titles.png) · [Test results](TESTING.md)

![All sixteen games in library order](NES2-3.0-Screens.png)

## Browse the 16 games

Start without content to open the BIOS library. The D-pad and L/R browse one game at a time. X or Y jumps between pages. Highlight a game to watch a four-second loop of actual gameplay. The preview uses recorded inputs in a separate simulation, so it cannot change a live game.

Press A or Start for the title screen. In games 9–16, X advances the stage selector and Y goes back. Each has three stages available immediately. Use Left/Right for player count where supported. Start begins play. The 3.0 core supplies the expanded menu and checks all sixteen cartridges with the existing BIOS. The original eight cartridges are unchanged.

## Cartridge loader

Use the updated core with this BIOS. Older DLLs reject the new BIOS message field. Save states are tied to the BIOS checksum. Keep nes2_bios.bin in System/BIOS and never select it as game content.

Choose **Load Content** and select an uncompressed `.n2rom`. The core validates the cartridge before starting it. Disc images, .bin files and other non-N2ROM extensions trigger **Discs or other cartridges arent supported**. Some frontends filter unsupported files before the core receives them, so they may show their own message instead.

## Play in Windows RetroArch

These paths describe a local 64-bit build. The source ZIP contains no Windows DLL.

1. Open **Settings → Directory** in RetroArch and note **Cores**, **Core Info**, and **System/BIOS**. Close RetroArch before replacing an older build.
2. Copy these three files to the matching directories. Put the BIOS directly in the configured system directory and keep the exact filename.
3. Restart RetroArch. Select **Load Core → NES 2 - Unofficial Fan-Made Concept → Start Core**. After the 1.8-second boot check the library opens. To shorten the animation press Start, A or B. All remaining self-tests still run.
4. Use the D-pad or L/R to browse. Press A or Start to open a title. For multiplayer choose the player count with Left/Right. Press A or Start again to play. B returns to the library.

| File | RetroArch directory |
| --- | --- |
| `cores/nes2_libretro.dll` | Cores |
| `info/nes2_libretro.info` | Core Info |
| `system/nes2_bios.bin` | System/BIOS |

**Direct cartridge launch.** Keep `games/` anywhere you like. Select **Load Content**, choose a single uncompressed `.n2rom` and select the NES 2 core. Boot goes to that cartridge’s title. B opens the library with that game in its engine slot. Start Core with no content uses a built-in copy of each of the sixteen cartridges, so it works without scanning any folders. Both methods require the external BIOS.

**Security.** This is an unsigned fan build. A Windows warning was reported for an earlier package and the exact detection remains unknown. Leave any flagged file quarantined and keep security protections enabled. A source edition is included separately for inspection. See `TESTING.md` for the extent of the checks performed.

## Play and save

Player 1 handles menus. Start or Select pauses. Start or B resumes. In pause, use Up/Down and A to resume, restart the challenge, or open the library. Select from pause also returns to the library. From results, Start retries the stage or advances after a win. Select returns to the library.

Use **Quick Menu → Save State** and **Load State**. States include the active game, players, random sequence, music, timers, boot progress, menu position and previous inputs. Use the same core release, architecture, BIOS and launch method. Different cartridge contents and states from previous core versions are rejected. The no-content library shares one set of slots. Use separate slots for different games or launch cartridges individually. No separate battery save is needed.

| Game | Players | Objective and controls |
| --- | --- | --- |
| Starbound Rescue | 1 | Touch the three orange pilots and board the shuttle at the right edge within two minutes. Jump with A and hold it for thrust. Land to refuel. B fires a pulse. Red markers on the progress bar turn mint after rescue. |
| Turbo Toad Rally | 1 | Beat 50 seconds on a winding coastal course. Hold A for gas, steer with Left/Right, brake with B and press X to spend boost. Drive through turquoise chevrons to refill. Traffic and the shoulder slow you down. |
| Crystal Caverns | 1 | Collect three gems in each of three rooms and enter the glowing door. A jumps. B swaps the solid color, even in midair. Dotted ledges are inactive. X resets the room. Falling keeps collected gems. |
| Skyblade Legends | 1 | Cross the bridges to defeat the three wardens. Bring the seals back to the northwest shrine. Tap A for a circular slash, move and press B to dash, or press X for a barrier. Magic recharges over time. |
| Pixel Soccer ’92 | 1–2 | Blue attacks right and red attacks left. Approach the ball to dribble or steal it. A shoots toward goal, with Up/Down to aim. Hold B to sprint. Win by scoring three goals. Solo includes a CPU opponent. |
| Robot Ranger | 1 | Reach the foundry reactor and deplete its meter before the 90-second deadline. A jumps, holding B fires continuously, and X releases a shockwave when charged. |
| Mystic Garden | 1 | Explore the paths around the ponds and trees. Walk over red berries, then press A beside a creature to share. Hold B to run. X highlights the nearest missing friend. Find all six. |
| Mega Maze Challenge | 1–4 | Use the D-pad to follow the corridors. A dashes and B points to the nearest gem. Collect eight gems in 50 seconds solo. With friends, race to eight or lead at 75 seconds. Equal scores can draw. A replay generates a fresh layout. |
| Moonlight Delivery | 1 | Jump with A and jump again in midair. Land beside each golden mailbox and hold B to deliver. Reach the END flag. |
| Deep-Sea Dynamo | 1 | Swim with the D-pad. Hold A to send sonar rings that stun jellyfish. Use B to jet toward the pearls. |
| Clockwork Castle | 1 | Stand near a gear and tap A. That lamp and its immediate neighbors flip together. Light every lamp. B resets the puzzle. |
| Comet Kart Grand Prix | 1–2 | Hold A for gas, steer with Left/Right, brake with B and boost with X when the gold meter fills. Avoid meteors on the 1, 2 and 3 km tracks. Play against the CPU or P2. |
| Wildwood Quest | 1 | Spin with A beside each tree to turn its crown gold. The spin clears thorns temporarily. Dash with B and return to HOME at lower left. |
| Boulder Bashers | 1–2 | Move with the D-pad and hold A to dig in that direction. B blasts nearby rock. Each miner has a separate cooldown. Walk onto gems to fill the shared total. |
| Neon Ninja Sprint | 1 | Pass through every pink gate before the sweep catches up. A double jumps, B dashes and Y sprints. Land on the last roof. |
| Sky Harbor Heroes | 1 | Fly with the D-pad and hold A to clear 16, 20 or 24 storm drones. B rolls through danger. Keep moving to protect your hearts. |

## RetroPad and Xbox prompts

The core reads standard Libretro RetroPad buttons on up to four ports. The frontend handles the physical controllers. Assign a separate device to each port in **Settings → Input → RetroPad Binds**. Keep the port device type set to RetroPad. Use **Quick Menu → Controls** for game or core remaps.

| NES 2 | Logical RetroPad | Typical positional Xbox mapping |
| --- | --- | --- |
| D-pad | Up, Down, Left, Right | D-pad |
| A | A | B on the right |
| B | B | A on the bottom |
| X | X | Y at the top |
| Y | Y | X on the left |
| L / R | L / R | LB / RB |
| Start / Select | Start / Select | Menu / View |

**Match the on-screen letters.** In **Quick Menu → Core Options**, select **Button prompts → Xbox** for the usual Xbox layout. To learn a custom face-button remap, press Select in the library, then R, and press the physical A, B, X and Y buttons one at a time as prompted. The core learns which RetroPad signals these produce on port 1. All ports share the resulting prompts. Select or Start goes back. Changing prompts never changes what a button does.

Libretro does not expose the physical labels of arbitrary controllers. Run the label check again after changing remaps. The core requests that the frontend save the learned order. If it cannot, set **Face labels in RetroPad A B X Y order** manually. Default follows the selected preset. An explicit order overrides just the four face labels. The controller screen shows simultaneous inputs from all ports.

## Video and sound

The core outputs 384×216 XRGB8888 at 60 Hz with square pixels. Set **Video scale** to 1×, 2× or 3× for nearest-neighbor output up to 1152×648. RetroArch controls the final window size. Disable bilinear filtering for sharp edges. The synthesizer sends 800 stereo frames per video frame at 48 kHz. **Audio channels** switches between stereo and mono. Master, music and effects each have independent 0–100% settings.

## Build the DLL, BIOS and cartridges

Use GNU Make, a C++17 compiler and Python 3.9 or later. Python uses only the standard library. The Libretro API v1 header is vendored from [RetroArch v1.20.0](https://github.com/libretro/RetroArch/blob/v1.20.0/libretro-common/include/libretro.h). Run all commands from the folder containing this README and the Makefile.

**Windows x64.** In an MSYS2 MinGW64 shell with GNU Make, 64-bit MinGW-w64 GCC and Python installed, run the commands below. Use `mingw32-make` if that is the name of the installed Make command.

```sh
python tools/pack.py all
make PLATFORM=windows CXX=g++ PYTHON=python
```

**Cross-build on Linux.** Use the 64-bit MinGW-w64 toolchain.

```sh
make images
make PLATFORM=windows CXX=x86_64-w64-mingw32-g++
```

The compiled `nes2_libretro.dll` appears next to the Makefile. Copy it to the frontend’s Cores directory. The matching metadata is in `info/`. Run `make clean` before switching compilers. To build and test a native Linux version instead, run `make images`, `make`, then `make check` using a native GCC toolchain.

**Rebuild only the BIOS.** Edit `firmware/boot.json`, then run `python3 tools/pack.py bios` to write `system/nes2_bios.bin`. On Windows use `python` or `py -3` instead of `python3`. The image holds the original logo, color bands, system name, diagnostic program and boot timing. No DLL rebuild is needed for a compatible firmware change.

**Rebuild games.** Edit the JSON files in `cartridges/`, then run `python3 tools/pack.py games`. This writes the sixteen individual cartridges to `games/` and the embedded library to `src/catalog.inc`. Rebuild the core to update its built-in library. Directly loaded cartridges work without recompiling. See [FORMAT.md](FORMAT.md) for the byte layouts and a one-goal soccer example.

## Troubleshooting

- **Missing BIOS.** Check **Settings → Directory → System/BIOS**. The file must be readable there, named exactly `nes2_bios.bin` and 512 bytes long. Restart content after changing the file.
- **Invalid BIOS or cartridge.** Rebuild the indicated file from the included sources. This release accepts only version 1 of the fictional image formats. Earlier `.n2cart` launchers and ordinary NES games are incompatible.
- **Generic load failure.** Enable RetroArch logging, retry, and look for the line starting with `NES 2 -`. The core sends specific failures to both the frontend message interface and the log. Some frontends replace a failed-load notification with a generic message.
- **Core absent from the list.** Check the DLL architecture and the separate Core Info directory. Restart RetroArch after copying the files.

The MIT license covers the original code and art. The included Libretro header retains its original license. Names and trademarks belong to their respective owners.
