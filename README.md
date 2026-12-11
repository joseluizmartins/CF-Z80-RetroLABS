# CF-Z80 — RetroLABS

**English** · [Português](README.pt-BR.md)

**A CompactFlash hard disk for vintage Z80 computers. It plugs into the CPU socket and leaves the machine unmodified.**

JL Martins · Luiz Pacheco · 2026

---

## What it is

The CF-Z80 is a small board that goes where an 1980s computer's Z80 processor normally sits. The original Z80 moves to a socket on top of the board, and a CompactFlash card becomes the machine's hard disk.

A machine with no disk drive, or with worn-out drives, gets fast and reliable storage and can boot its operating system straight from the card. Disk images of games and programs fit on the card.

## Why it exists

People restoring vintage computers in Brazil have few modern storage options:

- Imported solutions are expensive, and on some machines they mean replacing the original ROM.
- Other well-known boards are rare here, and some are no longer made.
- Floppy disks and drives keep aging, and parts are harder to find every year.

The CF-Z80 was made to be **affordable, built from easy-to-find parts, and respectful of the original machine**.

## The philosophy: minimal, reversible intervention

- **No wires soldered to the motherboard.** The board plugs into the Z80 socket.
- **The original ROM stays where it is.** While the board is installed it can present its own ROM in place of the original, which stays intact.
- **To go back to stock, just remove the board** and put the Z80 back in its socket.
- On some machines the board even keeps the original factory startup screen.

## CP/M where it didn't fit before

The project also aims to bring **CP/M** to machines that would otherwise need major hardware work to run it: memory expansion, a changed memory map, deep modifications to the motherboard.

That is what the **Rev D** is for. It carries **its own RAM**, so the machine gets the room CP/M needs without being modified. The usual rule still applies: remove the board and the machine is back to what it was.

## Which machines

| Status | Machines |
| --- | --- |
| **Working, tested on real hardware** | Prológica CP-300 · Digitus DGT-100 / DGT-1000 |
| **Coming next** (same family as the tested ones) | TRS-80 Model I and Model III · Prológica CP-500 · Sysdata JR III Plus · Dismac D-8000 |
| **In development** (working in emulation) | Altos 5-15 · Polymax Poly 901 (Brazilian version of the Altos ACS8000) · Prológica Sistema 600 · Intertec SuperBrain · Ringo R-470 |
| **Early tests** | Microdigital TK-90X (ZX Spectrum family) |
| **Future** | ZX81 family · other ZX Spectrum compatibles · Prológica Sistema 700 · Altos ACS8000 family (ACS8000-1, ACS8000-2 and ACS8000-10) |

Many of these are Brazilian machines from the 1980s, often compatible with well-known foreign computers: the CP-300, CP-500, DGT-100, Sysdata and Dismac belong to the TRS-80 family, the Ringo to the ZX81 family, the TK-90X to the ZX Spectrum family, the Polymax Poly 901 is a version of the Altos ACS8000, and the Sistema 600 is a version of the Intertec SuperBrain.

To take the board, a machine needs its Z80 in a socket, not soldered directly to the motherboard.

## Operating systems

Depending on the machine, the board boots from the card with:
- **LDOS / LS-DOS** and **DIGIDOS**, on the TRS-80 line and its Brazilian compatibles;
- **CP/M**, on the Altos (ACS8000 family and 5-15), the Polymax and the SuperBrain family;
- and each machine's own software, on the Sinclair line (ZX81 and Spectrum).

## Tools

The project also provides:
- an **image manager** for building and organizing the card's contents on a PC, including from the floppy images used with Gotek drives;
- an **XTree-style file browser** that runs on the machine itself, with a version for each operating system, for browsing the card's partitions and files.

## Project status

The first batch is being assembled by hand. The main board is working on real hardware, and smaller versions are being made to fit inside the TRS-80 and Ringo cases. The Rev D, with its own RAM, is in development.

## Who makes it

**JL Martins** (José Luiz Martins) is a Brazilian electronics technician and vintage hardware restoration specialist, and the author of *Manutenção em Sistemas Z80 — Teoria e Prática* (Z80 Systems Maintenance — Theory and Practice). He works under the **RetroLABS** banner.

**Luiz Pacheco** is the project's co-author.

---

*This repository presents the project. The technical files (schematics, logic and firmware) are not published here.*

*Product names and trademarks mentioned belong to their owners and are used only to indicate compatibility.*
