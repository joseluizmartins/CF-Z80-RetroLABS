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

## Brazilian computers, in a nutshell

From the late 1970s into the early 1990s, Brazil restricted imports of computers under a policy known as the *market reserve* (*reserva de mercado*). Local companies such as Prológica, Microdigital, Digitus, Dismac, Sysdata, Polymax and Ritas filled the gap by making their own versions of well-known foreign computers. Some were licensed, many were not, and almost all of them added something of their own.

That is why many machines below have names you may never have heard of, though inside they are close relatives of computers you probably know. The table gives the foreign equivalent of each one.

## Which machines

**Status:** ✅ working, tested on real hardware · 🔜 coming next (same family as a tested machine) · 🧪 in development (working in emulation, bench tests next) · 🔬 early tests · 🕓 future

### TRS-80 family

| Machine | Maker | What it is | Status |
| --- | --- | --- | --- |
| CP-300 | Prológica (Brazil) | TRS-80 Model III compatible | ✅ |
| DGT-100 / DGT-1000 | Digitus (Brazil) | TRS-80 Model I compatible | ✅ |
| CP-500 | Prológica (Brazil) | TRS-80 Model III compatible, with built-in monitor and drives | 🔜 |
| JR III Plus | Sysdata (Brazil) | TRS-80 compatible | 🔜 |
| D-8000 | Dismac (Brazil) | TRS-80 Model I compatible | 🔜 |
| TRS-80 Model I and Model III | Tandy / Radio Shack (USA) | The originals | 🔜 |

### Altos ACS8000 family

| Machine | Maker | What it is | Status |
| --- | --- | --- | --- |
| ACS8000-1, ACS8000-2, ACS8000-10 | Altos (USA) | The originals: Z80 CP/M business computers | 🧪 |
| Poly 901 | Polymax (Brazil) | A modified ACS8000-1 without the floppy controller, made to work on a MUX network | 🧪 |
| Poly 201 DP | Polymax (Brazil) | A clone of the ACS8000-2 | 🕓 |
| Altos 5-15 | Altos (USA) | A later, more compact Altos CP/M machine | 🧪 |

### Intertec SuperBrain family

| Machine | Maker | What it is | Status |
| --- | --- | --- | --- |
| SuperBrain (QD 3.05 and 4.003) | Intertec (USA) | The original all-in-one CP/M computer | 🧪 |
| Sistema 600 | Prológica (Brazil) | Brazilian version of the SuperBrain | 🧪 |
| Sistema 700 | Prológica (Brazil) | Also from the SuperBrain family (waiting for its ROM to be found) | 🕓 |

### Sinclair ZX81 family

| Machine | Maker | What it is | Status |
| --- | --- | --- | --- |
| Ringo R-470 | Ritas (Brazil) | ZX81 compatible, with extras of its own | 🧪 |
| TK82C, TK83, TK85 | Microdigital (Brazil) | ZX81 compatibles; the TK85 is the most common | 🕓 |
| CP-200 | Prológica (Brazil) | ZX81 compatible | 🕓 |
| ZX81 / Timex Sinclair 1000 | Sinclair (UK) / Timex (USA) | The originals | 🕓 |

### Sinclair ZX Spectrum family

| Machine | Maker | What it is | Status |
| --- | --- | --- | --- |
| TK-90X | Microdigital (Brazil) | ZX Spectrum 48K compatible | 🔬 |
| TK-95 | Microdigital (Brazil) | Improved successor of the TK-90X, also Spectrum compatible | 🕓 |
| ZX Spectrum 48K | Sinclair (UK) | The original | 🕓 |

To take the board, a machine needs its Z80 in a socket, not soldered directly to the motherboard.

## Operating systems

Depending on the machine, the board boots from the card with:
- **LDOS / LS-DOS**, on the TRS-80 line, and **DIGIDOS**, the Digitus DOS, on the DGT machines;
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
