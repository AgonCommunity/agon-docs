# Software for the Agon platform
Please note that this list is far from exhaustive. If you have a project that you would like to add to this list, poftease submit a pull request.

- [Distributions](#distributions)
- [Editors](#editors)
- [Emulators](#emulators)
- [Firmware](#firmware)
- [Games](#games)
- [Graphical demos](#graphical-demos)
- [Graphics](#graphics)
- [Libraries and sample code](#libraries-and-sample-code)
- [Network](#network)
- [Operating systems](#operating-systems)
- [Simulation](#simulation)
- [Software Development](#software-development)
- [Sound](#sound)
- [Utilities](#utilities)

## Distributions

[Popup MOS](https://github.com/AgonCommunity/popup-mos)<br>
A batteries-included SDCard template for the Agon platform, with BASIC interpreters, development tools, fonts, demos and games.

## Editors

[aed](https://github.com/avalonbits/aed)<br>
A text editor with screen navigation inspired by various text editors (notepad / nano / kate / vim) 

[nano](https://github.com/lennart-benschop/agon-utilities#nano)<br>
A text editor with familiar nano shortcuts for searching, cutting and pasting text.

[ne](https://github.com/lennart-benschop/agon-utilities#ne)<br>
An extended editor with largely the same functionality as nano. Edit large text files with nano-style controls without specifying a buffer address.

[vi](https://github.com/tomm/toms-agon-experiments/tree/main/vi)<br>
A port of BusyBox vi that brings modal editing to the MOS command line.

## Emulators

[Fab Agon Emulator](https://github.com/tomm/fab-agon-emulator)<br>
Run Agon Light, Light 2 and Console8 software on a desktop computer using SDL.

## Firmware

### Community Edition
[Agon MOS (Community)](https://github.com/AgonCommunity/agon-mos)<br>
The currently most up-to-date community version of MOS for the Agon family

[Agon VDP (Community)](https://github.com/AgonPlatform/agon-vdp)<br>
Community ESP32 firmware for graphics, sound and input, including support for buffers and programmable fonts.

### Legacy Quark Edition
[Agon MOS (Quark)](https://github.com/breakintoprogram/agon-mos)<br>
Part of the official Quark firmware for the Agon series of microcomputers

[Agon VDP (Quark)](https://github.com/breakintoprogram/agon-vdp)<br>
Part of the official Quark firmware for the Agon series of microcomputers

### Electron Edition
[AgonElectron](https://github.com/S0urceror/AgonElectron/tree/main)<br>
Switch between Electron and Quark using paired firmware images for the eZ80 and ESP32.

[Agon Electron HAL](https://github.com/S0urceror/AgonElectronHAL)<br>
The Agon Electron Hardware Abstraction Layer will provide virtual hardware abstractions in the ESP32 'governor' that the EZ80 retro chip can talk to

### VGA driver
[VGA-EZ80](https://github.com/tomm/vga-ez80)<br>
An experimental driver that generates a VGA signal directly from eZ80 GPIO pins and scrolls a framebuffer.

## Games

[2048](https://github.com/sijnstra/agon-projects/tree/main/2048)<br>
Slide and merge numbered tiles in this native Agon port of the CP/M terminal game.

[3D Maze](https://github.com/richardturnnidge/3dmaze)<br>
Explore a maze in first person using a simulated 3D view drawn by Z80 assembly routines.

[3D Tic-Tac-Toe](https://github.com/tonedef71/agon-3dttt)<br>
Line up three marks in a cube, play against the computer or reverse the goal in avoidance mode.

[AgCadia](https://peteshobby.itch.io/agcadia)<br>
A wave-based space shooter inspired by Arcadia on the ZX Spectrum.

[Agon Invaders](https://github.com/lperry65/agon-invaders)<br>
A free game for the Agon Platform, by Lee Perry, in the style of the 1978 arcade game Space Invaders

[AgonLight Game Library](https://github.com/eightbitswide/AgonLight-Game-Library)<br>
BBC Micro and Electron games converted for Agon Light and Console8, including Grand Prix.

[Agon Light Invaders](https://github.com/pgregory/agon-light-invaders)<br>
Defend the screen against rows of descending aliens in this Space Invaders adaptation.

[Agon Light Text Adventures](https://github.com/The-8bit-Noob/Agon_Light_Text_Adventures)<br>
A collection of ported adventures with the extra data files some games need alongside their BASIC programs.

[Agonoids](https://github.com/to-pse/agonoids)<br>
Vector-style arcade space game for the Agon platform

[AgonZone](https://github.com/to-pse/agonzone)<br>
Drive a tank across a wireframe battlefield in this Battlezone-inspired game for Console8.

[Akalabeth](https://github.com/sijnstra/Akalabeth)<br>
Explore dungeons in a BBC BASIC conversion of World of Doom, the precursor to Ultima.

[Amines](https://github.com/sijnstra/agdev-projects/tree/main/mines)<br>
Use number clues to flag hidden mines, displayed with custom characters in this C port of Minefield.

[Chain Reaction](https://github.com/james7780/AgonLight-Chain-Reaction)<br>
Play against a friend or the computer in a BBC BASIC conversion of the Atari ST strategy game from COMPUTE! magazine.

[Chuckie Egg](https://github.com/xianpinder/AgonChuckieEgg)<br>
Collect eggs and dodge birds in an assembly rewrite with joystick controls and sound.

[Cybernoid](https://github.com/xianpinder/Agon-Cybernoid)<br>
Pilot a spacecraft through enemy defences in a port of the ZX Spectrum game for Agon Light and Console8.

[Dans la prison hantée](https://mokona78.itch.io/dans-la-prison-hante)<br>
Search a haunted prison for hidden treasure while avoiding its ghosts.

[Death House](https://github.com/tonedef71/agon-death-house)<br>
A BBC BASIC adaptation of Mark S. Boucher’s Commodore 64 horror text adventure.

[Desolate](https://github.com/lovejoy777/Desolate)<br>
An Agon Light 2 port of the TI calculator adventure, based on the ZX Spectrum conversion.

[Diamond Quest](https://github.com/richardturnnidge/diamond)<br>
Collect diamonds in a game built to demonstrate eZ80 assembly programming on the Agon Light.

[Draegerman](https://github.com/8BitVino/draegerman)<br>
Blast passages with dynamite to rescue trapped miners and collect gems underground.

[Drug Wars](https://github.com/oldpatientsea/DRUG-WARS-for-the-Agon-Light)<br>
Trade goods across neighbourhoods and pay off your debt in a BBC BASIC adaptation of the DOS game.

[ELIZA](https://github.com/blufftek/agon-console8-basic/tree/main/ELIZA)<br>
Type messages to a simulated therapist in this BASIC adaptation of the early conversational program.

[Escape the Mansion](https://github.com/richardturnnidge/adventure)<br>
Navigate a multi-room graphical adventure with the keyboard, joystick or Wii Nunchuk.

[Eternal Castle](https://github.com/julian-rose/Eternal-Castle-adventure-for-Agon)<br>
A Scott Adams-style text adventure that accepts commands of up to five words.

[FlAgon](https://github.com/sijnstra/agdev-projects/tree/main/flagon)<br>
Guide a bird through gaps in the obstacles in this graphical adaptation of an ASCII game.

[Foggy’s Quest](https://github.com/xianpinder/Agon/tree/main/Foggy)<br>
Help a stranded tourist find crystals, a splicer and his ship by solving puzzles across an alien dimension.

[FSUDOKU](https://github.com/theflynn49/fsudoku)<br>
Sudoku game app for Agon Light

[Game of Life](https://github.com/craiglp/agon-life)<br>
Watch cells live and die under Conway’s rules in a version adapted from the Amstrad CPC.

[Jotto 2020](https://github.com/tonedef71/agon-jotto-2020)<br>
Deduce a hidden word from successive guesses using clues inspired by Jotto and Mastermind.

[Lunar Lander](https://github.com/richardturnnidge/lunar_lander)<br>
Control your descent onto a lunar pad with the keyboard, joystick or Wii Nunchuk.

[Missile Command](https://github.com/richardturnnidge/missile_command)<br>
Agon interpretation of classic arcade game

[Moles](https://github.com/richardturnnidge/moles)<br>
Use the mouse to move a spade and whack as many moles as possible in 30 seconds.

[NOMIS](https://github.com/tonedef71/agon-nomis)<br>
Repeat increasingly long sequences of colours and sounds in a BBC BASIC memory game.

[Nonograms](https://github.com/robogeek42/nono_agonc)<br>
Picture logic puzzle game in which cells in a grid must be coloured or left blank to reveal a hidden picture

[Nova-Star](https://github.com/NicholasPratt/Nova-Star)<br>
Face a swarm of alien jellies in a sprite game developed entirely on an Agon Light 2.

[Nurples](https://github.com/bgates747/nurples)<br>
Fire lasers at enemies and turrets while keeping track of your ship’s fuel and shields.

[Oregon Trail](https://github.com/LuzrBum/Agon-OregonTrail)<br>
Manage supplies and travel decisions as you lead a wagon party west.

[Pac-Man](https://github.com/bgates747/pac-man)<br>
Clear the maze and evade four ghosts in an Agon Light 2 adaptation that preserves the arcade maze’s tile layout.

[Painter](https://github.com/robogeek42/painter)<br>
Trace the edges of boxes to colour them in this recreation of the BBC Micro arcade game.

[Pitman](https://github.com/xianpinder/Agon/tree/main/Pitman)<br>
Move rocks and clear a path through puzzle stages in this BBC BASIC port.

[Pizza Dash](https://github.com/NicholasPratt/Pizza-Dash)<br>
Race through a side-scrolling course in a sprite game written entirely on the Agon Light in BASIC.

[Realm](https://github.com/NicholasPratt/Realm)<br>
An adventure written for the 24-bit BBC BASIC interpreter, BBCBASIC24.

[Rokky](https://github.com/nihirash/Agon-rokky)<br>
Dig through levels and collect diamonds while avoiding falling rocks.

[Sargon Chess](https://github.com/sijnstra/agon-projects/tree/main/sargon)<br>
Play against Dan and Kathe Spracklen’s 1978 chess engine on the Agon.

[Slider](https://github.com/richardturnnidge/slider)<br>
Reassemble a picture by sliding scrambled tiles around a four-by-four grid.

[Snac-Snake](https://github.com/tonedef71/agon-snac-snake)<br>
Steer a growing snake towards food while avoiding its tail in this BBC BASIC variant.

[Sokoban](https://github.com/envenomator/agon-sokoban)<br>
Choose a level and push crates onto their targets without trapping them against walls.

[Space Birds](https://github.com/james7780/Agon_SpaceBirds)<br>
Shoot alien birds that hatch, grow and split into smaller attackers across successive levels.

[Starship Sentinel](https://github.com/richardturnnidge/starship_sentinel)<br>
Destroy the invaders before your fuel or air runs out in a shooter that uses VDP transformations.

[Steady Eddy](https://github.com/lovejoy777/Steady_Eddy)<br>
2D Platformer for the Agon Light 2 & Agon Console8

[Tale of Ancient Land](https://github.com/pleumann/adventure)<br>
Adaption of Delysio's Tale of Ancient Land to the PASTA/80 compiler

[Tetris](https://github.com/TurBoss/agon-tetris)<br>
Fit falling blocks into complete rows in an Agon Light version built with z88dk.

[Tetris for the Agon Light](https://github.com/dgreefhorst/Tetris-for-Agon-Light)<br>
Tetris clone

[The Valley](https://github.com/james7780/The-Valley)<br>
Explore a fantasy valley in James Higgs’s BBC BASIC conversion of the adventure game.

[TINACOT](https://github.com/tonedef71/agon-tinacot)<br>
Combine falling-block puzzles with tower defence in a BBC BASIC strategy game.

[Vezza](https://sijnstra.itch.io/vezza-agon)<br>
Play all of the Infocom classics including Zork, along with many hundreds of other text adventrues and games. This z-machine interpreter also supports real-time games. More details and examples are available on the itch.io website above

[Wizard’s Castle](https://github.com/thrazen/AgonLight)<br>
Explore the castle in an Agon BBC BASIC adaptation of the 1979 dungeon adventure.

[Wolf3D](https://github.com/bgates747/AgonWolf3D)<br>
Explore corridors and fight enemies in a first-person shooter inspired by Wolfenstein 3D.

[X-O](https://github.com/AgonCommunity/popup-mos#files-in-games)<br>
A Pascal version of noughts and crosses distributed as a playable binary with Popup MOS.

## Graphical demos

[AgonAsciiWars](https://github.com/LuzrBum/Agon-Projects/tree/main/ASW)<br>
A BBC BASIC player animates Star Wars scenes from a text file of ASCII frames.

[Agoniccc](https://github.com/Optimus6128/AgonSTNICCC/releases)<br>
Replays the Atari ST STNICCC polygon animation on Console8.

[Agon Raytracer](https://github.com/astralaster/Agon-Raytracer)<br>
Renders textured scenes with a ray tracer originally developed for the TI-84 Plus CE.

[Agon Rally](https://github.com/bgates747/AgonArcade/tree/main/rally)<br>
Drive a flat oval track in a C++ demonstration of pseudo-3D roads and procedurally generated scenery.

[Bad Apple](https://movievertigo.github.io/downloads/agonlight/badapple)<br>
An Agon Light adaptation of the high-contrast silhouette animation, distributed as a ZIP archive.

[Bubble Universe](https://movievertigo.github.io/downloads/agonlight/bubbleuniverse)<br>
Watch patterns of points form moving, bubble-like shapes.

[Elite](https://github.com/xianpinder/Agon/tree/main/Elite)<br>
A downloadable Elite demonstration supplied as a standalone Agon binary.

[Lemmings](https://github.com/mikedailly/Agon)<br>
An educational demo by Mike Dailly showing how Lemmings works on the Agon.

[Mandelbrot generator](https://movievertigo.github.io/downloads/agonlight/mandelbrot)<br>
Explore the Mandelbrot set interactively with a native Agon program.

[Matrix](https://github.com/sijnstra/agondev-projects/tree/main/matrix)<br>
An interactive cascade of characters based on the terminal screensaver CMatrix.

[Wolf](https://github.com/robogeek42/wolf)<br>
A first-person graphics demonstration in the style of Wolfenstein 3D.

[Z80 Plasma Demo](https://github.com/jblang/z80demos)<br>
Assembly examples for creating a moving plasma effect on Agon computers.

## Graphics

[ANSIplay](https://github.com/sijnstra/agon-projects/tree/main/ANSIplay)<br>
Display ANSI art files from MOS and pause at the end to view the finished picture.

[BTMG](https://github.com/8BitVino/btmg)<br>
Build a 14 × 14 playfield from 16 × 16 bitmap tiles. MapMaker supersedes this tool.

[EPTO fonts](https://github.com/epto/epto-fonts/tree/master)<br>
Bitmap fonts in several cell sizes, including the Fantasy font used in Popup MOS.

[MapMaker](https://github.com/8BitVino/mapmaker)<br>
Design tile maps for BASIC games and try them with the included dungeon examples.

[miniGraf](https://github.com/DjPoke/miniGraf)<br>
Draw vector illustrations for text adventures and other BBC BASIC programs.

[Sprite editor](https://github.com/robogeek42/agon_sped)<br>
Create and edit bitmap sprites directly on the Agon in BBC BASIC.

## Network

[arp](https://github.com/Radiotux/Agon-Software/tree/main/arp)<br>
Show the Wi-Fi module’s hardware address and its relationship to the local gateway.

[File-Hunter Repository](https://agon-files.rf.gd/?i=2)<br>
Search downloadable Agon games, MOS commands, networking tools and source archives by name or category.

[ftp](https://github.com/Radiotux/Agon-Software/tree/main/ftp)<br>
Connect to an FTP server over Wi-Fi and transfer files from the MOS command line.

[get](https://github.com/Radiotux/Agon-Software/tree/main/get)<br>
Copy files from a computer running the supplied Python server to the Agon’s SD card over Wi-Fi using ESP-AT firmware.

[ifconfig](https://github.com/Radiotux/Agon-Software/tree/main/ifconfig)<br>
Display the Wi-Fi adapter’s IP address, subnet mask, hardware address and gateway.

[Netman](https://github.com/nihirash/Agon-MOS-Tools/tree/main/esp8266/netman)<br>
Configure an ESP8266 module and connect it to a Wi-Fi network from the Agon.

[netstat](https://github.com/Radiotux/Agon-Software/tree/main/netstat)<br>
List active TCP and UDP connections on the ESP-01S, including remote addresses and ports.

[nslookup](https://github.com/Radiotux/Agon-Software/tree/main/nslookup)<br>
Look up the IP address of a host by querying DNS through the Wi-Fi module.

[ntpsync](https://github.com/Radiotux/Agon-Software/tree/main/ntpsync)<br>
Set the Agon clock from a network time server with an optional UTC offset.

[ping](https://github.com/Radiotux/Agon-Software/tree/main/ping)<br>
Check whether a host responds over Wi-Fi and measure the round-trip time.

[route](https://github.com/Radiotux/Agon-Software/tree/main/route)<br>
Display the local network route and default gateway using the ESP-01S configuration.

[Snail](https://github.com/nihirash/agon-snail)<br>
Browse Gopher sites through an ESP8266 module or view Gopher menus locally.

[zget](https://github.com/Radiotux/Agon-Software/tree/main/zget)<br>
Download files over HTTP using an ESP-01S running ZiModem firmware.

## Libraries and sample code

[Agon BASIC](https://github.com/robogeek42/agon_basic_mycode)<br>
A collection of BBC BASIC experiments for the Agon Light and Console8, including graphics demos.

[Agon Light 2 C Template](https://github.com/ncot-tech/agon-template)<br>
Start a C project with a makefile, sample source, asset directories and editor configuration.

[AgonLight Code Library](https://github.com/eightbitswide/agonlight-code-library)<br>
Try small BBC BASIC examples for reading a joystick and displaying sprites.

[Ray Tracing Demo](https://github.com/robogeek42/agon_basic_mycode/blob/main/rtdemo/HowDoesItWork.md)<br>
A walkthrough of the calculations behind a compact BBC BASIC ray tracer.

[UART BASIC](https://github.com/richardturnnidge/uart_basic)<br>
Open the serial port, send keystrokes, receive data and close the port from BBC BASIC.

## Operating systems

[CP/M 2.2](https://github.com/nihirash/Agon-CPM2.2)<br>
Boot CP/M from MOS without replacing the Agon firmware.

[CP/M 2.2 with extra disk images](https://github.com/julian-rose/Agon-CPM2.2/tree/playpen)<br>
A fork of the Agon CP/M port with additional disks of ready-to-run software.

[FreeRTOS/MOS](https://github.com/julian-rose/FreeRTOS-for-Agon)<br>
Run real-time tasks on the eZ80 alongside services provided by MOS.

[TRS-OS](https://github.com/sijnstra/agon-projects/tree/main/OSboot)<br>
Use OSboot to start an eZ80 port of the TRS-80 operating system LS-DOS from MOS.

[Zeal 8-bit OS](https://github.com/sijnstra/agon-projects/tree/main/OSbootZ)<br>
Launch Zeal-OS from the MOS command line with the OSbootZ bootstrap program.

[ZINC](https://github.com/nihirash/ZINC)<br>
Run compatible CP/M programs directly under MOS through a compatibility layer.

## Simulation

[Mini-SPS](https://github.com/TKRoth/Mini-SPS)<br>
A German-language simulator for experimenting with programmable logic controllers.

[UE14500](https://github.com/sijnstra/agdev-projects/tree/main/ue14500)<br>
Simulate the Usagi Electric vacuum-tube computer, based on the one-bit Motorola MC14500 architecture.

## Software Development

[acc](https://github.com/avalonbits/acc)<br>
Compile C99 source directly on the Agon into MOS applications or small MOS commands.

[A(gon)Basic](https://github.com/TKRoth/ABasic)<br>
Write, edit and run programs on the Agon in a BASIC dialect with its own development environment.

[Agondev](https://github.com/AgonCommunity/agondev)<br>
Cross-compile C and C++ for the eZ80 in ADL mode using an LLVM toolchain derived from CEdev.

[agon-ez80asm](https://github.com/AgonCommunity/agon-ez80asm)<br>
Assemble eZ80 source directly on the Agon and generate binaries for MOS.

[B Simple compiler](https://github.com/nihirash/bsimple-ez80-compiler)<br>
Compiler for B Simple - a B-inspired, general-purpose typeless programming language 

[Bargo](https://github.com/vascocosta/bargo)<br>
Organise BASIC source into modules and let the build tool handle dependencies and line numbering.

[BBC BASIC III (Z80)](https://github.com/breakintoprogram/agon-bbc-basic)<br>
A port of BBC Basic III to the Agon, limited to the 64KB address space of the eZ80 CPU in Z80 mode

[BBC BASIC III (ADL)](https://github.com/breakintoprogram/agon-bbc-basic-adl)<br>
A port of BBC Basic III to the Agon, using the full 24-bit address space of the eZ80 CPU in ADL mode

[BBC BASIC V (ADL)](https://github.com/AgonCommunity/agon-bbc-basic)<br>
A port of BBC Basic V to the Agon, using the full 24-bit address space of the eZ80 CPU in ADL mode. This port tracks the official upstream [R.T.Russel BBC Basic V5 for the Z80](https://github.com/rtrussell/BBCZ80)

[bin2asm](https://github.com/nihirash/Agon-MOS-Tools/tree/main/bin2asm)<br>
Convert a binary file into data statements you can include in assembly source.

[Agon Forth](https://github.com/lennart-benschop/agon-forth)<br>
Choose between 16-bit Forth in Z80 mode and 24-bit Forth with access to all available RAM.

[KISS](https://github.com/richardturnnidge/kiss)<br>
Simple language for the Agon Platform

[LZ80N](https://www.c64va.pro/lz80n-agon.html)<br>
A statically typed, Lua-inspired language and compiler for the Agon Platform

[PASTA/80 Compiler](https://github.com/pleumann/pasta80)<br>
Turbo Pascal 3.0-compatible compiler that generates machine code for classic and modern Z80 machines (currently CP/M, Sinclair ZX Spectrum 48K/128K/Next, and Agon Light/Console8).

[TinyContext](https://github.com/Oleg-N-Cher/Context)<br>
A small self-hosting language with byte and word types, functions and an Agon implementation.

[Turbo Rascal Syntax Error](https://lemonspawn.com/turbo-rascal-syntax-error-expected-but-begin)<br>
Develop retro games and demos in an integrated environment with a compiler and graphics tools.

[zap](https://github.com/avalonbits/zap)<br>
A single-pass eZ80 assembler designed to accept the same source and command-line options as ez80asm.

[z88dk](https://github.com/z88dk/z88dk)<br>
A cross-development kit with C compilers, an assembler and libraries for Z80-family systems.

## Sound

[agonAMP](https://github.com/SanPollo/agonAMP)<br>
Music player, and libraries for use in games, etc.

[Agon Jukebox](https://github.com/bgates747/AgonJukebox)<br>
Play WAV files from the SD card by streaming audio into alternating VDP buffers.

[Agon MOD](https://github.com/HeathenUK/agon_mod)<br>
Play tracker music in MOD format on the Agon Light using the playmod command.

[Agon SFX Generator](https://github.com/lovejoy777/Agon-SFX-Generator)<br>
Design sound effects on the Agon Light 2 using an assembly-language sound editor.

## Utilities

[12AM Commander (mc)](https://github.com/lennart-benschop/agon-utilities#mc)<br>
Manage files in a two-panel interface inspired by Midnight Commander, with configurable commands for opening files.

[64C font loader](https://github.com/eightbitswide/agon_64cfontloader)<br>
Load Commodore 64 character sets from .64c files in BBC BASIC.

[Agon BASIC Header](https://github.com/The-8bit-Noob/AGON_BASIC_HEADER)<br>
Display a custom header when BASIC starts. The supplied startup file also selects a UK keyboard layout.

[agon-bench](https://github.com/tomm/toms-agon-experiments/tree/main/agon-bench)<br>
Run a benchmark on the Agon using the program in Tom’s collection of eZ80 experiments.

[Agon Bootlogo](https://github.com/sijnstra/agon-projects/tree/main/bootlogo)<br>
Show a startup logo with the current screen settings and palette from autoexec.txt.

[Agon CRC32](https://github.com/AgonCommunity/agon-crc32)<br>
Calculate checksums for one or more files, including files selected with wildcards.

[Agon Flash](https://github.com/AgonCommunity/agon-flash)<br>
Install MOS or VDP firmware from files stored on the SD card.

[Agon Hex](https://github.com/HeathenUK/agon_hex)<br>
Inspect and edit binary data as hexadecimal bytes on the Agon.

[Agon Light 2 Serial Printer](https://github.com/tdg8934/Agon-Light-2-Serial-Printer)<br>
Connect a thermal receipt printer to the UART and send it output from the Agon.

[Agon recovery utility](https://github.com/AgonCommunity/agon-recovery)<br>
Restore erased or damaged MOS or VDP firmware on Agon Light and Console8 hardware.

[Agon Software](https://github.com/Radiotux/Agon-Software)<br>
Various utilities for the Agon including ping, ftp, get, ntpsync, ifconfig, deltree, minicom, wc, touch, find, locate and more

[Agon Utilities](https://github.com/lennart-benschop/agon-utilities)<br>
Lennart Benschop’s MOS tools include a file manager, text editors and character encoding converters.

[Agon Utils](https://github.com/vascocosta/agon-utils)<br>
Vasco Costa’s Unix-style commands include echo, head and tail, with C source for each tool.

[Agon VDP installer](https://agoncommunity.github.io/flash/)<br>
Install VDP firmware from a web browser over a serial connection.

[alarm (alarma)](https://github.com/Radiotux/Agon-Software/tree/main/alarma)<br>
Set a two-tone alarm for a specified hour and minute from the MOS command line.

[bat](https://github.com/Radiotux/Agon-Software/tree/main/bat)<br>
View source files with syntax highlighting and line numbers.

[cal](https://github.com/lennart-benschop/agon-utilities#cal)<br>
Display a calendar for a given month or year.

[calc24](https://github.com/sijnstra/agon-projects/tree/main/calc24)<br>
Perform 24-bit integer arithmetic in decimal or hexadecimal interactively or from the command line.

[comp](https://github.com/lennart-benschop/agon-utilities#comp)<br>
Compare two files and report the offset of the first difference or a mismatch in length.

[concat](https://github.com/lennart-benschop/agon-utilities#concat)<br>
Join multiple files into a single output file.

[deltree](https://github.com/Radiotux/Agon-Software/tree/main/deltree)<br>
Remove a directory and its contents recursively from the MOS command line.

[diff](https://github.com/Radiotux/Agon-Software/tree/main/diff)<br>
Compare two files line by line and optionally save the differences to a file.

[echo](https://github.com/Radiotux/Agon-Software/tree/main/echo)<br>
Print text to the screen or write it to a file, with an option to append.

[eZapple](https://github.com/rickshoe2/AgonLight-Assembly-Programming)<br>
A machine-code monitor for transferring and testing assembly programs on the Agon Light 2.

[find](https://github.com/lennart-benschop/agon-utilities#find)<br>
Search the file system for names matching a pattern.

[fontctl](https://github.com/lennart-benschop/agon-utilities#fontctl)<br>
Select a previously loaded font for the display.

[grep](https://github.com/lennart-benschop/agon-utilities#grep)<br>
Print lines that contain a search string in text files.

[gunzip](https://github.com/sijnstra/agon-projects/tree/main/gunzip)<br>
Decompress a gzip file and optionally specify the destination filename.

[head](https://github.com/Radiotux/Agon-Software/tree/main/head)<br>
Display the beginning of one or more files.

[hexdump](https://github.com/sijnstra/agon-projects/tree/main/hexdump)<br>
Browse a file interactively with hexadecimal bytes and printable characters side by side.

[HEXLOAD](https://github.com/AgonCommunity/agon-hexload)<br>
Transfer Intel HEX data over a serial port to test programs without moving the SD card.

[hwclock](https://github.com/leighbb/agon-hwclock)<br>
Read or set an external Olimex MOD-RTC or MOD-RTC2 real-time clock from MOS.

[loadfont](https://github.com/lennart-benschop/agon-utilities#loadfont)<br>
Load raw bitmap fonts or Linux console fonts in PSF format into the VDP.

[locate](https://github.com/Radiotux/Agon-Software/tree/main/locate)<br>
Search an index of file paths created by updatedb without scanning the SD card again.

[mdview](https://github.com/dgreefhorst/Markdown-Viewer-for-Agon-Light)<br>
Read Markdown in the Agon terminal with formatted headings, lists and code blocks.

[memfill](https://github.com/lennart-benschop/agon-utilities#memfill)<br>
Fill a region of memory with a chosen byte value for testing.

[minicom](https://github.com/Radiotux/Agon-Software/tree/main/minicom)<br>
Use the Agon as a serial terminal with session capture and XMODEM and YMODEM file transfers.

[more](https://github.com/lennart-benschop/agon-utilities#more)<br>
Read text files one screen at a time.

[More Agon Utilities](https://github.com/sijnstra/agon-projects/tree/main)<br>
Shawn Sijnstra’s assembly projects include memory inspection tools, archive extractors and terminal examples.

[recode](https://github.com/lennart-benschop/agon-utilities#recode)<br>
Convert text between Unicode and legacy code pages and change line endings.

[setcolor](https://github.com/Radiotux/Agon-Software/tree/main/setcolor)<br>
Change the foreground and background colours of console text.

[setmode](https://github.com/Radiotux/Agon-Software/tree/main/setmode)<br>
List available screen modes or switch to a different display resolution.

[sort](https://github.com/lennart-benschop/agon-utilities#sort)<br>
Arrange lines of text in ASCII order.

[strings](https://github.com/sijnstra/agon-projects/tree/main/strings)<br>
Extract printable strings of a specified minimum length from binary files.

[tail](https://github.com/Radiotux/Agon-Software/tree/main/tail)<br>
Show the last part of one or more files.

[Tasks](https://github.com/vascocosta/agon-tasks)<br>
Maintain a to-do list directly on the Agon Light.

[termbench](https://github.com/tomm/rusty-vdp/blob/main/agon-tools/termbench.asm)<br>
Measure terminal-mode performance and compare results across VDP implementations.

[touch](https://github.com/Radiotux/Agon-Software/tree/main/touch)<br>
Update a file’s timestamp or create an empty file.

[tscreen](https://github.com/Radiotux/Agon-Software/tree/main/tscreen)<br>
Check a monitor’s picture and colours with six display tests.

[uniq](https://github.com/Radiotux/Agon-Software/tree/main/uniq)<br>
Remove or report consecutive duplicate lines in a text file.

[unzip](https://github.com/sijnstra/agon-projects/tree/main/unzip)<br>
Extract ZIP archives on the Agon, including files in subdirectories.

[updatedb](https://github.com/Radiotux/Agon-Software/tree/main/updatedb)<br>
Build or refresh the filename index used by locate.

[uptime](https://github.com/Radiotux/Agon-Software/tree/main/uptime)<br>
Show how long the Agon has been running since startup.

[vbmp](https://github.com/Radiotux/Agon-Software/tree/main/vbmp)<br>
Display BMP images from the SD card on the Agon.

[vdpbench](https://github.com/tomm/rusty-vdp/blob/main/agon-tools/vdpbench.asm)<br>
Benchmark VDP operations using the test suite and reference results supplied with Rusty VDP.

[ver](https://github.com/Radiotux/Agon-Software/tree/main/ver)<br>
Report the installed MOS version and platform details.

[wc](https://github.com/lennart-benschop/agon-utilities#wc)<br>
Count lines, words and characters across one or more text files.

---
