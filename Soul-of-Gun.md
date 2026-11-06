E2200 shooter. Status: **cannot run**.  The executable is wrapped in a Sentinel HASP Envelope whose section keys come from the cabinet's HASP HL key ([[E2200]], "Fish and shooter games"); the list marks the sets `supported="no"`.  The sets build and verify.

| Version | Id (`hash/e2200.xml`) | Disk layout | Executable |
| --- | --- | --- | --- |
| M102CN | `soulofgun_m102cn` | Soul of Gun (p3 502,992 + 3,215,520, p4 376,992 + 126,000) | 10,359,376 bytes |

The CHD is version 4 (the list's SHA-1 is its raw data SHA-1 at header offset 88).

**Boot:** `/usr/sbin/postcat __KERNEL__ "-no-print -SoulOfGun"` writes `/mnt/head` (p3 sector 1,941,373) and `/mnt/GECA` (p2 sector 328,846 + `/usr/bin/bison`); GECA cats the head and `/lib/libsog<d>.so`, `d` in `14523768` (`cut`, `s` 20 −2, `t` 12 +2), into `/SOG/SoulOfGun`; the kernel FPGA-decrypts it into `/SOG.bin/SoulOfGun`; p3 on `/SOG`.  ROFS profile `soulofgun`.  [[Disk Formats]], [[Keys]].