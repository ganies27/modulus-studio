# EPS Pod Studio

Web-based configurator for Modulus Housing EPS pods. This is **Part A**, the customer-facing prototype: the client looks at the product, opens a real 3D model, customises it and sends an order request.

![EPS Pod Studio start page](docs/images/v1.0.0-home.png)

## What it does

- **Start page** with an animated factory, truck and crane sequence and the uses of a pod.
- **Product tour** of the two products, *EPS Pod with Steel Frame* and *EPS Panel Cabin*, with a rotating 3D model and an assembly view.
- **Designer** for size, windows and doors, paint, finished, unfinished and exploded views, and five backgrounds.
- **Order request**: save several pods, fill in contact details, review the summary and confirm. The request is kept in the browser and can be downloaded as JSON.

## Run it

It is a single HTML file with no build step. Open `index.html` in a modern browser (Chrome, Edge or Firefox). An internet connection is needed the first time, for three.js and the fonts from their CDNs.

To serve it locally instead:

```bash
python -m http.server 8000
# then open http://localhost:8000
```

## Built with

- Plain HTML, CSS and JavaScript in one file
- [three.js](https://threejs.org/) r128 with OrbitControls for the 3D model

## Roadmap

- Part B: quotation request PDF and emails
- Part C: staff portal for admins and engineers
- Later parts: engineering design, BOM and drawings

See [CHANGELOG.md](CHANGELOG.md) for the release history.
