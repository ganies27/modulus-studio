# Modulus Studio

**Design, engineer and document EPS PODs in the browser.**

Modulus Studio is a web application I built for Modulus Housing (Chennai) to take an EPS POD from the client's first idea to buildable engineering output. The client designs the POD in 3D and sends a quotation request. An engineer opens the same design, builds the real engineering model on the steel frame, and downloads the BOM, the full drawing set and CAD/BIM files.

![Version](https://img.shields.io/badge/version-2.2.0-f26b1d) ![Single file](https://img.shields.io/badge/app-single%20HTML%20file-0e1316) ![three.js](https://img.shields.io/badge/three.js-r128-049ef4)

![Modulus Studio home page](docs/images/home.png)

## Contents

- [What it does](#what-it-does)
- [Screenshots](#screenshots)
- [Getting started](#getting-started)
- [How it is built](#how-it-is-built)
- [Project structure](#project-structure)
- [Version history](#version-history)
- [Roadmap](#roadmap)
- [Author](#author)

## What it does

### For the client (website)
- One-page site with a 3D animation of a POD being built in the factory, transported and placed on site, and animated use cases.
- 3D POD designer: framed or panel cabin, size, windows and doors (with chajja), paint, finished, unfinished and exploded views, natural site backgrounds.
- Quotation request in four steps, a quotation PDF with one drawing sheet per POD, and confirmation emails to the client and the engineering team.

### For the Modulus team (staff portal)
- Admin and engineer roles: admins manage users and who is notified of new requests.
- Orders board: New, In progress (under design or under construction) and Completed.
- Open any order to see the client details and edit the client's design.

### Engineering design
- **Structure:** framed POD on a steel frame read from an IFC model, or a non-framed POD with load-bearing EPS walls on a plinth.
- **Panels:** EPS wall, roof and floor panel layout around the real frame, with meshes, rods, chajja, panel marks and a schedule.
- **Openings:** editor to place, move and highlight windows and doors, with clash checks.
- **Electrical:** lights, fans, AC, switch boards and DB. Conduit is routed automatically and checked for fill.
- **Plumbing:** toilet, bathroom, basin and urinal sets. Water and drain pipes are routed in the raised floor, with falls and fittings.
- **Inside view** and a 30-second walkthrough of the finished POD.

### Outputs
| Output | Format |
|---|---|
| Bill of material | Excel, in the company BOM template |
| Engineering drawing set | PDF: G, A, S, D, E and P sheets with title block and revisions |
| Structural fabrication drawings | PDF: SF-001 to SF-108, part marks, cutting list |
| AutoCAD drawings | DXF: A-101, S-202, S-101, S-203, S-304, E-101, P-101 |
| Revit / BIM model | IFC2x3 or IFC4 |
| Quotation request | PDF and emails |

## Screenshots

| Client POD designer | Engineering design |
|---|---|
| ![POD designer](docs/images/pod-designer.png) | ![Engineering design](docs/images/engineering-design.png) |

| Electrical layout | Drawing sheets (from the PDF set) |
|---|---|
| ![Electrical layout](docs/images/electrical-layout.png) | ![Drawing sheets](docs/images/drawings.png) |

## Getting started

There is no build step and no server code. The whole app is `index.html`.

1. Download or clone the repository.
2. Open `index.html` in Chrome, Edge or Firefox, or serve the folder:

   ```bash
   python -m http.server 8000
   # open http://localhost:8000
   ```
3. An internet connection is needed for the libraries and fonts, which load from CDNs.

**Staff portal:** click the person icon at the top right, then *Continue as Admin* or *Continue as Engineer*. A default admin account is created on first run (see `DB.get('users')` in `index.html`). Change its password from the Admins page.

**Where data is stored:** orders, users and designs are kept in the browser's `localStorage` under keys starting with `mh_`. Clearing the browser data resets the app.

> The staff sign-in is a client-side prototype. It is fine for internal use and demos, but it is not real security. Real accounts and order emails need a small backend: `CFG.endpoint` in the code is the hook for it.

## How it is built

| Part | Technology |
|---|---|
| UI | Plain HTML, CSS and JavaScript, one file, no framework |
| 3D | [three.js](https://threejs.org/) r128 + OrbitControls |
| PDF | [jsPDF](https://github.com/parallax/jsPDF) 2.5.1, vector drawings drawn by own code |
| Excel and zip | [JSZip](https://stuk.github.io/jszip/) 3.10.1 (xlsx written as Office Open XML) |
| IFC import | Own STEP reader for the steel frame |
| DXF / IFC export | Own DXF (R2013) and IFC (STEP) writers |
| Storage | Browser localStorage |

All calculations (panel layout, BOM, conduit and pipe routing, drawings, exports) run in the browser. Nothing is uploaded.

More detail: [docs/architecture.md](docs/architecture.md).

## Project structure

```
modulus-studio/
├── index.html            The whole application
├── CHANGELOG.md          Release history (21 versions)
├── docs/
│   ├── architecture.md   How the code is organised
│   ├── releases/         Release notes, one file per version
│   └── images/           Screenshots used in this README
├── .gitignore
└── .gitattributes
```

## Version history

| Version | Highlights |
|---|---|
| 2.2.0 | DXF export for AutoCAD, IFC export for Revit |
| 2.1.0 | Non-framed POD |
| 2.0.0 | UFL, clearer MEP 3D views, conduit sizes, inside view, walkthrough |
| 1.14.0 | Renamed Modulus Studio, structural fabrication drawings |
| 1.13.0 | Engineering openings editor |
| 1.12.x | Part H: plumbing |
| 1.10.0 to 1.11.0 | Part G: electrical |
| 1.9.x | Part F: engineering drawings |
| 1.8.0 | Chajja |
| 1.7.0 | Part E: BOM to Excel |
| 1.6.0 | Part D: engineering design from IFC |
| 1.5.x | Part C: staff portal |
| 1.4.0 | Part B: quotation request, PDF and emails |
| 1.0.0 to 1.3.0 | Part A: client website and 3D designer |

Full list in [CHANGELOG.md](CHANGELOG.md). Each version has a git tag (`v1.0.0` … `v2.2.0`).

The app was always rebuilt in place, and only two builds were kept: the first prototype (v1.0.0) and the current version (v2.2.0). The commits for v1.1.0 to v2.1.0 carry the release notes of those versions, without their code.

## Roadmap

- **Revit add-in** that reads a Modulus Studio exchange file and creates native, editable Revit elements: walls, families, conduits and pipes as real systems.
- **Cloud RVT** generation through Autodesk Platform Services.
- **Backend** for real staff accounts, order storage and sending emails.

## Author

**Ganesh Chavan**, BIM Engineer, Modulus Housing. GitHub: [@ganies27](https://github.com/ganies27).

## License

No open-source license has been chosen yet, so all rights are reserved. Please ask before reusing the code.
