# Emusyne

**Emusyne** is a multi-system emulator focused on accuracy, low-level emulation and debugging, with cores from
the COSMAC VIP to the original Xbox. It runs on macOS (Apple Silicon), Windows and Linux. (It used to be called JSMooCh.)

<img src="https://raw.githubusercontent.com/raddad772/emusyne/main/images/gba1.png" height="160" alt="Game Boy Advance">
<img src="https://raw.githubusercontent.com/raddad772/emusyne/main/images/gen1.png" height="160" alt="Genesis">
<img src="https://raw.githubusercontent.com/raddad772/emusyne/main/images/ps1_1.png" height="160" alt="PlayStation">
<img src="https://raw.githubusercontent.com/raddad772/emusyne/main/images/tg1.png" height="160" alt="TurboGrafx-16">
<img src="https://raw.githubusercontent.com/raddad772/emusyne/main/images/sms1.png" height="160" alt="Master System">
<img src="https://raw.githubusercontent.com/raddad772/emusyne/main/images/nes1.png" height="160" alt="NES">

## Get started

- **Play:** ready-made downloads are coming soon. Until then, build it yourself, below.
- **Build it:** [Building Emusyne](Building), with step-by-step pages for [macOS](Building-on-macOS),
  [Windows](Building-on-Windows) and [Linux](Building-on-Linux).
- **Xbox setup:** see [README-XBOX.txt](https://github.com/raddad772/emusyne/blob/main/docs/README-XBOX.txt).
  You mostly need the BIOS; you can convert a xemu hard disk or let Emusyne create a fresh one.
- **Xbox peripherals:** [Light Gun](Light-Gun) (also Dreamcast), [Microphone](Microphone) (karaoke games and the Communicator),
  [Real Steel Battalion Controller](Real-Steel-Battalion-Controller).
- **Found a problem?** [Open an issue](https://github.com/raddad772/emusyne/issues).

The GUI has two faces: a console-style one (the default, RetroArch-like) for playing, and the full GUI with the
advanced debugging and configuration. Builds can also leave cores out, down to a single system.

## Systems

★ marks the cores recommended for actual play rather than curiosity. Percentages come from automated
compatibility runs: the first is how many games boot, the one in brackets how many were nudged into gameplay by
automated button mashing.

| System | Status |
|---|---|
| Apple IIe | Boots to BASIC, with disk drive support; Oregon Trail plays well. Mockingboard is coming. |
| Atari 2600 | Some games play. Not a strong core yet. |
| ★ Casio PV-1000 | Works with all games. |
| Commodore 64 | Boots to BASIC and runs a few .prg games; much of the hardware isn't emulated yet. |
| ★ COSMAC VIP / CHIP-8 | Works great, and sideloads CHIP-8 programs. |
| ★ Dreamcast | Fairly fast and fairly accurate on every platform; tested on 128 games. |
| Galaksija | The 1980s Yugoslavian microcomputer boots and displays properly. No tape support yet. |
| ★ Game Boy / Color | 93.5% DMG (57.5% play), 95.1% GBC (69.5% play). |
| ★ Game Boy Advance | 99.3% (93% play). No sun sensor. |
| ★ Genesis / Mega Drive / 32X | 97.9% (75.1% play), and every commercial 32X game runs. Likely the most accurate low-level CPU and video timing available. |
| IBM PC (8086 to 486) | Accurate and decent, but setup is poorly documented so far. |
| ★ PC (Pentium to Pentium III) | Windows 98SE, with hardware-accelerated Glide and GeForce 3. Tested with Deus Ex, Turok and System Shock 2. |
| Mac Classic / Quadra 700 | Boots Doom. Making a compatible hard disk needs external tools. |
| ★ Xbox | Low-level emulation of the whole machine. Every tested game runs at 150%+ speed on a MacBook Air M4 and a 15 W Ryzen laptop, and at 100%+ on a Steam Deck. |
| ★ NES | Good compatibility, with sound and save states. MMC5 is incomplete. |
| ★ Nintendo DS | Roughly 40-60% of the library plays fine; rendering still has inaccuracies. At your own peril. |
| ★ Neo Geo AES | Plays many games; sound is a work in progress. Single-file Geolith ROMs only. |
| ★ Neo Geo Pocket / Color | Seemingly plays every game. |
| ★ Master System / Game Gear / SG-1000 | 100% SMS (89.9% in game), 93.2% GG (69.8% play). |
| ★ PlayStation | All 114 tested games work well. |
| Super NES | 99.2% boot and render; no enhancement chips yet. |
| ★ TurboGrafx-16 / SuperGrafx / CD | 93.7% (68.8% play) for HuCards, with the lowest-level timing of any TG-16 emulator whose source the author has seen (some of it is educated guesses). CD compatibility isn't measured yet. |
| ZX Spectrum | Most .tap games play, with fast-load turned on automatically. |

On a MacBook Air M4, the NDS runs at about 150-200 FPS, the Genesis at about 270 and the GBA at about 700. The
PC core often reaches 1-2 GHz of guest speed when uncapped.

And yes, it runs DOOM: on the GBA, PlayStation, 32X, PC, Mac Quadra and Xbox.

## More

- [The README](https://github.com/raddad772/emusyne) has the project's history and each core's notes and known
  issues.
- [A note on AI use](https://raddad772.github.io/2026/09/28/stance_on_ai_and_emusyne.html) in this project.
- License: PolyForm Noncommercial 1.0.0; see [LICENSE](https://github.com/raddad772/emusyne/blob/main/LICENSE).
