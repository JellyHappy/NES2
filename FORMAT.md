# NES 2 image formats · revision 1

**Unofficial Fan-Made Concept**

The two image types are original to this fictional console. The core interprets a small boot program from the BIOS and loads game data into one of sixteen gameplay engines. A cartridge can change the rules, layout, music and artwork within its engine. Adding a new engine requires a change to the core. No image contains host executable code.

## Build your own cartridge

1. Copy `cartridges/05-pitch.json` to `cup.json`.
2. Change `name` to `One Goal Cup`, `title1` to `One Goal`, `title2` to `Cup` and `description2` to `one goal. Solo or versus.`
3. Change `rules` to `[1, 100, 119, 158, 95]`. This makes the first goal decide the match.
4. Run the following command from the project folder. On Windows, use `py -3` in place of `python3` if needed.

```sh
python3 tools/pack.py cart cup.json cup.n2rom
```

Open `cup.n2rom` with the NES 2 core. This cartridge replaces the soccer slot for this session. Closing content and choosing Start Core restores the built-in lineup. The filename is independent of the internal title. The packer checks the input fields and byte widths. The core also checks engine-specific record ranges. Playtest custom layouts to ensure that all objectives are reachable.

## Common header

Offsets and sizes below are decimal bytes. Integers are unsigned little-endian. Text is printable ASCII, followed by a zero terminator and zero padding to the field width. Use short English labels and the characters supported by the bitmap font in `src/pixels.cpp`. All reserved bytes are zero. The loader requires the exact image length.

| Offset | Bytes | Value |
| --- | --- | --- |
| 0 | 4 | ASCII magic `N2BI` for BIOS or `N2RM` for ROM |
| 4 | 2 | Format revision 1 |
| 6 | 2 | Total file size, 512 or 1024 |
| 8 | 4 | CRC-32 of bytes 16 through the end, as in Python `zlib.crc32` |
| 12 | 4 | Reserved |
| 16 | 32 | `Unofficial Fan-Made Concept` |

CRC-32 checks for damage. It does not authenticate a publisher.

## Cartridge · 1024 bytes

| Offset | Bytes | Contents |
| --- | --- | --- |
| 48 | 24 | Library name, up to 21 visible characters |
| 72, 84 | 12 each | Two title lines, up to 11 characters each |
| 96 | 24 | Genre |
| 120, 152 | 32 each | Two objective lines |
| 184 | 48 | Controls. `@A`, `@B`, `@X`, `@Y` expand to the selected face labels |
| 232 | 1 | Engine index 0–15 |
| 233 | 1 | Maximum port count, determined by engine |
| 234 | 1 | Frames per melody step, 4–16 |
| 235 | 1 | Number of level records |
| 236, 239, 242 | 3 each | Accent, primary and secondary colors as red, green, blue bytes |
| 245 | 3 | Reserved |
| 248 | 8 | Engine rules in the order given below. Unused bytes are zero |
| 256 | 16 | Melody. Zero is a rest. 1–37 encode semitones 0–36 above the current transposed base. JSON uses −1 through 36 |
| 272 | 400 | Player sprite, rows separated by a slash |
| 672 | 352 | Up to 44 level records, each four unsigned 16-bit words. Pad unused records with zeros |

Each sprite has 1–20 rows, each 1–20 pixels, with a maximum of 399 characters including separators. Rows are horizontally centered and anchored at the feet. The JSON source uses one string per row. A dot is transparent. `#` is the outline, `M m H` are the primary color and its shade and highlight, `A a` are the secondary color and its shade. `w g r p n b c s o f` select the fixed ivory, gold, red, pink, navy, blue, mint, slate, orange and peach colors. The game engine may add animation and equipment.

## Engine rules and records

Coordinates are in world pixels, with positive X to the right and positive Y downward. Record and platform numbers start at zero. All timing uses 60 frames per second. A single byte can hold up to 255.

| ID and JSON engine | Ports | Rules in byte order | Records in file order |
| --- | --- | --- | --- |
| 0 · orbit | 1 | Seconds 1–255, hearts 1–6, three pilot platform indices 0–13 | 14 platforms on a 1484-pixel map |
| 1 · coast | 1 | Seconds 1–255, boost cost 1–100, recharge 1–100 | 35 rows of [lane, type, 0, 0]. Lanes 0–2 run left to right. Type 0 is traffic, 1 is a boost pad. Spacing is 300 course units |
| 2 · caves | 1 | Rooms to complete 1–3 | 21 platforms grouped into rooms of 6, 7 and 8, followed by one [gem1, gem2, gem3, 0] record per room. Gem indices are local to the room. The last platform holds the door |
| 3 · islands | 1 | Hearts 1–6, dash and barrier costs 1–100 | Shrine [x, y, 0, 0], then three wardens [x, y, HP 1–32, 0]. Keep positions on the floating islands |
| 4 · pitch | 2 | Winning goals 1–9, stamina 1–255, CPU and human speed 50–250 in hundredths of a pixel/frame, kick speed 30–160 in twentieths of a pixel/frame | None |
| 5 · foundry | 1 | Seconds 1–255, hearts 1–6, reactor HP 1–100, drone HP 1–9 | 16 platforms on a 1763-pixel map |
| 6 · grove | 1 | Creatures required 1–6, friendship radius 12–64 | 36 rows of [x, y, 0, 0] comprising 4 ponds, 14 trees, 12 berries and 6 creatures |
| 7 · maze | 4 | Gem goal 1–9, solo seconds and versus seconds 1–99, gems 9–80, loop divisor 1–100, dash cooldown and dash duration 1–255 frames | None. The maze is generated from the simulation seed. Higher loop divisors yield fewer shortcuts |

### Engines 8–15

Each has one rule byte for starting hearts (1–6, ignored in non-health modes) and three stage records. Each record holds [layout seed 1–99, seconds 20–240, objective count 1–6, pace 1–4]. The seed controls positions or scenery. Pace affects rooftop spacing, enemies, rock hardness or CPU speed where applicable. The goal sets the number of objects, lamps, gates, kilometres or groups of four drones.

| ID | Engine | Ports | Goal |
| --- | --- | --- | --- |
| 8 | roofs | 1 | Mailboxes |
| 9 | reef | 1 | Pearls |
| 10 | gears | 1 | Lamps |
| 11 | comet | 2 | Kilometres |
| 12 | woods | 1 | Tree spirits |
| 13 | mine | 2 | Shared gems |
| 14 | neon | 1 | Gates |
| 15 | harbor | 1 | Groups of four drones |

### Original platform and map limits

Platforms are [x, y, width, phase] with width at least 8, x + width within the map, and y in 44–200. Phase 0 is permanent. Caves also allow 1 for mint and 2 for pink. Caves are 384 pixels wide. The first platform is the spawn. The first five platforms in orbit and foundry are checkpoints. For islands and grove the position bounds are x 14–754 and y 35–417.

## Boot firmware · 512 bytes

The original source is `firmware/boot.json`. Build it with `python3 tools/pack.py bios`. The source controls the mark, system name, palette, test schedule, chime and handoff timing. The interpreter lives in `src/media.cpp`.

| Offset | Bytes | Contents |
| --- | --- | --- |
| 48 | 32 | System name |
| 80 | 12 | Four RGB colors |
| 92 | 8 | Reserved |
| 100 | 272 | 34×8 logo, row-major. Bytes 0, 1, 2 represent transparent, ivory and palette color 0. JSON uses dot, 1, 2 |
| 372 | 32 | Eight instructions, each [frame, opcode, argument, 0] |
| 404 | 108 | Unsupported media message, null-padded printable ASCII. All zeros select the built-in fallback for older firmware. |

Each opcode occurs once. Frame numbers increase strictly. The logo runs first on frame 1. Launch runs last on frame 60–240. The boot program cannot branch, open files or call native code. Start, A or B during boot executes any remaining diagnostics before handing off.

| Opcode | JSON | Operation |
| --- | --- | --- |
| 1 | logo | Animate the bands and logo over 1–60 frames |
| 2 | chime | Trigger a synthesizer sound indexed 0–10. Sound 9 is the startup chime |
| 3 | bios | Recheck the loaded firmware header and CRC |
| 4 | ram | Write and read complementary patterns in the virtual effect memory using the argument as seed |
| 5 | video | Draw a test frame and check corner and center colors using the argument as a gray value |
| 6 | audio | Render a test tone to a temporary buffer, verify both signal polarities and restore mixer state |
| 7 | rom | Check the sixteen decoded cartridge slots against their load-time checksums |
| 8 | launch | Enter the library or the inserted cartridge title |

Unused arguments should be zero. The loader validates the firmware before interpreting it. A diagnostic failure halts on the affected check. These checks cover the fictional device inside the core. They cannot diagnose a PC's RAM, display or speakers.
