The games' own data formats. `igs-assets` (built with the loader: `build/igs-assets`, `build\win\igs-assets.exe`) lists, dumps, checks and extracts every one of them:

```
igs-assets formats
igs-assets list|dump|check <file>...
igs-assets extract <file>... -o <dir>        # <dir>/<file name>/: PNG, WAV, OBJ, JSON, raw members, index.json
igs-assets scan <dir>...                     # check every file a format claims; counts per format
```

`-f <format>` forces a format; `--game <id>` (or a path under a set or cache folder named after the id) supplies the FPGA asset mask for the encrypted E2100 assets; `--mask <hex>` gives one directly.

## E2100 Fish engine (zl)

Fish Hunter 4, 6, Final 6, Harpoon Lagoon, Ocean Party; ACT also in Percussion Master 3 and We Dance.

| Page | Format | Files |
| --- | --- | --- |
| [[Format ACT]] | `act` | `action/*.rom`: images and actions |
| [[Format ACT We Dance]] | `act` | We Dance `texture/rom/*.rom` |
| [[Format ACTOGRE]] | `actogre` | Percussion Master 3 `media/rom/*.rom` |
| [[Format FON]] | `fon` | `system/*.fon`, Speed Driver 2, We Dance fonts |
| [[Format FPGA WAV]] | `fpga-wav` | encrypted `sound/*.wav` |

## E2000 / E1000 2D engine (TSG)

Gold Captain, Pirate Revenge, Go Go Ball 2 DX, Panda Family, Percussion Kids.

| Page | Format | Files |
| --- | --- | --- |
| [[Format TSGROM]] | `tsgrom` | `*.rom` image and action banks |
| [[Format TSGFONT]] | `tsgfont` | `system/font_*.rom`, `font_l24.gb`, `STDFONT.15` |
| [[Format SOD]] | `sod` | `sod/**/*.sod` stage scripts |
| [[Format MAC]] | `mac` | `image/**/*.mac` action names |
| [[Format SNDTAB]] | `sndtab` | `sound.cmd`, `sound/**/*.txt` |
| [[Format TSGDEMO]] | `tsgdemo` | `preview/*.dem`, `*.demo` |
| [[Format KEYLOG]] | `keylog` | Panda Family `demoplay/*.keylog` |
| [[Format KEYIN]] | `keyintab`, `keyinbox`, `keyindir` | `keyindat/`, `table.dat`, `phonetic.tab` |
| [[Format STORENAME]] | `storename` | `storename.dat` |
| [[Format PRSET]] | `prset` | Pirate Revenge `fec_data/gameset.bin` |
| [[Format GGBBOOK]], [[Format GGBINFO]], [[Format GGBTEST]] | `ggbbook`, `ggbinfo`, `ggbtest` | Go Go Ball 2 `rf_data/` |
| [[Format PFRANK]], [[Format PFVOL]], [[Format PFSTG]] | `pfrank`, `pfvol`, `pfstg` | Panda Family `pf_data/`, `main/*.csv` |

## E2000 3D engine (zl)

Speed Driver 2, We Dance Online 2.

| Page | Format | Files |
| --- | --- | --- |
| [[Format ZPK]], [[Format ZPK We Dance]] | `zpk`, `zpkhdr`, `wedozpk` | `data.ZPK` + `data.hdr`, `*.ZPK` |
| [[Format ZLZ]] | `zlmodel`, `zlscene` | `*.z` models, `*.map.z` scenes |
| [[Format ZLCAM]] | `zlcam` | `*.cam` |
| [[Format ZXP]], [[Format ZLSHADER]], [[Format ZLMAP]] | `zxp`, `zlshader`, `zlmap` | `*.zxp`, `*.shader`, `*.map` |
| [[Format ZHL]] | `wedozhl` | `*.zhl` |
| [[Format EMI]] | `wedoemi` | `*.emi` particle systems |
| [[Format SD2RPD]] | `sd2rpd` | Speed Driver 2 `data/*.rpd` replays |
| [[Format SD2CAR]] | `sd2car` | `car/**/*.dat` |
| [[Format SD2AI]] | `sd2ai` | `*.aip`, `*.aii`, `*.ail` |
| [[Format SD2BIN]] | `sd2bin` | Speed Driver 2 `data/*.bin` |
| [[Format SD2TEX]], [[Format SD2TXT]] | `sd2tex`, `sd2txt` | `inf/*.inf`, text tables |
| [[Format WEDO CHART]], [[Format WEDO EFF]], [[Format WEDO SONGLIST]] | `wedochart`, `wedoeff`, `wedolist` | `sound/music/csv*` |
| [[Format WEDO TABLES]] | `wedotable`, `wedoavset` | `model/*.mlt`, `npc_list.lst`, `avatar_setting.set` |
| [[Format WEDO TITLES]] | `wedotitle`, `wedotitletest` | `model/appellation.ini`, `test_appellation.ini` |
| [[Format WEDO INFO]] | `wedobook`, `wedosound`, `wedostore`, `wedonet`, `wedogameset`, `wedokeyerr` | `info/` |

## Ogre games

Hero of Robots, Percussion Master 3, Speed Rider.

| Page | Format | Files |
| --- | --- | --- |
| [[Format OSMENC]] | `osmenc` | Hero `media/osmbin/*.osmenc` |
| [[Format SBIN]] | `sbin` | Hero `media/cache/*.sbin` |
| [[Format HEROSAVE]] | `herobook`, `herocards`, `herotime`, `herofont` | Hero `rw_data/`, `*.font` |
| [[Format PM3CHART]] | `pm3chart`, `pm3songs` | `media/script_AES/*.enccut`, `SongList.enc` |
| [[Format PM3SAVE]] | `pm3book`, `pm3set`, `pm3sel`, `pm3total`, `pm3rank`, `pm3top`, `pm3hot`, `pm3vol`, `pm3ccd`, `pm3list` | `rewrite/*.dat`, downloaded lists |
| [[Format ZIPSEP]] | `zipsep` | Speed Rider `data/zip/*.zipsep` |
| [[Format SRSAVE]] | `srchamp`, `srrank`, `srghost`, `srvehicle` | `rewrite/*.dat`, `data/vehicle/*.dat` |
| [[Format SRSCENE]] | `srdesc`, `srinfo`, `srhe`, `srtexinf` | `script/**/*.desc`, `*.info`, `*.he`, `2dtexture.inf` |

## Not parsed

| Files | Why |
| --- | --- |
| Speed Driver 2 `*.col` (4) | no code in the game reads them |
| Hero of Robots `child.rom`, every game's `asic36.bin` | protection-chip firmware, encrypted with an unknown key |
| Hero of Robots: 2 `.osmenc` over 512 KiB | the game reads them undecrypted and cannot use them either |

Standard formats inside the sets are left to standard tools: WAV, OGG, OGV, MP4, AVI, FLC, DDS, TGA, PCX, BMP, PNG, JPG, SWF and Scaleform `.gfx` (Scratch's `*.swf.ifs` are plain SWF), Ogre `.mesh`/`.skeleton`/`.material`/`.program`/`.compositor`/`.overlay`/`.fontdef`, Particle Universe `.pu`, OgreMax `.osm`, Cg/GLSL/HLSL sources, Lua 5.1 sources and bytecode, SQLite, ZIP, TTF/TTC, Wavefront `.obj`, XML and INI-style configs, ELF and PE binaries. Authoring leftovers (`vssver.scc`, `Thumbs.db`, `.sfk`, `.bak`, `.max`, `.xls`, `.lnk`, `.bat`) carry no game data.
