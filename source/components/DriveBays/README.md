# DriveBays

Front view of a server's drive cage, drawn from data: shows at a glance how many bays a chassis has and which take NVMe.

- `groups`: one entry per 8-slot backplane, left to right: `{kind, nvme}` or the short form `[8, kind, nvme]`. `kind` = `sas` (2.5" SAS / SATA), `universal` (SAS / SATA / NVMe), `nvme`, `blank` (empty filler); `nvme: 4` turns the first 4 slots of that backplane into NVMe. `perGroup` changes the slots per backplane (default 8).
- `lff`: number of 3.5" bays instead (drawn in rows of 4, e.g. 12 = 3 × 4).
- `label`: accessible name ("Front view: 16 × 2.5" SAS / SATA, 8 × NVMe"). `width` or CSS sets the size; the drawing keeps its 5 : 1 ratio.
- `DriveBaysLegend` lists the bay kinds used (pass the same `groups` / `lff`, or `kinds`); Mono xs, swatches 10px.
- Colours are the `bay-*` tokens: dark face, grey SAS/SATA, light grey LFF, NVMe `bay-nvme` blue. NVMe is never brand pink: pink stays for the call to action.
- Used on model pages: a small map under each chassis photo (about 120px), in the "Pick a drive cage" strip (about 26px high) and in the chassis CompareTable.
