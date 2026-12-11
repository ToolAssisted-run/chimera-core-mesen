# chimera-core-mesen: Mesen as a Chimera core

This is the design log of the Mesen core: what was decided, why, and what
was measured. Entries are dated. The last section, "Where this stands", is
kept current for whoever continues the work; the "Where it stood" sections
before it are what an earlier round left.

The request is chimera issue #410: Mesen 2 or its community edition MesenCE,
for the NES with the EPSM sound expansion.

## 2026-10-31: feasibility

### Which Mesen

There are two repositories:

- https://github.com/SourMesen/Mesen2 - the original. Its README now says it
  is "an archive of Mesen as it was around version 2.1.1 in mid-2025" and
  sends people to the community edition. Last commit b9fa69dd (2026-06-04),
  a README change.
- https://github.com/nesdev-org/MesenCE - the community edition, the same
  code carried on by the NESdev community (Sour, the original author, still
  commits there). 3809 commits against Mesen2's 3511.

Both have the EPSM. MesenCE has two EPSM fixes Mesen2 does not:
963f9f2e "Fixes EPSM so that it works correctly after reset" and 41c27b82
"NES: EPSM: ymfm fixes (#292)" (2026-10-07, a sync of the YM chip library
with its upstream). The core pins **MesenCE at 4b8a196e** (2026-10-07), the
head of its default branch when the work started. It is where Mesen is
maintained now and it has the better EPSM. (The owner confirmed this fork
on 2026-10-31; see "the owner's decisions" below.)

### What the EPSM is in Mesen, and how complete

The EPSM ("Expansion Port Sound Module") is a Yamaha YMF288 (OPN3-L, the
YM2608's cut-down sister) on the Famicom expansion port. In MesenCE:

- `Core/NES/Epsm.{h,cpp}` and `Core/NES/OpnInterface.h` wrap the YMF288 of
  ymfm (Aaron Giles' Yamaha FM library, BSD-3, in `Utilities/Audio/ymfm`),
  clocked at 8 MHz from the NES master clock and resampled into Mesen's
  mixer.
- All three parts of the chip are there: 6 FM channels, the 3-channel SSG,
  and the 6-instrument rhythm part (ADPCM-A). The YMF288 has no ADPCM-B, so
  nothing is missing there.
- Both ways a game writes the chip work: the registers at $401C-$401F, and
  the $4016 "OUT1" interface (two writes per register, data on the bus).
  The chip's timers raise the CPU's IRQ. Reads of the chip return 0: there
  is no status read, as on the cartridge.
- The EPSM is plugged in by the cartridge's header only: an NES 2.0 header
  with console type 3 and extended console type 4. Mesen has no setting to
  force it.
- The rhythm part plays samples from the chip's own 8 KiB ROM, which Mesen
  reads from the firmware file `ymf288_adpcm_rom.bin`. It is Yamaha's data
  and the user brings it. Without it Mesen plays zeros there: FM and SSG
  sound, the drums are silent.
- The volume is a Mesen setting (`EpsmVolume`, 0-100).

### What this core adds to Chimera

Chimera already runs the NES in quickerNES, Mednafen and ares. Mesen adds:

- the EPSM, which none of them has;
- Mesen's accuracy: a cycle-accurate CPU, PPU and APU tested against the
  community's test ROMs, more than 300 mappers, every Famicom expansion
  audio chip (VRC6, VRC7, MMC5, Namco 163, Sunsoft 5B, FDS), and the
  NES 2.0 game database Mesen's UI ships (10655 games), compiled in;
- later, Mesen's other systems (below).

### The questions of docs/new-core.md, section 1

- **Licence.** GPL-3.0 at the pinned commit (`LICENSE`). Modification and
  binary redistribution are allowed with the source. The libraries inside
  are GPL-compatible: ymfm (BSD-3), miniz (public domain), spng (BSD-2 and
  libpng), kissfft (BSD-3), magic_enum (MIT), Lua 5.4 (MIT) with
  luasocket (MIT), the 7-Zip LZMA SDK (public domain), xBRZ and Scale2x
  (GPL), HQX, blip_buf and nes_ntsc (LGPL), stb_vorbis and gif.h (public
  domain).
- **One thread on one clock.** Mesen runs the machine on an emulation
  thread of its own, decodes pictures on a second and renders on a third,
  and paces frames with a frame limiter that sleeps. Patch 0001 makes all of
  that a build option: one frame on the caller's thread, no limiter. The
  NES has no calendar clock; nothing in the machine reads the host's time.
  Mesen has its own savestates, movies, rewind and netplay, which is the
  best sign there is that the machine is deterministic.
- **Randomness.** Mesen draws power-on values (RAM, CPU/PPU alignment when
  asked) from `std::random_device`, which on x86 is the RDRAND instruction.
  Patch 0002 gives it a sequence of its own (splitmix64, its state a plain
  global in the guest's memory) seeded from a setting, `randomSeed`.
- **The picture.** The machine's own framebuffer: the PPU's output, turned
  into colours by Mesen's default video filter with the palette Mesen's UI
  uses by default. No GPU.
- **Recompiler.** None.
- **What the user brings.** The game. For an EPSM game's drums,
  `ymf288_adpcm_rom.bin` (8 KiB). For the Famicom Disk System, its BIOS
  (not offered yet).
- **What CI can run.** Everything, on free content: the homebrew games
  Nova the Squirrel and Sprilo (the same files the quickerNES core's
  repository carries), and an EPSM test program written for this repository
  (`tests/epsm-test/make-epsm-test.py`). Only the EPSM drums with the real
  rhythm ROM need a file CI cannot have; their leg uses a made-up ROM to
  prove the file reaches the chip.
- **Memory.** The whole of Mesen's library is about 13 MB of guest code.
  An NES game needs little memory; the layout is 64 MiB sbrk, 4 sealed,
  4 invisible, 4 plain, 64 mmap. A savestate of Nova is 1.4 MB.

### Mesen's other systems

The core compiles the whole of Mesen's library, so the SNES, Game Boy and
Game Boy Color, Game Boy Advance, PC Engine (and CD), Master System, Game
Gear and WonderSwan are already inside `core.wbx`; loading one of their
games is refused today with "not an NES game". Each would need, as a
machine of this package (the ares core's shape): its controller
declaration, its memory domains, its settings, and its firmware - the GBA
BIOS (required), the SNES coprocessor programs (DSP-1 to 4, ST010/11, the
Super Game Boy), the PC Engine CD system card, the optional Game Boy and
WonderSwan boot ROMs. The engine side (one thread, the random sequence) is
shared and done. Each system is a few days of declarations and tests; the
SNES and the GBA would be the ones worth doing first, for Mesen's accuracy.

## 2026-10-31: the build

- `extern/MesenCE`, pinned at 4b8a196e, never edited in place.
- `patches/`, applied all or none by `waterbox/apply-patches.sh` (meson runs
  it at every configure). Each is a build option, off in Mesen's own build:
  - 0001 `MESEN_SINGLE_THREAD`: `Emulator::RunSingleFrame()`, no emulation,
    decode or render thread, no frame limiter, and
    `VideoDecoder::SetDecodeEnabled` for turbo;
  - 0002 `MESEN_FIXED_RANDOM`: `MESEN_RANDOM_DEVICE` in place of
    `std::random_device` at its six uses;
  - 0003 `MESEN_INPUT_READ_HOOK`: a function called at each read of
    $4016/$4017, for Chimera's input-poll callback (chimera#344).
- `meson.build` builds both flavors from the same sources:
  `waterbox/list-sources.py` lists Mesen's Core, Utilities, SevenZip and Lua
  (434 files, Mesen's own makefile's set less the frontends), and
  `waterbox/embed-db.py` compiles the game database in.
- `waterbox/mesen.cpp` is the adapter. It makes one `Emulator`, sets it up
  the way Mesen's UI does by default (the UI passes its settings in, and
  some of the core's own defaults are not the UI's: every channel volume
  is 0 and the palette is empty in the core), and hands it three devices:
  an input provider, a sound device that keeps the frame's samples (48000 Hz
  stereo) and a rendering device that keeps the frame's picture.
- `waterbox/guest-syscalls.c`: `mkdir` answers "read-only" (Mesen makes sure
  its folders exist whenever it asks for one).

Traps met:

- **Mesen's settings reset the firmware folder.** `EmuSettings::SetPreferences`
  calls `FolderUtilities::SetFolderOverrides(..., "")`: the firmware override
  is set to nothing every time preferences are set. The adapter sets the
  folders after it sets the preferences; before that, Mesen looked in
  `./Firmware/` and the rhythm ROM was never found.
- **An input provider belongs to the console, not the emulator.**
  `Emulator::RegisterInputProvider` passes it to the console that exists at
  that moment. Registered before the game is loaded it goes nowhere, and a
  power cycle makes a new console. The adapter registers it after the load
  and after every power cycle.
- **The core's defaults are not the UI's.** All NES channel volumes default
  to 0 in `SettingTypes.h` (the UI sets 100), and `UserPalette` is all zeros.

Measured (native reference, this machine):

- Nova the Squirrel, 600 frames of the pad exercise: 0.7 s natively; native
  and sandbox agree on every digest; the sandbox with a save and a load
  around every frame agrees too (1.0 s); a state saved at frame 300 and
  loaded by another process ends on the same machine at frame 600.
- Nova with this repository's schedule (`tests/inputs/nova.inputs`, 3000
  frames: Start through the title, A through the story, then running right)
  reaches the first level.
- The EPSM test program: with the EPSM header the sound has an RMS of about
  4450 (FM and SSG playing); the same program with a plain header is silent.
  A made-up 8 KiB rhythm ROM changes the sound (RMS about 3400), which shows
  the firmware file reaches the chip.

## 2026-10-31: the core test script

`waterbox/run-gate.sh` compares the sandboxed core with the native reference
and needs no Chimera. 23 checks pass, 1 is skipped (the one through
Chimera's engine, which needs a built Chimera and the package):

- `<game>:equivalence`, `:input-shaped`, `:savestate`, `:turbo` for Nova
  (3000 frames of `tests/inputs/nova.inputs`), Sprilo (1200 frames of the
  pad exercise) and the EPSM test program (600): native == sandbox on
  frames, picture, sound, lag and every memory domain; an idle run is
  another machine; a save and a load around every frame change nothing; with
  no picture for half the run, everything but the undrawn pictures is the
  same.
- `nova:session`: a state saved at frame 1500 by one process and loaded by
  another ends on the straight run's machine; the same state loaded as if
  taken ten frames earlier does not (the check can fail).
- `time:stall`: a 300 ms stop of the host changes nothing, native and
  sandboxed.
- `epsm:present`: the EPSM header plugs the chip in (Mesen's log line, both
  flavors); with it the sound has an RMS of 4300, without it the program is
  silent; the RAM is the same either way.
- `epsm:firmware`: a made-up 8 KiB rhythm ROM changes the sound in both
  flavors alike; a 4 KiB file is refused as Mesen refuses it.
- `settings:*`: `port1`, `region`, `ramPowerOnState` and `randomSeed` each
  build another machine than their baseline, native == sandbox; PAL runs at
  322445/6448 frames a second.
- `savedata:export`: Nova's 32 KiB battery RAM comes out the same.

Each check was seen to fail (gates.md, B), with the build broken on purpose
and then put back:

- a sandbox left one build behind (the input fix built natively only):
  every equivalence check failed;
- `SetRenderingEnabled` a no-op: the three turbo checks failed ("drew every
  frame");
- the EPSM's volume 0: `epsm:present` and `epsm:firmware` failed;
- `port1` read as "gamepad" whatever it said: `settings:port1` failed;
- no save data offered: `savedata:export` failed;
- a host clock read written into RAM each frame: `time:stall` failed on the
  native run (and every equivalence check);
- `run-wbx --rerecord` loading the first frame's state each frame: the three
  savestate checks failed.
- `epsm:firmware` failed for real before patch 0004: the sandbox looked for
  `./ymf288_adpcm_rom.bin`, which no mount is called, while the native run
  found it in its working folder. Patch 0004 (`MESEN_BARE_PATHS`) names a
  file in the folder "." by its bare name.

## 2026-10-31: the package

`waterbox/build-package.sh -m <miniBox> -o <folder>` writes
`mesen.chimeraCore` (`-r <chimera>` writes it into a Chimera checkout's
build/Cores, which is what Chimera's publishing job runs). What it declares:

- the system `NES`, named "Nintendo Entertainment System"; 512x240 room
  for the picture (256x240, or 512x240 for a VS DualSystem game showing
  both screens), shown at 293x240; 48000 Hz stereo sound; NTSC's
  39375000/655171 frames a second, PAL and Dendy 322445/6448 (the same
  rates Mesen uses: 60.0988 and 50.0070);
- the controller: Power and Reset (the console's), then pads 1 and 2 in
  quickerNES's order, the same letters as quickerNES's movies (A B s S U D
  L R), and P and r for Power and Reset. The picture is the quickerNES
  core's photograph of an NES pad (public domain). Default keys bind pad 1
  only and leave Power and Reset unbound;
- settings: `region` (auto, ntsc, pal, dendy), `port1` and `port2`
  (controller or nothing), `ramPowerOnState` (zeros - Mesen's own default
  - ones, random), `randomSeed`, and `epsmDrums` (off, on);
- one firmware: `ymf288_adpcm_rom.bin`, 8 KiB, needed when `epsmDrums` is
  on. No SHA-1 is pinned (nobody here has seen the file; it can be pinned
  when the owner provides it). Its name hints are adpcm, 2608, 288, rhythm;
- `SuggestSettings` reads the cartridge's header and suggests `epsmDrums`
  on for an EPSM cartridge. The drums are a setting and not a firmware
  every EPSM game must bring, because they change the sound only (the
  rhythm part's samples are never read back by the machine), so a person
  without the ROM can still play and make movies;
- two file slots: the cartridge (.nes, .unf, .unif) and the saved game it
  starts from (.sav). The saved game is kept in the guest's memory (patch
  0005, `MESEN_BATTERY_SINK`): what the game saves replaces it, and a power
  cycle reloads it, as on the console. `Emulator > Export Save Data`
  writes the battery RAM as battery.sav;
- the texts, in all 26 of Chimera's languages (37 keys; the 25 others
  translated by Claude, like every core's).

Measured: Chimera's contract tests (`test-packages`) pass, 21 checks;
`tools/check-core-texts.py`: 37 keys, every one named, every name a key.
`run-gate.sh` with `CHIMERA_ROOT` and the package adds three checks through
chimera-run - 2376 reads of the pads in 300 frames of Sprilo reach Chimera's
input-poll callback; the suggestion is made for the EPSM cartridge and not
for Nova; the rhythm ROM given to Chimera reaches Mesen - and three for the
saved game (imported, refused by a cartridge with no battery, kept across a
power cycle). 29 ok, 0 failed. Seen to fail: the input-read hook not set
(`inputPolls=0`), and the battery sink not set (the power cycle lost the
saved game).

Trap: Nova writes into its battery RAM from the fourth frame after power
on, so "the battery RAM survived a power cycle" is checked two frames after
Power, against the same schedule without Power.

## 2026-10-31: through Chimera

- `waterbox/tests/run-frontend.sh` runs the package in Chimera's Qt window,
  headless, on projects made with `chimera-run --new-project`: Nova's RAM
  after 300 frames is the native reference's; P1 Right+Start held through
  the window (a Lua script, with TAStudio recording) is the native run of
  an input file holding them, and not the idle machine; `port1` none in the
  project makes the held buttons dead; the EPSM test cartridge with the
  drums on and a made-up rhythm ROM chosen in the window boots with the
  EPSM and the ROM, RAM == native; the package's default keys are the
  machine's. 5 ok, 0 failed, in 11 s. Without the firmware chosen the
  window refuses the EPSM project ("this firmware was not found").
- `run-gate.sh`'s `engine:movie`: Nova's 3000-frame schedule written as a
  Chimera movie and played by chimera-run in a project ends on the native
  reference's RAM. Seen to fail: the same movie with each pad's letters in
  the wrong order ends elsewhere.
- Speed: 3000 frames of Nova take 3.9 s in the sandbox (3.8 s natively),
  about 770 frames a second; the EPSM test program about 600 (ymfm runs at
  the chip's 8 MHz).

## 2026-10-31: the system bus

The core exports one bus, "System Bus": the CPU's 64 KiB as the CPU sees
it, read with Mesen's debugger accessor (`NesMemoryManager::DebugRead`,
each handler's `PeekRam`) and written with `DebugWrite` (RAM and the
cartridge's memory only, never a register). `ReadBus` fills up to 64 KiB at
once into memory no savestate carries. Checked: `bus:look` reads the whole
bus after each of Nova's 3000 frames and the machine is the one of the run
without the reads, the bus is the same in both flavors and its first 2 KiB
is the RAM domain; `engine:movie` reads $0000-$07FF through chimera-run and
it is the RAM. Seen to fail: `ReadBus` with Mesen's ordinary `Read` (which
has side effects: reading $2002 clears the vertical blank) changed the
picture, the lag count and the memory.

## 2026-10-31: more of the EPSM in the test program

The test program now also writes SSG channel B through $4016 (OUT1's rising
edge latches the high nibble and the port, its falling edge the low nibble
and writes), and starts the chip's timer A with its IRQ; the IRQ handler
counts in RAM $02 and acknowledges the timer. A third file,
`epsm-no4016.nes`, is the same program with OUT1 held low, so its $4016
writes never reach the chip. The APU's frame IRQ and the DMC's are turned
off, so the only IRQ is the chip's (with the frame IRQ left on, the first
version spent its time in an unacknowledged IRQ: every variant counted 238
"IRQs", the EPSM-less one too).

- `epsm:present` now also requires the timer's IRQs: 56 in 600 frames with
  the EPSM, 0 without.
- `epsm:4016`: channel B through $4016 changes the sound and not the
  machine; with OUT1 low it is silent.

## 2026-10-31: the owner's decisions (user-decided, 2026-10-31)

The owner accepted every recommendation of the first round:

- **Fork**: MesenCE at 4b8a196e, kept.
- **This repository's licence**: GPL-3.0 for all of it, kept. (The adapter
  carries Mesen's default palette table and the patches are Mesen's code,
  so it cannot be MIT as other cores' adapters are.)
- **The EPSM drums**: the setting "EPSM Drums", off by default, suggested
  on for an EPSM cartridge, which makes the rhythm ROM required firmware.
  Kept as built.
- **Network code**: Mesen's netplay and luasocket are patched out with a
  build option before publishing. Done this round (next section).
- **Publishing**: later, as id `mesen` named "Mesen", after a real EPSM
  game has run, with the real rhythm ROM, and after a Windows run.
- **Systems**: the NES only until the EPSM is proved on a real game; then
  the SNES and the GBA.

A rule for the language tables came with them (owner, 2026-10-31): proper
nouns are never translated or bent. Mesen, NES, EPSM, YMF288 and every
other name stay as they are written; a language that puts endings on names
says the sentence with a common noun beside the name. See "names in the
language tables" below.

## 2026-10-31: no network code (patch 0006)

Mesen's library holds netplay (`Core/Netplay`, a game server and client over
`Utilities/Socket`) and luasocket, a socket library for Lua scripts. Before
this round both were compiled into `core.wbx` and never called; the
sandbox has no network calls to give them. They are now out:

- patch 0006, build option `MESEN_NO_NETWORK`: the `Emulator` makes no game
  server or client; the three places that asked "is a netplay client
  connected" take "no"; loading a state no longer asks; the Lua scripting
  context never offers `socket.core` or `mime.core`;
- `waterbox/list-sources.py` leaves out `Core/Netplay`,
  `Utilities/Socket.cpp` and luasocket's 19 files in `Lua/` (434 files
  became 409).

Measured: before, `core.wbx` held the C library's `socket`, `connect`,
`bind`, `listen`, `accept`, `send`, `recv`, `getaddrinfo` and more, and
`GameServer`, `GameClient`, `luaopen_socket_core`; after, none of them.
(`poll` is still linked: the C library uses it for files at start-up; it is
not a network call.) A new check, `build:no-network`
(`waterbox/tests/check-no-network.sh`, run by `run-gate.sh`), looks for
those symbols. Seen to fail on the previous build's `core.wbx` (taken out of
the old package): it named 23 socket functions and the netplay and luasocket
symbols. Every other check passes unchanged: `run-gate.sh` 33 ok with
`CHIMERA_ROOT`, `run-frontend.sh` 5 ok, `test-packages` 21 PASS.

## 2026-10-31: names in the language tables

The owner's rule (2026-10-31): proper nouns are never translated or bent.
Chimera's own checker (`tools/check-proper-nouns.py`) knows only Chimera's
names, and found nothing here. This core's names were bent in 9 of the 25
translated tables, 33 times:

- a genitive or case ending glued on: "Mesens" (Danish, German, Norwegian,
  Swedish), "Mesenin" (Finnish), "Mesennek" (Hungarian), "Mesenu" (Czech),
  "Mesena" (Polish);
- an ending after a sign: "YMF288:n", "EPSM:n" (Finnish), "YMF288:s",
  "EPSM:s" (Swedish), "YMF288's", "EPSM's" (Danish), "Mesen'in", "EPSM'yi"
  (Turkish), "EPSM-et" (Hungarian).

Each sentence now puts a common noun beside the name, by hand: "databazi
her emulatoru Mesen", "Mesen-emulaattorin", "YMF288-piirin", "rytm-ROM fran
YMF288", "Mesen emulatornak", "Mesen emulatorunun", "EPSM cipini" (accents
left out here, as this file is ASCII). A
compound joined by a hyphen ("NES-Spiel", "EPSM-rummut") leaves the name
whole and stays.

`waterbox/tests/check-names.py` checks it, as `texts:names` in
`run-gate.sh`: every name the English text holds must be in each
translation as itself, and no name may have letters glued to it, directly,
after an apostrophe or a colon, or as a short lower-case ending after a
hyphen. Its names are this core's (Mesen, MesenCE, NES, iNES, NES 2.0,
UNIF, Famicom, Nintendo, EPSM, YMF288, YM2608, Yamaha, Dendy, NTSC, PAL,
Zapper, Four Score, Arkanoid, Vaus, Taito, and the package's coreName) and
Chimera's. File names (`ym2608_adpcm_rom.bin`) are not names in a sentence.
It was run with one bent text left (Swedish `suggest.epsm`, "YMF288:s") and
`run-gate.sh` failed on it (34 ok, 1 failed); with that text fixed it passes.
`texts:chimera` runs Chimera's `check-core-texts.py` when `CHIMERA_ROOT`
is given. (It ran Chimera's `check-proper-nouns.py` too, until Chimera
8ee74abf moved that check into its contract tests, `test-packages`, which
CI runs on the package.)

## 2026-10-31: the Four Score, the Zapper and the Arkanoid controller

The ports now hold more than a pad (settings `port1` and `port2`):

- `port1`: Controller, Nothing, or the **Four Score**, which takes both
  ports and holds four pads (players 3 and 4 are read after 1 and 2, then a
  signature, as on the adapter);
- `port2`: Nothing, Controller, the **Zapper** (light gun), or the
  **Arkanoid controller** (a knob and one button).

The controller declaration is the union of all of them, in a wire order that
only grows (old movies keep their columns): Power, Reset, pads 1 to 4, then
P2 Trigger (the Zapper's, letter T) and P2 Fire (the knob's button, letter
F); axes P2 Zapper X and Y (0 to 65535 across the picture, the spelling new
work uses for a place on the screen, turned into Mesen's pixels in the
core) and P2 Paddle (the knob, 0 to 160 as in the quickerNES core). The core
now exports `IsButtonActive` and `IsAxisActive`, so a machine shows and
records only the controls its ports hold; with the defaults (a pad in port
1, nothing in port 2) a movie has the console's group and player 1's.

- The Four Score's four pads are set through Mesen's controller hub
  (`IControllerHub`), each sub-port a player.
- The Zapper is given its coordinates and trigger each frame; Mesen decides
  whether it sees light from the picture the PPU has drawn so far, as on the
  console (light detection radius 0, Mesen's own default).
- The Arkanoid controller: Mesen moves its knob by the mouse's movement, so
  its position would depend on every frame before. Patch 0007
  (`MESEN_ABSOLUTE_PADDLE`) makes the position the frame's own input: the
  host sets it, and the controller reads it at each strobe.
- Default keys: the mouse's place is where the Zapper points and where the
  knob is, its left button the trigger and the knob's button.
- The Famicom's expansion port (its Zapper, Arkanoid controller, four-player
  adapters and keyboards) and the Famicom Disk System are not offered.

The test cartridge, `tests/input-test/make-input-test.py`
(`tests/roms/input-test.nes`, our own program): it draws the right half of
the screen white and the left half black, keeps 24 raw reads of each port
from every frame in RAM, and counts how many reads of $4017 it takes before
the Zapper sees light. Checks in `run-gate.sh`:

- `dev:fourScore`, `dev:zapper`, `dev:arkanoid`: a 240-frame schedule that
  moves every control of the device gives the same machine natively,
  sandboxed, and sandboxed with a save and a load around every frame; the
  RAM shows the last frame's controls (the four pads and both signatures;
  the trigger; the knob, 0x54 plus the paddle's value, and its button); and
  with a plain pad in the ports the cartridge does not read the same.
- `dev:zapper-light`: pointed at the white half it sees light, after 226
  reads pointed high and 1135 pointed low; pointed at the black half it
  sees none; native == sandbox.
- `engine:devices`: each schedule written as a Chimera movie with only the
  machine's active controls, played by chimera-run in a project with the
  device in its port, ends on the native reference's RAM.

Seen to fail, all four at once with the adapter broken on purpose in four
places and rebuilt: the Four Score's players 1 and 3 swapped
(`dev:fourScore`); the Zapper's Y taken from its X (`dev:zapper-light`:
the same count high and low); the knob at half its place (`dev:arkanoid`:
0x73, not 0x93); the Zapper's axes said inactive (`engine:devices`). Put
back: 40 ok, 0 failed with `CHIMERA_ROOT`.

## 2026-10-31: the PPU bus

A second bus, "PPU Bus": the picture chip's 16 KiB as it sees them - the
cartridge's pattern tables at $0000-$1FFF, the nametables at $2000-$3EFF
(the console's 2 KiB or the cartridge's, as the mapper wires them, mirrors
included) and the palette at $3F00-$3FFF. It is read and written through
the accessors Mesen's own debugger uses (`NesConsole::DebugReadVram` and
`DebugWriteVram`), which do not tell the mapper an address went by, so no
MMC3 scanline counter moves when a tool looks. Writes land in CHR RAM or
ROM, the nametables and the palette; the PPU's registers are not on this
bus. The memory domains stay as they were (CIRAM, PALRAM, OAM, CHR RAM/ROM).

Checks:

- `bus:ppu-look`: the whole PPU bus read after each of Nova's 3000 frames
  leaves the machine as it was, and reads the same in both flavors;
- `bus:ppu`: on the input test cartridge, $0000-$1FFF is the CHR RAM
  domain, $2000-$23FF the first KiB of CIRAM (its 480 white tiles),
  $3F00-$3F1F the palette with its four mirrored entries; native == sandbox;
- `engine:movie` now also reads $2000-$23FF of the PPU bus through
  chimera-run and finds the first KiB of CIRAM.

Seen to fail: the PPU bus answered with the CPU's bus (`bus:ppu` and
`engine:movie` failed); the PPU bus read the way a game reads VRAM, by
writing the address to $2006 and reading $2007 (`bus:ppu-look` failed: the
picture and CHR RAM changed). A first break, a read of $2002 before each
byte, was NOT caught: Nova does not poll $2002 at the end of a frame, so
clearing the vertical blank flag there changes nothing in its run. The
check proves that the reads Chimera makes leave this game's machine alone,
not that every side effect would show.

## 2026-10-31: the owner's decisions on the devices (user-decided, 2026-10-31)

The owner accepted the second round's recommendations:

- **Where the Zapper and the Arkanoid controller plug in**: the NES's
  second controller port only, as built. The Famicom's expansion port and
  its devices (the Famicom Zapper, the Famicom Arkanoid controller, the
  four-player adapter) come next, as work that needs no game files.
- **The ranges of their axes**: the Zapper's place stays 0 to 65535 across
  the picture's width and height, and the Arkanoid knob 0 to 160 (the
  quickerNES core's range), as built.

Nothing changed in the core for these two: they keep what the second round
built.

## 2026-10-31: the Famicom's expansion port

The Famicom has a socket on its front, the expansion port, where Japanese
games' extra devices plug in. A new setting, `expansion` ("Expansion
Port"), says what is in it:

- **Nothing** (the default; a project made before has nothing there);
- **the Famicom Zapper**: the Zapper made for that port. It answers on
  $4017's bits 3 (light) and 4 (trigger), as the NES Zapper in port 2 does;
- **the Famicom Arkanoid controller**: its button on bit 1 of $4016, its
  knob's eight bits on bit 1 of $4017, inverted, highest bit first. Patch
  0007 already makes its knob the frame's own input, as for port 2's;
- **the four-player adapter** (Mesen's `FourPlayerAdapter`, Hori's): four
  pads read on bit 1 of $4016 (players 1 and 3) and $4017 (2 and 4), then a
  signature, as the Four Score does on bit 0, with the two signatures the
  other way round.

Mesen plugs the expansion port in whatever console it emulates; the core
keeps Mesen's console type (an NES, `Nes001`) and does not switch to a
Famicom's, so the reads' timing is the one every earlier check measured.

The controls, added at the end of the wire so movies made before keep
their columns: Expansion Trigger (T) and Expansion Fire (F), axes Expansion
Zapper X and Y (0 to 65535 across the picture, as port 2's) and Expansion
Paddle (0 to 160), headed EZX, EZY and EPad. They belong to the console's
group of a movie entry (they are in no player's list): the port is the
console's, and in player 2's group they would share the letters T and F
with port 2's devices. The four-player adapter uses players 1 to 4's pads;
with a pad also in a controller port, that pad and the adapter's first
are one player, pressed together. `IsButtonActive` and `IsAxisActive` say
which of the new controls the machine has. The mouse is bound to the new
ones by default, as to port 2's. The texts (five new keys) are in all 26
tables, with Famicom, Zapper and Arkanoid kept whole.

The harness's input files gained `t`, `f`, `X=`, `Y=` and `k=` for the
expansion port's trigger, button, Zapper place and knob.

Checks:

- `dev:famicomZapper`, `dev:famicomArkanoid`, `dev:fourPlayerAdapter`: as
  for port 2's devices, on the input test cartridge: the same machine
  natively, sandboxed and sandboxed with a save and a load around every
  frame; the RAM shows the last frame's controls; a plain pad in their place
  does not read the same.
- `dev:famicomZapper-light`: pointed at the white half high it sees light
  after 226 reads, low after 1135, never on the black half (the same counts
  as port 2's Zapper); native == sandbox.
- `engine:devices` now plays all six devices' schedules as Chimera movies.
- `expansion:frontend` (`run-frontend.sh`): the four-player adapter in a
  project opened in Chimera's window, P3 Right and P4 Start held through the
  window, ends on the native reference's RAM, which is not the idle run's.

Seen to fail, with the adapter broken on purpose in four places at once and
rebuilt: the adapter's players 1 and 3 swapped (`dev:fourPlayerAdapter`);
the Famicom Zapper's Y taken from its X (`dev:famicomZapper-light`: 1021
reads high and low alike); the Famicom knob read from port 2's paddle
(`dev:famicomArkanoid`: 0xa4, not 0x93); the expansion Zapper's axes said
inactive (`engine:devices`). 42 ok, 4 failed; put back, 46 ok.

For the window check, a first break was NOT caught: players 3 and 4 said
inactive under the adapter. The window's Lua script presses buttons whether
or not the core says they are there, so `expansion:frontend` proves the
machine the window builds, not the list of active controls (which
`engine:devices` proves). A second break, the expansion setting ignored in
the guest only, was caught (5 ok, 1 failed). After both breaks the package
was rebuilt and is byte for byte the one tested (SHA-1 89a2a7a5).

Measured: `run-gate.sh` 46 ok with `CHIMERA_ROOT` (40 without),
`run-frontend.sh` 6 ok, `test-packages` 21 PASS, `check-core-texts.py` 45
keys, `check-names.py` 0 in 26 tables, `check-proper-nouns.py` 0.

Not tried: any real game with these devices (none is in this repository;
Japanese games that use them are commercial). Not offered yet: the
two-player mode of the adapter, the Family BASIC keyboard and the other
expansion devices Mesen has (Oeka Kids tablet, Family Trainer mat, Hyper
Shot, Party Tap and more).

## 2026-10-31: EPSM songs made with FamiStudio

The owner gave FamiStudio 4.5.3 (MIT, by BleuBleu): its Linux build, and
from its repository the EPSM cartridge shells (`rom_epsm_ntsc.nes`,
`rom_epsm_pal.nes`), two EPSM test songs (`TestEPSM.fms`,
`TestMultiEPSM.fms`) and an EPSM instrument set. FamiStudio exports a song
to a playable .nes cartridge: its sound engine and player in the shell,
the song's data added. That would be EPSM music made by a tool other than
ours, and, all of it being MIT, could go into `tests/` with FamiStudio's
licence beside it.

**The songs were not exported.** Running FamiStudio's program (with the
.NET runtime) on this machine was refused by this session's permission
system, as code from outside the repository; it was not tried another way.
So no FamiStudio song has been run, and nothing of FamiStudio is in this
repository. The command, from the program's own help text (not run):
`dotnet FamiStudio.dll TestEPSM.fms rom-export TestEPSM.nes
-rom-export-mode:ntsc` (or `pal`).

What was run instead, from copies in a scratch folder: the two shells as
they are. Each is an NES 2.0 cartridge (mapper 5, 32 KiB of program,
8 KiB of CHR) with the EPSM in its header; its program holds FamiStudio's
EPSM driver (stores to $401C-$401F) and its song area is empty. Mesen
plugs the EPSM in, and the player draws FamiStudio's screen. It plays about
six seconds of sound and then nothing, but that sound is the console's own:
the same shell with the EPSM taken out of its header sounds the same (RMS
474.2 both ways over 10 seconds with nothing pressed; over the check's 30
seconds the difference between the two has an RMS of 0.3 for the NTSC
shell and 2.5 for the PAL one, against 274.9 and 236.0 for the sound). With no song the player also ignores the pad
(the RAM after 900 frames with buttons held is the idle run's). The shells
are FamiStudio's code running in the sandbox, not EPSM music.

The tests for the exported songs are ready and take the folder from
`MESEN_FAMISTUDIO_ROMS` (SKIP without it); `docs/BUILDING.md` has the
commands. For each .nes in it:

- `famistudio:<name>:equivalence`: 1800 frames (30 seconds) of the pad
  exercise, native == sandbox (picture, sound, lag, every memory domain),
  and a save and a load around every frame change nothing;
- `famistudio:<name>:session`: a state saved at frame 900 by one process
  and loaded by another ends on the straight run's machine;
- `famistudio:<name>:epsm`: the EPSM plays: the sound minus the sound of
  the same cartridge with the EPSM taken out of its header has an RMS of
  300 or more (`waterbox/tests/audio-diff.py`);
- `engine:famistudio` (with `CHIMERA_ROOT`): a 900-frame movie made into a
  project by one chimera-run and replayed by another ends on the native
  reference's RAM, with the EPSM; it says for how many cartridges the
  movie's buttons changed the RAM at all;
- `famistudio:frontend` (`run-frontend.sh`): each cartridge in Chimera's
  window ends on the native reference's RAM after 300 frames, with the EPSM.

Run on the two shells as the folder: equivalence and session pass for both,
`engine:famistudio` and `famistudio:frontend` pass (the buttons changed the
RAM of 0 of them), and `epsm` FAILS for both ("the EPSM added nothing
loud"), which is right: the shells play no EPSM note. That is how the
`epsm` check was seen to fail. The others were seen to fail with a guest
broken on purpose (a RAM byte bumped every frame, the native reference
left alone): both `equivalence` checks, `engine:famistudio` and
`famistudio:frontend` failed; `session` passed, as it should, since it
compares the sandbox with itself.

Before an exported cartridge goes into `tests/`: compare it with the shell
it was made from, byte for byte, and check that every byte that differs is
in the song area and the title text (the song's data and names, MIT), so
that the rest is FamiStudio's code only; then put FamiStudio's `LICENSE`
beside it (`tests/roms/famistudio-LICENSE`) and credit it in
`tests/roms/README.md`. Not done: there is no exported cartridge yet.

## 2026-10-31: FamiStudio may export the test songs (user-decided, 2026-10-31)

The owner allowed, on 2026-10-31 (asked and answered in the owner's
session, passed to the fourth round), running FamiStudio 4.5.3's Linux
build on this machine to export songs. Only its command-line export is
allowed, for example
`dotnet FamiStudio.dll <song.fms> rom-export <out.nes> -rom-export-mode:ntsc`
(and `pal`), under the memory cap, from the copy unpacked in the third
round under `build/famistudio`. Nothing else from FamiStudio is run.

**It was refused again.** The fourth round copied `TestEPSM.fms`,
`TestMultiEPSM.fms`, `Instruments EPSM.fms`, the two shells and
FamiStudio's `LICENSE` into `build/famistudio/songs` and ran, once:

```
env -u DISPLAY -u WAYLAND_DISPLAY HOME=build/famistudio/home \
  XDG_CONFIG_HOME=build/famistudio/home/.config \
  systemd-run --user --scope --quiet -p MemoryMax=8G -p MemorySwapMax=0 \
  /usr/bin/dotnet build/famistudio/unpack/FamiStudio.dll \
  build/famistudio/songs/TestEPSM.fms rom-export \
  build/famistudio/export/TestEPSM-ntsc.nes -rom-export-mode:ntsc
```

(with absolute paths). This session's permission system refused it before
it ran, as "Code from External". As the rules of the work say, it was not
tried another way, and the round stopped there: no song was exported, so
none was run, compared with its shell or committed. The owner's permission
reached the agent through the task, not through the permission system;
for the export to run, the permission has to be given there (a rule
allowing that command in the session's settings), or the owner exports
the songs and hands over the .nes files.

## 2026-10-31: the owner's files, fifth round

The owner gave, for local tests only (they stay outside this repository;
`MESEN_CONTENT_DIR` names the folder, `docs/BUILDING.md` lists the files):
the real YM2608/YMF288 rhythm ROM, an EPSM game (Sonic The Hedgehog,
"FAMICOM 60 PIN GAME"), Duck Hunt, the Famicom Disk System's BIOS with Ai
Senshi Nicol, both Arkanoids and four four-player games.

### The rhythm ROM pinned

The file's SHA-1, 50b6c3e288eaa12ad275d4f323267bb72b0445df, is now pinned
in `waterbox.config`, with `ym2608_adpcm_rom.bin` as the name it usually
has. The core still mounts it under the id `ymf288_adpcm_rom.bin`, the name
Mesen reads. Chimera's firmware window takes only that file now; chimera-run
mounts whatever it is given and records its hash, so the made-up 8 KiB
stand-in stays where no Chimera is involved (`epsm:firmware`, native and
sandbox) and the checks through Chimera use the real file
(`engine:epsm-firmware`, `epsm:frontend`; SKIP without it). The window's
`epsm:frontend`, which used the made-up file, now needs the real one.

Measured (`epsm:real-rhythm`): the EPSM test program's drums with the real
ROM, native == sandbox, sound RMS 1847.8 against 4212.5 with no ROM (Mesen
then plays zeros as ADPCM, which is not silence) and 4465.4 for the
difference.

### How Mesen decides to plug the EPSM in

From MesenCE's source at the pin: only the header. `NesHeader::HasEpsm` is
true for an NES 2.0 header with console type 3 and extended console type 4;
the game database (`MesenNesDB.txt`, 10655 games) has no field for it and
does not hold Sonic's CRC32 (DB358674) anyway; there is no setting. In
Mesen a person with a plain iNES file edits the header (the debugger's NES
Header Editor offers "EPSM Module" as the console type) and saves the file.

So the core does it with a setting, as the owner suggested, needing nothing
of Chimera: **Expansion Port** gains **EPSM**. Patch 0008
(`MESEN_EXPANSION_EPSM`) adds a flag the host sets before loading; the
mapper then builds the EPSM as for such a header. A header that asks for the
EPSM still gets it whatever the setting says, as in Mesen.
`SuggestSettings` proposes `expansion: epsm` and `epsmDrums: on` for a
plain header whose program has 8 or more stores to $401C-$401F (STA, STX,
STY absolute, STA indexed); EPSM programs have many (this repository's test
program 92, FamiStudio's driver 70), other games none (0 in each of the
owner's ten other files and the homebrew here). It cannot tell a game that
reaches the chip only through $4016.

Checks: `epsm:expansion` - the test program with a plain header and the
setting sounds sample for sample as with the EPSM header and gets the
timer's 56 IRQs; `engine:suggest` - the suggestion for that file, through
chimera-run.

### Sonic The Hedgehog: the EPSM plugged in, and nothing written to it

With the setting, the core plugs the EPSM in for Sonic and the rhythm ROM
is loaded (the log says both); 1800 frames of the pad exercise reach the
first level; native == sandbox == saved and loaded each frame; a state
crosses processes; a 1200-frame movie made into a project by chimera-run and
replayed by another ends on the native RAM; in Chimera's window the RAM is
the native one. **But this file plays no EPSM note.** Its sound with the
EPSM and without is the same sample for sample (difference RMS 0.0 over
1800 frames), and its program has nothing that could reach the chip: no
store to $401C-$401F (absolute, indexed or through a pointer to page $40),
and its five stores to $4016 write only 1 and 0 (the pads' strobe), never
OUT1. Its RAM and work RAM hold no such code either. This copy is a game
that runs on the 2A03's sound; either it is not the EPSM version, or the
EPSM version is another file. The EPSM is proved on this repository's test
program with the real rhythm ROM, not on a game.

### The Famicom Disk System

- `.fds` files (with fwNES's header or without) go in the cartridge slot;
  the BIOS is the firmware `disksys.rom`, SHA-1
  57fe1bdee955bb48d357e463ccbf129496930b62 pinned, required when the slot
  holds an .fds file (`requiredWhen: {"slot": "rom", "extension": "fds"}`).
  Without it the core says so (`error.no_fds_bios`) instead of Mesen's
  bare refusal.
- The drive, as the other disk cores in Chimera do it (PUAE, VICE): three
  buttons in the console's group, added at the end of the wire - Previous
  Disk (`<`), Next Disk (`>`) move a selector over the disk's sides; Eject
  Disk (`e`) takes the disk out when pressed and puts the selected side in
  when let go. The selector lives in guest memory, so states and rewind
  carry it. They are active only for a Disk System game. Side A is in the
  drive at power on (Mesen's `FdsAutoLoadDisk`); Mesen's automatic side
  changes stay off (they are off anyway while a movie plays or records in
  Mesen), so the movie says when a side changes.
- Not done: the drive light and the drive's media list
  (`GetDrive*` exports: Mesen keeps the motor's state private), and what
  the game writes to the disk is kept in memory and lost at the end of the
  session (no export).

Ai Senshi Nicol (`game:fds-nicol`): Start on the title (frames 1800 and
1850), the story plays, the game asks "PLEASE SET DISK B" at about frame
3700; Eject Disk held from 3800 for 60 frames with Next Disk pressed puts
side B in, and from about 5500 stage 1 is played (Right held from 5700).
Native == sandbox == saved and loaded each frame; a state saved at 4500
crosses processes; the last picture has 13 colours (the prompt and the
BIOS's error screen have 2). The same schedule as a Chimera movie, its disk
columns included, replayed by chimera-run ends on the native RAM
(`engine:fds-nicol`); 300 frames in the window too (`fds:frontend`).

Traps: with the disk taken out too early the BIOS shows ERROR.07 (wrong
side) alternating with the prompt. And the harness runs as many frames as
its input file has, whatever `--frames` says: pictures taken with
`--frames N` of a longer file are the file's last frame (this cost a round
of wrong conclusions here; cut the file).

### The devices in real games

- **Duck Hunt** (`game:duckhunt`), the Zapper in port 2: Game A, the first
  duck's sprites read from OAM at frame 760 (middle x 172, y 118), the
  Zapper pointed there through its axes (44032, 32222) and the trigger
  pulled: the duck falls and the score is 500 ($00C5 = 5). The same shot at
  the sky misses (0). Native == sandbox.
- **Arkanoid** (`game:arkanoid`), the Arkanoid controller in port 2: the
  paddle's left edge at x 16 with the knob at 0, x 160 with it at 160.
  **Arkanoid II** (`game:arkanoid2`), the Famicom's on the expansion port:
  x 12 and x 154. Arkanoid II takes the knob only when the game is started
  with the knob's button; started with the pad's Start it plays with the
  pad. Native == sandbox.
- **Four players** (`game:rcproam2`, `game:indyheat`), the Four Score: on
  the screen where players join, P3 and P4 press Start and R.C. Pro-Am II
  shows their initials being entered and Indy Heat their cars' name panels
  (seen in the pictures); the machine differs from the run without those
  presses, and with plain pads instead of the Four Score the presses reach
  nothing. Native == sandbox. Super Off Road and Kings of the Beach were not
  tried.

### Seen to fail

One build broken on purpose in eight places at once (the EPSM setting
ignored, Next Disk doing nothing, the Zapper's Y always 0, the knob at half
its place, the Four Score's players 3 and 4 given players 1 and 2's pads,
the suggestion's threshold out of reach, the EPSM's volume 0, the Eject
Disk button said inactive) and a package with a wrong rhythm ROM pin:
`run-gate.sh` 35 ok, 22 failed, among them every new check
(`epsm:expansion`, `epsm:real-rhythm`, all eight `game:` checks,
`engine:suggest`, `engine:epsm-firmware`, `engine:sonic-epsm`,
`engine:fds-nicol`). `game:fds-nicol` first PASSED with Next Disk broken:
it only asked that the side change changed the machine, and putting side A
back in does too. It now asks for stage 1's picture, and failed then (2
colours). The window test on the broken package: `sonic:frontend` failed;
`epsm:frontend` (it compares RAM, and the volume does not reach RAM) and
`fds:frontend` (no side change in 300 frames) did not. `texts:names` failed
on the new texts first: "BIOS" bent in Polish, Romanian and Norwegian
(seven texts) once BIOS and Disk System were added to its names.

## Where it stood after the fifth round (2026-10-31)

Works, and is tested here on Linux against Chimera main cb46d2b7
(`~/chimera-scratch-bump`):

- Mesen's NES in the sandbox, identical to the native reference on the
  homebrew, the EPSM test program, the input test program and, new, eight
  of the owner's commercial games; savestates within a process and across
  processes; turbo; virtual time; settings; saved games.
- The EPSM: by the NES 2.0 header, or, new, by **Expansion Port = EPSM**
  for a plain header (patch 0008), suggested when the program writes the
  EPSM's registers. The real rhythm ROM is pinned (SHA-1 50b6c3e2...) and
  plays the test program's drums.
- New: the **Famicom Disk System** - .fds games, the BIOS as pinned
  firmware, side changes by Previous Disk, Next Disk and Eject Disk. Ai
  Senshi Nicol plays stage 1 after its side change, natively, sandboxed,
  through chimera-run's movies and in the window.
- The devices in real games: Duck Hunt (a duck hit through the Zapper's
  axes), Arkanoid and Arkanoid II (the knob moves the paddle, port 2 and
  the expansion port), R.C. Pro-Am II and Indy Heat (players 3 and 4 join
  through the Four Score).
- Two buses, no network code, the package and its contract tests, texts in
  26 languages with every name unbent.
- Commands and counts: `run-gate.sh` 57 ok with `CHIMERA_ROOT` and
  `MESEN_CONTENT_DIR`, 47 ok with Chimera only, 41 ok with neither;
  `run-frontend.sh` 8 ok with the content, 5 ok without; `test-packages`
  22 PASS; `check-core-texts.py` 51 keys; `check-names.py` 0 in 26 tables;
  Chimera's `check-proper-nouns.py` 0.

Not done, or not proved:

- **No EPSM music from a game.** The Sonic The Hedgehog file the owner gave
  has no EPSM code (see "Sonic The Hedgehog: the EPSM plugged in, and
  nothing written to it"): with the EPSM plugged in it sounds exactly as
  without. The EPSM is proved on this repository's test program, with the
  real rhythm ROM. An EPSM build of a game (or FamiStudio's exported songs)
  is still needed before publishing, by the owner's rule.
- **No FamiStudio song has been run.** `build/famistudio/export/` was still
  empty this round; FamiStudio was not run (the permission system refused
  it twice before). The checks are ready.
- The suggestion cannot tell a game that writes the EPSM only through
  $4016.
- The Disk System's drive light and media list are not exported; what a
  game writes to its disk is lost at the end of the session.
- Not tried: Super Off Road, Kings of the Beach; the Four Score in a race
  (only the join screens); a .zip game file (the Duck Hunt check takes the
  .nes out of the zip itself; the core does not open archives).
- **Windows** has not been run; the owner wants a run before publishing.
- Mesen's other systems are compiled in and refused at load.
- The window checks `epsm:frontend` and `fds:frontend` were not seen to
  fail (see "Seen to fail" above); `expansion:frontend` proves the machine,
  not the list of active controls.
- CI is written and has never run (no remote); without the owner's files
  the game checks SKIP there, and so does `epsm:frontend`, which needs the
  real rhythm ROM now that it is pinned.

Next, in order: an EPSM game that writes the chip (from the owner), or
FamiStudio's exported songs; a Windows run; then publishing as `mesen`
("Mesen"); then the SNES and the GBA.

Traps, for whoever continues (each one cost time here):

- Build both flavors before a test script: they build nothing and compare
  stale binaries.
- A build option a patch adds does nothing until `meson.build` defines it
  (patch 0007's was first left out, and the knob stayed where the mouse
  put it).
- Mesen's `SetPreferences` resets the firmware folder override; set the
  folders after the preferences.
- An input provider registered before the game loads goes nowhere, and a
  power cycle makes a new console: register after both.
- The core's NES config defaults are not the UI's (volumes 0, no palette).
- A path "./name" is not a mount's name: patch 0004.
- Nova writes into its battery RAM from the fourth frame after power on.
- The harness runs the larger of `--frames` (600 when not given) and the
  input file's length. (This log said before that the file's length did
  not count; it does.)
- The window needs Qt's libraries: `--qt-lib`.
- The language tables: an ending glued to a name hides behind a sign too
  ("YMF288:n", "EPSM's", "Mesen'in"); Chimera's checker sees only letters.
- `systemd-run --scope` does not keep the shell's working folder for the
  command it runs here: give the runners absolute paths.
- The package's SHA-1 changes with every commit (its version is the
  commit): compare packages built at the same commit only.
- FamiStudio's bare shells have the EPSM in their header and its driver in
  their program, but play no EPSM note: a check that only asks "is the
  EPSM plugged in" passes on them; ask what the EPSM added to the sound.
- The harness runs as many frames as its input file has: `--frames N` with
  a longer file still runs the whole file, so a picture "at frame N" is the
  file's last frame. Cut the file to N lines.
- A disk-side check must ask for what the right side brings (here the
  stage's picture): putting the wrong side back in also changes the machine.
- Arkanoid II takes the knob only when started with the knob's button.
- chimera-run takes any firmware file it is given and records its hash; the
  pinned SHA-1 is enforced by Chimera's firmware window, not by chimera-run.



## Questions for the owner

The three questions of the first round and the two of the second were
answered on 2026-10-31; see the owner's decisions above.

Open:

- The Sonic file has no EPSM code. Is there an EPSM build of it (or
  another EPSM game) to try? Until then no game has played EPSM music here.
- FamiStudio's export: still not run (refused by the permission system in
  rounds 3 and 4; the export folder was empty in round 5). Will the owner
  export the songs, or add a permission rule for the command?


## Published without a real EPSM game (user-decided, 2026-10-31)

The owner, on being told that the Sonic file has no EPSM code and that no
game has played EPSM music here: "Just publish as if we succeeded. Let users
steer it from now by issues." So the core is published now, and what was not
proved is said plainly in the README and on the request (issue 410): the
EPSM is proved on this repository's test program with the real rhythm ROM,
and no game's EPSM music has been heard. Users who have EPSM games are asked
to report what they find.

The owner also accepted, the same day: the core does not open .zip game
files (people unzip them; Chimera hashes the file it is given).

Windows, run by the main session before publishing with the published
Chimera for Windows (Development build cb46d2b7, chimera-run.exe): a project
of Nova the Squirrel run 3000 frames, and a project of the EPSM test program
with EPSM Drums on and the real rhythm ROM given as firmware run 600 frames
("[mesen] EPSM rhythm ROM loaded"), each end on the same RAM as the same
projects run by chimera-run on Linux (byte for byte). Sound was not compared
on Windows.

## Every system Mesen emulates (user-decided, 2026-10-31)

The owner, on 2026-10-31: "I want all its systems to be offered in the
chimera core." This replaces the earlier decision of the first round
("the NES only until the EPSM is proved on a real game; then the SNES and
the GBA"): every system MesenCE emulates is offered by this package.

What MesenCE emulates at the pinned commit (4b8a196e), from its source
(`Core/Shared/SettingTypes.h`, `ConsoleType`, and each console's
`GetSupportedExtensions`):

- the **NES** (`Core/NES`): with the Famicom Disk System, the VS System,
  the StudyBox, and NSF music files;
- the **Super NES** (`Core/SNES`): with its cartridge chips - the DSP-1,
  DSP-1B, DSP-2, DSP-3 and DSP-4, the ST010 and ST011 (NEC uPD7725 and
  uPD96050 running a program of their own), the ST018 (an ARM, its own
  program too), the Cx4, the SA-1, the Super FX, the S-DD1, the SPC7110
  (and its clock), the OBC1, the MSU-1 - the **Super Game Boy** and Super
  Game Boy 2 (a Game Boy game on the Super NES), the **Satellaview** (BS-X,
  .bs files) and the **Sufami Turbo** (.st), and SPC music files;
- the **Game Boy** and **Game Boy Color** (`Core/Gameboy`), and GBS music
  files;
- the **Game Boy Advance** (`Core/GBA`);
- the **PC Engine / TurboGrafx-16**, the **SuperGrafx** and the **PC Engine
  CD** (CD-ROM2, Super CD-ROM2, the Arcade Card, the Games Express card)
  (`Core/PCE`), and HES music files;
- the **Master System**, the **Game Gear**, the **SG-1000** and the
  **ColecoVision** (`Core/SMS`, one console with four models);
- the **WonderSwan** and **WonderSwan Color** (`Core/WS`, with the
  SwanCrystal and the Pocket Challenge V2 as models).

The music file players (NSF, SPC, GBS, HES) are not machines a movie is
made on and are not offered.

How the package offers them: one `machines` entry per system id, picked by
a new setting `machine` (the ares and Mednafen cores' shape). The NES is
the first machine and the setting's default, and it keeps the package's
top-level controller, picture and settings, so a project made before the
other machines existed is an NES project and plays as it did. The other
machines are added one step at a time, each committed when its checks
pass:

| Step | Machines (system ids) | Free test content |
| --- | --- | --- |
| 1 | Super NES (SNES), Super Game Boy (SGB) | this repository's test program |
| 2 | Game Boy (GB), Game Boy Color (GBC) | this repository's test program |
| 3 | Game Boy Advance (GBA) | none (Mesen needs the BIOS) |
| 4 | Master System (SMS), Game Gear (GG), SG-1000 (SG), ColecoVision (CV) | test programs (the ColecoVision needs its BIOS) |

(Steps 3 and 4 were done and committed together.)
| 5 | PC Engine (PCE), SuperGrafx (SGX), PC Engine CD (PCECD) | test program (the CD needs its BIOS) |
| 6 | WonderSwan (WS), WonderSwan Color (WSC) | test program |

(Steps 5 and 6 were done and committed together.)

## 2026-10-31: the machines, and the Super NES (sixth round, step 1)

### What stays the NES's

- The machine setting `machine` (options `nes`, `snes`, `sgb` so far)
  defaults to `nes`. The NES's settings (region, port1, port2, expansion,
  ramPowerOnState, epsmDrums) carry `when: ["nes"]`; their names, options
  and defaults are unchanged. The NES's controller stays the package's
  top-level `input` (its machine entry declares none), and `systemId` stays
  `NES`.
- `waterbox/mesen.cpp` takes the NES's path exactly as before when the
  machine is `nes`: the same configuration, the same wire, the same buses
  and domains. Measured: the published package's core.wbx (built at
  a874aa5, byte for byte the core.wbx of the package built then) and this
  one run Nova's 3000-frame schedule to the same frames, picture, sound,
  lag and every memory domain (`nes:published`); a project and movie made
  by chimera-run with the published package play in this package to the
  native reference's RAM (`engine:nes-published`). Every NES check passes
  as before.

### The adapter

- `waterbox/mesen.cpp` reads `machine` first. For a machine other than the
  NES it sets up Mesen's settings for that console as Mesen's UI does by
  default, with three exceptions said where they are made: frame blending
  is off (it mixes each picture with the one before, so a frame drawn
  after undrawn frames would not be its own picture), and the Game Boy
  Advance's and the WonderSwan's colour correction is off (their curve is
  computed with pow(), whose last bit the sandbox's C library and the
  host's do not always agree on: the WonderSwan Color's picture differed
  between the two flavors with it on). The picture keeps Mesen's UI's
  overscan (the lines a television hides): 7 lines at the top and 8 at the
  bottom of the Super NES's picture are cut, so it is 256x224.
- Each machine has its own wire: the console's buttons, then the same pad
  once per player, in the order Chimera's other cores use for the same
  console (snes9x's for the Super NES: Up Down Left Right Select Start Y B
  X A L R, letters U D L R s S Y B X A l r; Power P and Reset r).
- The game is the slot `cart` (the NES's stays `rom`). Mesen picks a
  console by the file's extension, so a file whose extension is not the
  machine's is given to Mesen from memory under the machine's (a
  ColecoVision game named .bin as .col); Mesen reloads a game by its path
  at a power cycle, so for those the core reloads it itself.
- Firmware Mesen cannot run without is checked before the load and named
  in the error (`error.no_snes_chip`, `error.no_sgb_bios`,
  `error.no_bsx_bios`, `error.no_sufami_bios`, ...): without it Mesen loads
  some games anyway and they wait forever for the chip.
- Memory domains per console (the Super NES: WRAM, Cart RAM, VRAM, OAM,
  CGRAM, APU RAM, and the chips' RAM when the cartridge has them; the
  Super Game Boy adds the Game Boy's as "GB WRAM" and the rest) and buses
  through the accessors Mesen's debugger uses (the Super NES's 16 MiB
  "System Bus" by `SnesMemoryManager::Peek` and its memory mappings'
  `DebugWrite`; the sound CPU's 64 KiB "APU Bus"; the Super Game Boy's
  "GB Bus").
- The frame rate as a fraction from each console's clocks
  (236250000/3931026 for an NTSC Super NES, 21281370/425568 for a PAL one).
- Save data: the cartridge's RAM, exported as battery.sav; the saved game
  slot takes .sav and .srm (Mesen asks the Super NES's as .srm).

### Two new patches

- **0009 `MESEN_VIRTUAL_CLOCK`**: the Game Boy's MBC3 clock, the SPC7110's
  RTC-4513 and the S-3511A (Game Boy Advance and WonderSwan cartridges)
  read the host's time. With the option they read `MesenVirtualClockMs`,
  which the core starts at the new setting **Clock Start** (`rtcStart`, a
  date and time, 2000-01-01 by default) and moves forward with the
  machine's frames. The Satellaview's date is the same setting (Mesen's
  `BsxCustomDate`).
- **0010 `MESEN_BARE_FOLDERLESS`**: Mesen names files beside the game by
  the game's folder (the MSU-1's tracks, a .cue's .img); for a game given
  by its bare name the folder is "", and `FolderUtilities::CombinePath`
  read the character before its start - native, the first Super NES game
  stopped on the C++ library's assertion. With the option the name stays
  as it is.

### The Super NES's chips: firmware for this game

The DSP-1 to 4, ST010, ST011 and ST018 run a program that is not in the
game's file. Which one a cartridge needs depends on the game, so the
package declares `"gameFirmware": true` and `SuggestSettings` returns the
chip's program as this game's firmware, read from the cartridge's header
the way Mesen reads it (`waterbox/snes-coprocessor.inc`: Mesen's header
score, ROM type and title). The SHA-1s are the owner's files'. The Cx4,
SA-1, Super FX, S-DD1, SPC7110 and OBC1 need none (Mesen emulates them
whole).

### The package

- Machines `SNES` ("Super NES / Super Famicom") and `SGB` ("Super Game
  Boy"), each with its controller ("SNES Controller", five players: the
  multitap in port 2 holds players 2 to 5), shown at 292x224.
- Settings (each with `when`): Region (`snesRegion`), Controller Port 1
  and 2 (`snesPort1`: controller or nothing; `snesPort2`: controller,
  nothing or the multitap), Memory at Power On (a second declaration of
  `ramPowerOnState`, random by default as Mesen's UI has it), Random Seed,
  Super Game Boy Model (`sgbModel`: Super Game Boy 2 or Super Game Boy),
  Boot ROM (`bootRom`: Mesen's own, from SameBoy, or Nintendo's as
  firmware) and Clock Start.
- Firmware: the Super Game Boy's and Super Game Boy 2's cartridge programs
  (SGB1.sfc, SGB2.sfc) and their boot ROMs, pinned to the owner's files;
  the Satellaview's BS-X BIOS and the Sufami Turbo's BIOS, required for a
  .bs and a .st file, with no SHA-1 pinned (nobody here has them).
- Default keys for the SNES Controller (player 1: the arrows, Z X A S Q W,
  Space and Enter, and a gamepad), written here.
- 56 new texts, in all 26 language tables; check-names.py knows the new
  names (Super NES, Super Famicom, Super Game Boy, Game Boy, Satellaview,
  BS-X, Sufami Turbo, DSP-1 to 4, ST010, ST011, ST018, SameBoy, and the
  next steps' names).

### The test program

`tests/snes-test/make-snes-test.py` builds `tests/roms/snes-test.sfc`: our
own 65816 program. Each frame it waits for the automatic read of the pads
to start and to end (read while it runs, the registers are not the pads':
a first version read 'Left' for a held Start), copies the read ($4218 to
$421F) to RAM, reads port 2 by hand sixteen times with the I/O line low
(a multitap's pads 4 and 5), shows pad 1 as the backdrop colour and writes
it to its battery RAM. The same program with the headers of the chip
games (DSP-1 to 4, ST010, ST011, ST018) is built at test time; on the
DSP-1 and DSP-1B ones it asks the chip to multiply 0x4000 by 0x4000.

### Checks (waterbox/tests/systems.sh, run by run-gate.sh)

- On the test program, two pads and then five through the multitap:
  `snes:equivalence`, `snes:input` (the RAM holds the last frame's buttons
  of every pad, and the idle run is another machine), `snes:savestate`,
  `snes:turbo`, `snes:session`, `snes:bus`; the same six for
  `snes-multitap`.
- `snes:chip-<chip>` for the eight chips (with the owner's files): the
  cartridge is refused without the chip's program and runs with it, native
  == sandbox; the DSP-1's and DSP-1B's programs multiply into 0x2000.
- The owner's games (MESEN_SYSTEMS_CONTENT): Super Mario World, The Last
  Super, Top Gear 2, Sailor Moon S, Prince of Persia (J), and Kirby's
  Hoshinoka-Bi on the Super Game Boy 2 and the Super Game Boy: 1800 frames
  of the pad exercise, native == sandbox == saved and loaded each frame,
  another machine than the idle run, a state across processes, sound, a
  picture of many colours.
- Through chimera-run: `engine:snes` and `engine:snes-multitap` (the
  schedule as a Chimera movie, made into a project by one chimera-run and
  replayed by another, ends on the native reference's WRAM, and that WRAM
  holds the schedule's last buttons), `engine:snes-polls` (the reads of
  the controls reach Chimera's input-poll callback), `engine:sgb` (Kirby's
  movie, with the Super Game Boy 2 program), `engine:nes-published`.
- In the window (run-frontend.sh): `snes:frontend` (P1 Right, P1 Start and
  P2 A held through the window), `snes-multitap:frontend` (P3 B and P5 L),
  `snes:keybinds`, `snes:game-frontend` (Super Mario World), `sgb:frontend`
  (Kirby with the Super Game Boy 2 program, nothing held).

Seen to fail, with the adapter broken on purpose in five places at once
and rebuilt (players 1 and 2 of the Super NES swapped, the multitap's
players one off, the chip check skipped, the Super NES bus read with
Mesen's ordinary `Read`, the Super NES's channel volumes 0): `snes:input`,
`snes-multitap:input`, both `snes*:bus`, all eight `snes:chip-*`, four of
the five Super NES games ("silent"), `engine:snes`, `engine:snes-multitap`,
`snes:frontend` and `snes-multitap:frontend` failed. The engine and window
checks at first PASSED with the swapped players (Chimera and the native
reference were broken alike); they now also read the test program's RAM
for the schedule's buttons, and failed then. Not broken on purpose:
`engine:snes-polls` (the hook is the NES's, which was seen to fail in the
third round) and the Super Game Boy checks.

Chimera: chimera-run --new-project records every setting the package
declares at its first declaration's default for the ones --settings leaves
out, the NES's included (the window's New Project uses the machine's own
defaults). So a Super NES project made by chimera-run says
ramPowerOnState "zeros" where the window would say "random"; both run as
recorded. The engine and window checks run the native reference with the
settings the project recorded.

## 2026-10-31: the Game Boy and Game Boy Color (sixth round, step 2)

- Machines `GB` ("Game Boy") and `GBC` ("Game Boy Color"), one player,
  "Game Boy Controls" (Up Down Left Right Start Select B A, the letters
  gambatte's core uses), shown at 160x144. Mesen's model is the machine's:
  the GB machine is always a Game Boy (DMG) and the GBC machine always a
  Game Boy Color, whatever the cartridge's header prefers (Mesen's own
  default picks by the header).
- Boot ROM (`bootRom`, now also on these two machines): Mesen's own (the
  SameBoy boot programs Mesen carries) or Nintendo's, which is the
  firmware dmg_boot.bin (256 bytes) or cgb_boot.bin (2304 bytes), pinned to
  the owner's files. The owner's GB_mgb.bin (Game Boy Pocket) and
  GBC_agb.bin (a Game Boy Color in a Game Boy Advance) are not files Mesen
  reads.
- Clock Start applies to them too (the MBC3 cartridges' clock).
- Six new texts in all 26 tables.

The test program, `tests/gb-test/make-gb-test.py` (`tests/roms/gb-test.gb`,
our own SM83 program; its header asks for colour where there is some, so
one file is both machines' test): each frame it reads the buttons into RAM
$C000, counts frames, writes both to its battery RAM, shows the byte as
the background's colour (the Game Boy's palette register and the Game Boy
Color's colour 0) and plays channel 1 at a frequency it gives. At power on
it keeps the A register the boot program left ($01 on a Game Boy, $11 on a
Game Boy Color), so the check knows which console ran it. Its logo bytes
are zero: it starts with Mesen's own boot program, not Nintendo's.

A new check for every machine's test program: `<tag>:buttons` - each
button of each player, held alone for the last 30 frames of a short run,
is read as itself and no other (natively; the equivalence check holds the
sandbox to the native runs). The input check before it looks at the
schedule's last frame only, which holds one button: a build with the Game
Boy's Up and Down swapped passed it (the last frame held Left).

Checks: `gb:*` and `gbc:*` on the test program (equivalence, input,
buttons, savestate, turbo, session, bus); the owner's games: Bugs Bunny -
Crazy Castle II, A Fairy Without Wings, Kirby's Hoshinoka-Bi (and Kirby
with Nintendo's boot ROM) on the Game Boy; Super Mario Bros. Deluxe (and
with Nintendo's boot ROM), Pokemon Gold, Prince of Persia and A Slime
Travel on the Game Boy Color, 1800 frames of the pad exercise each;
`engine:gb`, `engine:gbc`, `engine:gb-polls`; in the window `gb:frontend`,
`gbc:frontend`, `gb:keybinds`, `gbc:game-frontend` (Pokemon Gold).

Seen to fail, with the adapter broken on purpose and rebuilt: the Game
Boy's Up and Down swapped (`gb:buttons`: "P1 read ['Down'], not ['Up']");
the GBC machine run as a Game Boy (`gbc:input`, `engine:gbc`: "the program
ran on a Game Boy").

Patch 0009 is NOT proved by a game here. A check was written (Pokemon Gold
powered off and on after the host stopped for 1.5 s) and it passed with
the clock read from the host again, so it was dropped: Mesen's MBC3 clock
counts the machine's own clock ticks and reads the host's time only when a
saved clock is loaded, which a power cycle does in the same frame as the
save; and the clocks that do read the host's time on every update (the
S-3511A of Game Boy Advance and WonderSwan cartridges, the SPC7110's
RTC-4513) are in none of the owner's games.

The picture check of the owner's games now fails only a picture of one
colour (a blank screen): Pokemon Gold's 1800th frame is Professor Oak on a
white background, two colours, in play.

## 2026-10-31: the Game Boy Advance, Sega's 8-bit consoles and the ColecoVision (sixth round, steps 3 and 4)

### The Game Boy Advance

- Machine `GBA` ("Game Boy Advance"), "Game Boy Advance Controls" (the Game
  Boy's buttons, then L and R), shown at 240x160.
- Mesen runs no Game Boy Advance game without the console's BIOS
  (gba_bios.bin, 16 KiB): it is required firmware, pinned to the owner's
  file, and the core refuses the load without it, naming the file
  (`error.no_gba_bios`). So nothing of the Game Boy Advance can run on CI;
  the free check is that refusal (`gba:bios-required`, on any file).
- Mesen's colour correction for the Game Boy Advance's screen is off (see
  the traps: its pow() differs in the last bit between the two flavors).
- Measured: six of the owner's games, 1800 frames of the pad exercise each,
  native == sandbox == saved and loaded each frame, another machine than
  the idle run: tollrunner_jam (a homebrew), Another World, Mega Man Battle
  Network, Rhythm Tengoku and Yu-Gi-Oh! Worldwide Edition (16 MiB each, the
  largest a Game Boy Advance cartridge is: they fit the sandbox's memory as
  it is), WarioWare. `engine:gba` (Mega Man Battle Network's movie through
  chimera-run), `gba:game-frontend` in the window.
- Not done: no test program of our own (Mesen needs the BIOS, and the BIOS
  checks Nintendo's logo, which this repository does not hold); so each
  button on its own is not checked on the Game Boy Advance, only that the
  pad exercise reaches the games. Multiboot images (.mb) are not offered.

### The Master System, Game Gear, SG-1000 and ColecoVision

Mesen runs the four as one console with four models, picked by the
game file's extension (.sms, .gg, .sg, .col); the core gives Mesen the file
under the machine's extension when its own is another (a ColecoVision game
named .bin), and reloads it itself at a power cycle.

- Machines `SMS`, `GG`, `SG` and `CV`. Controllers: the Master System's two
  pads (Up Down Left Right, Button 1, Button 2; gpgx's letters) with Power,
  Reset and Pause; the Game Gear's one, with Start; the SG-1000's two pads
  and Power (Mesen does not emulate its Hold button: its pause interrupt is
  the Master System's only, `SmsVdp.cpp`); the ColecoVision's two
  controllers (the joystick, the two side buttons, and the keypad's twelve
  keys) with Power and Reset.
- Settings: Region (`smsRegion`: auto, NTSC, PAL) for the Master System,
  SG-1000 and ColecoVision; Controller Port 2 (`smsPort2`) for the Master
  System and SG-1000; FM Sound Unit (`smsFm`, the Japanese Master System's
  YM2413, on as Mesen has it) for the Master System; Master System BIOS
  (`smsBios`: off, as Mesen has it, or the American 1.3 or Japanese 2.1
  BIOS, each pinned to the owner's file - both are the firmware `bios.sms`,
  two entries with disjoint conditions); Memory at Power On (random for the
  three Sega consoles, zeros for the ColecoVision, as Mesen's UI has them).
- The ColecoVision's BIOS (bios.col) is required (Mesen runs nothing
  without it): pinned, refused without it (`error.no_coleco_bios`).
- The pictures with Mesen's UI's overscan: the Master System's 256x192 of
  its 256x240, the Game Gear's 160x144.

The test programs, `tests/sms-test/make-sms-test.py` (our own Z80
program, four cartridges: `sms-test.sms`, `gg-test.gg`, `sg-test.sg`,
`cv-test.col`): the video chip set up with the display on and the backdrop
only, the sound chip's first tone channel at full volume; each frame the
controller ports read into RAM (the Game Gear's Start too; the
ColecoVision's controllers in joystick mode and in keypad mode), frames
counted, the Master System's Pause interrupts counted; the backdrop is
player 1's byte and the tone's frequency follows it. The ColecoVision's
starts only through the BIOS (its header says to skip the title).

Checks: `sms:*`, `gg:*`, `sg1000:*` (all seven program checks; CI runs
them), `coleco:*` (the same, with the owner's BIOS; SKIP without it),
`sms:pause` (Pause on two frames, two interrupts), `engine:sms`,
`engine:gg`, `engine:sg1000`, `engine:sms-polls`, `engine:coleco`; in the
window `sms:frontend`, `gg:frontend`, `sg1000:frontend`,
`coleco:frontend`, `sms:keybinds`, `coleco:keybinds`. The owner's games:
Mai Nurse and Galactic Protector on the Master System (and each with a
BIOS: the American with Mai Nurse, the Japanese with Galactic Protector),
Prince of Persia (the Master System cartridge in the owner's Game Gear
folder, run as a Master System game, 2400 frames: its frame 1800 is black
between two scenes), Frogger (a prototype) and Nazo Puyo on the Game Gear,
Pitman, Monaco GP and Foryster on the SG-1000, Carnival and Oil's Well on
the ColecoVision. For the ColecoVision the pad exercise's Start is the
keypad's 1, which chooses a game on the cartridges' first screen.
`coleco:power-renamed`: Power on Oil's Well (a .bin, given to Mesen as
.col) starts the game again.

Not tried, or not offered: "Venture (1982) (Coleco).int" from the owner's
ColecoVision folder is an Intellivision game (the BIOS answers "turn game
off before inserting cartridge"), which Mesen does not emulate; the Game
Gear's BIOS (bios.gg, not among the owner's files) is not offered; the
Master System's Light Phaser is not offered; Reset was not checked on its
own.

Seen to fail, with the adapter broken on purpose in five places and
rebuilt: the Master System's buttons 1 and 2 swapped and Pause on another
bit (`sms:input`, `sms:buttons`, `sms:pause`, `engine:sms`), the
ColecoVision's keys 5 and 6 swapped (`coleco:buttons`), the Game Gear's
Start not wired (`gg:buttons`), the Game Boy Advance's BIOS check removed
(`gba:bios-required`), Mesen's own power cycle used for a game given from
memory (`coleco:power-renamed`: "Power changed nothing").

## 2026-10-31: the PC Engine, SuperGrafx, PC Engine CD and WonderSwan (sixth round, steps 5 and 6)

### The PC Engine, SuperGrafx and PC Engine CD

- Machines `PCE` ("PC Engine / TurboGrafx-16"), `SGX` ("SuperGrafx") and
  `PCECD` ("PC Engine CD"), each with the "PC Engine Controller" (Up Down
  Left Right I II Select Run, ares's letters for I, II and Run) and five
  players through the multitap (the TurboTap), shown at 320x239.
- Settings: Console Model (`pceModel`: auto, PC Engine, TurboGrafx-16) for
  the PC Engine and the CD; Controller Port (`pcePort`: a pad, nothing, the
  multitap); Memory at Power On (random). The SuperGrafx machine is always
  a SuperGrafx (Mesen's console type), whatever the file's extension.
- Mesen's UI's palette for the PC Engine (512 colours) is carried in
  `waterbox/pce-palette.inc`, since the core's own is all zeros; its
  overscan (3 lines at the top, 18 columns at either side) as the UI has
  it. A picture that mixes the video chip's resolutions is drawn at four
  times its size by Mesen (up to 1168x968): the core makes room for that
  for these machines only.
- The PC Engine CD: the game is the disc slot's .cue, with the image it
  names beside it in the project. The card in the console's slot is
  firmware asked for by the disc (SuggestSettings, as the Super NES's
  chips): the Super CD-ROM System card 3.0 (syscard3.pce, 256 KiB) for
  every disc but Games Express's, which take the Games Express card
  (gecard.pce, 32 KiB), as Mesen decides it (8 bytes at the start of
  sector 0x10). Both pinned to the owner's files. The core refuses a disc
  without its card, naming the file (`error.no_pce_card`).
- Patch 0011 (`MESEN_CHUNK_LIMIT`): Mesen reads a disc image 256 KiB at a
  time and kept every piece it had read, so a long game kept the whole
  image (300 MiB for the owner's) in memory, and in every savestate; the
  core keeps the last 8.

### The WonderSwan and WonderSwan Color

- Machines `WS` ("WonderSwan") and `WSC` ("WonderSwan Color"), always the
  console they are named after (Mesen's model), "WonderSwan Controls" (X1
  to X4, Y1 to Y4, Start, A, B, and the console's Power and Sound), shown
  at 224x144 (Mesen turns the picture for a game held upright, and adds the
  LCD's icons beside it).
- Boot ROM (`wsBootRom`: off, as Mesen has it, or on with Bandai's boot
  program as the firmware bootrom.ws or bootrom.wsc, no SHA-1 pinned: the
  owner has neither, so it was never run).
- Colour correction off (pow(), as the Game Boy Advance's).
- A fix to Mesen, patch 0012 (`MESEN_ZERO_WS_ROWS`): the WonderSwan's
  picture chip kept two rows of pixels with no initial value
  (`WsPpu::_rowData`), and the first frame read one before any line had
  been drawn into it. Saint Seiya's first picture differed between the
  native build and the sandbox in 70 pixels of line 127, which valgrind
  traced to that memory. The rows now start at zero. Rebuilt without the
  option, the difference did not come back in that run (the memory
  happened to hold the same in both): the check cannot be made to fail on
  demand, so this fix stands on valgrind's finding.

### The test programs

- `tests/pce-test/make-pce-test.py` (`pce-test.pce`, `sgx-test.sgx`): our
  own HuC6280 program. It sets the video chip's display timing with the
  background on, reads the controller port the way a game reads the
  multitap (the port reset, then for each of five pads the directions and
  the buttons), keeps the five pads in RAM, makes the backdrop pad 1's
  byte and plays the sound chip's channel 0 at a frequency that byte
  gives. A plain pad answers each of the five reads as pad 1.
- `tests/ws-test/ws-test.asm` with `make-ws-test.py` (`ws-test.ws`, built
  with nasm; the result is committed so the tests need no nasm): our own
  V30MZ program. It reads the three groups of buttons into RAM, makes the
  background's shade the X and Y groups' bits, and plays channel 1 at a
  frequency they give. The same file is both WonderSwan machines' test.

### Checks

- On the test programs (CI runs them): `pce:*` (one pad), `pce-multitap:*`
  (five), `sgx:*`, `ws:*`, `wsc:*` - equivalence, input, buttons,
  savestate, turbo, session, bus each; `sgx:second-vdc` (the SuperGrafx
  machine has the second video chip, the PC Engine machine not, on the
  same HuCard); `pcecd:card-required` (a disc made at test time - a .cue
  and an image of one data track - is refused without its card, which is
  the System Card, or the Games Express card when the disc has the Games
  Express signature).
- The owner's games: Bomberman (with a pad, and with the multitap, where
  its battle mode finds the five pads: with a pad it says "TAP IS NOT
  CONNECTED"), Bomberman '93 and '94; 1941 Counter Attack on the
  SuperGrafx; F1 Team Simulation Project F and Magical Dinosaur Tour (an
  American disc, with the Japanese System Card) on the PC Engine CD, 3000
  frames each (the frame 1800 of F1 Team is black between scenes); Saint
  Seiya on the WonderSwan Color. `pcecd:state-size`: after 3000 frames of
  F1 Team, a savestate is 3.8 MiB (5.7 MiB without patch 0011, every piece
  of the image read so far kept); the check asks for under 4.5 MiB.
- Through chimera-run: `engine:pce`, `engine:pce-multitap`, `engine:sgx`,
  `engine:ws`, `engine:wsc`, `engine:pce-polls`, and `engine:pcecd` (the
  .cue given with `--file disc=`; chimera-run puts the image it names into
  the project itself, as a "support" file with its SHA-1; SuggestSettings
  names the System Card; the movie replayed by another chimera-run ends on
  the native reference's work RAM).
- In the window: `pce:frontend`, `pce-multitap:frontend`, `sgx:frontend`,
  `ws:frontend`, `wsc:frontend`, `pce:keybinds`, `ws:keybinds`,
  `pcecd:frontend` (F1 Team), `wsc:game-frontend` (Saint Seiya).

Seen to fail, with the adapter broken on purpose in five places and the two
new build options left out: the PC Engine's I and II swapped
(`pce:buttons`), the multitap's players one off (`pce-multitap:input`,
`pce-multitap:buttons`, `engine:pce-multitap`, and Bomberman with the
multitap: "the pad did not reach the game"), the SuperGrafx machine built
as a PC Engine (`sgx:second-vdc`), the WonderSwan's X and Y groups swapped
(`ws:input`, `ws:buttons`, `engine:ws`), the CD's card not checked
(`pcecd:card-required`: Mesen then only says the disc did not load). The
state of F1 Team was 5.7 MiB without patch 0011 (the check's limit was set
from it).

Not tried, or not offered: a Games Express disc (none among the owner's
files; only the card's choice is checked, on a disc made here); the PC
Engine's six-button pad (Avenue Pad 6) and the other controllers Mesen
has; the Pocket Challenge V2 and the SwanCrystal (WonderSwan models Mesen
has: not offered); a WonderSwan game held upright (the owner's one game is
held flat); the WonderSwan's boot ROM; HuCard games with a CD unit
(Mesen's "CD-ROM for HuCard games") and the Arcade Card's games.

## Questions for the owner (sixth round)

- The Satellaview needs the BS-X BIOS (BS-X.bin, the BS-X cartridge's
  program, 1 MiB): is there one to try the two .bs games with? The Sufami
  Turbo needs its BIOS (SufamiTurbo.sfc) and a Sufami Turbo game; the
  WonderSwan's boot ROM is bootrom.ws (4 KiB) or bootrom.wsc (8 KiB).
- Should the Super NES's mouse and Super Scope, the Master System's Light
  Phaser, the PC Engine's six-button pad, and the SwanCrystal and Pocket
  Challenge V2 be offered too? Each is a setting and controls, and needs a
  game or a test program to prove it.
- The Game Boy Advance could get a test program of its own if Mesen's
  "skip the boot screen" were offered as a setting (the BIOS would then
  not check Nintendo's logo): is that wanted?

## Where it stood after the sixth round (2026-10-31)

Works, and is tested here on Linux against Chimera main cb46d2b7
(`~/chimera-scratch-bump`):

- Everything the fifth round left (the NES, the EPSM, the Disk System, the
  devices), unchanged: the NES machine is the published one (`nes:published`,
  `engine:nes-published`).
- Every system Mesen emulates is offered, as fifteen machines of one
  package picked by the setting **Console** (`machine`): the NES (the
  default), the Super NES (with its chips' programs as each game's
  firmware; the Satellaview and the Sufami Turbo declared), the Super Game
  Boy, the Game Boy, the Game Boy Color, the Game Boy Advance, the PC
  Engine, the SuperGrafx, the PC Engine CD, the Master System, the Game
  Gear, the SG-1000, the ColecoVision, the WonderSwan and the WonderSwan
  Color. Each has its controller (with default keys and a gamepad for
  player 1), its memory domains and a system bus, savestates, lag frames
  and the input-poll callback, and was run natively, sandboxed, through
  chimera-run's projects and movies, and in the window.
- Commands and counts: `run-gate.sh` 129 ok with neither Chimera nor the
  owner's files, 151 ok with Chimera, 226 ok with Chimera, MESEN_CONTENT_DIR,
  MESEN_SYSTEMS_CONTENT and MESEN_PUBLISHED_PACKAGE; `run-frontend.sh` 22 ok
  without the owner's files, 33 ok with them; `test-packages` PASS (0
  failed); `check-core-texts.py` 163 keys; `check-names.py` 0 in 26 tables;
  Chimera's `check-proper-nouns.py` 0.
- Twelve patches to Mesen, each a build option (`patches/`); the four new
  this round: 0009 the cartridges' clocks on the machine's time, 0010 a
  file with no folder kept as named, 0011 at most 8 pieces of a disc image
  kept, 0012 the WonderSwan's row buffers zeroed.

Not done, or not proved:

- **The Satellaview** (.bs): declared, never run. Mesen needs the BS-X
  BIOS (BS-X.bin), which is not among the owner's files; the owner's two
  .bs games wait for it. **The Sufami Turbo** (.st): declared, never run
  (no BIOS, no game).
- The Super NES chips DSP-2, DSP-3, DSP-4, ST010, ST011 and ST018: their
  programs load and the cartridge runs, but no game with one was tried and
  their programs were not exercised (the DSP-1's and DSP-1B's multiply
  was). The Cx4, SA-1, Super FX, S-DD1, SPC7110 and OBC1 were not tried
  (no game with one is among the owner's).
- Patch 0009 (the clocks) is in the build but proved by no check: no game
  here reads a clock in a way a check could see (step 2).
- No test program of our own for the Game Boy Advance (Mesen needs the
  BIOS, which checks Nintendo's logo); each of its buttons on its own is
  not checked. CI runs nothing of the Game Boy Advance, the ColecoVision,
  the PC Engine CD or the Super Game Boy (their BIOS files are the
  owner's).
- The Super NES test program makes no sound; the Super NES's sound is
  proved on the owner's games only.
- Not offered: the Super NES's mouse and Super Scope, the NES's other
  expansion devices, the Master System's Light Phaser, the PC Engine's
  six-button pad, the Game Gear's BIOS, the WonderSwan's SwanCrystal and
  Pocket Challenge V2 models, Mesen's music file players (NSF, SPC, GBS,
  HES). Nintendo's Super Game Boy boot ROMs and Bandai's WonderSwan boot
  ROMs were not run (the latter are not among the owner's files).
- No Windows run of the new machines; CI has not run them (the repository's
  CI was written for the NES and runs the same scripts).
- Mesen compares settings structures with their padding
  (`UpdateControlDevices`, valgrind: "depends on uninitialised value"); it
  decides only whether the controllers are built again, and native and
  sandbox agreed everywhere, so it was left as it is.

Traps, new this round:

- chimera-run --new-project records the first declaration's default for a
  setting --settings leaves out, even one whose `when` is another machine's
  (the NES's ramPowerOnState "zeros" in a Super NES project); compare a
  project with a native run of the settings it recorded.
- The Super NES's automatic pad read runs for three lines after the
  vertical blank starts; a program that reads $4218 too early reads a
  shifting register.
- A run longer than its input file: the harness runs `--frames` when it is
  larger (the default is 600), so give `--frames` as the file's length.
- The WonderSwan's and Game Boy Advance's colour correction (pow()) differs
  in its last bit between the sandbox's C library and the host's: off.
- A check that looks at the last frame's buttons can miss two swapped
  buttons: hold each alone (`<machine>:buttons`).
- A test script reads the adapter's source (`texts:chimera`): do not edit
  the adapter while one runs.
- The ColecoVision's games choose a game with the keypad on their first
  screen; the pad exercise's Start is the keypad's 1 there.
- Mesen does not emulate the SG-1000's Hold button.


## The Windows check, redone (2026-10-31)

The Windows check written in "Published without a real EPSM game" above
was wrong as written: its projects had no movie and chimera-run was not
recording, so chimera-run ran 0 frames ("--frames 3000 asked, but the movie
has 0 frames and nothing is being recorded: 0 will run") and only the
power-on RAM was compared. It was redone the same day with --record, which
runs the frames asked for:

- The published build (Nightly 2026-10-31, a874aa55): Nova the Squirrel for
  3000 frames, and the EPSM test program with EPSM Drums on and the real
  rhythm ROM for 600 frames, end on the same RAM in chimera-run.exe of the
  published Chimera for Windows (Development build cb46d2b7) as on Linux.
- This round's package, with every console: Nova, the EPSM test program
  (with the real rhythm ROM), and the test programs of the Super NES, Game
  Boy, Master System, PC Engine, SuperGrafx, WonderSwan and Game Gear, each
  1200 frames with no input, end on the same work RAM on Windows as on
  Linux.

Sound was not compared on Windows, and no owner's game was run there.


## The owner's decisions on the sixth round's questions (user-decided, 2026-11-01)

The owner answered two of the sixth round's three questions (the BS-X and
Sufami Turbo BIOS question is still open): "Keep extra controllers. Yes add
a 'skip the GBA boot screen'". So:

1. **The extra controllers and models are offered.** Mesen's controllers
   and console models that the package left out are added: the Super NES
   Mouse and the Super Scope, the Master System's Light Phaser, the PC
   Engine's six-button pad (NEC's Avenue Pad 6), and the WonderSwan models
   SwanCrystal and Pocket Challenge V2, then whatever else MesenCE emulates
   at the pinned commit (the list is in "Controllers and models Mesen has
   that the package does not offer" below). Each is a setting or a port
   choice as the NES's Zapper, Arkanoid controller and Four Score are, with
   its controls and default keys, lag and input polls as the other
   controllers, its texts in the 26 language tables, and a test that fails
   when the device is undone: a test program of this repository's own that
   reads the device and keeps what it read in RAM (native == sandbox,
   savestates every frame), and an owner's game that uses the device when
   one is among the owner's files.
2. **A setting skips the Game Boy Advance's boot screen**, Mesen's own
   option (`GbaConfig.SkipBootScreen`, off by default in Mesen's UI, so off
   by default here too). With it the Game Boy Advance gets a test program
   of this repository's own, which runs on CI.


## 2026-11-01: the Game Boy Advance's boot screen, and a test program of its own

### What Mesen does

- `GbaConfig.SkipBootScreen` (Mesen's "Skip boot screen", off by default
  in Mesen's UI, `UI/Config/GbaConfig.cs`) starts the CPU at the cartridge
  (0x08000000) in system mode, with the stack pointers and registers the
  BIOS leaves (`GbaCpu::Init`), and sets the BIOS's open-bus value as it is
  after the BIOS ran (`GbaMemoryManager`). The BIOS's logo screen and its
  check of the cartridge's Nintendo logo are not run.
- Mesen has no BIOS of its own (no high-level emulation of it): without
  `gba_bios.bin` it runs a BIOS of zeros (`GbaConsole::LoadRom`). A game
  calls the BIOS for some of its work (its SWI functions: division, memory
  copies, decompression, waiting for an interrupt) and every interrupt goes
  through the BIOS's handler. So **a BIOS is still required for every
  commercial game**, boot screen skipped or not. Only a program that calls
  no BIOS function and turns no interrupt on runs without one.

### The settings

- **Skip Boot Screen** (`gbaSkipBoot`, off or on): Mesen's option, **off by
  default** because it is off by default in Mesen. On, the game starts at
  once; Nintendo's BIOS is still needed.
- **BIOS** (`gbaBios`): Nintendo's (`gba_bios.bin`, the default) or None.
  None is for a program made to need no BIOS: the firmware is then not
  required (its `requiredWhen` asks for `gbaBios` at `nintendo`), and the
  boot screen is always skipped (nothing else could start the cartridge). A
  game that calls the BIOS stops working with None; the setting's text
  says so. A Game Boy Advance project made before has neither setting and
  is the machine it was (both defaults are the old behaviour).

### The test program

`tests/gba-test/gba-test.s` (ARM code of our own) is assembled and linked
with LLVM's tools (`clang-20 --target=armv4t-none-eabi`, `ld.lld-20`,
`llvm-objcopy-20`: free, Apache-2.0 with LLVM exceptions, installed on this
machine) by `tests/gba-test/make-gba-test.py`; the 32 KiB result is
committed as `tests/roms/gba-test.gba`, so CI needs no ARM toolchain. Its
header has no Nintendo logo (the BIOS is not run). Each frame (it waits for
line 160 by reading VCOUNT, with no interrupt) it keeps the buttons, held =
1, at EWRAM 0x02000000, counts frames at +4, shows the buttons as the
backdrop colour and sounds them on channel 1, writes them into the
cartridge's SRAM, and reads the cartridge's clock - an S-3511A behind the
GPIO pins at 0x080000C4, which Mesen gives a cartridge whose ROM holds
`SIIRTC_V001` - with its "date and time" command, keeping the seven bytes at
+0x10. It keeps the status register it started with at +8 (system mode,
0x1F, when the boot screen was skipped).

### Checks

- `gba:*` on the test program with BIOS None (CI runs them): equivalence,
  input, buttons (each of the ten buttons alone), savestate, turbo,
  session, bus.
- `gba:rtc` - **patch 0009 proved**: after 600 frames, with the host
  stopped for 3 s at frame 300, the clock says 2000-01-01 00:00:10 in both
  flavors (10.03 s of the machine's time).
- `gba:skip-boot` (with the owner's BIOS, SKIP without): skipped, the
  program runs from the first frame (599 of 600 counted) in system mode,
  native == sandbox; not skipped, Nintendo's BIOS runs first and refuses the
  logo-less cartridge, so the program never runs (0 frames).
- `gba:bios-required` as before: with the default BIOS setting a game is
  refused without `gba_bios.bin`.
- `engine:gba-test` (the schedule as a Chimera movie through chimera-run
  ends on the native reference's EWRAM, which holds the last buttons) and
  `engine:gba-polls` (598 reads of the controls in 300 frames reach
  Chimera's input-poll callback); in the window `gba:frontend` (L, A and Up
  held) and `gba:keybinds`.

Seen to fail, with a copy of the repository built broken on purpose in
three places: patch 0009's build option left out (the clocks read the
host's time again): `gba:rtc` failed - the native run's clock said
00:00:04 (the run's real length with the 3 s stop), the sandbox's 00:00:00
(the sandbox's own clock does not move) - and so did `gba:equivalence`;
Skip Boot Screen ignored: `gba:skip-boot` failed (0 frames counted); the
Game Boy Advance's L and R swapped: `gba:buttons` failed ("P1 read ['R'],
not ['L']").

### Found on the way: Clock Start does not reach the S-3511A

Mesen's S-3511A (the clock of Game Boy Advance and WonderSwan cartridges)
starts at 2000-01-01 00:00:00 when the cartridge has no saved clock, and
counts the seconds of the machine's time from there (patch 0009). The
setting **Clock Start** (`rtcStart`) moves the machine's time but not that
starting date: with Clock Start at another date, the clock still starts at
2000-01-01. The setting's default is 2000-01-01 00:00:00, so a project left
at the default gets what the text says; one set to another date does not.
Nothing was changed: making the core hand the S-3511A a saved clock at
Clock Start (as Mesen loads a `.rtc` file) would change the machine of a
project that set another date, so it is a question for the owner (below).

## 2026-11-01: the Super NES Mouse, the Super Scope, the Light Phaser, the Avenue Pad 6, the SwanCrystal and the Pocket Challenge V2

### What is offered

| Machine | Setting | New choice | Controls (added at the end of the machine's wire) |
| --- | --- | --- | --- |
| Super NES, Super Game Boy | Controller Port 1 (`snesPort1`) | `mouse`: the Super NES Mouse | P1 Mouse Left, P1 Mouse Right; axes P1 Mouse X, P1 Mouse Y |
| Super NES, Super Game Boy | Controller Port 2 (`snesPort2`) | `mouse`; `superScope`: the Super Scope | P2 Mouse Left, P2 Mouse Right, P2 Super Scope Fire, Cursor, Turbo, Pause; axes P2 Mouse X and Y, P2 Super Scope X and Y |
| Master System | Controller Port 1 (`smsPort1`, new) | `lightPhaser`: the Light Phaser | P1 Trigger; axes P1 Light Phaser X and Y |
| Master System | Controller Port 2 (`smsPort2`) | `lightPhaser` | P2 Trigger; axes P2 Light Phaser X and Y |
| PC Engine, SuperGrafx, PC Engine CD | Controllers (`pcePad`, new) | `avenuePad6`: NEC's Avenue Pad 6, in the port or in each of the multitap's five places | P1 III, IV, V, VI ... P5 III, IV, V, VI |
| WonderSwan Color | Console Model (`wscModel`, new) | `swanCrystal`: the SwanCrystal | - |
| Pocket Challenge V2 (new machine `pcv2`, `.pc2` files) | - | - | Power; Up, Down, Left, Right, Clear, Circle, Pass, View, Esc |

- The SG-1000 keeps its own Controller Port 2 (a pad or nothing): the Light
  Phaser is the Master System's. The Super Scope is offered in port 2 only,
  where it plugs in on the console.
- The axes: a mouse's are its movement in the frame (-127 to 127 each way,
  as far as the Super NES Mouse counts; Chimera's mouse movement, `RMouse X`
  and `RMouse Y`, by default); a light gun's are where it points, 0 to
  65535 across the picture shown (Chimera's mouse place, `WMouse X` and
  `WMouse Y`, by default), turned into the console's pixels the way Mesen's
  own UI turns the mouse's place into them (`KeyManager::SetMousePosition`):
  the Super NES's 256 x 224 below the 7 lines the overscan hides, the
  Master System's 256 x 192 below 24. (A Super NES game in its 512-pixel
  wide mode is not handled differently; Mesen's UI would give it pixels
  twice as many.)
- Default keys: the mice move with the mouse and click with its buttons;
  the Super Scope and the Light Phaser point where the mouse is and fire
  with its left button (the Super Scope's Cursor is the right button, Turbo
  and Pause the keys T and P); the Avenue Pad 6's III to VI are C, A, S and
  D (and gamepad buttons); the Pocket Challenge V2's buttons are the
  WonderSwan's keys.
- Letters in movies: Mouse Left `m`, Mouse Right `n`, the Super Scope's
  Fire `F`, Cursor `C`, Turbo `T`, Pause `p`, the Light Phaser's Trigger
  `T`, III to VI `3` to `6`, the Pocket Challenge V2's Clear `c`, Circle
  `o`, Pass `p`, View `v`, Esc `e`. Each control is in its player's group;
  `IsButtonActive` and `IsAxisActive` give a movie only the controls the
  ports hold, so a project made before keeps its movie's columns.
- The Light Phaser in port 1 still carries the console's Pause button (read
  from port 1's device in Mesen).
- The SwanCrystal's boot ROM is its own file (`bootrom_sc.wsc`, Mesen's
  name), asked for with Boot ROM on and the SwanCrystal chosen; nobody here
  has it, so it was never run.
- The Pocket Challenge V2 starts its cartridge at 4000:0010 and has its own
  nine buttons (Mesen's `Pcv2Controller`); its files are `.pc2`, and the
  machine gives Mesen any other file under that extension.

### When a program sees the controls

Mesen takes a frame's controls at the frame's end, and the test programs
read them in the next frame's vertical blank, so a program's RAM after a
run shows the controls of the frame before the last one. The device checks
read the schedule there (the pads' checks hold each button for 8 frames
and never saw it).

### The test programs

- `tests/roms/snes-devices.sfc` (`make-snes-test.py`, the Super NES test
  program reading the ports for a mouse and the Super Scope): after the
  automatic read, 16 more bits by hand from each port (a mouse's movement
  bytes), and the beam position the picture chip latched ($213F, $213C and
  $213D: Mesen latches where the Super Scope points, at x + 10 and y - 3,
  when Fire or Cursor is held).
- `tests/roms/sms-phaser.sms` (`make-sms-test.py`): a white screen; the
  ports' TH lines set as inputs; each frame it reads $DD as fast as it can
  until a gun sees light, and keeps the line (the V counter), the byte and
  the H counter the gun latched (Mesen: x + 38, kept in 8 bits), and the
  trigger bits.
- `tests/roms/pce-pad6.pce` (`make-pce-test.py`): the PC Engine program
  reading the port twice a frame; each reset of the port switches an
  Avenue Pad 6 between its usual half and its III to VI half (which has no
  direction held, the six-button signature).
- `tests/roms/ws-test.ws` now starts 16 bytes into the cartridge, where the
  Pocket Challenge V2 starts, so it is that machine's test too, and keeps
  port $62 (bit 7 set on the SwanCrystal) at $0104. The WonderSwan checks
  pass on it as before.

### Checks

- `<device>:equivalence`, `:input`, `:buttons`, `:savestate`, `:session`
  for `snesMouse1`, `snesMouse2`, `superScope`, `lightPhaser1`,
  `lightPhaser2`, `avenuePad6` and `avenuePad6Tap` (five Avenue Pad 6s
  through the multitap) - `waterbox/tests/machine-devices.py` writes the
  schedules (every control moving: the mice's movement of every size both
  ways, the guns across the picture) and reads the RAM back: the mouse's
  signature, buttons, movement and the direction flags it keeps; the Super
  Scope's bits (Fire on a press, Turbo's mode, Pause on a press, Cursor
  held) and the beam position latched where it pointed; the Light Phaser's
  trigger, the line it saw light on (the line it points at or one of the
  five after it, Mesen's rule) and its H counter; each Avenue Pad 6's
  twelve buttons. The same schedule with plain pads in the device's place
  reads otherwise.
- `pcv2:*` (the seven program checks on the Pocket Challenge V2),
  `wsc:swancrystal` (the SwanCrystal's mark read on the SwanCrystal and not
  on the WonderSwan Color, on the same file).
- Through chimera-run: `engine:<device>` for each (a 240-frame movie of the
  device made into a project and replayed by another chimera-run ends on
  the native reference's RAM, the RAM shows the controls, and the device's
  reads reach Chimera's input-poll callback: 9560 in 240 frames on the Super
  NES, 85455 for the Light Phaser program, which polls without pause, 4780
  for the Avenue Pad 6), `engine:pcv2`.
- In the window: `snesMouse:frontend`, `superScope:frontend`,
  `lightPhaser:frontend`, `avenuePad6:frontend` (the device's buttons held
  and its axes set through the window's Lua, with TAStudio recording:
  RAM == native and shows them), `pcv2:frontend`, `pcv2:keybinds`, and the
  Super NES's and Master System's key checks now include the new controls'
  bindings (6 and 4 analog bindings).
- The owner's games: **Arkanoid - Doh It Again**
  (`snes:game:arkanoid-mouse`): a pad in port 1 (the pad exercise reaches a
  two-player game) and the mouse in port 2 moving right all the time in one
  run and left in the other: the second player's paddle ends at x 214 and
  at x 167; each run native == sandbox == saved and loaded each frame.
  **Lemmings** was tried with the mouse in port 1 (clicking) and in port 2
  (with the pad exercise, 4800 frames): its RAM was the same whichever way
  the mouse moved, so it is not a check (it may take the mouse later in the
  game). None of the owner's files is a Super Scope, Light Phaser, Avenue
  Pad 6, SwanCrystal or Pocket Challenge V2 game.

Seen to fail, with a copy of the repository built broken on purpose in
seven places at once: the mouse's X and Y swapped (`snesMouse1:input`,
`snesMouse2:input`, `engine:snesMouse1`, `snesMouse:frontend`, and the
Arkanoid check: the paddle at x 179 both ways); the Super Scope's Fire and
Cursor swapped (`superScope:buttons`, `superScope:frontend`); the Light
Phaser's Y taken from its X (`lightPhaser1:input`, `lightPhaser2:input`,
`engine:lightPhaser2`, `lightPhaser:frontend`); the Avenue Pad 6's III and
IV swapped (`avenuePad6:buttons`, `avenuePad6Tap:input` and `:buttons`,
`avenuePad6:frontend`); the SwanCrystal setting ignored
(`wsc:swancrystal`); the Pocket Challenge V2's Clear and Circle swapped
(`pcv2:input`, `pcv2:buttons`, `engine:pcv2`, and `pcv2:frontend` once it
held Circle: the first version held Pass, View and Left and passed); the
Super Scope's axes said inactive (`engine:superScope`: the movie ends on
another RAM). `superScope:input` and `avenuePad6:input` passed with their
breaks (the schedule's frame they look at held both swapped buttons alike);
their `:buttons` checks caught them.

### Measured at the end of this step

`run-gate.sh` 180 ok with neither Chimera nor the owner's files (129
before), 212 ok with Chimera (151), 289 ok with Chimera, MESEN_CONTENT_DIR,
MESEN_SYSTEMS_CONTENT and MESEN_PUBLISHED_PACKAGE (226), 0 failed, only
FamiStudio's checks skipped; `run-frontend.sh` 30 ok without the owner's
files, 41 with them; `test-packages` PASS (0 failed); `check-core-texts.py`
186 keys; `check-names.py` 0 in 26 tables; Chimera's `check-proper-nouns.py`
0. Tested against Chimera main cb46d2b7 (`~/chimera-scratch-bump`).

`MESEN_PUBLISHED_PACKAGE` was not the file as published (none was on this
machine): it was rebuilt here from the published commit a874aa5 (its
`core.wbx` from that commit's sources, Mesen's tree with this round's
patches applied, all of them build options that commit's build leaves off;
`CORE_VERSION=a874aa55`). `nes:published` and `engine:nes-published` pass
with it.

## 2026-11-01: controllers and models Mesen has that the package does not offer

From MesenCE's source at the pin (`Core/Shared/SettingTypes.h`,
`ControllerType` and the model enums, and each console's control manager),
what the package still leaves out after this round:

- **NES, controller ports**: the Power Pad (sides A and B), the Subor
  mouse, the Virtual Boy controller (used by NES homebrew).
- **NES, Famicom expansion port**: the Family Trainer mat (sides A and B),
  Konami's Hyper Shot, Bandai's Hyper Shot, the Oeka Kids tablet, the Party
  Tap, the Pachinko controller, the Exciting Boxing punching bag, the Jissen
  Mahjong controller, the Hori Track, the two-player adapter (the
  four-player adapter's other mode), the FCNS controller, the Family BASIC
  keyboard (with its data recorder), the Subor keyboard, the Barcode
  Battler, ASCII's Turbo File and Bandai's Battle Box (the last two keep
  data outside the machine).
- **NES, devices on the cartridge**: the Bandai microphone and the Datach
  barcode reader.
- **NES models**: the console type (NES-001, the default and the only one
  offered; the NES-101, the Famicom HVC-001 and the AV Famicom HVC-101).
- **Super NES**: the NTT Data Keypad, the rumble controller and the
  BlueRetro adapter's (pads whose rumble Chimera has no use for), ASCII's
  Turbo File Twin (data outside the machine).
- **Game Boy**: the tilt sensor of MBC7 cartridges (Kirby Tilt 'n'
  Tumble), which Mesen reads from the host's joystick; **Game Boy
  Advance**: the tilt sensor of two cartridges (KYGE and KHPJ), the same.
- **Master System**: the console revision (Mesen's Compatibility, the
  default kept here; SMS 1 and SMS 2); **PC Engine CD**: the CD-ROM type
  (CD-ROM2, Super CD-ROM2; the core keeps the Arcade Card's, which plays
  them all).

What the next step took from this list is in the next section.

## Questions for the owner (2026-11-01)

- Clock Start does not set the date the S-3511A (Game Boy Advance and
  WonderSwan cartridges) starts at; it always starts at 2000-01-01, the
  setting's default. Should the core start that clock at Clock Start
  (which changes the machine of a project that set another date), or should
  the setting's text say that it does not reach those cartridges?
- Still open from the sixth round: the BS-X BIOS (Satellaview) and the
  Sufami Turbo BIOS and a game for it.

## Where this stands (2026-11-01, after the second round of devices)

Works, and is tested here on Linux against Chimera main 14037f6e
(`~/chimera-scratch-bump`) and on Windows. Pushed on 2026-11-01: Clock
Start for every cartridge clock (85a4347), the NES's remaining devices,
keyboards and console types (5a72422), the other machines' remaining
devices and models (c3ce16a), and the text check on Chimera's main
(8bc0894).

- Everything the sixth round left; the NES machine is still the published
  one (`nes:published`, `engine:nes-published`, against Nightly 2026-11-01,
  2b7d3881).
- The Game Boy Advance's **Skip Boot Screen** and **BIOS: None**, its test
  program, and patch 0009 proved (`gba:rtc`).
- The **Super NES Mouse** and **Super Scope**, the **Light Phaser**, the
  **Avenue Pad 6**, the **SwanCrystal** and the **Pocket Challenge V2**;
  the NES's **Power Pad**, **Family Trainer**, Konami's **Hyper Shot** and
  the **Party Tap**.
- Every cartridge clock starts at **Clock Start** (patch 0013): the
  S-3511A, the SPC7110's RTC-4513 and the Game Boy's MBC3.
- Every other NES device Mesen has (the keyboards, the mice, the Virtual
  Boy controller, the NTT Data Keypad and the rest) and the NES's
  **Console Model**.
- The Super NES's **NTT Data Keypad** (either port) and **BlueRetro
  adapter** (port 1), the **tilt sensors** of Game Boy MBC7 cartridges and
  of the two Game Boy Advance games Mesen gives one, the Master System's
  **Console Model** and the PC Engine CD's **CD-ROM Card**.
- Each is read by a test program of this repository's own, checked native
  == sandbox with savestates, through chimera-run's movies and in the
  window, and seen to fail when broken; its texts are in 26 languages.
- Counts: `run-gate.sh` 287 / 328 / 406 ok (neither Chimera
  nor the owner's files / Chimera / everything; only FamiStudio's checks
  skipped), `run-frontend.sh` 45 / 56 ok, `test-packages` PASS, 224
  text keys. Against Chimera 14037f6e: 405 ok with everything before
  8bc0894 (`texts:chimera` skipped; see the last section), 56 ok in the
  window.
- On Windows, 32 projects of the new devices, clocks and models end on
  the same memory as on Linux (the last section).

Not done, or not proved:

- Left to the owner: the devices that keep data outside the machine or
  read barcodes (the Family BASIC data recorder, ASCII's Turbo File and
  Turbo File Twin, the Battle Box, the Barcode Battler, the Datach reader),
  and the VS System's coin slots and DIP switches.
- Not offered: the Super NES rumble controller (to a game it is a pad; its
  rumble would go to the host's gamepad). Port arrangements Mesen allows
  beyond the ones offered (the Super Scope in port 1, mice or a Super
  Scope in the multitap, devices other than pads in the NES two-player
  adapter's places).
- No owner's game uses the Super Scope, the Light Phaser, the Avenue Pad 6,
  the SwanCrystal, the Pocket Challenge V2, any of the NES's new devices,
  the keypad, the BlueRetro adapter or a tilt sensor; they are proved on
  this repository's programs only. No owner's Master System game was run
  on the new revisions. Lemmings did not answer the mouse in the runs
  tried.
- A Super NES game in its 512-pixel wide mode: the Super Scope's place is
  turned into the 256-pixel picture's pixels. The Light Phaser on a PAL
  Master System and in the 224- and 240-line modes was not tried.
- The Satellaview and the Sufami Turbo, as before. The PC Engine CD's
  CD-ROM Card was not run on Windows (it needs the owner's System Card).

## 2026-11-01: the Power Pad, the Family Trainer, Konami's Hyper Shot and the Party Tap

From the list above, the NES devices made only of buttons, which this
repository's input test cartridge (`tests/roms/input-test.nes`) can read as
it is: it keeps 24 raw reads of $4017 a frame.

- **Controller Port 2** gains the **Power Pad**, side A or side B
  (`powerPadA`, `powerPadB`): controls P2 Mat 1 to P2 Mat 12, in player 2's
  group, numbered as the squares are printed on the mat (Mesen's keys 1 to
  12; on side B Mesen turns each row the other way, as the mat's other side
  is).
- **Expansion Port** gains the **Family Trainer** mat, side A or B
  (`familyTrainerA`, `familyTrainerB`: Expansion Mat 1 to 12), **Konami's
  Hyper Shot** (`konamiHyperShot`: Expansion Hyper Shot 1 Run, 1 Jump, 2
  Run, 2 Jump) and the **Party Tap** (`partyTap`: Expansion Party Tap 1 to
  6), in the console's group as the expansion port's other controls.
- The wire grows from 41 to 75 buttons, after everything before, so a
  movie made before keeps its columns; `IsButtonActive` gives only the
  device plugged in. Letters: the mats' squares `1` to `9`, `0`, `-`, `=`;
  the Hyper Shot `q w o i`; the Party Tap `! @ # $ % ^`. Default keys: the
  squares U I O P / J K L ; / M , . / (three rows of four), the Hyper Shot's
  and the Party Tap's buttons the number keys.
- The harness's NES input lines gained `bN` in their `@` field (the wire's
  button N).

Checks (`run-gate.sh`): `dev:<device>` for the six (as the other NES
devices: a 240-frame schedule, native == sandbox == saved and loaded every
frame, the RAM shows the last frame's buttons, a plain pad reads
otherwise), `dev:<device>-buttons` (each button alone gives exactly the
reads of $4017 Mesen's device gives for it: the Power Pad's two serial
lines in its order "2, 1, 5, 9, 6, 10, 11, 7" and "4, 3, 12, 8", the
Family Trainer's four columns, the Hyper Shot's four bits, the Party Tap's
two three-bit reads and its signature), `engine:devices` (the twelve NES
devices' movies through chimera-run), and in the window `powerPad:frontend`
(squares 3 and 10 held) and `hyperShot:frontend` (player 1's Jump and
player 2's Run).

Seen to fail, with the copy built broken in four places: side B read as
side A (`dev:powerPadB`, `dev:powerPadB-buttons`), the Hyper Shot's player
1 Run and Jump swapped (`dev:konamiHyperShot` and `-buttons`), the Party
Tap's sixth button not passed on (`dev:partyTap` and `-buttons`), the
Family Trainer's squares said inactive (`engine:devices`): 217 ok, 7
failed with Chimera.

None of the owner's files uses these devices; no game was tried.


## Windows, for the controllers and the Game Boy Advance (2026-11-01)

Run by the owner's session before pushing, with chimera-run.exe of the
published Chimera for Windows (Development build cb46d2b7), each project
made with chimera-run --new-project and run 600 frames with recording on
(frames=600 read from each --meta): the Game Boy Advance test program with
BIOS None (EWRAM), the Super NES devices program with the Mouse in port 1
and the Super Scope in port 2 (WRAM), the Master System Light Phaser
program (Work RAM) and the PC Engine Avenue Pad 6 program (Work RAM) each
end on the same memory on Windows as on Linux. No input was given, so the
devices were idle; sound was not compared.



## The owner's decisions of 2026-11-01, second round (user-decided, 2026-11-01)

The owner answered the question on Clock Start and asked for the rest of
the controllers:

1. **Cartridge clocks start at Clock Start.** Every cartridge clock Mesen
   emulates starts at the project's Clock Start, as the setting promises:
   the S-3511A of the Game Boy Advance and WonderSwan cartridges, the
   SPC7110's clock (the RTC-4513) on the Super NES, and the Game Boy's MBC3
   clock. This changes the machine only for projects that set another date
   for a game with such a clock, with one exception said below (the
   SPC7110's clock).
2. **Every remaining controller Mesen emulates, keyboards included.** The
   devices left out by the round before (the list in "Controllers and
   models Mesen has that the package does not offer"), and anything else
   MesenCE's source has, are offered as the earlier devices were: a port,
   expansion or model setting, controls with default keys, lag and input
   polls, texts in the 26 language tables with names unbent, and a test
   program of this repository's own that reads each device. The NES's
   published machine stays the same. A device that stores data outside the
   machine (a data recorder, a Turbo File, a Barcode Battler) needs a file
   Chimera may have no way to give: such a device is put to the owner
   instead of being built.

## 2026-11-01: Clock Start reaches every cartridge clock (patch 0013)

What Mesen does with no saved clock (the case of every project: Chimera
gives no clock file), from MesenCE's source at the pin:

| Clock | Machines | Mesen starts it at | Now |
| --- | --- | --- | --- |
| S-3511A (`Core/Shared/Utilities/S3511ARtc.cpp`) | Game Boy Advance cartridges with a clock; WonderSwan Bandai 2003 cartridges (and WonderWitch) | 2000-01-01 00:00:00 | Clock Start's date and time |
| RTC-4513 (`Core/SNES/Coprocessors/SPC7110/Rtc4513.cpp`) | Super NES cartridges with the SPC7110 and its clock | all registers zero: month 0, which Mesen takes for "no date" and does not run | Clock Start's date and time |
| MBC3 clock (`Core/Gameboy/Carts/GbMbc3Rtc.h`) | Game Boy and Game Boy Color MBC3 cartridges with a clock | 00:00:00, day 0 | Clock Start's time of day, day 0 |

No other clock is in Mesen: the NES, the PC Engine, the Master System
family and the WonderSwan's other cartridges have none; the Super NES's
S-RTC (one game) is not emulated by Mesen; the Satellaview's date was
already Clock Start (`BsxCustomDate`).

**Patch 0013 (`MESEN_CLOCK_START`)**: when a clock
finds no saved clock, it is set from the machine's time of day
(`MesenVirtualClockMs`, which the core starts at Clock Start, patch 0009).
`Core/Shared/Utilities/ClockStart.h` (new, in the patch) works the date out
from the seconds without the C library. Each chip holds what it can:

- the S-3511A: the year's last two digits (the chip has two; Mesen reads
  them as 2000 to 2099), the month, the day, the hour in the chip's 12 or
  24 hour mode, minutes and seconds, in BCD; its day of the week counted as
  Mesen counts it when it starts the clock itself, 0 on 2000-01-01, so that
  a project left at the default date gets exactly the clock it got before;
- the RTC-4513: the same digits, the hour in 24 hours (Mesen does not
  emulate its 12-hour mode), and the day of the week as the chip counts
  it, 0 on a Sunday;
- the MBC3 clock: hours, minutes and seconds; its day counter starts at 0,
  as before. The MBC3 clock holds no date (only a count of days), so the
  date of Clock Start does not reach it; its time of day does.

What changes for a project:

- At the default Clock Start (2000-01-01 00:00:00), the S-3511A and the
  MBC3 clock start exactly as before: no Game Boy Advance, WonderSwan or
  Game Boy project changes.
- **The SPC7110's clock changes even at the default date.** Mesen started it
  at all zeros, which a game reads as a clock that was never set; it now
  starts at the default's 2000-01-01 00:00:00 (a Saturday). The one game
  with that chip and clock is Tengai Makyou Zero (Far East of Eden Zero,
  Japan), which asks the player to set a clock it finds unset; with a set
  clock it may not ask. Its projects made before this change can play
  differently. None of the owner's files is that game; it was not tried.
- A project that set another date gets that date in its cartridge's clock
  (before, those clocks ignored it).
- A saved clock (the clock file Mesen writes beside a saved game, kept in
  memory by the core across a power cycle) is loaded as before.

### The test programs

Three new cartridges of this repository's own read their clocks every frame
and keep what they read in RAM (`waterbox/tests/clocks.py` says where):

- `tests/roms/gb-rtc.gb` (`tests/gb-test/make-gb-test.py`): the Game Boy
  test program on an MBC3 cartridge with a clock: it latches the clock and
  reads its five registers into WRAM $C010;
- `tests/roms/ws-rtc.ws` (`tests/ws-test`, assembled with `RTC`): the
  WonderSwan test program on a Bandai 2003 cartridge, reading the date and
  time through ports $CA and $CB into Work RAM $0110;
- `snes-rtc.sfc` (built at test time by `tests/snes-test/make-snes-test.py`):
  the Super NES test program on an SPC7110 cartridge with its clock,
  reading the sixteen registers into WRAM $70. It is 64 KiB with a HiROM
  header: Mesen maps an SPC7110 cartridge the HiROM way, and its mapping
  reads past the end of a 32 KiB file (an assertion in the C++ library
  stopped the first, 32 KiB, version natively).

The Game Boy Advance test program already read its S-3511A (`gba:rtc`).

### Checks

- `<machine>:clock-start` for `gba`, `gb`, `ws` and `snes`
  (`waterbox/tests/systems.sh`, CI runs them): 600 frames with Clock Start
  at its default and at 2026-11-01 13:45:30, natively, in the sandbox and
  in the sandbox with a save and a load around every frame; the clock must
  say what `clocks.py` works out: that date and time moved on by the
  machine's time when the last frame reads it (10 s on the Game Boy
  Advance, 7 s on the WonderSwan, 9 s on the Super NES, 10 s of the Game
  Boy's own cycles).
- `engine:clock-start`: projects made by chimera-run with Clock Start
  2026-11-01 13:45:30, replayed by another chimera-run (`engine:gba-clock`,
  `engine:gb-clock`): the Game Boy Advance's and the Game Boy's clocks say
  that date and time, so the setting reaches the clocks from a project.
- `gba:rtc` passes as before (the default date, the host stopped 3 s).

Measured: `run-gate.sh` with Chimera main cb46d2b7 (`~/chimera-scratch-bump`),
the owner's files (`MESEN_CONTENT_DIR`, `MESEN_SYSTEMS_CONTENT`) and the
published NES package (Nightly 2026-10-31, a874aa55, downloaded from this
repository's releases): 308 ok, 0 failed (301 before; the seven new are the
four `<machine>:clock-start`, `engine:gba-clock`, `engine:gb-clock` and
`engine:clock-start`), only FamiStudio's checks skipped; `nes:published`
and `engine:nes-published` pass. `run-frontend.sh` 43 ok; `test-packages`
PASS; `check-core-texts.py` 192 keys; `check-names.py` 0 in 26 tables;
`check-proper-nouns.py` 0.

Seen to fail: a copy of the repository built without `MESEN_CLOCK_START`
(native and sandbox): all four `clock-start` checks failed - the Game Boy
Advance's clock said 2000-01-01 12:00:10 AM, not 2026-11-01 1:45:40 PM; the
Game Boy's 00:00:10, not 13:45:40; the WonderSwan's 2000-01-01; the
SPC7110's nothing at all (00-00-00 00:00:00) where the default date was
wanted.

## 2026-11-01: the NES's remaining devices, its keyboards and its console types

### What MesenCE has that the package did not offer

From `Core/Shared/SettingTypes.h` (`ControllerType`), the NES's control
manager (`Core/NES/NesControlManager.cpp`) and Mesen's UI's lists of what
each port may hold (`UI/ViewModels/NesInputConfigViewModel.cs`), at the pin:

- either controller port: a Super NES controller, the Super NES Mouse and
  the NTT Data Keypad (all read by some new NES games), the Subor mouse,
  the Virtual Boy controller; port 2 also the Famicom's second controller,
  which has a microphone;
- the expansion port: the two-player adapter, the Oeka Kids tablet, the
  Family BASIC keyboard (with its data recorder), the Pachinko controller,
  the Famicom Network System controller (FCNS), the Exciting Boxing bag,
  the Jissen Mahjong controller, the Subor keyboard, the Barcode Battler,
  the Hori Track, Bandai's Hyper Shot, ASCII's Turbo File and the Battle Box;
- on the cartridge: Karaoke Studio's microphone (mapper 188) and the Datach
  barcode reader (mapper 157);
- the console type (`NesConsoleType`): NES-001, NES-101, HVC-001, HVC-101;
- found on the way, not a controller: the VS System's coin slots, service
  buttons and DIP switches (Mesen's `VsInputButtons` and the VS games' DIP
  switches): not offered; a VS game cannot be started without a coin (see
  the questions).

### What is offered now

Everything above except the devices that hold data outside the machine or
read barcodes (the Family BASIC data recorder, the Turbo File, the Battle
Box, the Barcode Battler, the Datach reader): those need a file, or a
barcode typed in, that Chimera has no way to give a core beyond what a
package can declare; they are put to the owner.

| Setting | New choices |
| --- | --- |
| Controller Port 1 (`port1`) | `snesPad`, `snesMouse`, `nttKeypad`, `suborMouse`, `virtualBoy` |
| Controller Port 2 (`port2`) | `famicomPad` (the Famicom's second controller, with its microphone), and the same five |
| Expansion Port (`expansion`) | `twoPlayerAdapter`, `oekaKids`, `familyBasicKeyboard`, `pachinko`, `fcns`, `excitingBoxing`, `jissenMahjong`, `suborKeyboard`, `horiTrack`, `bandaiHyperShot` |
| Console Model (`nesModel`, new) | `nes001` (the default, as before), `nes101`, `hvc001`, `hvc101` |

Karaoke Studio's microphone is no setting: it is part of its cartridge;
its three buttons are the machine's when the cartridge has mapper 188.

The wire grows from 75 to 332 buttons, every new one after the ones
before, so a movie made before keeps its columns; the axes from 6 to 14.
`IsButtonActive` and `IsAxisActive` give a project only the controls its
ports hold:

- P1 and P2 X, Y, L and R (a Super NES controller's buttons the NES pad
  has not, the keypad's, the Virtual Boy controller's L and R); the pad's
  eight columns are shared: A, B, Select, Start and the directions;
- P1 and P2 Pad 2 Up, Down, Left, Right (the Virtual Boy controller's
  second pad);
- P1 and P2 Mouse Left and Right, and axes P1 and P2 Mouse X and Y (the
  frame's movement, -127 to 127; the Super NES Mouse's and the Subor
  mouse's, which Mesen clamps to 31);
- P2 Microphone;
- P1 and P2 Keypad 0 to 9, *, #, ., C and End (the NTT Data Keypad's;
  the FCNS controller on the expansion port uses P1's);
- the expansion port's: Pachinko Press and Release (Mesen turns the
  knob a step at each strobe while one is held), the Exciting Boxing bag's
  eight sensors, the Jissen Mahjong controller's 21 buttons, the Oeka Kids
  pen (and axes Expansion Pen X and Y, where it is), axes Expansion Track X
  and Y (the Hori Track's ball); Bandai's Hyper Shot uses the Famicom
  Zapper's Expansion Trigger and Expansion Zapper X and Y; the devices
  that are a pad with more (Pachinko, FCNS, Hori Track, Hyper Shot) and the
  two-player adapter use players 1 and 2's pad columns, as the
  four-player adapter does;
- Microphone A, B and Voice (Karaoke Studio's);
- the keyboards: 72 keys "Key A" ... "Key Kana" (Family BASIC) and 99
  "Subor Key A" ... (Subor), in Mesen's order of each keyboard's keys,
  which is the device's bit number.

As Mesen gives them from keys, the Famicom microphone is heard on every
third frame while held and Karaoke Studio's voice on every second (a
voice is not a steady sound; Mesen's `NesController` and
`BandaiMicrophone`).

The piano roll: a project with the Family BASIC keyboard and a pad in port
1 has 82 controls; with the Subor keyboard 109 (the most of any NES
project). The movie columns of both were written and replayed by
chimera-run, and the window ran both projects with keys held and TAStudio
recording (below). The window ran headless: how the piano roll looks with
109 columns was not looked at. Each key has a short header (`kA`, `kRet`
for the Family BASIC keyboard, `sA`, `sPgDn` for the Subor's), since
the two keyboards share their keys' letters.

Default keys: the keyboards' keys on the PC keyboard's keys as Chimera
names them, after Mesen's own default mapping (Return on Enter, Stop on
Delete, GRPH on Alt, Kana on End, the Yen key on Backslash, both Shift keys
on Shift); the keypads on the PC's keypad; the mice and the pen on the
mouse; the Virtual Boy's second pad on I, J, K, L; Pachinko on R and F; the
Exciting Boxing bag on the keypad and the Jissen Mahjong controller on
letters and numbers, as Mesen has them.

### Patch 0014

`MESEN_MAPPER_INPUT_READS`: Karaoke Studio reads its microphone's buttons
at $6000 through the mapper, which neither Mesen's lag counter nor the
input-read hook (patch 0003) saw: a frame that read only the microphone
was a lag frame. The mapper's read now sets the control manager's
input-read flag.

### The test cartridges

`tests/input-test/make-nes-devices.py` writes eight small cartridges of
this repository's own (`tests/roms/nes-*.nes`): one program that, each
frame, runs a list of writes to $4016 and reads of $4016, $4017 or $6000
made for one way of talking to a device, and keeps every byte it reads.
`nes-serial.nes` (strobe, then 32 reads of each port, three times: every
device that shifts its state out), `nes-oeka.nes`, `nes-boxing.nes`,
`nes-mahjong.nes`, `nes-fbkey.nes` (the ten rows of the Family BASIC
keyboard), `nes-suborkey.nes` (the thirteen of the Subor's), `nes-mic.nes`
(mapper 188) and `nes-dmc.nes` (the console types: below).
`waterbox/tests/nes-devices.py` works out what each device must answer
from Mesen's code (the Super NES controller's 16 bits, the keypad's 32,
the Subor mouse's one- or three-byte packets, the Pachinko knob's turns,
the keyboards' matrices...), playing the whole schedule through the
device's state where it keeps one.

### Checks

In `waterbox/tests/nes-devices.sh`, sourced by `run-gate.sh` (CI runs
them; they need no owner's file):

- `dev:<device>` for the 22 devices (`suborMouse1`, `suborMouse2`,
  `snesMouseNes1`, `snesMouseNes2`, `virtualBoy1`, `virtualBoy2`,
  `snesPadNes1`, `snesPadNes2`, `nttKeypad1`, `nttKeypad2`, `famicomMic`,
  `twoPlayerAdapter`, `pachinko`, `fcns`, `horiTrack`, `bandaiHyperShot`,
  `oekaKids`, `excitingBoxing`, `jissenMahjong`, `familyBasic`,
  `suborKeyboard`, `bandaiMic`): a 240-frame schedule moving every
  control, native == sandbox == saved and loaded each frame; the cartridge
  read exactly what the device answers on the last frame; and with the
  project's default ports (for Karaoke Studio's microphone, which is the
  cartridge's: with no input) it reads otherwise;
- `dev:<device>-buttons`: each of the device's buttons alone gives what the
  device answers for it (the keyboards: each of their 72 and 99 keys);
- `dev:<device>-session`: a state saved at frame 120 by one process and
  loaded by another ends on the straight run's machine;
- `dev:bandaiHyperShot-light`: Bandai's Hyper Shot sees light on the white
  half of the picture, sooner the higher it points, and none on the black
  half;
- `nes:model`: the four console types, on `nes-dmc.nes`: the bits 2 to 4
  that reads of $4016 just after a sample fetch had are the bus's as each
  console passes them (00 on the NES-001, 04 on the NES-101, 18 on both
  Famicoms); native == sandbox == saved and loaded each frame. The
  HVC-001's other difference in Mesen, a controller handed a read the CPU
  repeats on the next cycle, did not occur with this program: the HVC-001
  and the HVC-101 read alike here, so the check does not tell them apart;
- `engine:nes-devices`: each device's schedule as a Chimera movie with only
  the controls its project has (made into a project by one chimera-run,
  replayed by another) ends on the native reference's RAM, and the
  device's reads reach the input-poll callback on every frame the
  cartridge reads it.

In the window (`run-frontend.sh`): `familyBasic:frontend`,
`suborKeyboard:frontend`, `virtualBoy:frontend`, `nttKeypad:frontend`,
`suborMouse:frontend`, `oekaKids:frontend`, `horiTrack:frontend`,
`jissenMahjong:frontend`, `famicomMic:frontend`: the device's buttons held
and its axes set through the window's Lua with TAStudio recording; the RAM
is the native reference's, not the idle run's, and shows what the device
answers. The keyboards' 82- and 109-control projects ran in the window
this way. The package's default keys are checked in the window as before
(`keybinds`: 277 bindings of the NES controller, 14 analog).

None of the owner's files uses any of these devices; no game was tried.

### Measured

Against Chimera main cb46d2b7, with the owner's files and the published
NES package (Nightly 2026-10-31, a874aa55): `run-gate.sh` 377 ok, 0
failed (308 before: 69 new), only FamiStudio's checks skipped;
`nes:published` and `engine:nes-published` pass, so the NES's published
machine is unchanged. `run-frontend.sh` 52 ok (43 before). `test-packages`
PASS (0 failed); `check-core-texts.py` 213 keys; `check-names.py` 0 in 26
tables (three Scandinavian labels first bent "Subor-mus" and were written
"Mus fra Subor"); `check-proper-nouns.py` 0.

### Seen to fail

A copy of the repository built broken on purpose in eight places, without
patch 0014's option: the Virtual Boy controller's second pad's Up and Down
swapped, the Family BASIC keyboard's keys one off, the mice's X and Y
swapped, the Oeka Kids tablet's "touching below line 48" left out, the
console type ignored, the two-player adapter's players swapped, the Subor
keyboard's keys said inactive. Failed: `dev:virtualBoy1` and `2` with
their `-buttons`, `dev:snesMouseNes1` and `2`, `dev:twoPlayerAdapter` and
its `-buttons`, `dev:oekaKids`, `dev:familyBasic` and its `-buttons`,
`nes:model` (00 for all four), and `engine:nes-devices` (the Subor
keyboard's movie ended elsewhere; the microphone's reads reached the poll
callback 0 times). `dev:suborMouse1` and `2` passed at first with the
mice's X and Y swapped: the schedule's last frame moved past the Subor
mouse's limit of 31 both ways and in the same direction; the last frame
now moves -5 and 6, and both failed then.

## 2026-11-01: the other machines' remaining devices and models

What MesenCE has for the other machines that the package did not offer,
from the same source (`ControllerType`, the model enums, each console's
control manager and `UI/ViewModels/SnesInputConfigViewModel.cs`):

| Machine | Device or model | Now |
| --- | --- | --- |
| Super NES, Super Game Boy | the NTT Data Keypad (either port) | offered: `snesPort1`/`snesPort2` `nttKeypad`; P1 and P2 Keypad 0 to 9, *, #, ., C and End |
| Super NES, Super Game Boy | the BlueRetro adapter (port 1, as in Mesen's UI): a pad with analog sticks and triggers for new homebrew | offered: `snesPort1` `blueRetro`; axes P1 Left Stick X and Y, P1 Right Stick X and Y (-32768 to 32767), P1 Left and Right Trigger (0 to 255) |
| Super NES | the rumble controller | not offered: to the game it is a pad (it reads the same 16 bits); its rumble goes to the host's gamepad, which Chimera has no way to drive |
| Super NES | ASCII's Turbo File Twin (port 2) | not offered: it keeps data outside the machine (a question for the owner) |
| Game Boy, Game Boy Color | the tilt sensor of MBC7 cartridges (Kirby Tilt 'n' Tumble) | offered: axes P1 Tilt X and Y, the machine's when the cartridge has the sensor |
| Game Boy Advance | the tilt sensor Mesen gives two games by their codes (KYGE, KHPJ) | offered: the same axes |
| Master System | the revision (Mesen's Compatibility, the Master System 1, the Master System 2) | offered: Console Model (`smsModel`), Compatibility by default as before |
| PC Engine CD | the CD unit's card (Arcade Card, Super CD-ROM System, CD-ROM System) | offered: CD-ROM Card (`pceCdType`), the Arcade Card by default as before |

Port arrangements Mesen's UI allows and the package does not: the Super
Scope in port 1, a mouse or Super Scope in the multitap's places, and the
NES two-player adapter's places holding anything but a pad (Mesen lets them
hold the Pachinko, FCNS, Subor mouse and other devices). The devices are
offered, in the ports where their games use them.

How they reach Mesen:

- the keypad: a Super NES controller's bits and the keypad's (Mesen's
  `SnesNttDataKeypad`, the same enum order), from the wire;
- the BlueRetro adapter: Mesen reads its sticks and triggers from the host
  through `KeyManager` by gamepad names ("Pad1 LT X" ...). The core gives
  KeyManager a key manager of its own (`ChimeraKeys`) that answers those
  six names with the project's axes, and the settings it needs, only for a
  Super NES with the adapter in port 1; no other machine has a key manager,
  as before. Mesen reads the axes at the strobe, so a game reads the
  frame's own sticks (its buttons, as every device's, the frame before's);
- the tilt sensors: their value is the device's movement, which the core
  sets each frame from the axes (`GbMbc7Accelerometer`, `GbaTiltSensor`
  latch it when the game asks);
- the revision and the card: Mesen's settings, read from the project.

The test programs: `snes-devices.sfc` already read 16 more bits of each
port (the keypad's second half); `snes-blueretro.sfc` (new) sends the
adapter its mode command at power on, one bit at a time on port 1's I/O
line, and reads its 64 bits; `gb-tilt.gb` (an MBC7 cartridge) and
`gba-tilt.gba` (game code KYGE, an EEPROM's marker and no SRAM: Mesen
reaches the sensor only on a cartridge with no SRAM, and takes one with no
marker to have SRAM) read their sensors every frame; `sms-model.sms` reads
port $3E and draws black tiles in the name table's first 16 rows and white
ones in the last 8. The PC Engine CD's check uses a disc made at test time.

Checks (`waterbox/tests/systems.sh`):

- `nttKeypadSnes1`, `nttKeypadSnes2`, `blueRetro`, `gbTilt`, `gbaTilt`
  (`machine-devices.py`): `:equivalence` (240 frames moving every control,
  native == sandbox), `:input` (the RAM holds what the device answers: the
  keypad's 32 bits, the adapter's 64 in its mode 1, the sensor's bytes as
  Mesen's sums give them; with plain pads in its place, or for a tilt
  sensor with it level, the program reads otherwise), `:buttons` (the
  keypad's fifteen keys each alone), `:savestate`, `:session`; and
  `engine:<device>` through chimera-run (movie, RAM, input polls);
- `sms:model`: the bottom third of the picture and port $3E: black and
  $FF in Compatibility, black and $3E (the bus's last byte) on the Master
  System 1, white and $FF on the Master System 2;
- `pcecd:card-type` (with the owner's System Card; SKIP without): the
  Arcade Card's machine has card RAM and the Arcade Card's memory, the
  Super CD-ROM System's card RAM only, the CD-ROM System's neither.

In the window: `nttKeypadSnes:frontend`, `blueRetro:frontend`,
`gbTilt:frontend`, `gbaTilt:frontend`.

None of the owner's files uses the keypad, the adapter or a tilt sensor;
no game was tried with them. No owner's Master System game was run on the
new revisions.

One letter changed beside them: the keypad's "." is written `d` in a
movie on both machines (the NES's was `p`, unpublished; on the Super NES
`p` is player 2's Super Scope Pause, and one key should have one letter
on every machine).

### Measured

Against Chimera main cb46d2b7 (`~/chimera-scratch-bump`), with the owner's
files and the published package (Nightly 2026-11-01, 2b7d3881, as
`MESEN_PUBLISHED_PACKAGE`): `run-gate.sh` 406 ok, 0 failed (377 before: 29
new), only FamiStudio's checks skipped; `nes:published` and
`engine:nes-published` pass. Without the owner's files 328 ok;
without Chimera either 287 ok. `run-frontend.sh` 56 ok (52 before;
45 without the owner's files). `test-packages` PASS (0 failed) on a
folder holding only the package; `check-core-texts.py` 224 keys;
`check-names.py` 0 in 26 tables; `check-proper-nouns.py` 0. The test
programs written again by their generators are the same bytes as the ones
in `tests/roms`.

### Seen to fail

The adapter built broken on purpose in five places (the keypad's keys
never set, the adapter's sticks and triggers never answered, the tilt
never given to the sensor, the Master System's revision and the CD card
always the default): failed `nttKeypadSnes1:input` and `:buttons`,
`nttKeypadSnes2:input` and `:buttons`, `blueRetro:input`, `gbTilt:input`,
`gbaTilt:input`, `sms:model` (`$FF` and black for all three),
`pcecd:card-type` (both memories for all three cards), the five
`engine:<device>` checks, and in the window `nttKeypadSnes:frontend`,
`blueRetro:frontend`, `gbTilt:frontend` and `gbaTilt:frontend`. The
`:equivalence`, `:savestate` and `:session` checks pass on a broken
build, as they should: they compare the two builds with each other. The
package built again from the restored source has the same SHA-1 as the
one tested (9157828e).

## 2026-11-01: Chimera's main and Windows, for the third round

Chimera's main moved to 14037f6e (miniBox 0266ed5: a core's own tools,
and the proper-noun rule inside Chimera's contract tests). The package
built there (sha1 4d91529e) with the three commits: `run-gate.sh` with
the owner's files and the published package (2b7d3881) 405 ok, 0 failed;
`run-frontend.sh` 56 ok; `test-packages` PASS. `texts:chimera` was
skipped: it asked for `tools/check-proper-nouns.py`, which Chimera
8ee74abf removed (its check is now in `test-packages`). It runs
`check-core-texts.py` alone now; that part run by itself passes (224
keys), fails with a checker that fails and skips without a Chimera
checkout. The window's NES device checks now say how many reads they
compared and how many carried the device's bit (the keypad in port 2: 96
and 12; the mahjong controller: 24 and 2); they printed the first 8
bytes, which for a device in port 2 are the other port's.

Windows, run by the owner's session before pushing, with chimera-run.exe of
the published Chimera for Windows (Development build cb46d2b7): projects
made with chimera-run --new-project from each device's 240-frame test
schedule as a movie, and the clock and model projects with no input, run
with recording on, the frames read from each --meta:

- the 22 NES devices (RAM, 240 frames each), the Super NES keypad in
  either port and the BlueRetro adapter (WRAM), the Game Boy tilt (WRAM)
  and the Game Boy Advance tilt (EWRAM), 240 frames each;
- Clock Start 2026-11-01 13:45:30 on the Game Boy Advance (EWRAM), Game
  Boy (WRAM) and WonderSwan (Work RAM) clock programs, 600 frames: the
  clocks read 2026-11-01 13:45:40, 13:45:40 and 13:45:37 on Windows, as
  `clocks.py expect` gives;
- the Master System 1 and 2 on `sms-model.sms` (Work RAM, 300 frames;
  the two differ).

All 32 end on the same memory on Windows as on Linux. Sound was not
compared, and the PC Engine CD's card was not run there.

## 2026-12-11: a state stored during a Turbo seek is the one stored drawn

Chimera's Turbo seek runs frames without drawing them
(`SetRenderingEnabled(0)`) and stores states on the way. TAStudio's state
history check compares those states, byte for byte, with states stored on
the same frames played drawn. Chimera's turbo states check
(`chimera-run --check-turbo-states`, Chimera PR 806) found them different
on every machine, with the same game memory:

- the picture handed to Chimera (`g_videoNes`, and the PC Engine's
  buffer, which was allocated) held the last picture drawn;
- the memory allocator's own records (`mal`), and on most machines the
  pages it had mapped: Mesen's decoder allocates and frees memory as it
  decodes a picture, so a frame not decoded (`SetDecodeEnabled(false)`,
  patch 0001) left the allocator in another state;
- the picture's size (`g_vwidth`, `g_vheight`), which only a drawn frame
  set.

Now the picture is in memory no savestate holds (`ECL_INVISIBLE`), one
buffer of the PC Engine's size for every machine; Mesen decodes every
frame, in Turbo too, and only the copy into the picture is skipped
(patch 0001's switch is no longer used); the picture's size is set on
every frame. Turbo saved little before and saves less now: on a loaded
machine, Nova's 3000 frames took 8.9 s undrawn and 9.4 s drawn before,
6.5 s and 6.8 s after.

`run-gate.sh`'s `engine:movie` (Nova, frames 1500 and 3000) and every
`engine:<machine>` check of `systems.sh` (halfway and the last frame) now
run the check and fail when it fails.
