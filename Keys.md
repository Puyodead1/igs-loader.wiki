Every key, mask and magic constant found so far, per game.  Each entry gives
its address so it can be re-checked.  The mechanisms are described in the
linked docs; this file is the lookup table.  The values the tools need
(ROFS key and profile, asset mask) are also in the machine-readable
software lists, `hash/<machine>.xml` (one `<software>`
entry per game id).

## Summary

| | Harpoon Lagoon | Ocean Party md105cn |
| --- | --- | --- |
| Machine | E2100 | E2100 |
| Kernel | `Fish4P-OS` (2.6.32.8) | `OceanParty-OS` (different build) |
| ROFS key literal | `Hunter4PFishV1.0` | `PartyOcean6PV1.0` |
| ROFS profile (extractor) | `fish4p` | `oceanparty` |

Fish Hunter 4 (profiles `fish`, plaintext, and `fish4p_m400`), Fish
Hunter 6 (`fish`, and `Fish6PHunterV2.0`, profile `fish6pv2`), Fish Hunter
Final 6 (`fish`, `fish4p`, `fish6pv2`), Scratch
m101cn (`SwinV1.00Scratch`, profile `scratch`) and Hero of Robots
m100fa (`RobotsHeroOfV1.0`, profile `heroofrobots`) are listed under ROFS
below; their runtime protocols are in [[Scratch]] and [[Hero of Robots]],
the Hero channel and smart-card keys under Runtime channel.

| | Harpoon Lagoon | Ocean Party md105cn |
| --- | --- | --- |
| Asset cipher mask | `eea8543c6a16835d0900d7739f6bf77f` | `9528df6122f17c6ec8a249c24b63db9a` |
| ASIC firmware upload key | `Open pccard0 !!!` | `Start BigFish6P!` |
| Runtime channel | per-word XOR | RC4 per direction |
| Channel key, ASIC → game | `0x82675251` | `0x364251` |
| Channel key, game → ASIC | `0x80678267` | `0xA5148F` |

## ROFS (encrypted root filesystem, p2)

Details: [[Disk Formats]].

**Common to both games:**
- **AES key.** AES-128 key = the 16-byte literal, split into four big-endian
  words `w0>>2, w1>>1, w2, w3<<1`.  The transform is in the kernel's key
  expansion, identical in both builds: Harpoon `0xC10201A4`, Ocean
  `0xC10208FC`.
- **AES itself** is standard: the S-boxes match FIPS-197.
- **Superblock magic** after decryption: `0xD4AA2684`.
- **Field XORs.** The kernel's `igs_rofs` init (`0xC1C64926` in both)
  stores five 32-bit constants.  Each field XOR is a constant ± a per-kernel
  delta.

### Harpoon Lagoon (`Fish4P-OS`)

- **Key literal:** `Hunter4PFishV1.0` at VA `0xC18CF847`.  Effective AES
  key: `12 1D 5B 9D 32 B9 1A 28 46 69 73 68 AC 62 5C 60`.
- **Init constants:**

  | Address | Value |
  | --- | --- |
  | `C1CACAF4` | `0x3CED9653` |
  | `C1CACAF8` | `0x9F3F2429` |
  | `C1CACAFC` | `0x3A9A818C` |
  | `C1CACB00` | `0x90CF6AC4` |
  | `C1CACB04` | `0x849C446F` |

- **Delta:** `0x3CE8` (subtracted).
- **Field XORs:**

  | Field | XOR |
  | --- | --- |
  | name length | `0x3A9A44A4` |
  | size | `0x3CED596B` |
  | table | `0x9F3EE741` |

- **Magic:** decrypted block at p2+`0xC8`, word 1.

### Ocean Party (`OceanParty-OS`)

- **Key literal:** `PartyOcean6PV1.0` at VA `0xC18CFBE9`.
  - It is copied twice: to `0xC192E4C0` for the metadata (AES-ECB) and to
    `0xC192E4D0` for the names (AES-CBC).
- **Init constants:**

  | Address | Value |
  | --- | --- |
  | `C1CACCE8` | `0x03CC0182` |
  | `C1CACCEC` | `0x1967C92D` |
  | `C1CACCF0` | `0xBCC26C88` |
  | `C1CACCF4` | `0x169787C0` |
  | `C1CACCF8` | `0x02C4A96B` |

- **Delta:** `0x805E`.
- **Field XORs:**

  | Field | Derivation | XOR |
  | --- | --- | --- |
  | name length | `CCF8 − 0x805E` | `0x02C4290D` |
  | size | `CCF8 + 0x805E` | `0x02C529C9` |
  | table | `CCE8 − 0x805E` | `0x03CB8124` |

  A flag at `byte_C192E4E0` switches the table delta to `+`; it is not set
  in this image.
- **Record checks:**
  - `dec(R+0x10)[1] ^ CCEC == 0xA5A5A5A5`
  - `dec(R+0x20)[3] ^ CCF0 == 0xAA55EB48`
- **Superblock checks** (mount `0xC101F792`):
  - `(CCE8 ^ x) == 0x1AABC8AF`
  - `(x ^ 0x8426AAD4) == 0x87EAAB56`
  - `(CCF4 ^ x) == 0x14532EAB`
  - `(CCF0 ^ x) == 0xAA55EB48`
- **Magic:** decrypted block at p2+`0x58`, word 0.
- **Also present:** a modified RC4 at `0xC10202FC` and `0xC102041C`.
  - Key schedule: `j += (S[i]+3) + key[k] + 17`, and the swapped value
    keeps its `+3`.
  - It is not used by the filesystem path; its purpose is unknown.

### Scratch m101cn (`Scratch-OS`)

- **Key literal:** `SwinV1.00Scratch` (kernel payload file offset
  `0x8D3649`); copied raw to `0xC19324C0` (ECB) and `0xC19324D0` (CBC).
  Effective AES key: `14 DD DA 5B 2B 18 97 18 30 53 63 72 C2 E8 C6 D0`.
- **Init constants** (`init_igs_rofs_fs` `0xC1C72926`): C0 `0xE1ED4C82`,
  C1 `0x3727876F`, C2 `0x928222CA`, C3 `0x38D7C982`, C4 `0x2C84E729`.
- **Delta:** `0xA631`.
- **Field XORs:** name length `dec(R)[3] ^ 0x2C858D5A` (C4 + delta), size
  `dec(R+0x30)[1] ^ 0x2C858D5A`, table `dec(R+0x50)[1] ^ 0xE1ECA651`
  (C0 − delta).
- **Record checks:** `dec(R+0x20)[1] ^ C1 == 0xA5A5A5A5`,
  `dec(R+0x60)[2] ^ C2 == 0xAA55EB48`.
- **Superblock:** magic in the unaligned block at `0x74`, word 2.  Checks:
  `dec(0x84)[3] ^ C0 == 0xD6CACBED`, `dec(0x64)[2] ^ 0x8426AAD4 ==
  0x65CBE656`, `dec(0xB4)[1] ^ C3 == 0x14532EAB`, `dec(0xF4)[2] ^ C2 ==
  0xAA55EB48`.
- **Per-file CRC-32C** (Castagnoli, init 0, no final XOR) over the stored
  extents, from `dec(R+0x10)`; skipped when words 2/3 are `0xA5A5A5A5` /
  `0xAA55EB48`.
- **Executable layer:** `/Scratch/swin` is FPGA-cipher encrypted.  At boot
  the kernel (`0xC100133A`) runs `/bin/unrar /Scratch/swin /Scratch.bin/swin
  Hello-ScratchWin`: the key string goes to the FPGA (`0x40106606` between
  `0x6607`/`0x6608`), the derived key comes back with `0x80106605`, then
  `0xC0106610` decrypts 64 KiB chunks.  The FPGA cipher's mask for that key
  is `e4be1b4e7f081654fa6b81698b039a06`, recovered from the known ELF
  header.  The decrypted file is 1,801,508 bytes (12 bytes of padding
  removed).

### Hero of Robots m100fa (`HeroOfRobots-OS`)

- **Key literal:** `RobotsHeroOfV1.0` at VA `0xC1912752`.  Effective AES
  key: `14 9B D8 9B 3A 39 A4 32 72 6F 4F 66 AC 62 5C 60`.
- **Init constants** (`0xC1CB8D59`, stored at `0xC1D09BB4..C4`): C0
  `0xFFF217D3`, C1 `0xF487BDBA`, C2 `0x5122181F`, C3 `0xFB77F357`, C4
  `0xEF24DDFC`.
- **Delta:** `0x265B`.
- **Field XORs:** name length `dec(R+0x40)[2] ^ 0x51223E7A` (C2 + delta),
  size `dec(R+0x30)[0] ^ 0xEF250457` (C4 + delta), table
  `dec(R)[2] ^ 0xF487975F` (C1 − delta; the root record alone uses
  `0xF487E415`, C1 + delta).
- **Record checks:** `dec(R+0x10)[1] ^ C1 == 0xA5A5A5A5`,
  `dec(R+0x20)[1] ^ C2 == 0xAA55EB48`.
- **Superblock:** magic at block `0xF0`, word 3.  Checks:
  `dec(0xE0)[1] ^ C0 == 0x0B75AA69`, `dec(0xC0)[0] ^ 0x8426AAD4 ==
  0x7BD4BD07`, `dec(0x50)[1] ^ C3 == 0x14532EAB`, `dec(0x60)[1] ^ C2 ==
  0xAA55EB48`.
- Names are plaintext with junk padding; the page table and data are plain.

### Fish Hunter 4 M101–M107CN (`Fish-OS`, plaintext)

Kernel addresses are in the decompressed payload loaded at `0xC0FFF000`
(its first page precedes `_text`; Harpoon's addresses above use
`0xC1000000`).

- **No AES and no key literal:** a cramfs-like record stream in plaintext
  (profile `fish`).
- **Init constants** (stored at `0xC1C6090C`, globals `0xC1CA88C0..D0`):
  C0 `0xED8D9463`, C1 `0xBE5C1609`, C2 `0x1BF9B3AC`, C3 `0xB1AC58E4`, C4
  `0xA5FF764F`.
- **Delta:** `0x2E9B`.
- **Record** (24 bytes + name padded to 4): word 0 = name length / 4 (bits
  0–5), gid (6–13), uid (14–29); word 1 ^ C2 == `0xAA55EB48`; word 2 ^ C1 ==
  `0xA5A5A5A5`; size = word 3 ^ `0xBE5BE76E` (C1 − delta), 28 bits; mode at
  `+0x10`; table = (word 5 ^ `0xED8D65C8` (C0 − delta)) × 4, 26 bits; the
  root record alone uses `0x1BF98511` (C2 − delta).
- **Superblock:** magic `0xD4AA2684` in plain at `0x78`; `sb[0x44] ^ C0 ==
  0x53D1826A`, `sb[0x40] ^ 0x8426AAD4 == 0x69AB3EB7`, `sb[0x60] ^ C3 ==
  0x14532EAB`; root record at `0x58`, first record `0xC0`, root offset
  `0xC0` or `0x2C0`.
- **Data:** stock cramfs: `ceil(size / 4096)` LE end offsets, one zlib
  stream per page.
- **Functions:** mount `0xC101F527`, iget `0xC101F186`, record offset
  `0xC101F0F0`, lookup `0xC101FA1F`, readpage `0xC101FB99`, inflate
  `0xC101FCE8`.

### Fish Hunter 4 M400CN (`Fish4P-OS` build #38)

- **Key literal:** `Hunter4PFishV1.0` (VA `0xC18CFFA3`, payload at
  `0xC0FFF000`); Harpoon's init constants (`0xC1C64926`) and delta
  `0x3CE8`.
- **Record:** header `0x58`, uid `+0x50`, gid `+0x52`, mode `+0x54`; name
  length `dec(R+0x10)[1] ^ 0x3A9A44A4` (C2 − delta), size `dec(R+0x30)[1] ^
  0x3CED596B` (C0 − delta), table `dec(R+0x20)[2] ^ 0x9F3EE741` (C1 −
  delta; C4 + delta for the root).
- **Record checks:** `dec(R)[2] ^ C1 == 0xA5A5A5A5`, `dec(R+0x40)[0] ^ C2 ==
  0xAA55EB48`.
- **Superblock:** magic `dec(0xB8)[1]`; `dec(0x98)[2] ^ C0 == 0xA3D2B27A`,
  `dec(0xC8)[2] ^ 0x8426AAD4 == 0xB8CB3C87`, `dec(0x40)[2] ^ C3 ==
  0x14532EAB`, `dec(0x80)[0] ^ C2 == 0xAA55EB48`; root record at `0x40`,
  first record `0x130`.
- **Functions:** mount `0xC101F58E`, iget `0xC101F1DA`, record offset
  `0xC101F121`, lookup `0xC101FB60`.

M401CN and M402CN use Harpoon's kernel (`Fish4P-OS` #3, profile `fish4p`).

### Fish Hunter 4 runtime (all versions)

| Item | Value | Where |
| --- | --- | --- |
| Channel cipher | none (M101–M105CN); RC4 per direction (M107CN, M400–M402CN): 4-byte LE key, standard KSA and PRGA, keystream over LE words, set once | M102 `vPcShareRam_ResetRc4Key` `0x80633B0` (unused), `RC4_vSetKey` `0x80645E0`, `RC4_vDataCodec` `0x80646C0`; M401 `sub_8063390`, `sub_8064630`, `sub_8064710` |
| RC4 keys | `0x82675251` (chip → game), `0x80678267` (game → chip) | same |
| Body | `[payload, headers, sum]`, header register 0 = `count \| payload << 7` | M102 `_vSendTo36` `0x8063AA0`, `_uipRecvFrom36` `0x8063B60` |
| Boot (CN) | P2A loader: start `0x08080808`, ready `0xF0F0F0F0` → `0x0A0A0A0A`, DONE `0x90909090` word 1 = upload checksum, reply `0x0C0C0C0C`; reset reply `(w0, w0 ^ CRC)` | M102 `P2A_LoaderAdv_iLoadData` `0x80860E0`, `P2A_Loader_iReset` `0x8086760` |
| Boot (4P) | firmware upload key `Open pccard0 !!!` | M401 `sub_808BB70` |
| Asset cipher | none on the CN builds (plain WAVs); the 4P builds keep Harpoon's mask in the list | |
| Fish values | 1, 2, 4, 3, 20, 50, 70, 30, 40, 10, 5, 100, 10, 100 per kind (word +10 of 36-byte rows) | M102 `0x8245340`, M401 `0x82C8E20` |
| Key-in / key-out rates | 10, 20, 50, 100, 200, 500 / 1, 10, 20, 50, 100, 200, 500 | M102 `KeyInRate` `0x8208C94`, `KeyOutRate` `0x8208CAC` |
| Station keys | `Player_KeySeq`: station p bits `8p+3, 8p+2, 8p, 8p+1, 8p+5, 8p+4` (left, right, up, down, fire, bet); Test bit 78 | M102 `0x82078C0` |

### Fish Hunter 6 M601FA–M606CN (`Fish-OS`)

Fish Hunter 4's `Fish-OS` profile `fish` (constants above) and M107CN's
runtime (RC4 keys `0x82675251` / `0x80678267`, set once, `[payload,
headers, sum]`).  No asset cipher.

### Fish Hunter 6 M607CN (`Fish6Pv2-OS`)

Addresses in the decompressed payload loaded at `0xC0FFF000`.

- **Key literal:** `Fish6PHunterV2.0` (VA `0xC18D2649`).  Effective AES
  key: `11 9A 5C DA 1B 28 24 3A 6E 74 65 72 AC 64 5C 60`.
- **Init constants** (`0xC1C72920`, stored at `0xC1CBACEC..F4`): C_EC
  `0x67CC9D08`, C_F0 `0xC26938AD`, C_F4 `0x683CD3E5`.
- **Delta:** `0xC7`.
- **Record** (header `0x78`, mode `+0x72`, uid `+0x70`, gid `+0x74`; names
  AES-CBC, zero IV, junk padding): name length `dec(R)[0] ^ 0x683CD4AC`
  (C_F4 + delta), size `dec(R+0x30)[0] ^ 0x67CC9C41` (C_EC − delta), 28
  bits; table `(dec(R+0x50)[3] ^ 0xC2693974) × 4` (C_F0 + delta), 26 bits.
- **Record checks:** `dec(R+0x20)[1] ^ C_EC == 0xA5A5A5A5`,
  `dec(R+0x60)[3] ^ C_F0 == 0xAA55EB48`.
- **Superblock:** magic `dec(0xD0)[1]`; first record `0x150`.
- **Data:** page table of 16-byte AES blocks, page end in word 3; zlib
  header blanked (`78 9C` restored by the kernel).
- **Functions:** iget `0xC101F421`, inode number = table `0xC101F368`, file
  check `0xC101F279`, readdir `0xC101FC0F`, lookup `0xC101FE2B`, readpage
  `0xC102007A`, block read `0xC101F666`, block decrypt `0xC101F248`, inflate
  `0xC1020214`.
- **Executable layer:** `/Fish6P/fish` is FPGA-cipher encrypted.  At boot
  the kernel (`0xC100133A`) mounts a tmpfs at `/Fish6P.bin` and runs
  `/usr/bin/info /Fish6P/fish /Fish6P.bin/fish Hello-Fish6PV2.0` (argv table
  `0xC16ED100`): key string to the FPGA (`0x6607`, `0x40106606`, `0x6608`),
  derived key back with `0x80106605`, `0xC0106610` over 64 KiB chunks.
  Mask for that key `daf30972a1f28a9577c4d09897983890` (feature
  `exe_mask`), recovered from the ELF `e_ident`; the output keeps the
  file's 2,698,336 bytes.
- **Asset mask** `567c8f1f6245c7a43f62a3a2996d3d3b` (sound and action
  files), from the WAV headers (45/45 decode `RIFF`, `WAVEfmt `, PCM,
  `data`).
- **ASIC firmware:** embedded (`0x824BBE0`, `0x80000` bytes), upload key
  `PC Card 0 Opened` (`sub_808BB30`).

| Item | Value | Where |
| --- | --- | --- |
| Channel cipher | each word XOR a 32-bit key per direction (the "RC4" context holds one key word) | key set `sub_80674F0`, codec `sub_8067550` |
| Keys | `0x82675251` (chip → game), `0x80678267` (game → chip) | `sub_8065350` |
| Re-keying | game → chip: message 5 words 11 / 12 (next header register 0..63, next key); chip → game: message 42 word 0 (taken once), message 6 word 12 (register) | `sub_8063BF0`, `sub_8064620` |
| Body | `[running sum, payload, headers]`, the sum shared by both directions | `sub_8064340`, `sub_8064480` |
| Asset key | message 43, 16 bytes, to the FPGA (`sub_8065590`) | `sub_8069040` |
| Fish values | as Fish Hunter 4; 13 kinds in the catch messages | `0x82CC060` |
| Station keys | `Player_KeySeq` as M102, six stations | `0x820E1E0` |

### Fish Hunter Final 6 U102CN (`fish6`, `fish6p`, `fish44`)

Kernels: `fish6` `Fish-OS` (profile `fish`), `fish44` `Fish4P-OS` #3
(`fish4p`), `fish6p` its own build with `Fish6Pv2-OS`'s ROFS key and
constants (`fish6pv2`).  Addresses: `fish6`'s executable.

| Item | Value | Where |
| --- | --- | --- |
| `fish6p` executable | FPGA cipher, kernel key string `Hello-Fish6PV2.0` (as M607CN) but mask `3af00e36a3aa82d3751050d1c5989932` (`exe_mask`), from the ELF `e_ident`; the file's 3,157,008 bytes | `/Fish6P/fish` → `/Fish6P.bin/fish` |
| Asset masks | `fish6` `2516b6794a33aef4f6ec05cbe169092f`, `fish44` `efbf4b780af0631b50c73d2ba5e7ac77`, `fish6p` `c515b13d486ba6b2f4388582b369a88d` | WAV `fmt ` blocks (PCM, 44.1 kHz mono 16-bit): 91/117 (`fish44` 10/11) agree, the rest are stereo |
| FPGA key | 16 bytes from the dongle (data object 49, bytes 0..15; default `xxxxxxxxxxxxxxxx`), bytes 0..7 replaced by the device ids of four PCI cards: class/vendor `0000`/`11AA` (Actel), `0200`/`10EC`, `0300`/`10DE`, `0600`/`8086` | `sub_806AB30`, `FAFC_iCombineHWInfoKey` `sub_8069EE0`, set `sub_806AA60` |
| Sentinel dongle | SafeNet Sentinel Keys, client linked in, `/var/run/sentinel/u.daemon`; developer id `0x5E07A0E1`, license `36435`, flags `0x20`; data object feature 49 read in 16-byte blocks, decrypted by AES feature 43 | `sub_806D880`, `sub_806D340` |
| Sentinel API entries | `55 89 E5 83 EC 38 C7 45 D8 <n> 00 00 00`, n = 1 GetLicense, 2 QueryFeature, 3/4 Read/WriteString, 5/6 Read/WriteInteger, 7/8 Read/WriteRawData, 9 CounterDecrement, 10/11 Encrypt/Decrypt, 12/13 Verify/Sign, 15 ReleaseLicense | `0x82352CA`.. |
| Dongle data (plaintext) | 16 game → chip key, 20 chip → game key, 24 running-sum start, 28/32/36 `0x100002D0`, `0x10000300`, `0x10000320` (`fish6` checks them, else `jmp $`; `fish44` does not), 64..75 fish per kind 0..11 in the opening scenes (≤ 39) | `PcShareRam_MainInit` `0x80695E0`, `sub_80692D0`, `sub_8083B20` |
| Plugin's dongle | AES key `IGS-FHF6-SNTL-43`, keys `0x80678267` / `0x82675251`, sum start 0 (invented) | `games/fishhunterfinal6` |
| Channel | each word XOR a 32-bit key per direction; `[running sum, payload, headers]`, the sum shared; game: message 5 words 9 / 10 next register / key; chip: message 6 word 12 register, message 37 key (taken once) | `sub_8067290`, `sub_80673D0` |
| Chip image | `fish6`: `asic36.bin`; `fish44`, `fish6p`: embedded (`0x82A3E20` in `fish44`, `0x80000` bytes), not uploaded (DONE word 1 = 0) | `sub_809C460` |
| System password | 12 digits: settings words 26..37 (default zeros), or the built-in `860222995048`, or a code for the page's challenge (below) | `sub_8096A30` |
| Challenge code | challenge: 8 octal digits from a random word; code digits 5, 11 pick row `d11 + 10·d5` of a 10-digit table (`0x825F5C0`); the other 10 digits minus the row mod 10, permuted by the row, read as a decimal number, RC4 (state `0x85C8680`, key word `0x093C3E46`) → 3-bit groups must equal the challenge; the bits above set the difficulty ceiling (settings word 47, ≤ 2) | `sub_808DCF0`, `sub_808C500`, `sub_806BD50` |

### Fish Hunter Plus 6P M602CN (`Fish6Pv2-OS`)

M607CN's kernel (same image): ROFS key `Fish6PHunterV2.0`, profile
`fish6pv2`, the same `info` key string.

| Item | Value | Where |
| --- | --- | --- |
| Executable | FPGA cipher, mask `3af00e36a3aa82d3751050d1c5989932` (`exe_mask`, as FHF6 `fish6p`), from the ELF `e_ident`; 2,703,776 bytes | `/Fish6P/fish` → `/Fish6P.bin/fish` |
| Asset mask | `a526c869480914e0bb9be3ef8972888d` | the first four blocks of 48 sound and action files M607CN has byte-identical: 192/192 agree |
| Channel keys | `0x82675251` (chip → game), `0x80678267`, XOR per word as M607CN; chip's next key in message 43, asset key in 44 | `sub_8065550`, `sub_8063FC0` |
| Chip image | embedded (`0x824CBE0`, `0x80000` bytes), upload key `PC Card0 Opening`, not uploaded | `sub_8065550` |
| Fish values | 1, 2, 4, 3, 20, 50, 70, 30, 40, 10, 5, 100, 200 (lobster), then the golden fish 10, 100 (not in the catch messages) | `0x82CD140` |

### Fish Hunter SKL M103CN, M104CN (`FishSKL-OS`)

| Item | Value | Where |
| --- | --- | --- |
| ROFS key literal | `SKLHunterFish-V1` (VA `0xC18CFBE9`), profile `fishskl` | `init_igs_rofs_fs` `0xC1C64926` |
| ROFS init constants | `0xACA4718D`, `0xA4C046DA`, `0x0165E37F`, `0xAB300837`, `0xBF63269C`; field XORs are the constants − `0x85D0` (root table: + `0x85D0` on the fifth) | `0xC1C64926` |
| Superblock | 336 bytes; magic block `0xD8` word 0; root record at `+0x40` (`dec(0x40)[2] ^ C4 = 0x14532EAB`); game version `dec(0xB8)[2] ^ C1 = 0x08643757`, game type `dec(0xE8)[2] ^ 0x8426AAD4 = 0x2882DB59` | `0xC101F795` |
| Record checks | `dec(R+0x00)[2] ^ C2 = 0xA5A5A5A5`, `dec(R+0x60)[3] ^ C3 = 0xAA55EB48` | `0xC101F376` |
| Channel keys | `0x82675251` (chip → game), `0x80678267`; M104CN XOR per word (re-keyed, as M607CN), M103CN RC4 set once | M104 `0x8065330`, M103 `0x80633A0` |
| Chip image | embedded (M104 `0x824ABE0`, M103 `0x8248FC0`, `0x80000` bytes), upload key `Pccard0 Open !!!`, not uploaded | `0x8065330`, `0x8064620` |
| Asset mask | M104CN `d120871f9dd7078780c64b8915e1ee1f`; M103CN assets are plain | M104CN: the M607CN plaintext of shared files, 260/260 blocks |
| Fish values | 1, 2, 4, 3, 20, 50, 70, 30, 40, 10, 5, 100, 120, 250 (14 kinds in the catch messages) | M104 `0x82CB060`, M103 `0x82C8440` |

### Fish Hunter SKL2 M105CN (`FishSKL2-OS`)

| Item | Value | Where |
| --- | --- | --- |
| ROFS key literal | `OSFSFishSKLv2-RF` (VA `0xC18F6670`), profile `fishskl2` | |
| ROFS constants | the image's own checks give them: `K0 = dec(0xE0)[0] ^ 0x130A65DC` = `0x394C4971`, `K1 = dec(R+0x20)[2] ^ 0xA5A5A5A5` = `0x2A462CAD`, `K2 = dec(R+0x60)[2] ^ 0xAA55EB48` = `0x8FE38908`, `K3 = dec(root+0x20)[2] ^ 0x14532EAB` = `0x25B66240`; fields XOR `K ± 0xAADE` | mount `0xC102037D`, inode `0xC101FF5B`, size/table `0xC101FEA2` |
| ROFS page head | pages longer than 0xA0 bytes: the first 0xA0 bytes AES-CBC, zero IV, the ROFS key | readpage `0xC1020C32`, `0xC101FC60` |
| Stage 1 | `/sbin/spfdisk`: `/mnt/head` = p3 sector 1,921,665 (1 KiB), `/mnt/GECA` = p3 sector 1,911,234 (1 KiB) + `/usr/sbin/grub`; tag `-FHSKLv2`, `--james` → `__GAME_FISHSKLV2_HF_H__` | `sub_8048200` |
| Stage 2 | GECA: pieces `/usr/lib/libqtx<d>.so`, `137865429`, cut `s` 6 +2, `t` 30 −1, into `/FishSKLv2/fish` | `main` `0x8048620`, `sub_80487A0` |
| Executable | `/bin/bzcat /FishSKLv2/fish Start_FishSKL-v2`: FPGA cipher, mask `002f982b91490ee237fce79e01212cd0` (`exe_mask`, from the ELF `e_ident`); 3,091,296 bytes, the ELF's 3,091,292 | kernel strings `0xC18E7020` |
| Asset mask | `182df00e9cc1618f814d39387e5f4c5a` | M607CN's plaintext of shared files: 220/220 blocks |
| Sentinel dongle | developer `0x5E07A0E1`, data object 47 (and 48, read raw), AES feature 43; 0..15 asset key, 16/20 game/chip keys, 24 sum start, 188/192/196 words answered in message 45 | client thread `0x806ABA0`, main init `0x806D720` |
| Plugin's dongle | AES key `IGS-FHSK2-SNT-43`, keys `0x80678267` / `0x82675251`, sum 0, words `0x534B4C32`, `0x46484E54`, `0x105` (invented) | `games/fishhunter6` |
| Chip loader | `P2A_LoaderAdv`: hello `r ^ 0xAA55AA55`; ready `0x55AA55AA` → `0x5A5A5A5A`; done `0xAA55AA55` (word 1 the upload's sum) → `0xFFFF`; image `0x829A3C0`, `0x90000` bytes | `0x8094A80` |
| Fish values | 1, 2, 4, 3, 20, 50, 70, 30, 40, 10, 5, 100, 150, 500, 120, 250 | `0x832AA00` |
| Coin rate | 1:1, 1:2, 1:3, 1:4, 1:5, 1:10, 2:1 | `0x8257660` |

### Demon Hunter M202CN, M100CN (`DemonHunter-OS`)

| Item | Value | Where |
| --- | --- | --- |
| ROFS key literal | `Hunter_DemonV1.0`, profile `demonhunter` | |
| ROFS constants | field XORs `0xD02D3979` (name length), `0xBEEF2E50` (size), `0x7587D5D4` (table): the init constants − `0xA37E`; magic block `0xD8` word 3 | |
| Channel keys | `0xCD4CABED` (chip → game), `0xADECB0A7`, XOR per word (re-keyed, as M607CN); chip's next key in message 41 (M100CN 40) | M202 `0x80660E0`, M100 `0x8065EB0` |
| Chip image | embedded (M202 `0x8246BE0`, M100 `0x8242D80`, `0x80000` bytes), upload key `Open pccard0 ok!`, not uploaded | same |
| FPGA AES key | M202CN: message 42's 16 bytes; M100CN: `xxxxxxxxxxxxxxxx` (none sent); only the mask matters to the loader | M202 `0x8066410` |
| Asset mask | M202CN `b687a2c38f874bcdfd98278e458c1332`, M100CN `ed81f69cefa75699ff91a782050c3e22` | M100CN: M202CN's plaintext of shared files, 42 blocks agree |
| Fish values | M202CN 1, 2, 4, 3, 20, 50, 70, 30, 40, 10, 5, 100, 200, 120; M100CN the first 13 | M202 `0x82CFB80`, M100 `0x82C6320` |

### Crazy Shoot M100CN (`CrazyShoot-OS`)

| Item | Value | Where |
| --- | --- | --- |
| ROFS key literal | `LsT9eNJaHQb2zmMw`, profile `crazyshoot`; magic block `0x100` word 3 | |
| ROFS fields | name length `dec(R+0x50)[1] ^ 0x1F011239`, size `dec(R+0x30)[3] ^ 0xA1075718`, table `dec(R+0x00)[1] ^ 0xBAA513A0` (fitted on the records: names, children ranges, sizes) | |
| p3 checks | the IGS_SHFS 4 header's words `0x54..0x60`: `0xBEA292C1 0x8021DD2A 0xCDD3E1A9 0xE852AC59` | |
| Stage 1 | `/usr/sbin/pegan`: `/mnt/head` = p3 sector 2,001,250 (1 KiB), `/mnt/GECA` = p3 sector 1,999,160 (1 KiB) + `/usr/bin/urcod`; tag `-CrazyShoot`, `--james` → `__GAME_CRAZYSHOOT_E21_H__` | `sub_8048200` |
| Stage 2 | GECA: pieces `/usr/lib/libjdf<d>.so`, `861574239`, cut `s` 3 +5, `t` 32 −2, into ramfs `/ShootBack/CrazyShoot` | `main` `0x8048620`, `sub_80487A0` |
| Executable | `/usr/bin/robn /ShootBack/CrazyShoot /ShootBin/CrazyShoot Ny35TtMaPq29AoLL`: FPGA cipher, mask `11167e6fa2339b1548c1202838a65463` (`exe_mask`, from the ELF `e_ident`), whole file in 64 KiB pieces; 15,479,760 bytes, the ELF's 15,479,748 | `main` |
| Chip image | `A36ROM` in `libPcShareram.so` (`0x90000` bytes), `P2A_LoaderAdv` | `iPcShareRam_MainInit` `0x32C62` |
| HASP key | feature 18, the vendor code in the plugin; RO memory 16 game → chip key, 20 chip → game key, 24 running-sum start, 28..39 message 0x30, 40 game parameters (byte 0 = 4: the 30 s balloon round) | `THaspKeyPro` |
| Plugin's HASP memory | keys `0x31534B43` (game → chip), `0x43534B31`, sum 0, words `0x43524153 0x5A595348 0x100` (invented) | `games/crazyshoot` |
| FPGA file cipher key | message 0x1D (16 bytes); the plugin sends `CrazyShootFAFC01` (invented); unused by the loader | |

### SangoMario (recovered, no OS)

| Item | Value | Where |
| --- | --- | --- |
| Channel cipher | RC4, 32-bit key as 4 little-endian bytes, stream kept between batches | `sub_8066730` (schedule), `sub_80668F4` |
| First keys | `0x82675251` ASIC → game, `0x80678267` game → ASIC | `sub_80629F3` |
| Re-key | ASIC: message 3 word 8 (index, 24-bit key); game: message 12 word 2, random 24-bit | `_uipRecvFrom36` `0x8063170`, `sub_8062F97` |
| Plugin's ASIC key | `0x5A6E31` (invented) | `games/sangomario` |
| Asset mask | `d6467a35a3f0567e9770edd09d26564e` | below |
| Old ext3 under Westtrip MD018CN | starts at disk sector 771,120; backup superblock block 163,840 (group 5); 4 KiB blocks, 8,144 inodes per group | [[SangoMario]] |

## E2000: Gold Captain (`GoldCaptain-OS-e65`, Linux 2.4.31)

Details: the E2000 part of [[Disk Formats]].  Nothing is
encrypted on disk; the constants below are integrity checks and the
executable-assembly recipe.

| Item | Value | Where |
| --- | --- | --- |
| Root ROFS magic | `0xD4AA2681` at p2+`0x4C` | kernel `0xC04849F1` |
| Root ROFS minor check | `sb[0] ^ magic == 0x55AA48EB` | `0xC0484A28` |
| Game type check | `sb[4] ^ root_version == 0xAD2423DB` (root_version `0xDB5A3430`) | `0xC0484A69` |
| Inode version check | `inode[0] ^ root_version == 0xEC3BC248` (inodes store `0x3761F678`) | `0xC04845ED` |
| IGS_SHFS magic | `0xD4AA2682` (`…83` byte-swapped) | `0xC0488506` |
| IGS_SHFS game type / version | `0xAD2423DB` / `0xEC3BC248` | `0xC04884B9` / `0xC04884D9` |
| IGS_SHFS major / minor | `0xDE5550B3` / `0x8448B33B` | `0xC0488C59` / `0xC0488C79` |
| Stage-2 stub (GECA) | p1 sector 6813, 1 KiB, + `/lib/libdb0.a` | `/bin/csh` `sub_80481D0` |
| Executable head | p2 sector 125515, 1 KiB | same |
| Piece order / trim | `47632518`, 1004 KiB, −17 per piece | GECA `0x804B54C` |
| Product string | `GoldCaptian-E2000-v1-e65` (sic) | csh, GECA |
| IGS036 message-key RC4 keys | `PRIGS036\0` (IGS036 → game), `PR_LINUX\0` (game → IGS036); standard RC4, continuous stream per direction | game `sub_80CCA10`, RC4 `sub_8070940` / `sub_8070610` |
| Message key | `rand() % 100000`, XORed over the payload words | `sub_80CD050` / `sub_80CD100` |
| BIOS fingerprint port | `/dev/roio` ioctl `0xFC`, address `^ 0x1FB8408E`, data `^ 0xB8` | game `sub_813B760` |
| Accepted BIOS (group 1) | `0xFE0C1` `L4S5MG3`, `0xFEC84` `6A6IXE19C-00`, `0xFECDF` `I6A6IXE19` | table `0x8173320` |
| PLX card | PCI9030, vendor `0x10B5`, serial `Pci9030-0`, SDK 4.3.0 | `sub_80CE840`, `sub_806B9D0` |

## E2000: Pirate Revenge m101cn (`PirateRevenge-OS-57P`, Linux 2.4.31)

Same filesystems and integrity constants as Gold Captain (the IGS_SHFS
superblock is the plain layout, without game type or version).  Game
addresses are in p3's `sship` (symbols kept).

| Item | Value | Where |
| --- | --- | --- |
| Stage-1 loader | `/bin/HWtest`, argv `/etc/rc.d/rc0.d __KERNEL__ "-no-print -PR"` | kernel strings `0x3DC20D` (decompressed) |
| Executable head | p1 sector 6813, 1 KiB | HWtest `sub_80481D0` |
| Stage-2 stub (GECA) | p2 sector 125515, 1 KiB, + `/etc/rc.d/rc0.d` | same |
| Pieces / skip | `/etc/rc.d/rc<d>.d`, order `6415237`, skip 9 KiB, +4 per piece | GECA `0x804B34C` (skip, step, mode 1 = add), `0x804B358` (order) |
| Product string | `PirateRevenge-E2000-v05-e61` | HWtest, GECA (`--james`) |
| IGS036 message-key RC4 keys | `PRIGS036\0`, `PR_LINUX\0` (as Gold Captain) | `ShareramOperator_ResetRC4Keys` `0x80CCE80` |
| Message key | `rand() % 100000` | `ShareramOperator_BufferToShareram` `0x80CD360` |
| BIOS fingerprint | `/dev/roio` ioctl `0xFC`, `^ 0x1FB8408E` / `^ 0xB8`; group 1 as Gold Captain | `BIOS_CRC` `0x813A4D0`, table `motherboard_serial_number` `0x8171760` |
| Settings | 754 words (`SaveData` `0x8796480`); disk copy `/fec_data/gameset.bin` = `SHIP_800` + `0xBC8` bytes | `SettingSaveData` `0x8076F20` |
| Rudder calibration | settings words 742, 743, 744 (`GameRudder_Init(w743, w742, w744)`) | `SettingLoadData` `0x80771B0` |
| Key bits | 0 right, 1 left, 2 bomb, 3/4 coin, 5 test, 6 service, 7 ticket | `CRKey_Init` `0x80CBA30` |
| Operator password | settings word 753 (default 1234); 7548 is accepted as the old password when changing it | `SettingSetPassword` `0x807C7C0` |
| `gameset.bin` magic | `SHIP_800`, no checksum ([[Format PRSET]]) | `SettingSaveData` `0x8076F20` |

## E2000: Go Go Ball 2 DX (`GoGoBall2-OS-e63`, Linux 2.4.31)

Same filesystems as Gold Captain; IGS_SHFS game type `0x5CAAEC43`, version
`0x55BBF972`, major `0x2FDB9F2B`, minor `0x3DC88801`.  Game addresses are
in the assembled `pitch` (stripped).

| Item | Value | Where |
| --- | --- | --- |
| Stage-1 loader | `/bin/csh`, argv `/etc/rc.d/rc0.d __KERNEL__ "-no-print -GGB2"` | kernel strings |
| Stage-2 stub (GECA) | p1 sector 6692, 1 KiB, + `/etc/rc.d/rc0.d` | csh |
| Executable head | p2 sector 129912, 1 KiB | csh |
| Pieces / skip | `/etc/rc.d/rc<d>.d`, order `2163547`, skip 168 KiB, −17 per piece; ramfs `/GoGoBall2/linux`, file `pitch` | GECA `0x804B3CC` (skip, step, mode 2 = subtract), main `0x8048718` |
| Product string | `GoGoBall2-E2000-v1-e63` | csh, GECA (`--james`) |
| IGS027A packet RC4 keys | 12 bytes `EncodeGGB   ` (game → chip, state `0x8546260`), `DecodeGGB   ` (chip → game, `0x8546680`); standard RC4, continuous | `sub_80832F0`; RC4 `sub_808BB50` / `sub_808B800` |
| Packet checksum | word 17 = sum of words 18..57 (plaintext) | `sub_8083470`, `sub_80834E0` |
| Re-key (type 16) | 20 bytes: function 0 mday, hour, min, sec, ms (chip → game); function 1 ms, sec, min, hour, mday (game → chip) | `sub_8083550`, `sub_8083610` |
| Mailbox | BAR3 byte 0 = sequence (1..15) \| port (`0x20`, `0x30`, `0x50`); chip answers `next \| 0x40`, start-up `0x80`; doorbell BAR3+14 | `sub_806B3D0`, `sub_806B290` |
| BIOS fingerprint | as Gold Captain (group 1) | table `0x81E3560`, check `sub_81A1B10` |
| Light-curtain calibration | factory `390, 292, 187, 249, 0, 800, 0, 600, 0, 78, 0, 46` | `0x81E5EE0` |
| Key bits (type 13) | 1 KEY2, 2 KEY1, 6 test, 7 service, 30 coin | `sub_8063A10` |
| Region (type 18, u16 at 8) | 1 `0CN`, 2 `0HK`, 3 `0FA`, 4 `0US`, 5 `0KR`, 6 `0TL`, other `0TW` | `sub_8072270` |
| Bookkeeping block | 1044 bytes from `0x8540380`, IGS027A command 48 (header words 0, 1, 3 = 4, 1, 1044); yearly copy `/rf_data/<year>.bin` ([[Format GGBBOOK]]); no checksum | `sub_8073F70`, `sub_8074400` |

## E2000: Speed Rider m109cnc (`SR-E2000-v1-e64`, Linux 2.4.31)

IGS_SHFS game type `0x3AEF3EEC`, version `0xF14C5AEA`, major `0x499E4D84`,
minor `0x993F2B99`.  Game addresses are in the assembled `SR` (stripped).

| Item | Value | Where |
| --- | --- | --- |
| Stage-1 loader | `/bin/csh`, argv `/etc/rc.d/rc0.d __KERNEL__ "-no-print -SR"` | GECA `main` |
| Stage-2 stub (GECA) | p1 sector 7145, 1 KiB, + `/etc/rc.d/rc0.d` | csh |
| Executable head | p2 sector 114921, 1 KiB | csh |
| Pieces / cut | `/etc/rc.d/rc<d>.d`, order `147568329`; skip `s` = 17 KiB +3, drop `t` = 413 KiB −9 per piece; ramfs `/sr/exec`, file `SR` | GECA `0x804B5AC` (s, step, mode 1 = add, t, step, mode 2 = subtract), `sub_8048958` |
| Product string | `SR-E2000-v1-e64` | GECA (`--james`) |
| IGS036 message RC4 | 8 bytes `ILoveIGS` (no NUL), one continuous stream for both directions; sub-message 1 re-keys with entry n of the 9-byte key table | init `sub_82D9B20`; table `0x893D5C0`; RC4 `sub_82DB940` / `sub_82DBA40` |
| Message key | header +8 (RC4); words +32..+60 and the sub-messages XOR it | `sub_82DA7A0`, `sub_82DAE40` |
| Sequence | status = BAR3 register 3 low byte; the game writes `(s+1) \| 0x80` to registers 0..6, then `s = (that+1) \| 0x80` | `sub_82DA590`, `sub_82DA620`, `sub_82DA650` |
| Sub-message | `[len, type, data…, (sum of the others) \| 0x80]`, a 0 length ends the list | `sub_82DA670`, `sub_82D99F0` |
| Versions (sub-message 3) | words 1, 2, 3, 0 = `0, 1, 0x30001, 100`; 5, 6, 7, 4 = `0, 1, 0x30001, 109` | `sub_832C120` |
| NVRAM blocks | 264, 660, 3604, 1444, 1444 bytes | `0x893D944` |
| Controls calibrated | block 0 byte 135 (version word 3 at byte 0) | `sub_830E9B0`, `sub_83031C0` |
| Zip prefixes | 2000 bytes per archive; index by name: 0 `OGRE.`, 1 `MENUUI.`, 2 `RACEUI.`, 3..6 `GREATDAM.` `SHANGHAI.` `TAIPEI.` `HEYLONG.`, 7..10 the `A` variants, 11 `FACTORY.`, 12 `CHAMPION.` | `sub_82D9D70`, `sub_82DA320` |
| Button events (0x30/0x31) | chip button → index: 6, 2, 3, 0, 1, 7, 5, 4 | `0x893D480` |
| Member-card bit order | 672 words (sub-message 0x42); code alphabet 128 bytes | `sub_846AA30`, `0x8948AE0` |
| Model numbers | `M:M-109CNC`, `O:S-109CNC`, `I:S-100CNC` | static init `sub_80BBB40` |
| Rank / ghost file checksum | u32 at 0 = sum of `x = b ^ (k >> 8)` over bytes 4.., `k` u16 from `0xD971`, `k = (x + k) * 0xCE6D + 0x58BF`; then `RevisionL:` and version 6 (rank) / 3 (ghost); the data itself is plaintext ([[Format SRSAVE]]) | `sub_8330610`, `sub_83307E0` |
| `.he` header check | u32 at 4 = XOR of the 13 header words ([[Format SRSCENE]]) | `sub_82D6D50` |
| `.desc` layout id | `46a6e077-6aca-4fee-a4e6-2de0b8f6b136@-8589870558996807058` (line 6 must equal it) | `sub_8330DD0` |
| Zip prefix cut | 2000 bytes per `.zipsep` ([[Format ZIPSEP]]) | `sub_82DA320` |

## E2000: Speed Driver 2 (`SD2-E2000-v05-e61`, Linux 2.4.31)

IGS_SHFS plain layout (major 2, minor 1).  Game addresses are in the
assembled `sd2` (stripped).

| Item | Value | Where |
| --- | --- | --- |
| Stage-1 loader | `/bin/HWtest`, tag `-SD2` | |
| Stage-2 stub (GECA) | p2 sector 114921, 1 KiB, + `/etc/rc.d/rc4.d` | GECA constants `0x804B54C` |
| Executable head | p1 sector 7145, 1 KiB | HWtest |
| Pieces / cut | `/lib/libc<d>.so`, order `143287569`; skip `s` = 3 KiB +4, drop `t` = 141 KiB −9 per piece; ramfs `/race/exec`, file `sd2` | GECA `0x804B54C` |
| IGS036 message RC4 | 8 bytes `ILoveIGS`, chip → game only, never re-keyed | init `sub_810FE68`; RC4 `sub_808D438` / `sub_808DD42` |
| Message key | header +20 (RC4); the sub-messages, the game's length (+24) and state (+60) XOR it | read `sub_81102C2`, write `sub_8112496` |
| Sequence | as Speed Rider; status also at BAR2 +0x3000 | `sub_811013C`, `sub_81101D2`, `sub_8110208` |
| Sub-message | `[len, type, data…, (sum of the others) \| 0x80]`, a 0 length ends the list | `sub_810FB26`, `sub_811021A` |
| `data.hdr` prefix (0xB2) | 128 bytes: u32 143 (directories), records `{u32 first file, name}` `data`, `data\2d` (0), `data\2d\ui` (0), `data\2d\ui\mark` (39), `data\2d\operator` (68), `data\2d\effect` (72), `data\2d\effect\lensflare` (72, no NUL); the file's first byte is the XOR of the prefix (`0xDD`) | `IGS_PK::LoadHead` `sub_808CBF0` |
| `data.ZPK` | `zlPack 0002`; entries: u32 size, zlib; directory in `data.hdr` ([[Format ZPK]]) | `zlPack::Open` `sub_81BC9E0`, uncompress `sub_81B9810` |
| `.he` check word | XOR of the 13 header words after it | `sub_82F2110` |
| AI data versions | `.aip` ≤ 0.54, `.aii` ≤ 0.44, `.ail` ≤ 0.45; field thresholds 0.4207, 0.43, 0.44, 0.45, 0.54 (compare margin 0.001) | `sub_82FE114`, `sub_82FD0B4`, `sub_8301012`, `sub_83032A8` |
| Stock replay mark | `.rpd` bytes 0..2 `IGS`: the replay's car and refit are not applied | `sub_80FBACC` |
| Store settings (0x39) | free play, start coins 1P/2P, continue coins 1P/2P | `sub_8114B88` |
## E2000: Panda Family (CN) (`PF-E2000-v1-e65`, Linux 2.4.31)

IGS_SHFS game type `0x2AD566DC`, version `0xEDEB1E16`, major `0x59A415B4`,
minor `0x85986F65`.  Game addresses are in the assembled `PF` (stripped).

| Item | Value | Where |
| --- | --- | --- |
| Stage-1 loader | `/bin/csh`, tag `-PF` | |
| Stage-2 stub (GECA) | first KiB of `/bin/tcsh` + `/bin/ksh` (feature `geca_head`) | GECA constants `0x804B5CC` |
| Executable head | p1 sector 6658, 1 KiB | csh |
| Pieces / skip | `/lib/libfun<d>.so`, order `413256`, skip 2 KiB, +12 per piece; ramfs `/linux`, file `PF` | GECA `0x804B5CC` |
| IGS036 packet RC4 | 7 bytes `RC4_36` (chip → game, state `0x86E17A0`), `RC4_PC` (game → chip, `0x86E1C00`), NUL included; OpenSSL RC4 over the checksum word only, continuous per direction | `sub_80726A0`; RC4 `sub_804DEA0`, `RC4_set_key` `sub_804DDA0` |
| Packet checksum | 32-bit sum of bytes 4..n−1; those bytes XOR its low byte | `sub_8072880`, `sub_8072990` |
| Status | BAR3 registers 0..3 low bytes: sequence \| length << 8; game writes sequence + 1 to registers 0..6, doorbell BAR3+14; first sequence 1 | `sub_804E4D0`, `sub_804E470`, `sub_804E360`, `byte_81C19B4` |
| Sub-message handler | `[type, length u16, data]` | `sub_8072E40` (`ShareRAM_36Packet_Handler`), add `sub_8072820` |
| Key bits (type 2) | 0..3 1P, 4..7 2P, 8 service, 9 test; keyboard fallback `asdfhjklv678` | `sub_8072B90`, table `0x8153F00` |
| Settings | 3132 bytes at `0x86EF2A0`; check `sub_8077C90`; defaults `sub_8078C20`: 2 coins / 1 credit, password 1234, volume 4/4, tickets on, 5..15, camera on | load `sub_8078EF0`, store `sub_8078FC0` |
| Models | `M:M%03d%s` (`M100CN`), `I:S%01d%02d%s` / `O:S…` from types 5 / 6 | `sub_8077D60` |
| Camera | `/proc/video/dev/video0..4`: `TP6800`, `TP6810`, `OV511`, `IP293 USB Camera` → types 1..4; photo when found and the setting is on | `libIGS_API` `CameraInfo_Read`; `sub_8068470`, `sub_808C2D0` |

## E2000: We Dance Online 2 (`WeDo-e2000-v1-e64`, Linux 2.4.31)

IGS_SHFS game type `0x8E1673C2`, version `0xB30596F1`, major `0xFD6700AA`,
minor `0xDB76E782`.  Game addresses are in the unpacked `wedo` (symbols
kept); launcher addresses in `poweron` (stripped).

| Item | Value | Where |
| --- | --- | --- |
| Stage-1 loader | `/bin/tcsh`, tag `-WeDo` | |
| Stage-2 stub (GECA) | p1 sector 6693, 1 KiB, + `/etc/rc.d/rc0.d` | GECA constants `0x804B5EC` |
| Executable head | p2 sector 129918, 1 KiB | tcsh |
| Pieces / skip | `/etc/rc.d/rc<d>.d`, order `314256`, skip 299 KiB, −3 per piece; ramfs `/WeDo/exec`, file `poweron` (the launcher) | GECA |
| `wedo` packer | UPX 3: l_info version 13, format 12 (linux/elf386), NRV2E (method 8), no filters; 3,220,000 → 8,254,965 bytes; original entry `0x8055670` | `romtool/igs_upx.py` |
| IGS027A packet RC4 keys | 12 bytes `EncodeGGB   ` (game → chip), `DecodeGGB   ` (chip → game), as Go Go Ball 2 | `protect_vKeyInit` `0x807C580` |
| Re-key (type 16) | as Go Go Ball 2 | `protect_vEncodeKeySet` `0x807C7B0`, `protect_vDecodeKeySet` `0x807C870` |
| `/dev/tdcr` cipher | RC4 variant: KSA `t = S[i] + 3; j += key[k] + t + 0x11; S[i] = S[j]; S[j] = t` (32-bit S), standard PRGA on the words' low bytes; key `abcdef123456` (12 bytes) for `system/CFVER` | kernel `cpu/tdcr` fops `0xC05C8B20`: ioctl `0xC01B9B88`, KSA `0xC01B9CB0`, PRGA `0xC01B9DB0`; game `protect_pvMalloc` `0x807CFA0` |
| `/dev/tdca`, `tdcm`, `tdc3` | modes 2..5 (key `1234` for 2, 3); unused by the game | `protect_prfopen`, `protect_pvMalloc` |
| BIOS fingerprint | `/dev/roio` as Gold Captain; group 5: `0xF086E` and `0xFEC7C` `i852-W83627HF`, `0xFEC8A` `6A69YILTC-00`, `0xFECDE` `Ph6A69YILT` | `bios_serial_number` `0x852B9A0`, `BIOS_CRC`; launcher table `0x80507C0` |
| Key bits (type 1) | 0 OK, 1 up, 2 down, 3 right, 4 left, 5 service, 6 test; keypad 15 `1`, 11 `2`, 7 `3`, 16 `4`, 12 `5`, 8 `6`, 17 `7`, 13 `8`, 9 `9`, 18 `*`, 14 `0`, 10 `#` | `m_saKeyMap` `0x8658060`, `key_iTest` `0x805D100` |
| Region (type 14, u16 at 8) | 1 China, 2 Hong Kong, 3 other, 4 USA, 5 Korea, 6 Thailand, other Taiwan; language 1 CN for 1, 2 EN for 4..6, else TW | `version_iInit` `0x8081420` |
| Network registration (type 18) | 80 bytes: store id, CPU key, MAC key, net and program versions (`"7"` at 28); copied to SysV shm key 3293 by the launcher | `net_iInit` `0x817F3E0`; `poweron` `main` `0x804A430` |
| Book-keeping file | `info/bookEnc.bin`: byte `i` XOR `(i − 20)` over 1040 bytes | `book_iIgs036Read` `0x809D760` |
| Avatar tables | `model/*.mlt`, `npc_list.lst`, `clothes_probability.ini`: every byte + 5 ([[Format WEDO TABLES]]) | `cardinfo_iTransDecode` `0x8153140`, `cardinfo_iTransEncode` `0x81530C0` |
| KoNet static AES-256 (ECB) | `KONETv0.1IGS2008` + `B0 DF BB 52 BF 57 B4 4C` + `ARCADE10`: `4B4F4E455476302E3149475332303038B0DFBB52BF57B44C4152434144453130`; login 0x11 and registration 0x21–0x23 | `net_iConnect` `0x817F820`, `net_iReg` `0x8181260` |
| KoNet session AES-128 (ECB) | the cabinet's keycpu (registration +4, 16 bytes; default `4a0f0000000802069d640000fffbebbf`) | `net_vRecv` `0x817FBB0` |
| KoNet HMAC-MD5 | key keymac (registration +20, 6 bytes; default `00145e7ea824`) ‖ keycpu, over the 8-byte challenge reordered `c0 c2 c4 c6 c1 c3 c5 c7` | `net_vRecv`, `net_iReg` |
| KoNet keycpu, keymac at registration | CPUID leaf 1 (`eax ebx ecx edx`) with bytes 0, 3, 4, 8, 12, 15 set to MAC bytes 5, 4, 3, 2, 1, 0; keymac the `eth0` MAC (`SIOCGIFHWADDR`); before the IGS027A read: store 10000000 with the defaults above | `net_iInit` `0x817F3E0` |
| KoNet blob check | CRC-16/ARC of the data XOR `lo16(n)` XOR `hi16(n)` | `_netAP_enAES`, `_netAP_enZ` |
| Keypad numbers (accounts, passwords) | `u64` = decimal value \| digit count << 56; Up = `0x4000000000000000` (cancel) | `PDTLogin::InputAccount` `0x81CFA80` |
| QR login text | `"%llu-%d"`: `(32 · (store − 10000000)) ^ 0x85B8060F9D12F`, `time ^ 0x1EDBAA25` | `QRcodeMng::Init` `0x82C5060` |
| Downloaded files | 32 hex MD5 + 1 byte, then the data | `NetWeb::GetWebFile` `0x82E6400` |

## E1000: Percussion Kids M105CN (Linux 2.4.24-gx, uClibc 0.9.26)

Nothing is encrypted on disk: five ext2 partitions (p4 the extended one).
Game addresses are in `pkids` (symbols kept).  Details: [[E1000]].

| Item | Value | Where |
| --- | --- | --- |
| a27 packet encode table | 2 rows × 256 bytes; data byte `i` (of the first 256) XOR row `key >> 7`, index `((key & 0xEF) + i) & 0xFF`; row 0 starts `31 CB E0 FE 35 3D 59 EB`, row 1 `9C ED 8E E5 17 3C DC 68` | `m_baaEncodeTable` `0x807E760`, `cmdport_vDecode` `0x805DF3C` |
| a27 packet checksums | +0x26: low byte of size + mode + bytes +8, +9, +0xE, +0x20, words +0xA, +0xC, +0x22, key; +0x27: 2 × that + data bytes 0..11 after decoding | `cmdport_vCheckSumCheck` `0x805DF90` |
| Answer checksums | +0xC / +0xD: the same over the answer header, its date and tick | `cmdport_vCheckSumSet` `0x805E048` |
| a27 start | 0-byte write, mode 29, at `lseek(254)` | `cmdport_vCmdPortInit` `0x805DCEC` |
| Status byte (read's return) | `0xF0`, `0xFD`, `0xFE` PC error, `0xF2` debug, `0xF3` value error, `0xF4` interrupt error, `0xF5` time-out, `0xFF` assert | `cmdport_vCmdPortValueCheck` `0x805DD60` |
| Region (command 3) | 1 China, 2 Hong Kong, 3 other, 4 USA, 5 Korea, 6 Thailand, 7 other without card, else Taiwan; version suffix `05CN`, `05HK`, `05FA`, `05US`, `05KR`, `05TL`, `05NC`, `05TW` | `version_vVersionInit` `0x8061290` |
| GX2 PCI IDs | `0x0028100B` (bus 0 dev 1 fn 0), `0x0030100B` (fn 1); BARs at config `0x80000910` (frame buffer), `…914` (GP), `…918` (DC), `…91C` (VP) | `gfx_detect_cpu` `0x807475C` |
| VSA registers | `0xAC1C` ← `0xFC53`, index; `0xAC1E` → data: `0x0200` frame buffer / 512 KB, `0x1201` core MHz | `gfx_get_frame_buffer_size` `0x80745F4`, `gfx_get_core_freq` `0x8074580` |
| GP alpha modes | `0x740000 \| a` blend, `0x460000` source (a = 255), `0x470000` destination (a = 0); colour key flag `0x800` | `gfx2_set_alpha_value` `0x8075C04`, `gfx2_set_source_transparency` `0x8075BBC` |
| Song table | `g_raBand1List` `0x8083A80`, 31 × 100 bytes: song struct, base rank, MTV rom path, wav list and count | `song_prRomSongGet` `0x8068984` |
| Song struct | +0 tempo × 100, +2 length (ticks), +5 scroll speed (px per tick), +6 name, +8 rank; +100 36 track pointers | `song_wSongTempoGet` `0x80671CC` |
| Chart event | u32: bits 0..13 tick (1/8 beat; `0x3FFF` ends a track), 14..23 wav index, 24..31 0 note / 1 roll start / 2 roll end | `song_vSongDataInit` `0x8067344` |
| Record files | `record/<name>_<rank>_<n>.rec`: 0x66-byte header, then `WAVEDIR `, `TREC1   `, `TREC2   `, `TRECBG  `, ` FILEEND` chunks (none on the disk) | `record_vRecordReadFromFile` `0x80714E0` |

## E2200: Percussion Master 3 M107FA (`PM3-OS`, Linux 2.6.32.8)

Details: [[E2200]], the E2200 part of
[[Disk Formats]].  Kernel addresses are in the
decompressed `PM3-OS`, launcher addresses in the decrypted `PowerOn`, game
addresses in the decrypted `pm3` (dynamic symbols).

| Item | Value | Where |
| --- | --- | --- |
| ROFS key literal | `E2200-PMaster-V3` (VA `0xC1931EB4`); effective AES key `11 4C 8C 8C 18 16 A8 26 61 73 74 65 E4 5A AC 66` | `init_igs_rofs_fs` `0xC1CF0D59` |
| ROFS init constants | C0 `0xCD84A430`, C1 `0xEC294A08`, C2 `0x498CEFAD`, C3 `0xE3D904E5`, C4 `0xF78A2A4E` (stored at `0xC1D42DA8..DB8`) | same |
| ROFS delta | `0xED2E` | `sub_C101FD38` |
| ROFS field XORs | name length `dec(R+0x20)[1] ^ 0x498C027F` (C2 − delta), size `dec(R+0x50)[3] ^ 0xCD83B702` (C0 − delta), table `dec(R+0x40)[0] ^ 0xEC285CDA` (C1 − delta; C4 + delta `0xF78B177C` behind a flag) | readdir `sub_C10205E5`, `sub_C101FD38`, inode `sub_C101FE06` |
| ROFS record checks | `dec(R)[3] ^ C1 == 0xA5A5A5A5`, `dec(R+0x60)[1] ^ C2 == 0xAA55EB48` | `sub_C101FE06` |
| ROFS superblock | magic `dec(0xD8)[1]`; `dec(0xB8)[2] ^ C0 == 0x21ADEE38`, `dec(0xE8)[1] ^ 0x8426AAD4 == 0x49A20EE4`, `dec(0x40)[3] ^ C3 == 0x14532EAB`, `dec(0xA0)[1] ^ C2 == 0xAA55EB48`; root mode at `+0xB4`, features at `+0xFC` | mount `sub_C1020225` |
| ROFS layout | Ocean Party's: header `0x78`, mode `+0x74` (uid `+0x70`, gid `+0x72`), names AES-CBC (zero IV), page table one encrypted block per page (end offset word 1), zlib headers blanked; root offset `0x150` or `0x350` | readpage `sub_C1020A56`, inflate `sub_C1020BF0` |
| Launcher decrypt | `/bin/uudecode /PM3/PowerOn /PM3.bin/PowerOn Hello-Percussion`; FPGA mask `2b36333bfe90358941f1c3dbc5399ea3` (from the ELF header) | kernel `sub_C100133A`, strings `0xC1922932` |
| Executable decrypt | `PowerOn` key table (16 bytes × 10, repeated for ids 10..15) at `0x804FC20`; key id bits: byte 0 bit 3, byte 1 bit 2, byte 2 bit 1, byte 3 bit 6; `pm3` key id 5, mask `3a0e2d44e578a0a81370dd147cbf2e19`; trailer {random, size, id} | `sub_804B61D`, `main` `0x804C22A` |
| `PowerOn` keys 0..9 | `4e67d598e73e6a6f671d87cda713b27c`, `332d473d27110272eef7a518e51f4a62`, `66118fad6703128c5a2dffb25c721e5e`, `3e07554807ae5a1f3a9d3e2278912e0e`, `3a8d7e5277a2ce3e9e687598e6eeca2f`, `45578593075e675fc47df93279029e36`, `e74d67ced71bb36c43628538ef3b2a66`, `618f87546544753d575a87fd37134274`, `62ed67fdaf6322bcc2edf63ecc6243ae`, `61603e59819475d3c00d7e92769947ce` | `0x804FC20` |
| Chart masks, keys 0..9 | `3258217a79e88261f139e5adc73d611a`, `d882845fd9c684ab158ff1281df44a03`, `890fe518073ea7283532720c5696da58`, `161de4f0b210bc08d6227528d6ffa952`, `958066ea688ce5d9eece582a5fe95a51`, `3a0e2d44e578a0a81370dd147cbf2e19`, `1803a73fa9fee3e0282df9209d249392`, `9adab82c2da8a0ea30bf41a3663c637a`, `98cfef1ac9b689a452ece22a53945a55`, `cf97d6c82769984790a0e170729b1b31` (59, 62, 96, 91, 79, 82, 98, 104, 78, 65 charts) | charts' statistics and trailers |
| Chart key id bits | word 0: bit 4, bit 10, bit 17, bit 29 (weights 1, 2, 4, 8) | `AES::iAESDecrypt` `0x86252C0` |
| Chart cut plaintext | `#------ BASE DAT` (every chart's first 16 bytes) | `BandScript::iLoadBandFile` `0x85ED050` |
| `SongList.enc` key | `3e07d297578e4a7f471d83c86793326c` (first 16 of 32 bytes); mask `1618a1da69c82069a53bc92cc6782552` | `0x98A2A80`, `BandScript::iLoadList` `0x85ECB60` |
| IGS036 upload key | `PM3FA Start Now!`; image `A36ROM` (`0x98A2AC0`, `0x80000` bytes) | `Igs036P2A::Igs036P2A` `0x8628FA0` |
| IGS036 channel RC4 | key schedule on 12 bytes `PM3   IGSA36`, then on the game's 8 random bytes (message 0); standard RC4, one S-box kept, `i`/`j` reset per message | `Game::iIgs036_CmdProcessSend` `0x85E35B0`; RC4 `0x85E3020` / `0x85E30B0` |
| Frame checks | game → chip: `+0` low byte = `r` + data sum, `+4` = `r`; chip → game: `+0` = `echo` + data sum, `+4` = `echo`, `+8` low nibble = next offset | `Igs036P2A::SendData` `0x8628AD0`, `ReadData` `0x8628CF0` |
| I/O board record | 20 bytes, byte 19 = sum of 0..18; coin bit 26, service 25, test 24 | `IOBoard::CheckRecvDataChecksum` `0x85F9490` |
| Developer keys (OIS) | key-in bits 0..23 `6 7 8 9 10 12 11 13 73 55 82 181 2 3 4 5 79 80 81 75 76 77 71 72`, 24..26 `20 47 46`; sensors 0..11 `30 33 17 31 32 18 36 39 23 37 38 24` | `0x95328E0`, `0x95328C8`, `0x9532940` |
| Judge lines | sensors per line: 3+4 (surface), 2+5 (rims), 0, 1 | `StagePy::CheckLineHit` `0x8554F50`, table `0x952B0A0` |
| Settings | `rewrite/SettingInfo.dat` (84 bytes): byte 57 coins per credit, 58 free play; network bytes in [[Percussion Master 3 Online]]; all fields [[Format PM3SAVE]] | `SettingData::SettingData` `0x85B0150` |
| Operator passwords | `SettingInfo.dat` +49 four digits (default 0000); +53 a master password, default `3293`, accepted as well | `Setting::PasswordSetting` `0x859F2C0`, `SettingData::vResetInfo` `0x85B0000` |
| Chart / list trailer | last 12 plaintext bytes: u32 random (> 0), u32 text length, u32 key id = the header's; `.enccut` block 0 = `#------ BASE DAT` ([[Format PM3CHART]]) | `AES::iAESDecrypt` `0x86252C0` |
| `filter_text.dat` | first line: MD5 (hex) of the rest | `IME::LoadFilterTable` `0x862E410` |
| Game link | plaintext: `u16 L` (n + 8, ≤ 4096), `u16` cmd, `u32 n`, data, `u16` CRC-16/ARC (table `0x9541DC0`: `0000 C0C1 C181 0140`, init 0); ping `L` = `0x4BFF`, reply `0x4FFF`, 10 s, drop after 60 s | `MessageSend` `0x8612AF0`, `KoTCP_SendMsg` `0x860C930`, `hash_CRC16` `0x8603960` |
| Challenge reply (0x113, 0x123, `pcli` 0x313) | `sprintf("%08X%08X", a & b, a \| b)` of the server's `u32 a, b`, 16 chars, then CPUID leaf 1 (`eax`, 0, `ecx`, `edx`) and the MAC | `NetManager::NetProcess` `0x85B19F0`; `pcli` `0x805A970` |
| Registration blob (chip 14 / 15 / 16) | `{u32 store id, MAC[6], 0}`, FPGA cipher, key `4e27d199473e7a0f573d82c83743629c` (real mask unknown; the loader's emulated FPGA uses an all-zero mask for this key) | `0x989E1E0`; `NetManager::pubResetNetDataWithEncrypt` `0x85B13C0`, `iRecvNetDataFrom36WithDecrypt` `0x85B1510` |
| Default servers | game `210.5.22.170:9999`, patch `210.5.22.170:9998`, FTP `210.5.22.171:6001`, lists `http://202.153.195.62:8080` | `NetManager::NetInit` `0x85B1DF0`; `pcli` `0x80594E0`; `rewrite/net.lst` |
| Patch FTP login | user `igs_pm3_patch`, password `PM3_PATCH_3293_2011`; `/pm3/patch[_fa]/verNNN/`, `edtNNNMMM/` | `pcli` main `0x805ABC0` |
| Message tags (not sent) | `IGS2011_PercussionMaster3_Game`, `IGS2011_PercussionMaster3_Patch` | `NetManager::NetInit`; `pcli` `0x80594E0` |
| Downloaded lists | first line 32 hex MD5 of the rest (checked, only logged) | `PowerOn` `0x804A31F` |
| Connect test pings | `127.0.0.1`, the FTP host, `168.95.1.1`, the game host | `Setting::ConnectTest` `0x859D630` |
| Sample boards and tickers | kinds `u8[19]` at `0x9540510`, texts `char[19][256]` at `0x9540540` (Big5); contest / dragon texts `0x95402AC`, `0x9540310`, `0x954036C`, `0x95403D8`, `0x9540444`; new-song lists `0x95404D4`, `0x95404E8`, `0x95404FC`; ticker of kind k at `0x9529C80` + 128 × (k + 2) | `BoardInfo::SetFakeData` `0x8602E70`, `RunWordInfo::SetFakeData` `0x85538F0` |
## E2200: Fish Hunter SKL2 8P, Ocean King, Poseidon, Full Attack, Soul of Gun, Westtrip

Details: [[E2200]], [[Disk Formats]] ("Variant: E2200 fish and shooter
disks"), [[Fish Hunter SKL2 8P]].  The ROFS fields were fitted on the
records (CBC-printable names, every empty directory's size word equal, the
table word mapping each directory onto record offsets, then every file
inflated); kernel strings are scrambled.  Stage-1 values are the
immediates of its head/GECA reads (`sub_8048200` in each).

### ROFS (p2)

| Profile | Key literal | Magic | Name length | Size | Table (×4) | Mode | Page end |
| --- | --- | --- | --- | --- | --- | --- | --- |
| `oceanking` (Ocean King, Poseidon, Full Attack; two kernel builds) | `OceanKingRFOSysK` | `0xD8` w1 | `dec(R+0x20)[0] ^ 0x1069E4F0` | `dec(R+0x50)[0] ^ 0xDBEC369E` | `dec(R+0x40)[1] ^ 0xB5CF8A8D` | `+0x74` | word 3 |
| `soulofgun` | `FSV2SoulRO-OfGun` | `0x100` w0 | `dec(R+0x50)[2] ^ 0xA2963B4A` | `dec(R+0x30)[1] ^ 0x1C937DAD` | `dec(R+0x00)[3] ^ 0x03301B0B` | `+0x74` | word 1 |
| `westtrip` | `MakeWestRFOSTrip` | `0x58` w2 | `dec(R+0x50)[3] ^ 0x27EB5867` | `dec(R+0x30)[0] ^ 0x27EC5B59` | `dec(R+0x00)[0] ^ 0x00F2465A` | `+0x74` | word 1 |
| `fishskl2_8p` | `8PFishSKLv2InOST` | `0x58` w2 | `dec(R+0x28)[1] ^ 0xD3A4465C` | `dec(R+0x08)[3] ^ 0x531CABC7` | `dec(R+0x48)[2] ^ 0x034FC930` | `+0x00` | word 1 |

All: first record `0x150`, header `0x78`, names AES-CBC, one encrypted
page-table block per page, zlib headers blanked, the first `0xA0` bytes of
a longer page AES-CBC.  Table XORs are given masked (`& 0x03FFFFFF` is all
the driver uses).  `oceanking` record check words: `dec(R)[2] = 0x106A104E`
(K ^ `0xA5A5A5A5`), `dec(R+0x60)[2] = 0xBA3FFB06` (K ^ `0xAA55EB48`); name
length = K − `0x2B5E`.

### Boot assembly and executables

| Set | Stage 1 (tag) | Head | GECA | Pieces, order | Cut `s`, `t` | Output | Exe mask |
| --- | --- | --- | --- | --- | --- | --- | --- |
| SKL2 8P M801CN | `/usr/bin/x86ld` (`-FHSKLv2`) | p3 1,921,665 | p3 1,910,562 + `/sbin/smbclient` | `/usr/lib/libshadow<d>.so`, `851462739` | 5 +3, 32 −2 | `/FishSKLv2-8p/fish` → `/FishSKLv2-8pBin/FHSKLv2-8p` | `82137c54650dbb103575e5efaaf36644` |
| Ocean King (all), Poseidon | `/sbin/pin` (`-OCEANK`) | p2 326,892 | p3 1,923,754 + `/etc/rc.d/rc0.d` | `/etc/rc.d/rc<d>.d`, `652471839` | 12 +3, 12 −1 | `/OceanKing/blue` → `/OceanKingBin/OceanKing` | `7ca0196a69fad6c657832fa34ba7c3aa` |
| Full Attack M802MY | `/sbin/pin` (`-OCEANK`) | p2 326,892 | p3 1,923,754 + `/etc/rc.d/rc0.d` | `/etc/rc.d/rc<d>.d`, `652471839` | 12 +3, 12 −1 | as Ocean King | `58e0197a69faceced78a2fab4fb7c3a8` |
| Soul of Gun M102CN | `/usr/sbin/postcat` (`-SoulOfGun`) | p3 1,941,373 | p2 328,846 + `/usr/bin/bison` | `/lib/libsog<d>.so`, `14523768` | 20 −2, 12 +2 | `/SOG/SoulOfGun` → `/SOG.bin/SoulOfGun` | `bb3b1d9b86e2337b43d2efaa088637c2` |
| Westtrip (all) | `/usr/bin/addftinfo` (`-WestTrip`) | p3 1,765,312 | p3 1,881,231 + `/bin/lesskey` | `/usr/lib/libmenu<d>.so`, `243786159` | 8 +1, 42 −3 | `/WT/WestTrip` → `/WT.bin/WestTrip` | `103283cb7365f1cb75b2cbc3e366c8e4` |

GECA's cut parameters are six `.data` words just before its order string:
skip, skip step, skip mode (1 add, 2 subtract), tail, tail step, tail
mode.  Masks come from the head's ELF `e_ident` (checked on block 1:
`e_type`, `e_machine`, `e_version`, `e_phoff`).  The p3 tails also hold
stale heads and GECA stubs of older images (p3 1,911,234 / 1,921,665 on
the Ocean King disks): only the stage 1 says which are live.

### Fish Hunter SKL2 8P M801CN

| Item | Value | Where |
| --- | --- | --- |
| Asset mask | `cb0568fc51aff735e90a08ab338922ef` | encrypted silence across 55 WAVs; all 55 RIFF headers check |
| p3 checks | IGS_SHFS 4 words `0x54..0x60`: `0x578559A2 0x9B1CCBD1 0x24F42ACA 0xF36FBAA2` | |
| HASP key | feature 2, the vendor code at `0x8364D40`; RO file `0xFFF5` 40 bytes read and `hasp_decrypt`ed: 0..15 asset key (message 44), 16 game → chip key, 20 chip → game key, 24 running-sum start, 28 / 32 / 36 words the chip returns in message 46 | `THaspKeyPro` vtable `0x8287388`, main init `0x806D060`, card `0x8066E10` |
| HASP client entries | `hasp_login` `0x8214880`, `hasp_logout` `0x8214820`, `hasp_read` `0x8213750`, `hasp_write` `0x82136A0`, `hasp_encrypt` `0x8214780`, `hasp_decrypt` `0x8214700` | |
| Plugin's HASP memory | asset key `FishHunterSKL2-8`, keys `0x80678267` / `0x82675251`, sum 0, words `0x534B4C38 0x46485038 0x801` (invented) | `games/fishhunter6` |
| Chip loader | `P2A_LoaderAdv`, image `0x82D4D20`, `0x90000` bytes | `0x8096250` |
| Channel | M607CN's re-keyed XOR, first keys from the HASP memory; next chip key in message 43 | receive `0x8065240`, chip → game `0x80653E0`, game → chip `0x80660A0` |
| Station inputs | `word_8288340`: station p = bits 8p+3, 8p+2, 8p, 8p+1, 8p+5, 8p+4 (left, right, up, down, fire, bet); Test 104; cabinet labels 1..8 = stations 0, 6, 1, 5, 3, 7, 4, 2 | `sub_8071480` |
| Coin rate | 1:1, 1:2, 1:3, 1:4, 1:5, 1:10, 2:1 | `0x828A6E0` |

### HASP Envelope (Ocean King, Poseidon, Full Attack, Soul of Gun, Westtrip)

| Item | Value | Where (Ocean King M806CN) |
| --- | --- | --- |
| Marker | `PATCHED_WITH_HASPE_LINUX_LOADER_1.1`; sections replaced by `protect`; entry in the stub | entry `0x87ED7EA` |
| Section cipher | libtomcrypt descriptors; per-section CBC with a key from a PRNG whose state (9,412 bytes) is copied from the file | `sub_87EB470`, `sub_87EDBB0` |
| PRNG seed | first run through `hasp_decrypt` on the HASP HL key (its own AES secret) | `sub_87F0BA0(2, …)` → `sub_87F0280` → `sub_87F27E0` |
| Per block | the PRNG draws 4 bytes per protected block: below the header's share the block itself goes through `hasp_decrypt`, else software CBC under the PRNG-derived key | `sub_87EB1B0` |
| Versions | `HASPE_LINUX_LOADER_1.1` (stub "Version: 3.55", 64-bit header fields; header at `0x88779C0`) and `1.0` (Ocean King M015CN / M800CN, Soul of Gun, Westtrip MD012CN; "Version: 4.0", 32-bit fields after the tag `0.1`) | |

What the key would have to answer, per set (offsets in the decrypted
executable the set holds): `hasp_decrypt` of the 9,412-byte seed, and of
each block the seeded PRNG then sends to the key (about the share × the
blocks: 3–5 blocks).  A memory image of the running, unwrapped process
from a cabinet would do as well.

| Set | Envelope | Seed (VA, file offset) | Blocks | Key share |
| --- | --- | --- | --- | --- |
| Ocean King M015CN | 1.0 | `0x88DA290`, `0x892290` | 271 | `0x03574790` (1.31 %) |
| Ocean King M800CN | 1.0 | `0x88D8290`, `0x88F290` | 271 | `0x03574790` |
| Ocean King M804CN | 1.1 | `0x89197D0`, `0x8D07D0` | 271 | `0x03574790` |
| Ocean King M806CN | 1.1 | `0x89507D0`, `0x9077D0` | 271 | `0x03574790` |
| Ocean King M808CN | 1.1 | `0x89557D0`, `0x90C7D0` | 271 | `0x03574790` |
| Ocean King M809CN | 1.1 | `0x89957D0`, `0x94D7D0` | 271 | `0x03574790` |
| Ocean King M812CN | 1.1 | `0x89F37D0`, `0x9AB7D0` | 271 | `0x03574790` |
| Ocean King M815CN | 1.1 | `0x89F47D0`, `0x9AB7D0` | 271 | `0x03574790` |
| Ocean King M816CN, M817CN | 1.1 | `0x89F57D0`, `0x9AC7D0` | 271 | `0x03574790` |
| Poseidon M806CN | 1.1 | `0x89FD7D0`, `0x9B47D0` | 271 | `0x03574790` |
| Full Attack M802MY | 1.1 | `0x89957D0`, `0x94D7D0` | 271 | `0x03574790` |
| Soul of Gun M102CN | 1.0 | `0x8A15290`, `0x9CD290` | 271 | `0x0502EC20` (1.96 %) |
| Westtrip MD012CN | 1.0 | `0x8E17290`, `0xDCE290` | 274 | `0x03547FD8` (1.30 %) |
| Westtrip MD100CN | 1.1 | `0x8E197D0`, `0xDD17D0` | 274 | `0x03547FD8` |
| Westtrip MD018CN, MD105CN, MD108CN | 1.1 | `0x8E217D0`, `0xDD97D0` (MD105CN `0xDD87D0`) | 274 | `0x03547FD8` |

No unwrapped copy is on the disks.  Searched: every file of the 18
sets (only the enveloped executable carries the game's code), deleted
inodes of p1 and p4 (block lists zeroed), and every sector of the 18
disks and the four E3000 Ocean King 2 disks for the games' strings, plain
ELF headers and FPGA-encrypted ELF heads under any mask.  What is left
over belongs to other images: stale 1 KiB heads in p3 (Full Attack, Ocean
King M806CN/M815CN/M817CN, Poseidon) decrypt to E2100 Fish Hunter
executables (M817CN's and Poseidon's to Fish Hunter Final 6 `fish44`'s),
older enveloped heads (Ocean King M816CN p2, Westtrip MD018CN/MD105CN/MD108CN
p3), plain decoy ELF headers in the `aa55` filler around the p2 head, and
on Westtrip MD018CN/MD108CN, in p3's free space, part of an older ext3
(a build machine's, created 2011-12-06, 4 KiB blocks, starting at disk
sector 771,120) holding kernel sources and an unrelated E2100-class slot
game, `SangoMario`.  Its executable (plain), IGS036 image, font, 84 of
its 120 WAVs and 11 action files were carved from it by their ext2
indirect blocks.

## Asset cipher (sound/*.wav, action/*.rom)

Details: [[Sound Crypto]].

- The 16-byte block shuffle is the same in both games: the `PERM`
  (plaintext byte i from byte `[14,10,8,1,0,12,9,4,3,6,11,7,2,13,5,15][i]`), the
  flipped bytes `{1,4,6,7,10,12,13,15}`, and rotations 1/3.
- Only the final XOR mask differs.  It follows the runtime key the ASIC
  sends; Harpoon stores it at `byte_84059A0`, from message 44.
- `igs_fpga_decrypt.py --game <id>` and the loader's `IGS_ASSET_MASK`
  select the mask; both take it from the game's software-list entry
  (`hash/<machine>.xml`, feature `asset_mask`).

| Game | Mask | How recovered |
| --- | --- | --- |
| Harpoon Lagoon | `eea8543c6a16835d0900d7739f6bf77f` | known WAV/RIFF plaintext, bit statistics |
| Ocean Party | `9528df6122f17c6ec8a249c24b63db9a` | most common block in the WAVs = encrypted silence (zo); mask = zo ⊕ E_harpoon(0) ⊕ MASK_harpoon. Checked on 85/85 WAVs and 26/26 `ACT_ZL3D` banks |
| Hero of Robots (`media/osmbin/*.osmenc`) | `4626ed14dc0ee8baed434037f7574619` | the key arrives in ASIC message 0; mask checked on `BB_Light.osmenc` (decrypts to a boost text archive with a valid length trailer), and the game loads its assets with it in the loader; all 4286 files under 0x80000 bytes decrypt and parse ([[Format OSMENC]]) |
| Scratch (`swin`, key `Hello-ScratchWin`) | `e4be1b4e7f081654fa6b81698b039a06` | first block = ELF `e_ident`; the whole file then parses as an i386 ELF. Scratch's assets themselves are not encrypted |
| Fish Hunter 6 M607CN (`fish`, key `Hello-Fish6PV2.0`) | `daf30972a1f28a9577c4d09897983890` | first block = ELF `e_ident`; the file parses as an i386 ELF |
| Fish Hunter 6 M607CN (assets) | `567c8f1f6245c7a43f62a3a2996d3d3b` | WAV headers (`RIFF`, size, `WAVEfmt `, PCM, `data`): 45/45; the game loads its sounds and animations with it |
| Fish Hunter Final 6 `fish6p` (`fish`, key `Hello-Fish6PV2.0`) | `3af00e36a3aa82d3751050d1c5989932` | first block = ELF `e_ident`; the file parses as an i386 ELF |
| Fish Hunter Final 6 (assets) | `fish6` `2516b6794a33aef4f6ec05cbe169092f`, `fish44` `efbf4b780af0631b50c73d2ba5e7ac77`, `fish6p` `c515b13d486ba6b2f4388582b369a88d` | WAV `fmt ` block (block 1: chunk size 16, PCM, mono, 44.1 kHz, 16-bit); the games load their sounds and animations with them |
| Fish Hunter Plus 6P (`fish`, key `Hello-Fish6PV2.0`) | `3af00e36a3aa82d3751050d1c5989932` | first block = ELF `e_ident`; the file parses as an i386 ELF |
| Fish Hunter SKL2 (`fish`, key `Start_FishSKL-v2`) | `002f982b91490ee237fce79e01212cd0` | first block of the assembled file = ELF `e_ident`; the result parses as an i386 ELF |
| Fish Hunter SKL2 (assets) | `182df00e9cc1618f814d39387e5f4c5a` | M607CN's plaintext of shared files: 220/220 blocks |
| Crazy Shoot (`CrazyShoot`, key `Ny35TtMaPq29AoLL`) | `11167e6fa2339b1548c1202838a65463` | first block of the assembled file = ELF `e_ident`; the result parses as an i386 ELF. Its Unity data are plain |
| Fish Hunter SKL M104CN (assets) | `d120871f9dd7078780c64b8915e1ee1f` | the M607CN plaintext of shared sound and action files: 260/260 blocks agree; the game loads its sounds and animations with it |
| Demon Hunter M202CN (assets) | `b687a2c38f874bcdfd98278e458c1332` | the game loads its sounds and animations with it |
| Demon Hunter M100CN (assets) | `ed81f69cefa75699ff91a782050c3e22` | M202CN's plaintext of the files the two share: the most common block mask (42 votes); the game loads its sounds and animations with it, M202CN's mask gives "File ID Error" |
| Fish Hunter Plus 6P (assets) | `a526c869480914e0bb9be3ef8972888d` | the M607CN plaintext of 48 files the two share: 192/192 blocks agree (its WAVs' rates vary, so a guessed `fmt ` block misleads); the game loads its sounds and animations with it |
| Fish Hunter SKL2 8P M801CN (assets) | `cb0568fc51aff735e90a08ab338922ef` | encrypted silence; 55/55 RIFF headers; the game loads its sounds and animations with it |
| Ocean King (all ten sets), Poseidon M806CN (assets) | `7f1ed8a4b17495e9b63b965109c9c086` | encrypted silence; every set's RIFF headers check (79–123 WAVs) |
| Full Attack M802MY (assets) | `5b5ed8b4b1748de1363296590dd9c084` | encrypted silence; 114/114 RIFF headers |
| Soul of Gun M102CN (assets) | `580d4176d44cbcddf7b4694bb9fe98a3` | encrypted silence; 141/143 RIFF headers |
| Westtrip (all five sets) (assets) | `ce31333ab5cb23ee50b4e46b3044837f` | encrypted silence; every set's RIFF headers check (225–270 WAVs) |
| SangoMario (assets; recovered, not dumped) | `d6467a35a3f0567e9770edd09d26564e` | a WAV's `fmt ` block (2 ch, 44.1 kHz, 16-bit); 157/157 recovered WAV headers check, and the 11 recovered `.rom` files decrypt to `ACT_*` banks ending in `FILE_END` |

## ASIC handshake and firmware

Details: [[E2100 Protection]].

**Session key:**
- The host writes four random words at BAR1 `0x108`.
- The ASIC proves it holds the key `k` with `0xF0F0F0F0 ^ k`; `0x90909090 ^ k`
  means done.
- Both games behave the same here, and the loader's HLE works for both.

**Firmware upload** (only when the ASIC asks with `0xD0D0D0D0`; the HLE never
does):
- **Harpoon:** pages decrypted with the FPGA cipher, key `Open pccard0 !!!`.
- **Ocean Party:** the image is embedded in the binary at `0x8257C00`
  (`0x80000` bytes), with key `Start BigFish6P!` (`sub_8068B80`).
- **Scratch:** embedded at `0x817E900` (`0x80000` bytes), key`
  `pccard0 Open OK!` (`sub_814E620`).  `asic36.bin` is read and ignored.
- **Hero of Robots:** embedded as `A36ROM` (`0x9D45D80`, `0x80000` bytes),
  key `StartHeroOfRobot` (`P2A_LoaderAdv_iLoadDataPointer`).
- **Fish Hunter 6 M607CN:** embedded (`0x824BBE0`, `0x80000` bytes), key
  `PC Card 0 Opened` (`sub_808BB30`); the M60x builds read `asic36.bin`.

**Dummy crypto check:** Harpoon runs a 64 KB crypto ioctl with the key
`298yvan42o 89phq24rl;` before reporting done.

## Runtime channel

| | Harpoon Lagoon | Ocean Party |
| --- | --- | --- |
| Cipher | each word XOR key | RC4 stream per direction (KSA with the key as 4 LE bytes; keystream XORed byte-wise over LE words; the stream continues across batches) |
| ASIC → game initial key | `0x82675251` | `0x364251` (`3555921`) |
| game → ASIC initial key | `0x80678267` | `0xA5148F` (`10818703`) |
| Key / index announcements, game → ASIC | type 5, words 11/12 | type 8 (heartbeat, header `392`), word 2 = index (low byte) and key (`>>8`, 24-bit) |
| Key / index announcements, ASIC → game | type 43 (key), type 6 word 12 (index) | type 3, word 11 = index (low byte) and key (`>>8`) |
| Code | `sub_8066450` / `sub_8066590` | `sub_8067130` / `sub_8068910`; RC4 `sub_806AAF0` / `sub_806ABD0` |

**Scratch** has no channel cipher (register-table transport, [[Scratch]]).

**Hero of Robots:** a modified RC4 (`Encrypt::RC4_CypherKey` `0x8918DF0`,
`RC4_CypherData` `0x8918E90`).  There is one S-box (`0x9E7C640`) shared by both
directions, and `i`/`j` restart at 0 on every call.  The game's batch is
encrypted first, then the ASIC's reply.  The game re-keys it:
- **Message 0** (start-up): the key schedule is first run with the 12-byte
  `LF KO IGSA36`; after encrypting, it runs with message 0's payload (8–252
  random bytes).
- **Message 5** (once per attract cycle): after encrypting, the key schedule
  runs with its payload.
- **Message 0 reply** `[flag][32-byte AES key]`: the real key is unknown;
  the loader sends `HEROOFROBOT` zero-padded (its FPGA ignores the key, the
  asset mask above is used instead).
- **Checksum:** trailer dword, low byte = running 8-bit sum of all
  plaintext bytes before it, shared by both directions, starting at 0
  (`Game+0xA20C`).
- **IO board message 4:** 12 bytes, byte 11 = 8-bit sum of bytes 0..10;
  keys = `r1 | r2 << 4 | r3 << 8` (coin `0x2000`, service `0x1000`, test
  `0x800`, up `0x400`, down `0x200`, P1 `0x1/0x2/0x4`, P2 `0x10/0x20/0x40`).
- **Region byte** (message 16 word 2): `0x24` USA (the loader's default),
  0 China, 2 Indonesia, 4 Japan, 6 Korea, `0x0C` Thailand, `0x0F` Hong Kong,
  `0x50` other, anything else Taiwan (`Version::_vVersionInit` `0x88B9E40`).
  The smart card's area byte must match it.

**Hero of Robots smart card** ([[Hero of Robots]], Smart card):
- **Applet AID:** `A0 00 00 00 62 03 01 0C 01 01`; INS `0x0F` query, `0x0D`
  debit.
- **Game → card:** RSA-2048, e = `0x010001`, n = the game's built-in
  modulus (`CRSA::CRSA` `0x8CDBFF0`) `C4B6023018F806D1…89D1D625`
  (full value in `games/heroofrobots/card.h`,
  `GAME_KEY_N`).  The private half is on the real card only (unknown).
- **Card → game:** decrypted with the four key parts the ASIC sends in
  message 6 (p, q, p⁻¹ mod q, d).  The real ASIC's key is unknown; **the
  loader's own key** (generated for it, e = 65537, n starting
  `9E07A450503238E5…`, ending `…B5C2886B`) is in `card.h` (`CARD_KEY_*`).

**Hero of Robots QR cards** ([[Hero of Robots]], QR cards): the printed
code is decoded by the ASIC (algorithm unknown, firmware not dumped); the
game only sees the card number (message 14).  The loader's NFC tags
([[Hero of Robots]], NFC) hold the 9-digit code in the clear: NDEF external
record `igs-loader:hero`, magic `HERO`, CRC-32 (IEEE, reflected
`0xEDB88320`); no key.

## Board fingerprint (Harpoon Lagoon kernel)

The kernel checks these BIOS strings at boot (table `0xC16EFAA0`).  The
loader runs no kernel, so it never meets this check.

| Address | Expected |
| --- | --- |
| `0xFE0DB` | `09/06/2010` |
| `0xFE0D4` | `V1.10` |
| `0xFE061` | `Phoenix - AwardBIOS v6.00PG` |
| `0xFE049` | `AdvantechIPC` |
| `0xFE0C6` | `DES-BT01` |
| `0xF00F3` | `Atom(` |
| `0xF0067` | `945GS` |
| `0xC0122` | `GT218 Board - 06930002` |
| `0xFEC71` | `09/01/2010-945GS-8A79YAK8C-00` |

## E3000: Speed Driver 3 M109CN (`SD3-OS`)

| Item | Value | Where |
| --- | --- | --- |
| Root (p2) | plaintext Game Image v2 ([[Disk Formats]]): offset key `0x016F88CC`, size key `0x0777613F` | |
| Asset cipher mask | `832c2bbde379fe571e8c39b0bb988dd7` (`.lua.enc` scripts; solved from their trailers) | `Fpga::decode` `0x8B98F30` |
| Script trailer | `[0 x 8][fastCheckSum][length]`, the last 16 bytes | `Fpga::encodeFpga` `0x86C4ED0` |
| Boot | plain P2A LoaderAdv, no masking (sum check `0x90909090` with the upload's IGScrc32) | `P2A_LoaderAdv_iLoadData` `0x8FFFC70` |
| Ring data mask | `w[k] ^= ++v` downward, v from `ptr + n + 0x5CFA37E9` | `A36Interface::setData` `0x8B9C210`, `getData` `0x8B9BB10` |
| Chip image | `sd3.bin`, IGS036 ROM encryption, key not known | `Real36::loadBinTo36` `0x8B9B240` |

## E3000: Power Truck (`PowerTruck-OS`)

| Item | Value | Where |
| --- | --- | --- |
| ROFS key literal | `PowerP-TTruck-v1` (profile `powertruck`) | `PowerTruck-OS` |
| ROFS positions | magic block `0x100` word 1; name length `0x50` word 1 ^ `0xE10A7F4C`, size `0x30` word 2 ^ `0x5F0D452F`, table `0x00` word 1 ^ `0x00AF2A69`; page ends word 3 | |
| Asset cipher mask | `e7daa49ffc202ca9bfe1467887de35f7` (`.lua.enc` scripts; solved from their trailers) | |
| Boot | `P2A_LoaderAdv_iLoadDataPointer`: Speed Driver 3's ladder under the session key (`iGetEncKey(cmd, 0xF0F0F0F0)`) | `0x98B5B30` |
| Chip image | `pt.bin`, not on the disk | `Real36::loadBinTo36` `0x944F2D6` |

## E3000: Speed Rider 2

| Item | Value | Where |
| --- | --- | --- |
| ROFS constants | `K_SIZE 0x505D3EC3`, `K_MAJ 0x1F416F72`, `K_MIN 0xBAE4CAD7`, `K_ROFS 0x10B1219F`, `K_ROOT 0x04E20F34`; field keys are these ± `0x2A1F` ([[Disk Formats]]) | kernel `init_igs_rofs_fs` (both builds) |
| ROFS AES key (FA inode headers, superblock chunks) | `riderspeed2-v1.0` (transformed: `1c9a59193939b8326564322dec625c60`) | kernel |
| Asset cipher mask (CN) | `c400ca6b7571e1d0956aa0a4783094c7` (`.lua.enc` scripts; solved from their trailers) | |
| Asset cipher mask (FA) | `77c2b4b2eaa3d6f403c23708e624c874` (`data/fa/script`; solved from the trailers) | |
| Chip image upload key | CN `speedrider2cn100`, FA / FANC `StartSpeedRider2` (image linked into the executable) | `P2A_LoaderAdv_iLoadDataPointer` |
| I/O board reply RC4 key | `16 03 00 00`, one stream per session | `sr::GameIOMgr` |

## E3000: Speed Driver 4

| Item | Value | Where |
| --- | --- | --- |
| ROFS key literal | `WeLikeSDAnyWhere` (transformed: `15d9531a35b2a9a2416e7957d0cae4ca`; profile `speeddriver4`) | kernel |
| ROFS constants | K1 `0x243ED26D`, K2 `0x2EF8FF8F`, K3 `0x8B5D5A2A`, K4 `0x2108B162`, K5 `0x355B9FC9`; field delta `0x5956`; name length `0x28` word 0 ^ `0x243F2BC3`, size `0x08` word 2 ^ `0x2EF8A639`, table `0x48` word 1 ^ `0x243E7917` | kernel |
| `sd3x` decrypt (`eqn`, the unpatched build) | FPGA mask `9fc5e75486473a14f731edf7fa28163d`, no header, 64 KiB chunks (solved from the ELF header) | kernel `eqn` |
| Asset cipher mask | `ae7fc6242bc93b0bd0c4f5c6928281de` (scripts; 12 columns from the trailers, 4 from known plaintext `os.execute`) | |
| Chip image | one per locale, linked into the executable (`tw36`, `en36`, `cn36`) | `Real36::loadBinTo36` |

Cipher CBC mode: 64 KiB chunk k (k >= 1) of a request is under the mask XORed with:

| k | delta |
| --- | --- |
| 1 | `13244a3c0775505d1830ddc5c6452de5` |
| 2 | `0b37dc001f8e4b917d6aa5946df8b20c` |
| 3 | `ad5afa8a870c2ccac1b5ce368c59b724` |
| 4 | `e2f9e45fa56b4bf6a8cbc2280ab0d52e` |
| 5 | `260ccc79affceca527bfb4fb7e690ba6` |
| 6 | `11849ee4df196c02041592faf2215831` |
| 7 | `159bd9bc16a335b2ac0277639f305bd8` |
| 8 | `54f0944c64124d9bf3f38bea4e0477b8` |
| 9 | `3e7e516b1b127778a7a1aa6b1292ce2e` |
| 10 | `9e8b1a3a9a3c49b94dc983ef0888d3df` |
| 11 | `fff8000e9e545b34b9a5804389fdbbce` |
| 12 | `61740b54eb85d362c3450741a3ab57dc` |
| 13 | `22a01013f0683ed882adf6eaf2309fef` |
| 14 | `2db6b83b5d79c6f2b8b5717f19051d3f` |
| 15 | `1676d91c83d3d826c508cdea23a042ef` |

## E3000 `_a38` disks (Golden Decision, Ocean King 2, Demon Hunter M102CN)

A patched GRUB 0.97 `stage2` decrypts the kernel (LBA 2048) and initrd (LBA 10240), 4 MiB each: AES-256-CBC (key1, iv1) over 0x3FFEF0 bytes, then a 256-byte signature and a tag = AES-256-CBC (key2, iv2) of MD5(salt64 + ciphertext).  Key block at stage2 VA `0x21970`.  p2 is dm-crypt (`aes-cbc-plain`) under a 32-byte key the A38 USB dongle (`/dev/ttyACM0`) sends at boot, encrypted with the kernel's transport key: not on the disks.

| Disk | key1 / iv1 | key2 / iv2 |
| --- | --- | --- |
| Demon Hunter M102CN | `e44dafcea2c6975250e2ec1f499b0efb523130667857aa44f110b46b6291378d` / `1c527c880c03a8b8d4e9b6d36d3519bf` | `62b645de0cba341a8c91d4a3633193b98c37d64efb54e2b2bf64638933839d4a` / `4a754fba8904dc5b2b8a90c2bf9e7812` |
| Golden Decision M800MY | `8591518399246fca4cd712631c80b2a9ba9a9722970f0243d31435a75f9db1fb` / `a94d49d1b19866e9dca2e5dc4b10418a` | `036b3fcce11e159ad9bd361ec26505e447299dc5a085b61300a8cb6d9017b2d8` / `75fdf7e3a6e623136646bf14d9374428` |
| Ocean King 2 M800MY, M801MY, MD800MY | `4f42c8886ae7ddf560b2d72ef98a1661ac34c64288b0469749cd3184d96c1798` / `3a3580c9c05e5841e03037db82d714ac` | `9973b84bf9128b1bbec97e1a5b9e00996a3f945d45bb4f60798eeea8fe64f255` / `0082d4d15b669c1a2bb43800f8d7e659` |
| Ocean King 2 MD800CN | `069402bc0249bd4af7462934067c045f1c041d9e62172d350824dd733383408c` / `281fe50e45f60ec39e5ae45f4d162a65` | `94e7c63359441007769545525ed9a439d6a087b959ba46d8f2f635ed21208ff7` / `ff7706e8413abb56e155e4ee600379a5` |

Kernel `kpd` table (A38 link transport key / iv; game-signature key / iv):

| Disk | transport | signature |
| --- | --- | --- |
| Demon Hunter | `3a7f2a28f5c565d316ab497c1b3d0094562d9aefb6b928510c31706f5827f517` / `3a74146da0427cba5af9ecb17680aa6b` | `91fc4b93dad67e08e7557d1e7284c4f40fc3aab15aefadc06258094cf2af0ffb` / `87770738e57646dfcb7d1c011542da80` |
| Golden Decision | `af91fc480ab81228d5b316c54eb541bd74f19450e15519ccbdc0fd623313661d` / `d6df23100be8301da3ba527faf5387dc` | `d2a60b7448950f0b310bc8bd8e843dfbe1ef4192231812204e0d828d82fb1862` / `d444d962b5d3383eea5df3b67438ceb8` |
| Ocean King 2 MY | `0bbd22b0c44a688cf02bee33651a718797545f75856d7d6326a52d95bce9a1c5` / `03eac30722b49833f799349dd5e6a0ed` | `c5af75586431d1a63ae66641f79fe9604d109529320a6c5e04678c7aa765418d` / `79cf83488665ed9fe28399e03cf37100` |
| Ocean King 2 CN | `97e90c1d59d4c53203f055d4db3d0047bee638d5f53e86a449cdc618b4e60c1f` / `956ae4d43323d99ea53816f742125edc` | `461b134b589e5ba3a1a72d42d3c4934f5b4a5b14d01ce4449847296de5da296f` / `bfd5266293fd912662dce3b7cc49961d` |
## E3000: MuziBox (`MuziBox-OS`)

| Item | Value | Where |
| --- | --- | --- |
| ROFS key literal | `KM5MuziBoxSYS_V1` (profile `muzibox`) | `MuziBox-OS` |
| ROFS positions | magic block `0x100` word 3; name length `0x50` word 3 ^ `0x0D50143C`, size `0x30` word 2 ^ `0xB34958DB`, table `0x00` word 2 ^ `0x00EA417D`; page ends word 0 | |
| Executable decrypt | `poweron`: `mbCliGame.exe` -> `/MuziBox.bin/mb`, FPGA mask `774b89a1bed8ff2bcf32d9b4230a27e0`, no header | `poweron` |
| Script key | `4E07D297573C4A7C6A1D83C167843F6C` (cmd 14 state script, `script/*.mba`); FPGA mask `774b89a1bed8ff2bcf32d9b4230a27e0` | `mb` `0x859C600` |
| Chip image key | `Start MuziBox !!` (512 KiB IGS036 image; the host decrypts it only to CRC it) | `mb` `0x859C5C0`, image `0x851C5C0` |
| Channel cipher | RC4 keyed `MUZIBOX_`; S box continues across messages, i and j reset per message | `mb` `sub_82788A0`, state `0x9035F40` |
| Boot | `P2A_LoaderAdv_iLoadDataPointer`, session key (`iGetEncKey(cmd, 0xF0F0F0F0)`) | |
| NV signature | `MusicBox` (cmd 17); op-menu 6 + / + Z writes `12345678` | `mb` `sub_8278870` |
| `info/setting.cfg` | byte i XOR `(i - 88) & 0xFF`, Lua source | `mb` `sub_8133A30` / `sub_8132D90` |
| Activation code (unused) | HMAC key `u!t1Mat360s5JerryGod`, master code `0000999988887777` | `mb` |
