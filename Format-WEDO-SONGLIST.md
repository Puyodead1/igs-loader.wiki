We Dance Online 2's song list: `sound/music/csvlist.csv` (online; the server can replace it with 0x16C), `csvlist_off.csv` (offline), `csvlist.bak` (the backup `csvlist_iInit` falls back to), and the older `csvlist.ini`, `csvlist_off.ini`. Read by `csvlist_iLoad` (`wedo` `0x80CA5F0`), checked by `csvlist_iCheckUpdateFile` (`0x80CCF80`).

CSV, Big5, CRLF; the first row names the columns, one row per song. Rows may stop short of the header (some `csvlist.csv` rows lack the last two columns).

Columns, as the header names them: `No` (the chart and stage file number, `csv/<No>.csv` / `.eff`), `New`, `Hide`, `Group`, `Tempo` (bpm), `Cover`, `SongName` and `Singer` (Big5) with their `SongIndex` / `SingerIndex`, the five difficulty levels `Easy`, `Normal`, `Hard`, `Special`, `Extreme`, `DownTime`, `SecondGenSong`, `Specific(bit)`, `Crystal`, `Arkoin`, `StartDate`, `EndDate`, `Week`, `RandomSong`, and in `csvlist.csv` only `LbStartDate`, `LbEndDate`.

## igs-assets

`wedolist`: `index.json` with the columns and one object per song keyed by column name (numbers as numbers, text converted from Big5).
