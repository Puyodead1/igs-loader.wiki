E2200 fish shooter. Status: **cannot run**.  The executable is wrapped in a Sentinel HASP Envelope whose section keys come from the cabinet's HASP HL key ([[E2200]], "Fish and shooter games"); the list marks the sets `supported="no"`.  The sets build and verify.

## Versions

| Version | Id (`hash/e2200.xml`) | Disk layout | Executable |
| --- | --- | --- | --- |
| M817CN | `oceanking_m817cn` (parent) | 2048 | 10,225,551 bytes |
| M816CN | `oceanking_m816cn` | 2048 | 10,225,551 bytes |
| M815CN | `oceanking_m815cn` | 63 | 10,221,455 bytes |
| M812CN | `oceanking_m812cn` | 63 | 10,221,455 bytes |
| M809CN | `oceanking_m809cn` | 63 | 9,836,431 bytes |
| M808CN | `oceanking_m808cn` | 63, dump 511 bytes in | 9,570,191 bytes |
| M806CN | `oceanking_m806cn` | 63 | 9,549,711 bytes |
| M804CN | `oceanking_m804cn` | 63 | 9,324,431 bytes |
| M800CN | `oceanking_m800cn` | 63 (older kernel build) | 9,056,848 bytes |
| M015CN | `oceanking_m015cn` | 63 (older kernel build) | 9,069,136 bytes |

## The disk

Layouts in [[Disk Formats]] ("Variant: E2200 fish and shooter disks"); ROFS profile `oceanking`.

**Boot:** `/sbin/pin __KERNEL__ "-no-print -OCEANK"` writes `/mnt/head` (1 KiB at p2 sector 326,892, past the ROFS) and `/mnt/GECA` (1 KiB at p3 sector 1,923,754 + `/etc/rc.d/rc0.d`); GECA cats the head and the pieces `/etc/rc.d/rc<d>.d`, `d` in `652471839` (`cut`, `s` 12 +3, `t` 12 −1), into `/OceanKing/blue`; the kernel FPGA-decrypts it (key string `OceanKingGameKey`) into `/OceanKingBin/OceanKing`; p3 on `/OceanKing`.  `/etc/X11/IGS` starts `aksusbd`, `winehasp`, `hasplmd` and loops `./OceanKing`.  The sets do the same.

## Protection

The decrypted executable is a HASP Envelope: entry in the stub, the sections replaced (`protect`), code and data at full entropy.  Keys and addresses: [[Keys]].