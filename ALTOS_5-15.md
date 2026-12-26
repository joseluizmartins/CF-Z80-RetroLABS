# CF-Z80 on the Altos 5-15

**English** · [Português](ALTOS_5-15.pt-BR.md) · [Back to the main page](README.md)

**Status: ✅ working on real hardware (December 20, 2026).** CP/M 2.2 boots from a CompactFlash card, and the floppy drive is still there.

---

## What you get

- **CP/M 2.2 (62K) booting from a CompactFlash card**: four 8 MB drives, **A: to D:**.
- **The original Altos startup.** The machine's own MONITOR 7.02 comes up first, exactly as always, and then CP/M loads from the card instead of the floppy.
- **The floppy drive keeps working** as drive **E:**. On our bench it is a Gotek, so moving programs between floppy images and the card is a single `PIP` command, for example `PIP A:=E:*.*`.
- **No changes to the machine.** Remove the board, put the Z80 back, and it is a stock 5-15 again. There is also a switch that makes the board transparent, so the 5-15 boots from floppy as usual without removing anything.

## How it works (the short version)

The CF-Z80 plugs into the Z80 socket and carries the Z80 on top of it. It adds only three things:

| On the board | What it does |
| --- | --- |
| A CompactFlash interface | The card becomes the hard disk |
| A flash chip, the "shadow ROM" | At power-up it answers in place of the boot EPROM, runs the same MONITOR 7.02 code, and then loads CP/M from the card |
| A small programmable logic chip (CPLD) | Glues it all together and gets out of the way when it is not needed |

Everything else is the Altos' own hardware:

| | On the CF-Z80? | Who does it |
| --- | --- | --- |
| RAM | No | The Altos' own RAM (all four banks) |
| Serial ports (console, printer) | No | The Altos' own serial controllers |
| Floppy | No | The Altos' own floppy controller and DMA, driven the same way the original Altos BIOS does it |
| Boot ROM | Shadow copy in flash | The original MONITOR 7.02 EPROM stays in its socket. As soon as CP/M starts, the machine switches its boot ROM off, and the shadow ROM goes with it |

So this is not a new computer inside the Altos. It is the Altos itself, with a hard disk added through the CPU socket.

## Next up: OASIS 5.6 (working in our emulator)

**Status: 🧪 runs in our 5-15 emulator, real-hardware test pending (December 24, 2026).**

OASIS, the multi-user operating system the 5-15 also shipped with, now boots from the same CompactFlash card. The card holds both systems: one switch setting on the board picks CP/M, another picks OASIS.

- **OASIS drive S is the card**: the original "OASIS 5.6 Boot Disk for Altos 5-15AD", with its programs and accounts.
- **OASIS drive A is the real floppy**, in the 5-15's second drive, just like the original system. Copying files between the card and a floppy is a single `COPYFILE`.
- The original OASIS is left as it was. Only its floppy routine was changed, so that drive S goes to the card.

These screens come from our emulator, running the same flash and card image that go on the real machine:

| | |
| --- | --- |
| ![Boot through the CF-Z80](images/altos515_oasis_1_boot_placa.png) | ![OASIS loaded from the card, logon](images/altos515_oasis_2_logon.png) |
| Boot through the original MONITOR 7.02, then OASIS loads from the card | OASIS 5.6 comes up and accepts the logon |
| ![FILELIST shows S and A](images/altos515_oasis_3_filelist.png) | ![LIST of a file on the floppy](images/altos515_oasis_4_list_disquete.png) |
| `FILELIST`: the same file on drive S (card) and drive A (floppy) | `LIST` of a file read from the floppy |

## What we learned on the way

- **The 5-15 is picky about memory while the boot ROM is on.** The original monitor never reads low memory until it has switched the boot ROM off. Our first boot code did, and the machine stayed silent. The final version boots through the original monitor itself and keeps its work area in the part of memory that is always available.
- **The card adapter needs its own power.** Without it the card does not answer at all.
- **The Altos floppy format** (80 tracks, 2 sides, 9 sectors of 512 bytes, 720 KB) was read straight from a real Altos CP/M 2.20 disk image, and the floppy driver follows the original Altos BIOS step by step.

## What's next

- **A new board revision** that fits much better on the 5-15 motherboard.
- **The CF card on the back panel**: the **JY expansion opening** will hold the card, so you can swap cards without opening the machine.
- **OASIS on the real machine** (it already runs in the emulator, see above).
- **The second floppy drive** as F: in CP/M (we found how the 5-15 selects it while working on OASIS).

## Why it matters to us

For months we could not find a hard disk controller for this 5-15, and our COBOL business system demo (RETROLABS ACME) at the last retrocomputing event had to run from floppies only. Not anymore.

---

*JL Martins · Luiz Pacheco · RetroLABS · 2026*

*This page presents the project. The technical files (schematics, logic and firmware) are not published here. Altos, CP/M, OASIS and other names belong to their owners and are used only to indicate compatibility.*
