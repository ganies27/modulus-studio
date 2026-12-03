# How Modulus Studio is organised

The whole app is one HTML file (`index.html`, about 3.3 MB, most of it embedded images). There is no build step, no framework and no server. Four libraries load from CDNs: three.js r128, OrbitControls, jsPDF 2.5.1 and JSZip 3.10.1.

The script is split into parts that follow the order the system was built in. Search the file for `/* =====` to jump between them.

## Units and coordinates

- Design data is in **millimetres**. The 3D scene works in metres (`M = 0.001`).
- The IFC frame keeps IFC axes: x east, y north, z up.
- Walls are numbered 0 front, 1 back, 2 left, 3 right. Positions along a wall are measured from its left end, seen from outside.

## Parts of the code

| Part | What it holds | Main names |
|---|---|---|
| Client site (A) | Hero animation, use-case scenes, product tour, 3D pod designer and backgrounds | `build(c)`, `hero()`, `setBg()`, `IM` (images) |
| Quotation (B) | Request form, quotation PDF, client and team emails, hook for sending | `CFG`, `sendOrder()` |
| Staff portal (C) | Sign-in, admins and engineers, orders board, order page | `DB` (localStorage, `mh_` keys), `U`, `SG`, `render()` |
| Engineering core (D) | IFC reader, frame model, panel layout, schedule, BOM rules | `EC` (`Ifc`, `defFrame`, `layout`, `bom`, `csv` …) |
| Engineering designer (D) | Tabs, 3D view, saving designs | `EN` (state), `engRecalc()` |
| BOM to Excel (E) | Fills the BOM template as .xlsx | `bomXlsx()` |
| Electrical (G) | Fixtures, switch boards, circuits, conduit routing, quantities | `ELX` (logic), electrical tab code |
| Plumbing (H) | Units, pipes on a floor grid, sizes, falls, fittings, raised floor | `PLX` (logic), plumbing tab code |
| Openings editor (I) | Place, move and highlight windows and doors | openings tab code |
| Inside view, walkthrough (K) | First-person view and the 30 s tour | `IV`, `WK` |
| Non-framed POD (L) | Load-bearing panel layout, plinth, starter bars | `NF` (wraps `EC.layout`) |
| Drawings (F, G, H) | Engineering PDF set: G, A, S, D, E and P sheets | `DW` (`data`, `make` …) |
| Fabrication (J) | Steel fabrication PDF, SF sheets | inside `DW` |
| CAD and BIM export | DXF writer and drawings, IFC writer and model, export panel | `DxfDoc`, `IfcFile`, `ifcModel()`, `XS` |

The logic modules (`EC`, `NF`, `ELX`, `PLX`) have no screen code. They take the design and return results (panels, warnings, routes, quantities), and the screen code, the drawings and the exports all read those same results. So the 3D view, BOM, PDF, DXF and IFC always agree.

## Main data

- **Design** (`EN`): frame `F` (from IFC, the default frame or the non-framed frame), parameters `P`, windows and doors, electrical `el`, plumbing `pl`, BOM settings, revisions.
- **Result** (`EN.res`): walls, bays and panels with marks, roof and floor panels, rods and meshes, chajja, schedule rows and warnings.
- **Orders and users:** stored in localStorage through `DB.get` / `DB.set`.

## Routing (electrical and plumbing)

- **Conduit:** each point is joined to its switch board and the DB along the walls and ceiling. Light and fan circuits are kept apart from socket and AC circuits. Wire counts set the conduit size from the preference list (fill at or under 40 %).
- **Pipes:** the raised floor is a 50 mm grid. Each network (water, drain) is a shortest tree from the wall hole to every fixture. The drain is sized by drainage units and checked for fall. If the two networks would have to cross, the water pipe is laid above the drain.

## Files the app produces

| File | Made by |
|---|---|
| Quotation request PDF | jsPDF, Part B |
| Engineering drawing set PDF | `DW.make` |
| Structural fabrication PDF | `DW`, Part J |
| BOM .xlsx | `bomXlsx`, written with JSZip |
| DXF drawings (.zip) | `DxfDoc` on an R2013 template |
| IFC model (.zip) | `IfcFile` / `ifcModel`, IFC2x3 or IFC4 |

Downloads go through `saveFile()`. It uses the host's download feature when the page runs as a Claude artifact, and a normal browser download everywhere else.
