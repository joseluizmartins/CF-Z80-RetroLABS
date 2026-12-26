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
| Altos 5-15 | Altos (USA) | A later, more compact Altos CP/M machine. **[CP/M from the card, floppy as E:; OASIS in the emulator](ALTOS_5-15.md)** | ✅ |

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
- the **[RetroLABS CF-Z80 Image Studio](https://github.com/joseluizmartins/RetroLABS-CFZ80-Image-Studio)**, an image manager for building and organizing the card's contents on a PC, including from the floppy images used with Gotek drives (download coming soon);
- an **XTree-style file browser** that runs on the machine itself, with a version for each operating system, for browsing the card's partitions and files.

## How to use it

A quick guide, from opening the box to booting the machine. Each machine's manual has the details.

### 1. Before you start

- **Check that the Z80 is in a socket.** Open the machine and find the processor (a 40-pin chip marked Z80). If it is soldered to the motherboard, the board will not fit.
- **Tell us which machine you have when you order.** The board comes set up for it.
- **Get a CompactFlash card**, plus a card reader for your PC.

### 2. Prepare the card on your PC

1. Open the **RetroLABS CF-Z80 Image Studio** and create a new card.
2. Pick the card type that matches your machine: TRS-80 (LDOS), Altos, Polymax, SuperBrain, ZX81 or Spectrum.
3. Add your programs and games. You can bring them in straight from the floppy images you use with a Gotek drive.
4. Choose **Write to CF card** and wait for the write and the check that follows.

### 3. Install the board

1. **Turn the machine off and unplug it** from the wall.
2. Before touching the chips, touch a grounded metal surface to discharge static.
3. **Note which way the Z80 faces.** The notch or dot on the chip marks pin 1. Take a photo if it helps.
4. Lift the Z80 out gently and evenly, ideally with a chip puller, so you don't bend any pins.
5. Plug the CF-Z80 into the empty socket, **with pin 1 on the same side** as the original chip.
6. Put the Z80 into the socket on top of the CF-Z80, **again with pin 1 on the same side**.
7. Connect the card cable and put the card in. On some machines the card fits in an opening of the case, with a 3D-printed bracket.

### 4. Turn it on

- The machine starts as usual, and on most machines you will see its own startup screen with RetroLABS added.
- The operating system then **boots from the card**: LDOS, DIGIDOS or CP/M, depending on the machine.
- On the SuperBrain and the Sistema 600, **hold down a key while turning on** to boot from the floppy drive instead of the card.

### 5. Everyday use

- The card's volumes show up as the machine's drives.
- To browse them, use the **XTree-style file browser**, which runs on the machine itself.
- To change what is on the card:
  1. Turn the machine off.
  2. Take out the card.
  3. Edit it on your PC with the Image Studio.
  4. Put it back.
- **Make backups.** The Image Studio can read the whole card into a file on your PC.

### 6. Going back to stock

Do the installation in reverse: take out the CF-Z80 and put the Z80 back in its socket, with pin 1 in the right place. The machine is exactly as it was.

### Good habits

- **Never put in or take out the card with the machine on.**
- If the screen fills with garbage and no message appears, turn the machine off and check that the board and the Z80 are fully seated, with pin 1 the right way round.
- If a message about the card appears, the hardware is fine. Check the card, or write it again with the Image Studio.

## Project status

The first batch is being assembled by hand. The main board is working on real hardware (CP-300, DGT-100 and, since December 2026, the [Altos 5-15](ALTOS_5-15.md)), and smaller versions are being made to fit inside the TRS-80 and Ringo cases. The Rev D, with its own RAM, is in development.

## Who makes it

**JL Martins** (José Luiz Martins) is a Brazilian electronics technician and vintage hardware restoration specialist, and the author of *Manutenção em Sistemas Z80 — Teoria e Prática* (Z80 Systems Maintenance — Theory and Practice). He works under the **RetroLABS** banner.

**Luiz Pacheco** is the project's co-author.

---

*This repository presents the project. The technical files (schematics, logic and firmware) are not published here.*

*Product names and trademarks mentioned belong to their owners and are used only to indicate compatibility.*
