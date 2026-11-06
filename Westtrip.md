E2200 fish shooter. Status: **cannot run**.  The executable is wrapped in a Sentinel HASP Envelope whose section keys come from the cabinet's HASP HL key ([[E2200]], "Fish and shooter games"); the list marks the sets `supported="no"`.  The sets build and verify.

| Version | Id (`hash/e2200.xml`) | Disk layout | Executable |
| --- | --- | --- | --- |
| MD108CN | `westtrip_md108cn` (parent) | Westtrip 2048 | 14,604,175 bytes |
| MD105CN | `westtrip_md105cn` | Westtrip 2048, dump 511 bytes in | 14,600,079 bytes |
| MD100CN | `westtrip_md100cn` | Westtrip 63 | 14,571,407 bytes |
| MD018CN | `westtrip_md018cn` | Westtrip 2048 | 14,604,175 bytes |
| MD012CN | `westtrip_md012cn` | Westtrip 63 | 14,557,776 bytes |

**Boot:** `/usr/bin/addftinfo __KERNEL__ "-no-print -WestTrip"` writes `/mnt/head` (p3 sector 1,765,312) and `/mnt/GECA` (p3 sector 1,881,231 + `/bin/lesskey`); GECA cats the head and `/usr/lib/libmenu<d>.so`, `d` in `243786159` (`cut`, `s` 8 +1, `t` 42 −3), into `/WT/WestTrip`; the kernel FPGA-decrypts it into `/WT.bin/WestTrip`; p3 on `/WT`.  ROFS profile `westtrip`.  [[Disk Formats]], [[Keys]].