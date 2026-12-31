# Changelog

Every entry added, removed, moved or reworded in the list, newest first. This file is generated from the history of `README.md`, so don't edit it by hand.

## 2026-12-31

### Added

- [AVE-100 MIDI++](https://github.com/jonnosan/ave100-midiplusplus) - Patch for the V1.2.0 firmware that adds a USB-MIDI mode: panel control by CC, harmony from MIDI notes, and a looper and echo that follow MIDI clock. (Audota)
- [virtualizer-303](https://github.com/jonnosan/virtualizer-303) - Replacement firmware that turns the DSP1000P into a bass synth with 606 and 808 style drums and a sequencer, burned to a new EPROM, with a browser editor. (Behringer)
- [deqonstruct0r](https://github.com/jonnosan/deqonstruct0r) - Patch for your own DEQ2496 V2 firmware 2.5 that adds loudness and true-peak meters, a true-peak limiter and mid/side EQ, with a browser installer and live panel. (Behringer)
- [Digitakt Mod Index](https://bassimatte.github.io/digitakt-mod-index/) (external) - Searchable catalog of Digitakt and Digitakt II mods, with the stock OS each needs and test evidence per build. (Elektron)
- [disk0rd](https://github.com/jonnosan/jtx-disk0rd) - Patch for the KordBot+ firmware that adds SysEx files on the SD card, a live browser panel and about 50 bug fixes. (ISLA)
- [A-Station OS 3.0.05](https://github.com/jonnosan/astatdsp) - Patch for your own OS 2.1.02 file that adds a SysEx monitor, with a browser installer, live panel, sound librarian and DSP voices loaded over MIDI. (Novation > A-Station)
- [Drum Station 1.4](https://github.com/jonnosan/dstatdsp) - Patch for your own 1.2 or 1.3 chip that adds a SysEx monitor, burned to a new EPROM, with a browser editor that works the panel and loads new programs into the sound chip. (Novation > Drum Station)
- [X-OS](https://github.com/Trancsfict8/Novation-Xstation-X-OS) - Replacement synth engine and UI built from your own OS 3.0.03: new oscillators and filter, a third LFO and a modulation matrix. (Novation > X-Station)
- [TRGR8](https://trgr8.gearup.app/) (external) - Firmware that dual-boots with the stock 1.61 and adds sampling, TR-707 and 727 banks, parameter locks, multitrack USB audio and a librarian. Paid. (Roland > TR-8)
- [libre-tr8s](https://github.com/marekstodolny/libre-tr8s) - Patching tools, bug fixes, mods and a monitor firmware, built from your own copy of the official firmware. (Roland > TR-8S)
- [S4 Switchyard](https://alibros.github.io/s4-switchyard/) (external) - Free synth, drum machine and effect plug-ins for the experimental USER menu, playable in the browser first. (Torso > S-4)
- [s4tools](https://slywriter.net/s4tools/) (external) - Browser tools to play the S-4 live from a computer, build projects and manage plug-ins. (Torso > S-4)
- [OpenGP5](https://github.com/OpenGP5/OpenGP5) - Open firmware platform with drivers, build tools and a C API, a NAM loader and a browser flasher. GP-5. (Valeton)
- [Frost](https://github.com/freelender/frost-gp5) - Multi-effects firmware with a nine-slot chain, NAM captures, cabinet IRs, setlists and a browser editor. GP-5. (Valeton)
- [PedalCue](https://github.com/asmodeliy/pedalcue) - Android app that loads a preset for each song part, with a patch on Frost that shows song names on the pedal. GP-5. (Valeton)
- [Little Blue](https://github.com/chriisu/little-blue-bluebox) - Insert effects, multiband compression, CV mapping and headphone EQ for the bluebox eurorack edition. (1010music)
- [Cobalt](https://github.com/sbsmnt/bluebox-cobalt-mod) - A synth on every track, insert and spectral effects, a DJ EQ and scenes for the bluebox desktop edition. (1010music)
- [Tanzanite](https://github.com/sticknobills/bluebox-tanzanite) - Turns the bluebox desktop into a sampling loop station with a 16-pad clip launcher and crossfader scenes. Alpha. (1010music)
- [Jamtronix wiki](https://wiki.jamtronix.com) (external) - Firmware notes for vintage synths, drum machines, samplers and effects: CPUs, memory maps, boot and update paths, undocumented SysEx. (Reference)

### Moved

- [t1-backup-file-format](https://github.com/pizboese/t1-backup-file-format) - T-1 backup format, with MIDI export and import. (from Torso to Torso > T-1)

### Changed

- [SR-18 V2.07](https://github.com/jonnosan/sr18-librarian) - Patch for your own V1.02 image that adds a SysEx monitor, with a browser installer, live panel, sound ROM backup and sample loading over MIDI. Maybe also the Akai XR20, untested. (Alesis, link updated)

## 2026-12-21

### Added

- [SR-18 V2.07](https://github.com/jonnosan/jtx-undocumented-midi-details/blob/main/sr18/firmware-v2.07.md) - Patch for your own V1.02 image that adds a SysEx monitor, so the whole unit can be read and reflashed over MIDI. Maybe also the Akai XR20, untested. (Alesis)
- [OpenLab](https://github.com/akumanara/openlab-minilab3) - Replacement firmware with scale lock, one-finger chords and an arpeggiator. Hardware revision A only. (Arturia > MiniLab 3)
- [The MiniLab Hub](https://github.com/vmax/theminilabhub) - Browser emulator that runs MiniLab 3 firmware images unmodified, with a catalog of firmwares to try and install. Hardware revision A only. (Arturia > MiniLab 3)
- [DSP1000P 2.0](https://github.com/jonnosan/jtx-undocumented-midi-details/blob/main/dsp1000p/firmware-2.0.md) - Adds MIDI clock sync, synced delays and LFOs, freeze, tap tempo and a SysEx monitor, burned to a new EPROM from a patch of your own chip. (Behringer)
- [Modwerk Web Builder](https://modwerk.app) (external) - Browser builder that adds community modules to your own stock firmware. Octatrack, Digitakt, Digitakt II, Digitone, Analog Rytm, Analog Four and Model:Cycles. (Elektron)
- [EOS 4.63](https://github.com/jonnosan/jtx-undocumented-midi-details/blob/main/e6400/eos-4.63.md) - Patch for your own EOS 4.62 that adds a SysEx monitor, command hooks and room for your own routines. Classic EOS samplers, tested on the E6400 only. (E-mu)
- [COMPUTE](https://github.com/alexknip-volgastimme/compute-blackbox) - Modular low-latency effects firmware: install only the effects you need, with scenes and a browser editor. (M-VAVE > Black Box)
- [TATER for SLOOP 2.8.5](https://github.com/davydegravy/tater-sloop2) - SLOOP with 30 built-in interactive lessons, from a first drum pattern to a whole song, in English and French. (M-VAVE > FM-1)
- [TATER for CoralFlower 8.0.1](https://github.com/davydegravy/tater-coralflower-8.0.1-fm1) - CoralFlower with 30 built-in interactive lessons on playing chords, in English and French. (M-VAVE > FM-1)
- [Simurgh](https://github.com/du-song/fm1-simurgh) - Bird-call instrument: recorded calls over slowly turning drones, or up to six birds answering each other. (M-VAVE > FM-1)
- [zoon](https://github.com/sinedied/zoon) - Browser app that installs new synth, drum and effect engines next to the official firmware, with backups, a sample editor and an engine SDK. (Teenage Engineering > OP-Z)

## 2026-12-07

### Added

- [az0x-open-source](https://github.com/inmusic-software/az0x-open-source) - Official GPL sources: patched kernel and libraries for MPC, Force and Engine OS units. Useful for matching toolchains. (Akai > MPC Live, One, X, Key and Force)
- [Multitone](https://github.com/w0ts/multitone) - Multi-boot kernel built from your own OS 1.12: starts other firmwares from the +Drive, with fallback and a shared data format. (Elektron > Digitone II)
- [morphagene-mods](https://github.com/briskcat/morphagene-mods) - Browser patcher for your own Morphagene mg204 firmware: tape overdub and feedback, scale-locked Varispeed, Turing mode and SD card updates. (Make Noise)
- [morphagene-patcher](https://github.com/vwal/morphagene-patcher) - Extends morphagene-mods with wider Varispeed, Gene density control, Morph Loop and settings reload without stopping playback. (Make Noise)
- [tr8-re](https://github.com/yo1frenchtoast/tr8-re) - Reverse engineering and browser patcher for v1.61: motion recording, per-instrument length and bar chain. (Roland > TR-8)
- [tr8-samples](https://github.com/andrdobr666/tr8-samples) - Play your own WAV files as extra or replacement tones. System v1.61. (Roland > TR-8)
- [Enaga](https://github.com/seawaffle/enaga) - Custom firmware framework for the Smpltrek platform (SmplTrek, Lofi12 XT, CyDrums). (Sonicware)
- [STRATA](https://github.com/Devko/STRATA) - 8-track groovebox built on Enaga. Synth and sample engines, step sequencer with parameter locks and trig conditions, and live performance tools. (Sonicware)
- [cydrums-multitrack](https://github.com/victorvillena/cydrums-multitrack) - Patcher that adds multitrack USB audio to CyDrums. (Sonicware)
- [smpltrek-re](https://github.com/seawaffle/smpltrek-re) - Reverse engineering of the SmplTrek, Lofi-12 XT and CyDrums, with a crossflash tool, symbol files and a board emulator. (Sonicware)

## 2026-11-29

### Added

- [BeatStep Pro custom firmware](https://github.com/angellinares/bstp_firmware_explore) - Browser patcher that adds step chance, conditions and ratchets to your own copy of the 2.0.1.6 update. (Arturia > BeatStep and BeatStep Pro)
- [Big Beat Studio Telegram 101](https://github.com/TexasRADIO/telegram-101-fm1-firmware) - 101-style lead, acid bass and an 808 drum machine, played together in Band arrangements, with knob-motion recording and a browser installer. (M-VAVE > FM-1)
- [tracker-ce-mods](https://github.com/simoianni/tracker-ce-mods) - Polymeter, rotate, new chance conditions, live fill, song repeats and per-track MIDI in, on top of the Community Edition. Tracker, Tracker+ and Tracker Mini. (Polyend)
- [OpenTracker](https://github.com/sandlbn/polyend-tracker-re) - Clean-room replacement firmware with up to eighteen synth engines, most loaded from the SD card when a song uses them. (Polyend > Tracker)
- [track3r-os](https://github.com/trak3r-os/track3r-os) - Replacement OS written from scratch, with a record screen and loop recorder, that still opens projects from the stock firmware. (Polyend > Tracker)
- [Retrack](https://github.com/math0ne/retrack-tracker) - Four-track looper firmware with overdub, punch-in, undo and redo. Very beta. (Polyend > Tracker)
- [tracker-ff](https://github.com/sbialy/tracker-ff) - Community Edition fork that brings synth engines, synth plug-ins and polyphony to the original Tracker. (Polyend > Tracker)
- [o3-303](https://github.com/trak3r-os/o3-303) - Acid bass firmware: a 303-style voice, a step sequencer on the pads and a performance screen. (Polyend > Tracker)
- [DOOM for the Polyend Tracker](https://github.com/sandlbn/polyend-tracker-doom) - Doom as its own firmware, with the music sent out as MIDI. Bring your own game data. (Polyend > Tracker)
- [opentracker-synths](https://github.com/opentracker-fw/opentracker-synths) - Synth engine modules for OpenTracker 3. (Polyend > Tracker)
- [opentracker-fx](https://github.com/opentracker-fw/opentracker-fx) - Master effect modules for OpenTracker 3: chorus, tape, drive, lo-fi and echo. (Polyend > Tracker)
- [PNEM CE](https://github.com/P-N-E-M/tracker-ce) - Community Edition fork with a few workflow features. (Polyend > Tracker+)
- [Modular-Trackular](https://github.com/FatRodzianko/Modular-Trackular) - Mods applied as patches to your own copy of stock firmware 1.2.0, with reverse engineering notes. (Polyend > Tracker+)
- [Tracker+ Conditional Trigs](https://psygoo.github.io/TrackerPlus-CT-Web/) (external) - Browser builder for firmware with conditional trigs and weighted random slice playback. (Polyend > Tracker+)
- [open-field](https://github.com/LaP0573/open-field) - Mod loader for the OP-1 Field on OS 1.7.3: a browser page adds it to your own unit's firmware, and each feature is a pack file you copy onto the unit. (Teenage Engineering > OP-1 and OP-1 Field)

### Moved

- [play-files](https://github.com/AlexCharlton/play-files) - Parse Polyend Play projects in Rust. (from Polyend to Polyend > Play)
- [RETracker](https://github.com/patois/RETracker) - Reverse engineering framework that patches the Tracker firmware. (from Polyend to Polyend > Tracker)

### Changed

- [Big Beat Studio BB-37 Telegram 101](https://github.com/TexasRADIO/smk37-elite-firmware) - 101-style lead, acid bass and 808 drums, played together in Band arrangements, with knob-motion recording and a browser installer that picks the package for your model. (M-VAVE > SMK-37)

## 2026-11-23

### Added

- [h1](https://github.com/jakehandy/h1) - Sixteen instruments with animated screens, from lo-fi keys and FM to drum kits, with a loop recorder, step sequencer, arpeggiator, and USB audio and MIDI. (M-VAVE > FM-1)
- [fm1-base](https://github.com/charlesvestal/fm1-base) - Framework and template for new firmwares, with Bluetooth MIDI, WiFi, USB audio, a host simulator and a browser emulator. Beta. (M-VAVE > FM-1)
- [RemoteFM1](https://github.com/Quixotic7/RemoteFM1) - Turns the FM-1 into a panel for firmwares that run on a computer, phone or browser, so you can switch firmwares without reflashing. (M-VAVE > FM-1)
- [fm1-browser-simulator](https://github.com/jakehandy/fm1-browser-simulator) - Run any FM-1 firmware built as an .rfm1 file in the browser, with the screen, sound, keys, encoders and lights. (M-VAVE > FM-1)
- [FM1VST](https://github.com/Quixotic7/FM1VST) - Mac VST3, AU and standalone app that runs ChoralRoot, Felucca and Melodee from their own source, with the FM-1 panel as its editor. (M-VAVE > FM-1)
- [Mewcoder + Harmoniser](https://github.com/MiloMeowzers/mewcoder-smk37/tree/harmoniser) - Mewcoder with a three-voice harmoniser after the Eventide H949 and a harmony lane on each track, each on its own USB stem. (M-VAVE > SMK-37)

### Changed

- [Mewcoder](https://github.com/MiloMeowzers/mewcoder-smk37/tree/mewcoder) - SLOOP with a 20-channel vocoder after the Sennheiser VSM201, two routed USB audio inputs and a per-track beat repeat, released for the Elite. (M-VAVE > SMK-37, link updated)
- [SLOOP SMK-37](https://github.com/MiloMeowzers/mewcoder-smk37) - SLOOP with six USB audio stems to the DAW and punch-in effects on every stem. (M-VAVE > SMK-37, link updated)

## 2026-11-19

### Added

- [MiniMod](https://github.com/ioma8/mpc-minimod) - Small additions to the stock app, loaded from the SD card: AutoTrim, spectral chop, harmonic and percussive split, a live looper and MIDI keyboard playback in 16 Levels. (Akai > MPC Sample)
- [Pendel](https://github.com/hugelton/Pendel) - Felucca's sibling: three effect slots, amp and cabinet models, a nine-second tape looper, a metronome and a tuner, with a browser installer. (M-VAVE > Pocket AMP)
- [opz-firmware-notes](https://github.com/ioma8/opz-firmware-notes) - Reverse-engineering notes on the encrypted firmware update format, the factory plug tables and a write path through the updater that needs no key. (Teenage Engineering > OP-Z)

## 2026-11-18

### Added

- [Melodee for the MPC Sample](https://github.com/keremimo/melodee-sample) - 16-track groovebox that runs from the SD card in place of the stock app, with a plug-in host, sampling, stem separation, a song mode and a looper. (Akai > MPC Sample)
- [MPC Plaits](https://github.com/keremimo/mpc-vst-plaits) - Plaits as a plug-in for Melodee, with all 24 models, up to eight voices and a modulation matrix. Also modded MPC Live, One, X, Key and Force. (Akai > MPC Sample)
- [Melodee](https://github.com/keremimo/melodee) - Felucca-based synth and sequencer: four synth parts, four MIDI tracks and 64-section songs, with Bluetooth MIDI and a browser installer. (M-VAVE > FM-1)
- [Saadet](https://github.com/keremimo/saadet) - Two-part synth with six engines, from Prophet and FM6 to CZ-1, JUNO-106 and PPG, with Bluetooth MIDI and a browser editor. Also SMK-37, in beta. (M-VAVE > FM-1)
- [Onyx](https://github.com/keremimo/melodee-fx) - Guitar multi-effects firmware with eight reorderable slots, NAM amp captures, cabinet IRs, a tuner and a drum machine. Also the Donner Pocket AMP. No releases yet. (M-VAVE > Pocket AMP)

## 2026-11-17

### Added

- [M-Flasher](https://github.com/jvitkauskas/m-flasher) - Desktop app to back up, restore and install firmware and m-bootloader over USB, even when the firmware is broken. FM-1 (and Fame MiniFM) and SMK-37 Pro/Elite. (M-VAVE)
- [Mewcoder](https://github.com/MiloMeowzers/sloop-smk37/tree/mewcoder) - SLOOP with a 20-channel vocoder after the Sennheiser VSM201 and two routed USB audio inputs, released for the Elite. (M-VAVE > SMK-37)
- [SLOOP SMK-37](https://github.com/MiloMeowzers/sloop-smk37) - SLOOP with six USB audio stems to the DAW and punch-in effects on every stem. (M-VAVE > SMK-37)
- [Big Beat Studio BB-37](https://github.com/TexasRADIO/smk37-elite-firmware) - Firmware with a 101-style synth, a 303-style synth, a synthesized 808 and pad-launched arrangements, with a browser installer. (M-VAVE > SMK-37)
- [all8](https://github.com/victorvillena/all8) - Firmware patchers for the Argon8, Cobalt8 and Carbon8, including Iron: Carbon8 firmware with the other two models' oscillators and filters and a 2-part multitimbral mode. (Modal Electronics)
- [zoom-l6-hacks](https://github.com/derekstavis/zoom-l6-hacks) - Emulator that runs the stock firmware in a mixer UI, with a firmware unpacker and repacker, patches and a MIDI editor. Also L6max. (Zoom > LiveTrak L6)

### Removed

- [te-op1](https://github.com/jstnfst/te-op1) - OP-1 Field patch format notes and tool. (Teenage Engineering > OP-1 and OP-1 Field)

## 2026-11-09

### Added

- [elekloader Mod Shop](https://elekloader.github.io/shop/) (external) - Browser catalog that builds a custom OS from the mods you pick and your own stock OS file. (Elektron)
- [Sidecar](https://github.com/trigcondition/sidecar-expander) - Voice and effects expander on a Raspberry Pi 4 or 5, with OS mods that control it from the Rytm. MKII. (Elektron > Analog Rytm)
- [Big Beat Studio BB-BOB](https://thebigbeat.app/bb-bob/about/) (external) - Replacement FM-1 firmware with a Western swing tune generator and live controls for steel solos, fills and section changes. (M-VAVE > FM-1)
- [Compás](https://thebigbeat.app/compas/) (external) - FM-1 rhythm section for cumbia, salsa, merengue and bolero, with live section cues and TR-727 percussion. (M-VAVE > FM-1)

### Removed

- [Digidrum](https://github.com/soejrd/digidrum) - Machinedrum machines, starting with TRX. Mk1. (Elektron > Digitakt)
- [octamachine](https://github.com/repeat98/octamachine) - Research toward running the Machinedrum OS on the Octatrack. (Elektron > Octatrack)

### Moved

- [Digitakt II All-in-One](https://github.com/karigardarsson/digitakt-ii-research) - Windows tool that builds a custom OS from your own 1.17 file, with 25 Plaits models, DX7 banks and wave zoom. Beta. (from Elektron > Digitakt to Elektron > Digitakt II, reworded)
- [dt2-machine-lab](https://github.com/lalzart/dt2-machine-lab) - Build custom machines, including a Plaits port. (from Elektron > Digitakt to Elektron > Digitakt II, reworded)
- [digitakt2-perform](https://github.com/toonst/digitakt2-perform) - Faster perform kit toggle and kept track levels. (from Elektron > Digitakt to Elektron > Digitakt II, reworded)
- [DigiSplash-II](https://github.com/Fadedlimes/digisplash-ii) - Custom boot animations. (from Elektron > Digitakt to Elektron > Digitakt II, reworded)
- [digi-roll](https://github.com/zooloo303/digi-roll) - Browser piano roll over SysEx. Also Digitone II. (from Elektron > Digitakt to Elektron > Digitakt II, reworded)
- [digikit](https://github.com/m-dwyer/digikit) - Emulator and analysis tools. Also Digitone II. (from Elektron > Digitakt to Elektron > Digitakt II, reworded)
- [digitakt-ii-firmware-research](https://github.com/lalzart/digitakt-ii-firmware-research-public) - Architecture notes. (from Elektron > Digitakt to Elektron > Digitakt II, reworded)
- [Overtone](https://github.com/complex-ping/overtone) - Patcher for OS 1.12: new machines (SOPHIE, MACHINEDRUM, LOOP, THRU), per-track inserts, GROOVE timing editor. (from Elektron > Digitone to Elektron > Digitone II, reworded)
- [dn2_firmware_explore](https://github.com/angellinares/dn2_firmware_explore) - OS mods such as a fourth LFO, new arp modes and LFO waves, applied in the browser, plus rebuild tools. (from Elektron > Digitone to Elektron > Digitone II, reworded)
- [dn2-cfw](https://github.com/naturarum/dn2-cfw) - Research and tools, with a flanger on the DSP. (from Elektron > Digitone to Elektron > Digitone II, reworded)
- [FM-1 firmware catalog](https://fm1-editor.com/firmware/) (external) - Catalog of custom FM-1 firmwares, with installers and emulators. (from M-VAVE to M-VAVE > FM-1)
- [FM1 Manager](https://store.grandtree.art/FM1_Manager/) (external) - Browser installer for over 100 open source FM-1 firmwares, pulled from GitHub, over USB MIDI. (from M-VAVE to M-VAVE > FM-1)
- [SYSTEM OSCILLATOR](https://github.com/tracelistener/aira-modular-system-osc) - Custom firmware that puts the SYSTEM-1m oscillator waves on the AIRA Modular Scooper and Demora. (from Roland to Roland > AIRA Modular)
- [AIRA Switcher](https://github.com/tracelistener/aira-switcher) - Switch an AIRA Modular unit between Bitrazer, Demora, Torcido and Scooper. (from Roland to Roland > AIRA Modular)

### Changed

- [RD-6 Scatter](https://github.com/tracelistener/rd6-scatter) - RD-6 firmware with live Roll, Ratchet, Slice and Cut effects and playback directions, with a browser updater. Experimental. (Behringer)
- [elekloader](https://github.com/elekloader/elekloader) - Mod loader that builds a custom OS from your stock OS. Most current Elektron devices. (Elektron, link updated)
- [digi1_mods](https://github.com/gdeo607/digi1_mods) - Synth machines, LFO matrix, scope, tuner, EQ and polyphony. (Elektron > Digitakt)
- [digisophie](https://github.com/soejrd/digisophie) - Four-mode percussive synth machine. (Elektron > Digitakt)
- [digistring](https://github.com/Alez22/digistring) - Karplus-Strong plucked string machine. (Elektron > Digitakt)
- [DT-FM](https://github.com/mtalikka/DT-FM) - Four-operator FM machine. (Elektron > Digitakt)
- [digigrain](https://github.com/lucykowal/digigrain) - Granular playback machine. (Elektron > Digitakt)
- [digislicer](https://github.com/irpina/digislicer) - Slice machine with auto-slicing. (Elektron > Digitakt)
- [digineighbor](https://github.com/irpina/digineighbor) - Neighbor machine that plays another track's audio. (Elektron > Digitakt)
- [DigiFilter](https://github.com/DigiAlchemydsp/DigiFilter) - Extra filter modes: BP, BP2, COMB, TRASH. (Elektron > Digitakt)
- [digirta](https://github.com/Alez22/digirta) - Octave-band analyzer. (Elektron > Digitakt)
- [digihealth](https://github.com/irpina/digihealth) - Lower DSP load and a system info readout. Also Digitone. (Elektron > Digitakt)
- [DigiCandy](https://github.com/DigiAlchemydsp/DigiCandy) - Full-screen image overlay on a key combo. (Elektron > Digitakt)
- [digitables](https://github.com/irpina/digitables) - M8-style pitch tables with an editor. (Elektron > Digitone)
- [Tone+FX](https://github.com/DigiAlchemydsp/Tone-FX) - Master effects: ring mod, EQ, lo-fi, wavefolder. (Elektron > Digitone)
- [DigiCosm](https://github.com/irpina/digicosm) - Microcosm-style effects for the inputs. (Elektron > Digitone)
- [DigiChroma](https://github.com/irpina/digichroma) - Chroma Console-style effects for the inputs. (Elektron > Digitone)
- [FM1 Open](https://github.com/m-vave/fm1_open) - Official open source firmware and SDK: eight tracks and six sound engines. The sound engine ships as a binary. (M-VAVE > FM-1)
- [BRIBELUGE](https://github.com/thisisbribery/deluge-bribes-v1) - Community firmware fork with drum synth engines, a 303 voice, a mono sequencer, stumble swing and autofill. Experimental. (Synthstrom)
- [OP-XY-MNMD](https://github.com/mmockett/OP-XY-MNMD) - Machinedrum and Monomachine engines written from scratch on the Open-XY SDK. Experimental. (Teenage Engineering > OP-XY)
- [zoom-l6-firmware](https://github.com/thade/zoom-l6-firmware) - Puts your last four takes on the sound pads for overdubbing and adds a switchable stereo AUX send, with a browser patcher. Not for the L6max. (Zoom > LiveTrak L6)
- [Hacktronauts](https://hacktronauts.com) (external) - Forum for hacking, modding and building music hardware. (Communities)
- [Elektronmods](https://elektronmods.com) (external) - Forum and catalog of Elektron mods. (Communities)
- [ElektronMods subreddit](https://reddit.com/r/elektronmods) (external) - Subreddit for Elektron mods. (Communities)
- [lines](https://llllllll.co) (external) - Forum for music, art and open source tools. (Communities)

## 2026-11-06

### Added

- [CHOPPAH](https://github.com/profikid/fm1-break-choppah) - Amen break chopper with eight breaks, sixteen slices each, and a four-slot FX chain. (M-VAVE > FM-1)

### Changed

- [Seal Eggs](https://github.com/thisisbribery/SealEggs_v1) - Browser tool that adds reverse, doppler, granular, micro-loop and tone mods to your own Sealegs 1.3.5.0 firmware. (Intellijel)

## 2026-11-03

### Added

- [Overtone](https://github.com/complex-ping/overtone) - Patcher for OS 1.12: new machines (SOPHIE, MACHINEDRUM, LOOP, THRU), per-track inserts, GROOVE timing editor. Digitone II. (Elektron > Digitone)
- [Synfact](https://synfact.app) (external) - Builds custom firmware and mods for the Syntakt from your own stock OS file. (Elektron > Syntakt)
- [Big Beat Studio BB1](https://github.com/TexasRADIO/bb1-firmware) - Felucca-based rhythm firmware with two drum layers, acid bass, echo, spring reverb and a song arranger. (M-VAVE > FM-1)
- [Elixir](https://github.com/dmajka/elixir) - Erica Synths LXR-02 drum synth port. (M-VAVE > FM-1)
- [subharmonicon-extended-firmware](https://github.com/brandon-tallent/subharmonicon-extended-firmware) - Extended firmware for the Subharmonicon. (Moog)
- [tracker-ce](https://github.com/polyend/tracker-ce) - Official open source Community Edition firmware for all Tracker models. (Polyend)
- [OP-FREE](https://github.com/mutlisensor/op-free) - Community synth and effect engines installed over USB as user plugs, with an SDK, a simulator and firmware research notes. (Teenage Engineering > OP-Z)
- [zoom-ms-zdl-effects-pack](https://github.com/matujuice/zoom-ms-zdl-effects-pack) - Seventeen custom effects with source code, made for synths and drum machines. Tested on MS-60B. (Zoom > MultiStomp)
- [bitbox-micro-fw-patch](https://github.com/modularpatcher/bitbox-micro-fw-patch) - Patcher that extends MIDI and adds new features to the Bitbox Micro. (1010music)
- [Bitbox MkII browser patcher](https://github.com/vwal/bitbox-mkii-patcher) - Browser patcher that adds workflow features to the Bitbox MkII. (1010music)

## 2026-10-28

### Added

- [push-hack-keyboard-visualizer](https://github.com/federico-pepe/push-hack-keyboard-visualizer) - Piano keyboard on the Push screen, from the notes Live sounds. (Ableton > Push 3 Standalone)
- [push-hack-automation](https://github.com/federico-pepe/push-hack-automation) - LFO-style MIDI CC automation sequencer. (Ableton > Push 3 Standalone)
- [push-mixxx-mode](https://github.com/itsrave/push-mixxx-mode) - DJ with Mixxx on the Push, with two decks and a skin on the Push screen. (Ableton > Push 3 Standalone)
- [push-random-preset](https://github.com/itsrave/push-random-preset) - Shift chords that load a random preset or drum kit on the selected track. (Ableton > Push 3 Standalone)
- [Push Tethered App](https://github.com/federico-pepe/push-tethered-app) - Desktop app that runs a tethered Push 2 or Push 3: display, pads, buttons, encoders and LEDs. (Ableton > Push 2 and Push 3 Controller)
- [pta-module-bcaseq](https://github.com/federico-pepe/pta-module-bcaseq) - BCA Seq: multi-layout MIDI step sequencer module. (Ableton > Push 2 and Push 3 Controller)
- [pta-module-gridseq](https://github.com/federico-pepe/pta-module-gridseq) - GridSeq: multitrack step sequencer module. (Ableton > Push 2 and Push 3 Controller)
- [pta-module-knobs](https://github.com/federico-pepe/pta-module-knobs) - Node.js process module example. (Ableton > Push 2 and Push 3 Controller)
- [Opus](https://github.com/LizardMan245/opus) - Plugin manager firmware for the original OP-1: a small core, with each synth, effect and feature a file you copy onto the disk. (Teenage Engineering > OP-1 and OP-1 Field)
- [Hundekraft](https://github.com/Hundekraft/op1-workshop) - Browser firmware builder for the original OP-1: pick synths, effects and tools, including op1r ports, and build locally. (Teenage Engineering > OP-1 and OP-1 Field)
- [op1-mod-registry](https://github.com/LizardMan245/op1-mod-registry) - Registry of the names and numbers each OP-1 mod adds, so mods and their sounds don't clash. (Teenage Engineering > OP-1 and OP-1 Field)

## 2026-10-27

### Added

- [Mutable Dreams](https://github.com/kidbee85-beep/mutable-dreams) - Six-track generative firmware with twelve engines, Biomes, user banks and a browser instrument and editor. (M-VAVE > FM-1)
- [OP-XY-MNMD](https://github.com/mmockett/OP-XY-MNMD) - Elektron Machinedrum and Monomachine engines written from scratch on the Open-XY SDK: four drum kits and the Monomachine machines as separate engines. Experimental. (Teenage Engineering > OP-XY)

## 2026-10-26

### Added

- [lxr-desktop-app](https://github.com/erica-synths/lxr-desktop-app) - Official open source firmware release. (Erica Synths > LXR-02)
- [openelixir-02](https://github.com/tunefish777/openelixir-02) - Fork of the open sourced firmware that aims to improve existing features and fix bugs. (Erica Synths > LXR-02)
- [Seal Eggs](https://github.com/thisisbribery/SealEggs_v1) - Browser tool that adds reverse, doppler, granular and tone mods to your own Sealegs 1.3.5.0 firmware. (Intellijel)
- [STOLPERBEATS ULTRA](https://github.com/thisisbribery/stolperbeats-ultra-v1) - Browser flasher that adds alt swing tables, ratchets, MIDI pitch per step and a fill mode to your own Stolperbeats 163 firmware. (Making Sound Machines)
- [Stolperbeats Visualiser](https://github.com/thisisbribery/stolperbeats_v2) - Browser emulator that shows each Timing, edits pattern bank files and creates your own swing tables. (Making Sound Machines)
- [BRIBELUGE](https://github.com/thisisbribery/deluge-bribes-v1) - Community firmware fork with drum synth engines (LXR-02, Cycles style, GIN), a 303 voice, a mono sequencer, stumble swing and autofill. Experimental. (Synthstrom)
- [reface-dx-firmware](https://github.com/thade/reface-dx-firmware) - Custom firmware that adds a FUNCTION menu switch to stop the MIDI clock it sends, with a browser patcher. reface DX. (Yamaha)
- [zoom-l6-firmware](https://github.com/thade/zoom-l6-firmware) - Custom firmware that puts your last four takes on the sound pads for overdubbing and adds a switchable stereo AUX send, with a browser patcher. Original L6, not the L6max. (Zoom > LiveTrak L6)

### Removed

- [OpenSP](https://opensp.fyi/) (external) - Firmware modding project and notes. (Roland > SP-404MKII)

## 2026-10-23

### Added

- [Digitakt II All-in-One](https://github.com/karigardarsson/digitakt-ii-research) - Windows tool that builds a custom OS from your own 1.17 file, with 25 Plaits models, DX7 banks and wave zoom. Digitakt II. Beta. (Elektron > Digitakt)
- [Syntakt MAX](https://github.com/karigardarsson/Synthack-OS/releases/tag/syntakt-max-v1.0) - Windows tool that builds SyntHack OS plus a Deja Vu LFO and a 31-wave SY CHORD bank from your own 1.41 file. Experimental. (Elektron > Syntakt)
- [Open-XY](https://github.com/etcetc000/open-xy) - SDK and browser builder that adds C++ synth and effect machines to your own stock OS. Experimental. (Teenage Engineering > OP-XY)

## 2026-10-20

### Added

- [RD-6 Scatter](https://github.com/tracelistener/rd6-scatter) - RD-6 firmware with live Roll, Ratchet, Slice and Cut effects, playback directions and a mute and roll mode, installed from a browser updater. Experimental. (Behringer)
- [FM1 Manager](https://store.grandtree.art/FM1_Manager/) (external) - Browser installer for over 100 open source FM-1 firmwares, pulled from GitHub, over USB MIDI. (M-VAVE)

## 2026-10-17

### Added

- [SyntHack OS](https://github.com/Angelo-politek/Synthack-OS) - Modular Syntakt firmware patches adding a master compressor, beat repeat, extra send effects and readable parameter values. (Elektron > Syntakt)

## 2026-10-16

### Added

- [FM1 Open](https://github.com/m-vave/fm1_open) - Official open source firmware and SDK from M-VAVE: eight tracks, six sound engines, GPLv3 with an SDK linking exception. The sound engine ships as a binary. (M-VAVE > FM-1)
- [FM1 Workbench](https://open.m-vave.com/fm1-workbench) (external) - Official browser editor and flasher over USB MIDI, with a simulator and a way back to the stock firmware. (M-VAVE > FM-1)
- [M-VAVE forum](https://forum.m-vave.com/) (external) - Official forum. (Communities)

### Removed

- [DOOMos +SYNTHS](https://github.com/TTplugs/sp404mk2-synth) - Polyphonic synth engine, built on DOOM OS. (Roland > SP-404MKII)
- [Unofficial Elektron Hacking Wiki](https://github.com/amorgan101010/unofficial-elektron-hacking-wiki) - Elektron firmware hacks and emulators. (Related lists)

### Changed

- [ems-octakit](https://github.com/LyingDalai/ems-octakit) - 256 kits per project instead of 4 parts per bank. (Elektron > Octatrack, link updated)

## 2026-10-15

### Added

- [Supermodel Edition](https://github.com/AveyCole/Modded-Cycles) - Modded-Cycles fork with a 909-style kit, wavetable machine, scale sequence generator, chord keys and a second LFO. (Elektron > Model:Cycles)
- [ElektronMods subreddit](https://reddit.com/r/elektronmods) - Subreddit for Elektron mods. (Communities)

## 2026-10-14

### Added

- [MPC-LiveXplore](https://github.com/TheKikGen/MPC-LiveXplore) - SSH and bootstrap images, hacks and a wiki for MPC and Force units. (Akai > MPC Live, One, X, Key and Force)
- [MockbaMod](https://github.com/MockbaTheBorg/MockbaMod) - Force mod that runs on the factory firmware, with add-ons and apps from the SD card. (Akai > MPC Live, One, X, Key and Force)
- [MPC-Force-SSH-Firmwares](https://github.com/bonsaipanda/MPC-Force-SSH-Firmwares) - Official MPC and Force firmware with SSH and mouse control enabled. (Akai > MPC Live, One, X, Key and Force)
- [Korg-SQ-64-Emulator](https://github.com/aleph-void/Korg-SQ-64-Emulator) - Browser-based WebAssembly emulator for custom firmware. Bring your own firmware image. (Korg > SQ-64)
- [MAKU](https://github.com/okumurari2/maku) - Always-on ambience machine. (M-VAVE > FM-1)
- [Rainbow mode](https://github.com/joshbartlettband-web/felucca-rainbow) - Felucca fork: a music toy for kids with colour-coded notes. (M-VAVE > FM-1)
- [GHOULBOX](https://github.com/jasonpersinger/ghoulbox-fm1-dungeon-synth) - Dungeon synth with drones and a hurdy-gurdy crank. (M-VAVE > FM-1)
- [ChoralRoot](https://github.com/Quixotic7/ChoralRootFM1) - Chord instrument with strum, arpeggio and pattern modes. (M-VAVE > FM-1)
- [Polly](https://github.com/charlesvestal/fm1-polly) - QY70-style arranger: a General MIDI band follows the chords you play. (M-VAVE > FM-1)
- [winampFM](https://github.com/hericdk/winampFM) - Synth groovebox in the look of Winamp 2.x, based on SLOOP. (M-VAVE > FM-1)
- [X0X for the SMK-37](https://github.com/genkigenki/fm1-x0x/tree/smk37) - X0X port: 909, 808 and two 303s. (M-VAVE > SMK-37)
- [FoMni for the SMK-37](https://github.com/genkigenki/fm1-fomni/tree/smk37) - FoMni port: chords on the keys, the pads as the strum plate. (M-VAVE > SMK-37)
- [RAINBOW37](https://github.com/genkigenki/RAINBOW37) - Rainbow mode port: the music toy for kids, notes lit on the pads. (M-VAVE > SMK-37)
- [GHOULBOX for the SMK-37](https://github.com/genkigenki/Felucca/tree/ghoulbox-smk37) - GHOULBOX port: dungeon synth with fader banks. (M-VAVE > SMK-37)
- [ChoralRoot for the SMK-37](https://github.com/genkigenki/ChoralRootFM1/tree/smk37) - ChoralRoot port: the chord functions on the pads, all 37 keys play. (M-VAVE > SMK-37)
- [ORBIT for the SMK-37](https://github.com/genkigenki/orbit/tree/smk37) - ORBIT port: groovebox with an event tape. (M-VAVE > SMK-37)
- [AMB-1 for the SMK-37](https://github.com/genkigenki/fm1-amb/tree/smk37) - AMB-1 port: generative ambient, bells on the pads. (M-VAVE > SMK-37)
- [Polly for the SMK-37](https://github.com/genkigenki/fm1-polly/tree/smk37) - Polly port: sections and progressions on the pads. (M-VAVE > SMK-37)
- [winampFM for the SMK-37](https://github.com/genkigenki/winampFM/tree/smk37) - winampFM port: the loop on the pads in each track's colour. (M-VAVE > SMK-37)
- [Circuit Extended](https://github.com/tracelistener/tracelistener-circuit-extended) - Custom firmware with Scale Follow, sample start, distortion type and a filter LFO. (Novation > Circuit)
- [LP-Firmware-Utility](https://github.com/mat1jaczyyy/LP-Firmware-Utility) - Web tool to update and patch Launchpad firmware, with custom palettes. (Novation > Launchpad)
- [SYSTEM OSCILLATOR](https://github.com/tracelistener/aira-modular-system-osc) - Custom firmware that puts the SYSTEM-1m oscillator waves on the AIRA Modular Scooper and Demora. (Roland)
- [Tallfree](https://github.com/Mudb0y/tallfree) - Screen reader firmware that speaks menus, settings and sample names. (Roland > SP-404MKII)
- [PX-RE](https://github.com/water-feature/PX-RE) - Patcher for the official OS with bug fixes and sample window changes, plus a larger SSD guide. Prophet X. (Sequential)
- [Tenori-on firmware](https://www.pika.blue/categories/tenori-on/) (external) - Over 40 new features: per-layer effects, splits, pitch bend, a grid mode for norns and more. Tenori-on. (Yamaha)
- [stomphacks](https://github.com/thammer/stomphacks) - Toolchain to build your own effects in C, with routing effects. MS Plus series. (Zoom > MultiStomp)
- [ZoomMultistompZDL](https://github.com/themanro/ZoomMultistompZDL) - Custom effects, NAM and IR loaders and a browser patch editor. Original MS series. (Zoom > MultiStomp)
- [MIDISTOMP](https://github.com/matujuice/zoom-ms-midistomp) - Custom firmware that adds MIDI CC, program change, MIDI clock and a tempo screen. MS-50G and MS-60B. (Zoom > MultiStomp)

### Removed

- [minibrute-editor](https://github.com/HelgeSverre/minibrute-editor) - Web editor for the MiniBrute. (Arturia > MicroBrute and MiniBrute)
- [X0X37](https://github.com/genkigenki/X0X37) - X0X port: 909, 808 and two 303s. (M-VAVE > SMK-37)
- [FoMni37](https://github.com/genkigenki/FoMni37) - FoMni port: Omnichord-style chord harp. (M-VAVE > SMK-37)

### Changed

- [dn2_firmware_explore](https://github.com/angellinares/dn2_firmware_explore) - OS mods such as a fourth LFO, new arp modes and LFO waves, applied in the browser, plus rebuild tools. Digitone II. (Elektron > Digitone)
- [SMK-37 firmwares](https://genkigenki.github.io/smk37/) (external) - Browser installer for the SMK-37 firmwares below, and the way back to the stock firmware. (M-VAVE > SMK-37)
- [Snoop37](https://github.com/genkigenki/sloop-fm1/tree/snoop37) - SLOOP port: four-track live groovebox. (M-VAVE > SMK-37, link updated)
- [fm1-to-smk37](https://github.com/genkigenki/fm1-to-smk37) - Guide and tools to port FM-1 firmwares to the SMK-37, and back. (M-VAVE > SMK-37, link updated)

## 2026-10-13

### Added

- [hj Firmware](https://github.com/hj-oja/vdcf) - Trig conditions, ghost notes, longer swing and bug fixes for the Volca Drum. Modified Korg 1.14. (Korg > Volca)
- [Pajen Volca FM firmware](https://drolez.com/blog/music/korg-volca-fm-firmware-update.php) (external) - MIDI velocity, SysEx patch transfer, program changes and LFO fixes. Modified Korg firmware, 1.09. (Korg > Volca)
- [Pajen Volca Sample firmware](https://ranzee.com/volca-sample-unofficial-firmware/) (external) - Polyphony, probability, chromatic play and extra reverbs. Modified Korg firmware, Beta 7. (Korg > Volca)
- [JIANT FM](https://github.com/juanjiant-bit/JIANT) - Felucca fork for live play and whole songs, with a browser emulator and installer. (M-VAVE > FM-1)
- [Fart Machine One](https://github.com/adamcharleswilsonmusic-code/Fart-Machine-One) - Eleven farts, reverb, delay and a 16-step sequencer. (M-VAVE > FM-1)
- [SMK-37 firmwares](https://genkigenki.github.io/smk37/) (external) - Browser installer for the SMK-37 ports below, and the way back to the stock firmware. (M-VAVE > SMK-37)
- [Makkuro37](https://github.com/genkigenki/Makkuro37) - Microtonal drone synth. (M-VAVE > SMK-37)
- [Snoop37](https://github.com/genkigenki/Snoop37) - SLOOP port: four-track live groovebox. (M-VAVE > SMK-37)
- [X0X37](https://github.com/genkigenki/X0X37) - X0X port: 909, 808 and two 303s. (M-VAVE > SMK-37)
- [FoMni37](https://github.com/genkigenki/FoMni37) - FoMni port: Omnichord-style chord harp. (M-VAVE > SMK-37)
- [MAKU37](https://github.com/genkigenki/MAKU37) - MAKU port: always-on ambience machine. (M-VAVE > SMK-37)
- [fm1-to-smk37](https://genkigenki.github.io/smk37/kit.html) (external) - Guide and tools to port FM-1 firmwares to the SMK-37. (M-VAVE > SMK-37)
- [mod_pr4x1s](https://sp1200.pr4x1s.fm/) (external) - Two-line segment screen, count-in, pad output readout and undo. Builds from your own 1.04 firmware and runs from memory. (Rossum Electro-Music > SP-1200)

### Changed

- [SuperFreaker](https://freakierfirmware.com/microfreak/) (external) - Patcher that adds effects, controls and shortcuts to your own firmware. (Arturia > MicroFreak and MiniFreak)
- [FM-1 firmware catalog](https://fm1-editor.com/firmware/) (external) - Catalog of custom FM-1 firmwares, with installers and emulators. (M-VAVE)
- [Baud Girl FM-1+VA](https://baudgirl.com/work/FM-1+VA) (external) - Virtual analog engine with four knobs on every screen. (M-VAVE > FM-1)
- [Groove OS](https://www.groove-os.com/) (external) - Eight-track groovebox with effects on every track. Paid. (M-VAVE > FM-1)
- [Baud Girl SMK-37+VA](https://baudgirl.com/work/SMK-37+VA) (external) - Virtual analog engine for the SMK-37 Pro, Elite and clones. (M-VAVE > SMK-37)
- [OpenSP](https://opensp.fyi/) (external) - Firmware modding project and notes. (Roland > SP-404MKII)
- [Deluge Community](https://delugecommunity.com/) (external) - Downloads, docs and developer guides. (Synthstrom)
- [op1.fun](https://op1.fun) (external) - Patch sharing site with a drum kit builder. (Teenage Engineering > OP-1 and OP-1 Field)

## 2026-10-12

The list started with 263 entries.
