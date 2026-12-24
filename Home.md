# igs-loader

Setup, rom sets and options are in the repository's README; the [[GUI]] page covers the launcher, [[Controllers]] wheels, pedals and pads. [[Games]] has each game's controls, settings and internals.

| Page | |
| --- | --- |
| [[Loader]] | the loader in depth: options, rom sets and software lists, architecture, the Windows loader, adding a game |
| [[E1000]] | E1000 hardware: the Geode GX2 board, the IGS027A's command protocol |
| [[E2000]] | E2000 hardware: PLX9030 interface, IGS036 shared-RAM, IGS027A packet and IGS036 message and packet transports, command sets |
| [[E2100 Protection]] | E2100 FPGA card and protection ASIC: kernel driver, boot handshake, runtime messages |
| [[E2200]] | E2200: the E2100 PC side, the IGS036 framing and messages, the drum I/O board, chart encryption, the screen flow |
| [[Disk Formats]] | E2100 and E2200 `igs_rofs`, E2000 ROFS and IGS_SHFS, boot chains |
| [[Sound Crypto]] | the FPGA asset cipher used on sounds and sprite banks |
| [[Keys]] | every key, mask and constant per game |
| [[Formats]] | the games' own data formats and `igs-assets`, the tool that extracts them |
