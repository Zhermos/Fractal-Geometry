<div align="center">

# Fractal Geometry — Gulf of Thailand Coastline Analysis

**Interactive scientific web platform applying Fractal Box-Counting, OLS log-log statistical regression, Richardson's Coastline Paradox, and 2D wave-erosion simulation to NASA satellite imagery of the Gulf of Thailand.**

[![Live Demo](https://img.shields.io/badge/Live_Demo-GitHub_Pages-2DD4BF?style=flat-square&logo=github&logoColor=white)](https://zhermos.github.io/Fractal-Geometry/)
[![JavaScript](https://img.shields.io/badge/JavaScript-ES6%2B_Canvas_2D-F7DF1E?style=flat-square&logo=javascript&logoColor=black)](https://developer.mozilla.org/en-US/docs/Web/API/Canvas_API)
[![Chart.js](https://img.shields.io/badge/Charts-Chart.js-FF6384?style=flat-square&logo=chartdotjs&logoColor=white)](https://www.chartjs.org/)
[![KaTeX](https://img.shields.io/badge/Math-KaTeX_0.16.8-111827?style=flat-square)](https://katex.org/)
[![Presets](https://img.shields.io/badge/Presets-5_Gulf_%2B_3_Math-6366F1?style=flat-square)](#built-in-presets)

<p>
  <a href="https://zhermos.github.io/Fractal-Geometry/">Live Demo</a> &middot;
  <a href="#overview">Overview</a> &middot;
  <a href="#architecture">Architecture</a> &middot;
  <a href="#quick-start">Quick Start</a> &middot;
  <a href="#deployment">Deployment</a> &middot;
  <a href="#testing">Testing</a> &middot;
  <a href="#limitations">Limitations</a> &middot;
  <a href="#references">References</a>
</p>

</div>

---

## Overview

**Coastal Erosion Complexity Analysis in the Gulf of Thailand** (`Fractal-Geometry`) is an interactive, zero-build scientific web application that quantifies coastline complexity using **Box-Counting Fractal Dimension ($D$)** and **Ordinary Least Squares (OLS) statistical modeling**. It processes real **NASA Earth Observation satellite imagery** of the Gulf of Thailand alongside theoretical fractal reference curves, pairing multi-scale box-counting grids and exact Student's $t$-test statistics with **Richardson's Coastline Paradox** ruler measurements, **GIS coordinate lookups**, and a **2D coastal wave-and-sediment erosion simulation**.

> **Live Demo:** [https://zhermos.github.io/Fractal-Geometry/](https://zhermos.github.io/Fractal-Geometry/)

### Key Features

- **Satellite Image Processing & Edge Extraction (`js/image-processor.js`):** Performs ITU-R BT.601 grayscale conversion, spectral reflectance water/land segmentation (`isWater`, `generateLandMask`), and border-artifact-filtered binary coastline edge detection on built-in NASA imagery or custom uploaded images.
- **Multi-Scale Box-Counting Engine (`js/box-counting.js`):** Counts occupied boundary boxes $N(\varepsilon)$ across box scales $\varepsilon$ with interactive single, historical-vs-modern, and dual animated grid overlays, plus CSV export (`export-csv-btn`).
- **Rigorous OLS Log-Log Regression (`js/ols-regression.js`):** Estimates fractal dimension $D$ from $\log N(\varepsilon)$ vs. $\log(1/\varepsilon)$, computing $R^2$, regression diagnostics, and exact two-tailed Student's $t$-distribution $p$-values via regularized incomplete beta and log-gamma implementations (`regularizedIncompleteBeta`, `lnGamma`).
- **Coastline Paradox Explorer (`js/coastline-paradox.js`):** Interactive divider/ruler measurement showing how estimated coastal perimeter diverges as ruler length shrinks.
- **2D Coastal Wave & Sediment Simulation (`js/wave-simulation.js`):** Loads the coastline landmass grid onto a real-time 2D wave solver with dynamic sediment particle transport.
- **GIS Lookup & DMCR Benchmark Context (`js/gis-lookup.js`, `js/presets.js`):** Translates canvas pixels to latitude/longitude DMS coordinates, computes Haversine distances (`haversineDistanceKm`), identifies the nearest coastal province, and compares results across **8 built-in presets** (5 Gulf regions + 3 mathematical benchmarks).

---

## Table of Contents

- [Overview](#overview)
  - [Key Features](#key-features)
- [Architecture](#architecture)
  - [JavaScript Modules](#javascript-modules)
  - [Built-In Presets](#built-in-presets)
  - [Project Structure](#project-structure)
- [Quick Start](#quick-start)
- [Deployment](#deployment)
- [Testing](#testing)
- [Limitations](#limitations)
- [References](#references)
- [Author](#author)

---

## Architecture

```mermaid
flowchart LR
    A["NASA Satellite Presets / Custom Upload (presets.js)"] --> B["ImageProcessor (BT.601, Water Mask, Edge Matrix)"]
    B --> C["BoxCounting (Multi-Scale N(epsilon) Grids)"]
    C --> D["OLSRegression (D, R^2, t-dist p-value)"]
    D --> E["Chart.js Log-Log Plot & CSV Export"]
    B --> F["WaveSimulation (2D Waves & Sediment)"]
    B --> G["CoastlineParadox (Divider / Ruler Engine)"]
    B --> H["GISLookup (Lat/Lon DMS, Haversine, Province)"]
```

### JavaScript Modules

| Module | Lines | Responsibility |
| :--- | :---: | :--- |
| `js/app.js` | `1,800` | Main controller wiring Simple/Advanced modes, canvases, charts, auto-tour, and CSV export |
| `js/presets.js` | `564` | 5 Gulf of Thailand satellite presets (with DMCR benchmarks) + 3 mathematical reference curves |
| `js/wave-simulation.js` | `460` | 2D coastal wave propagation against landmass masks and sediment particle simulation |
| `js/box-counting.js` | `445` | Multi-scale box-counting algorithm and interactive grid overlay visualizer |
| `js/image-processor.js` | `441` | ITU-R BT.601 luminance, spectral water classification, binary landmask & edge extraction |
| `js/gis-lookup.js` | `320` | Pixel-to-DMS conversion, Haversine distance (`haversineDistanceKm`), nearest province lookup |
| `js/ols-regression.js` | `258` | OLS log-log fit, `regularizedIncompleteBeta`, `lnGamma`, two-tailed $t$-test $p$-value |
| `js/coastline-paradox.js` | `191` | Variable-ruler divider measurement illustrating Richardson's Coastline Paradox |

### Built-In Presets

| Preset ID | Region / Benchmark | Type |
| :--- | :--- | :--- |
| `whole_gulf` | Entire Gulf of Thailand (`TH-ALL`, benchmark $D \approx 1.218$, $R^2 \approx 0.995$) | NASA Satellite |
| `upper_gulf` | Upper Gulf / Bight of Bangkok (`TH-UPP`, benchmark $D \approx 1.194$, $R^2 \approx 0.992$) | NASA Satellite |
| `eastern_gulf` | Eastern Gulf — Chonburi, Rayong, Trat | NASA Satellite |
| `western_gulf` | Western Gulf — Phetchaburi, Prachuap Khiri Khan | NASA Satellite |
| `southern_gulf` | Southern Gulf — Nakhon Si Thammarat, Songkhla, Pattani | NASA Satellite |
| `straight_line` | Euclidean Straight Line (theoretical $D = 1.000$) | Math Benchmark |
| `koch_curve` | Koch Snowflake Curve (theoretical $D \approx 1.2618$) | Math Benchmark |
| `fractal_coast_high` | High-Roughness Synthesized Coastline ($D \approx 1.42$) | Math Benchmark |

### Project Structure

```text
.
├── index.html                                  # Single-page scientific UI & canvas layout
├── css/
│   └── styles.css                              # Dark scientific dashboard styling
├── js/
│   ├── app.js                                  # Application controller & Chart.js integration
│   ├── box-counting.js                         # Multi-scale box-counting engine & overlays
│   ├── coastline-paradox.js                    # Divider/ruler coastline length explorer
│   ├── gis-lookup.js                           # Geo-coordinate & nearest province utilities
│   ├── image-processor.js                      # Spectral water mask & binary edge detector
│   ├── ols-regression.js                       # OLS regression & Student's t-dist p-value
│   ├── presets.js                              # 8 Gulf & mathematical reference presets
│   └── wave-simulation.js                      # 2D wave & sediment erosion simulation
└── assets/
    └── images/
        ├── satellite_thailand_bmng.png         # NASA Blue Marble Next Generation imagery
        ├── satellite_whole_gulf.jpg
        └── satellite_whole_gulf.png
```

---

## Quick Start

### Prerequisites

- Modern web browser (Chrome, Edge, Safari, or Firefox)
- Local HTTP server (**recommended** so canvas `getImageData()` pixel reads on local PNG/JPG satellite assets are not blocked by browser `file://` CORS restrictions)
- Internet connection for CDN libraries (`Tailwind CSS`, `Chart.js`, `Lucide Icons`, `KaTeX 0.16.8`, Google Fonts)

### Run Locally

```bash
git clone https://github.com/Zhermos/Fractal-Geometry.git
cd Fractal-Geometry
python -m http.server 8080
```

Open `http://localhost:8080` in your browser.

---

## Deployment

- **GitHub Pages *(active)*:** Deployed directly from `main` with zero build step — live at [https://zhermos.github.io/Fractal-Geometry/](https://zhermos.github.io/Fractal-Geometry/).
- **Vercel / Netlify / Cloudflare Pages:** Connect the repository with no build command and publish root `.`.

---

## Testing

The app ships with **3 mathematical reference presets** to validate box-counting and OLS accuracy directly in the browser:

| Benchmark / Check | Expected Behavior |
| :--- | :--- |
| `straight_line` preset | Estimated fractal dimension converges near theoretical $D \approx 1.000$ |
| `koch_curve` preset | Estimated fractal dimension converges near theoretical $D \approx \frac{\ln 4}{\ln 3} \approx 1.2618$ |
| `whole_gulf` preset | Binary edge map excludes outer image borders; OLS plot exhibits high linearity ($R^2 > 0.99$) |
| CSV export (`export-csv-btn`) | Downloads multi-scale $\varepsilon$ and $N(\varepsilon)$ table cleanly |
| Custom image upload | Accepts user map/shoreline images and reruns box-counting and OLS without console errors |
| Wave & Coastline Paradox views | Animation runs smoothly against loaded landmass masks and updates ruler measurements dynamically |

---

## Limitations

1. **Pixel Resolution & Spectral Thresholding:** Box-counting accuracy depends on source image resolution and heuristic RGB water-classification rules (`isWater`), which can be affected by sediment plumes, clouds, or shadows in custom uploads.
2. **Educational 2D Wave Solver:** The wave-and-sediment module illustrates coastal energy patterns qualitatively and is not a bathymetric or hydrodynamic engineering model.
3. **CDN Dependency:** Requires internet access for Tailwind CSS, Chart.js, KaTeX, Lucide Icons, and Google Fonts.

---

## References

1. Mandelbrot, B. B. (1967). *How Long Is the Coast of Britain? Statistical Self-Similarity and Fractional Dimension.* Science, 156(3775), 636–638.
2. Mandelbrot, B. B. (1982). *The Fractal Geometry of Nature.* W. H. Freeman and Company.
3. Richardson, L. F. (1961). *The problem of contiguity: An appendix of statistics of deadly quarrels.* General Systems Yearbook, 6, 139–187.
4. NASA Earth Observatory / Blue Marble Next Generation (BMNG) satellite imagery.
5. Department of Marine and Coastal Resources (DMCR, Thailand) — coastal erosion reference data.

---

## Author

**Zhermos** — [github.com/Zhermos](https://github.com/Zhermos)
