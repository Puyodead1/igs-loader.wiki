Speed Rider `data/zip/<name>_2.zipsep` (9 files, `igs-assets` format `zipsep`): zip archives without their first 2000 bytes. `data/Resource.cfg` names them (`zipsep=../data/zip/<name>.zip`); Ogre's `libZipSepArchive` asks the game for the missing prefix (`sub_82DA320`), which asks the IGS036 (sub-message 2, [[E2000]]); the loader rebuilds it ([[Speed Rider]]).

- Every offset in the archive is the whole zip's: file offset = zip offset − 2000.
- The end-of-central-directory record and the directory are intact: members are listed from them.
- Members are stored (method 0); deflate is handled too. A member whose local header lies in the cut has the central header's name and extra lengths.
- A member whose data starts before offset 2000 has lost bytes (one or two per archive); it is listed with `lost`, not extracted.
- Extracted members are CRC-32 checked and passed to the format that claims them (none of the DDS, mesh and material members is an IGS format).

Probe: no local header at offset 0, and the directory offset − 2000 + its size reaches the end record.

Outputs: the members (`EXTRACT`), the member list with sizes, CRCs, offsets (`DUMP`). All 9 archives parse.
