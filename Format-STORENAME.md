`storename.dat`: the store name typed on the operator's name-entry screen.

| Game | File |
| --- | --- |
| Go Go Ball 2 DX | `/rf_data/storename.dat` (written `sub_807D580`, read `sub_8093440` and `sub_8081080`, `pitch`; not in the set) |
| Gold Captain, Pirate Revenge | `keyindat/storename.dat` (not read) |

| Offset | Type | |
| --- | --- | --- |
| 0 | u32 | length n (`strlen`) |
| 4 | n | name, Big5 |
| 4 + n | u8 | NUL |

Go Go Ball 2 loads the name at network start-up (`net_iInit`) and as the entry screen's initial text.

## igs-assets

Format `storename` (probe: size = length + 5, NUL only at the end; the name breaks ties). → JSON: length, name (UTF-8).
