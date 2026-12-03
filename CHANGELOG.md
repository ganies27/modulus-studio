# Changelog

All releases of Modulus Studio (called EPS Pod Studio until v1.14.0), newest first. Version numbers follow [Semantic Versioning](https://semver.org/): a new part or feature raises the middle number, a fix raises the last one. Where only the month is known, the date shows the month.

Only v1.0.0 and v2.2.0 have their source code in this repository. The other builds were overwritten when the next version was made, so their entries link to release notes only.


## [2.2.0] - 2026-11-16: CAD and BIM export: DXF for AutoCAD, IFC for Revit

- DXF drawings for AutoCAD: A-101, S-202, S-101, S-203, S-304, E-101, P-101 (1:1 mm, layers, blocks with attributes, real dimensions)
- IFC model for Revit: IFC2x3 (open in Revit) or IFC4 (link), every element with marks and properties
- Exports downloaded as zip files with a README; works for framed and non-framed PODs

Details: [docs/releases/v2.2.0.md](docs/releases/v2.2.0.md)

## [2.1.0] - 2026-11-03: Non-framed POD

_Release notes only, source not kept._

- Engineering design can now be a **Framed POD** or a **Non-framed POD** (load-bearing EPS panel walls on a plinth)
- Structure tab inputs for size, plinth and starter bars; roof spans the width
- BOM, schedule and drawings follow the non-framed build (starter bars, corner pieces, D-301 starter bar details)

Details: [docs/releases/v2.1.0.md](docs/releases/v2.1.0.md)

## [2.0.0] - 2026-10-31: Version 2: UFL, clearer MEP views, inside view, walkthrough

_Release notes only, source not kept._

- FFL label changed to UFL (unfinished floor level)
- Electrical and plumbing 3D layouts show the structure faded so fixtures, conduit and pipes stand out; one large plumbing view
- Toilet and bathroom partitions on 8 stands per unit
- Conduit size preferences (20, then 25, then 32 mm) used only where the fill needs it
- Inside view (double-click in plan to stand there) and a ~30 s animated walkthrough

Details: [docs/releases/v2.0.0.md](docs/releases/v2.0.0.md)

## [1.14.0] - 2026-10-31: Renamed Modulus Studio; structural fabrication drawings

_Release notes only, source not kept._

- System renamed **Modulus Studio**
- Separate structural fabrication PDF from the IFC frame: sheets SF-001 to SF-108
- Part marks, member and plate drawings, BOM, cutting list from 6 m bars, weld and paint notes, model check

Details: [docs/releases/v1.14.0.md](docs/releases/v1.14.0.md)

## [1.13.0] - 2026-10: Openings tab works like the client designer

_Release notes only, source not kept._

- Select, highlight and edit windows and doors in 3D, as in the client designer
- Move switch, drag along or between walls with live gaps, ghost preview to place new openings
- Arrow keys nudge, Delete removes; new warnings for openings closer than 100 mm or over fan/pipe holes

Details: [docs/releases/v1.13.0.md](docs/releases/v1.13.0.md)

## [1.12.1] - 2026-10: Plumbing fix: floor drains at the back, every drain connected

_Release notes only, source not kept._

- Floor drains placed in a back corner (automatic, or back left / back right)
- Some drains were left unconnected; routing now also tries drain-first, and lays the water pipe above the drain where a crossing cannot be avoided
- Inlet and outlet default to the back wall; crossings marked on P-503

Details: [docs/releases/v1.12.1.md](docs/releases/v1.12.1.md)

## [1.12.0] - 2026-10: Part H: plumbing layout

_Release notes only, source not kept._

- Plumbing tab: toilet, bathroom, wash basin and urinal sets placed against a wall and snapped to corners
- Water supply and drain pipes routed automatically in the raised floor, with sizes, falls and fittings
- Plumbing quantities in the BOM and Excel
- Plumbing sheets P-501 to P-506

Details: [docs/releases/v1.12.0.md](docs/releases/v1.12.0.md)

## [1.11.0] - 2026-10: Electrical: move switch, live distances, alignment, remove

_Release notes only, source not kept._

- *Move elements* switch: elements move only when it is on, otherwise dragging only turns the view
- Live distance to the two nearest walls while placing or moving
- Alignment guides to items already placed
- Selected element highlighted, with a Remove pop-up

Details: [docs/releases/v1.11.0.md](docs/releases/v1.11.0.md)

## [1.10.0] - 2026-10: Part G: electrical layout

_Release notes only, source not kept._

- Electrical tab: place lights, fans, exhaust fans, AC, switch boards and the distribution board in 3D or plan view
- Automatic conduit routing, with lights and fans on separate conduits from sockets and AC
- Conduit fill check (40 %), wire and conduit quantities in the BOM and Excel
- Electrical sheets E-401 to E-404

Details: [docs/releases/v1.10.0.md](docs/releases/v1.10.0.md)

## [1.9.1] - 2026-10-28: Floor mesh overlap 200 mm

_Release notes only, source not kept._

- Floor mesh overlap changed from 400 mm to 200 mm (each mesh = inside width / 2 + 100), in both the drawing and the BOM

Details: [docs/releases/v1.9.1.md](docs/releases/v1.9.1.md)

## [1.9.0] - 2026-10: Part F: engineering drawing set (PDF)

_Release notes only, source not kept._

- One-click A4 landscape drawing set made from the engineering model
- Sheets for cover, index and notes, plan and elevations, isometric, EPS panel layout and schedules, panel cut details, floor and roof, mesh and rod details
- Title block with designed by, checked by, date and revision; each view scaled to fit its sheet

Details: [docs/releases/v1.9.0.md](docs/releases/v1.9.0.md)

## [1.8.0] - 2026-10: Part D update 1: chajja over windows and doors

_Release notes only, source not kept._

- Chajja over every window and door, on by default, switchable for indoor PODs
- Size: opening width + 150 mm each side, 300 mm projection, 100 mm thick (editable)
- Chajja marks (CJ1, CJ2 …) in the schedule and CSV; warnings for wall ends, overlaps and panel top
- Also shown on the client side, in the home animation and in quotation images

Details: [docs/releases/v1.8.0.md](docs/releases/v1.8.0.md)

## [1.7.0] - 2026-10-27: Part E: BOM extraction to Excel

_Release notes only, source not kept._

- BOM tab with quantities from the engineering model
- Excel export that fills the company BOM template (BOM and Standards sheets) with formulas and print settings

Details: [docs/releases/v1.7.0.md](docs/releases/v1.7.0.md)

## [1.6.0] - 2026-10: Part D: engineering design from the IFC frame

_Release notes only, source not kept._

- Engineering designer opened from the staff portal
- Reads the steel frame from an IFC model (or uses a default frame): columns, beams, hooks, base plates
- Lays out EPS wall, roof and floor panels around the real frame, with rods and meshes
- Openings checked against columns, panel schedule with marks (WP, RP, FP) and warnings

Details: [docs/releases/v1.6.0.md](docs/releases/v1.6.0.md)

## [1.5.1] - 2026-10: Staff sign-in fix

_Release notes only, source not kept._

- Signing in with a correct ID and password did not open the staff portal for admins or engineers. Fixed.

Details: [docs/releases/v1.5.1.md](docs/releases/v1.5.1.md)

## [1.5.0] - 2026-10: Part C: staff portal for admins and engineers

_Release notes only, source not kept._

- Staff icon at top right: *Continue as Admin* or *Continue as Engineer*
- Admins (max 3) manage admins and engineers, their IDs, passwords and email notification
- Engineers see orders as New, In progress (under design, under construction) and Completed
- Open an order to see client details and edit the client's design in the designer

Details: [docs/releases/v1.5.0.md](docs/releases/v1.5.0.md)

## [1.4.0] - 2026-10: Part B: quotation request, PDF and emails

_Release notes only, source not kept._

- Quotation request form in four sections: contact, project, configured PODs with quantities, confirmation
- A4 landscape quotation request PDF: summary page plus one drawing sheet per POD
- Thank-you email to the client with the PDF, and a notification email to Modulus engineers
- Client can download the PDF; the sending method is a hook to fill in later

Details: [docs/releases/v1.4.0.md](docs/releases/v1.4.0.md)

## [1.3.0] - 2026-10: Part A update 3: accurate 3D model

_Release notes only, source not kept._

- 8 columns only, 8 lifting hooks (one per column, plate with hole)
- Grooved roof and floor panels with TMT bars bent to the beams
- I-mesh and L-mesh shown as GI mesh with 8 mm TMT bars on both faces
- White glazed door 150 mm above base; no steel section or panel thickness shown
- New default pod 6500 x 3000 x 2850 mm

Details: [docs/releases/v1.3.0.md](docs/releases/v1.3.0.md)

## [1.2.0] - 2026-10: Part A update 2: one page, full-screen designer, natural backgrounds

_Release notes only, source not kept._

- Hero animation and use cases read as one continuous page
- All use-case animations visible together (more than 10)
- *Design the pod* opens a separate full-screen designer with a large 3D view
- Backgrounds rebuilt as natural 3D scenes so the pod sits on the ground

Details: [docs/releases/v1.2.0.md](docs/releases/v1.2.0.md)

## [1.1.0] - 2026-10: Part A update 1: Modulus Housing look and one-page site

_Release notes only, source not kept._

- Modulus Housing look and colours, top menu with *Tour the pods* and *Design the pod*
- One scrolling page with a 3D factory-to-site animation and animated use-case scenes
- Clearer selected states; windows and doors highlight in 3D on hover and open for editing on click
- Photo-style backgrounds: grassland, remote land, inside factory, construction site

Details: [docs/releases/v1.1.0.md](docs/releases/v1.1.0.md)

## [1.0.0] - 2026-10: Part A: first client prototype (EPS Pod Studio)

- Start page with an animated factory, truck and crane sequence and a strip of use cases
- Product tour of two products (EPS Pod with Steel Frame, EPS Panel Cabin) with a rotating 3D model and an assembly view
- 3D pod designer: size, windows and doors on any wall, paint colours, finished, unfinished and exploded views, five backgrounds
- Order request: save several pods, contact form, summary with snapshots, reference number, JSON download

Details: [docs/releases/v1.0.0.md](docs/releases/v1.0.0.md)

[2.2.0]: https://github.com/ganies27/modulus-studio/compare/v2.1.0...v2.2.0
[2.1.0]: https://github.com/ganies27/modulus-studio/compare/v2.0.0...v2.1.0
[2.0.0]: https://github.com/ganies27/modulus-studio/compare/v1.14.0...v2.0.0
[1.14.0]: https://github.com/ganies27/modulus-studio/compare/v1.13.0...v1.14.0
[1.13.0]: https://github.com/ganies27/modulus-studio/compare/v1.12.1...v1.13.0
[1.12.1]: https://github.com/ganies27/modulus-studio/compare/v1.12.0...v1.12.1
[1.12.0]: https://github.com/ganies27/modulus-studio/compare/v1.11.0...v1.12.0
[1.11.0]: https://github.com/ganies27/modulus-studio/compare/v1.10.0...v1.11.0
[1.10.0]: https://github.com/ganies27/modulus-studio/compare/v1.9.1...v1.10.0
[1.9.1]: https://github.com/ganies27/modulus-studio/compare/v1.9.0...v1.9.1
[1.9.0]: https://github.com/ganies27/modulus-studio/compare/v1.8.0...v1.9.0
[1.8.0]: https://github.com/ganies27/modulus-studio/compare/v1.7.0...v1.8.0
[1.7.0]: https://github.com/ganies27/modulus-studio/compare/v1.6.0...v1.7.0
[1.6.0]: https://github.com/ganies27/modulus-studio/compare/v1.5.1...v1.6.0
[1.5.1]: https://github.com/ganies27/modulus-studio/compare/v1.5.0...v1.5.1
[1.5.0]: https://github.com/ganies27/modulus-studio/compare/v1.4.0...v1.5.0
[1.4.0]: https://github.com/ganies27/modulus-studio/compare/v1.3.0...v1.4.0
[1.3.0]: https://github.com/ganies27/modulus-studio/compare/v1.2.0...v1.3.0
[1.2.0]: https://github.com/ganies27/modulus-studio/compare/v1.1.0...v1.2.0
[1.1.0]: https://github.com/ganies27/modulus-studio/compare/v1.0.0...v1.1.0
[1.0.0]: https://github.com/ganies27/modulus-studio/releases/tag/v1.0.0
