<p align="right"><sub><b>🇬🇧 English</b> · <a href="README.de.md">🇦🇹 Deutsch</a></sub></p>

<p align="center">
  <img src="docs/assets/banner.svg" alt="Novritsch Configurator: build your airsoft rifle in 3D, like a car configurator" width="100%">
</p>

<p align="center">
  <a href="https://puffybooy.github.io/novritsch-konfigurator/"><img src="https://img.shields.io/badge/Open_the-live_demo-ff7a59?style=for-the-badge&logo=githubpages&logoColor=white" alt="Live demo"></a>
  <img src="https://img.shields.io/badge/three.js-r170-0f1b33?style=for-the-badge&logo=threedotjs&logoColor=white" alt="three.js">
  <img src="https://img.shields.io/badge/One_HTML_file-no_build-0f1b33?style=for-the-badge&logo=html5&logoColor=white" alt="One HTML file, no build">
</p>

An unofficial **3D configurator for Novritsch airsoft rifles**, built like the configurator on a car maker's website. Pick a rifle, then mount an optic, muzzle device, bipod and magazine step by step and watch every part appear on a rotating 3D model. At the end you get a price list and a short build code you can share.

<table>
<tr>
<td width="60%"><img src="docs/screenshots/configurator.jpg" alt="SSR4 Mk2 in 3D with a 1-4x scope mounted and the optics list on the right"></td>
<td width="40%"><img src="docs/screenshots/model-picker.jpg" alt="Model picker with SSG11, SSG10 A3 and SSG96 Mk2 cards"></td>
</tr>
<tr>
<td align="center"><sub>Every part is mounted live on the 3D model</sub></td>
<td align="center"><sub>Choose from eight rifles</sub></td>
</tr>
</table>

<sub>The interface is in German.</sub>

## ✨ Features

| | |
|---|---|
| 🔫 **8 rifles** | SSG11, SSG10 A3, SSG96 Mk2, SSR4 Mk1, SSR4 Mk2, SSR74, SSQ4 and SSR9 DSG |
| 🧩 **Step by step** | Optic → muzzle → bipod → magazine → all accessories → summary, with the running total always visible |
| 🛒 **330+ accessories** | The complete accessory range from each rifle's "The … System" page, with price and stock status; lights, PEQ boxes and grips also in 3D |
| 🎥 **Camera presets** | 3/4, side, top, optic, muzzle and detail views, plus a turntable mode; drag to rotate, scroll or pinch to zoom |
| ⚖️ **Mk1 vs Mk2** | Both SSR4 versions on top of each other at the same scale, with every difference in handguard, muzzle, receiver and stock |
| 🔑 **Build code** | 8 characters encode the model, all four slots and the accessory packs, with 2 check characters; paste it under "Code laden" to restore a build |
| 📋 **Price list** | Copy the full parts list with prices in one click |
| 📱 **Responsive** | Works on desktop and phone |

## 🧱 How it's built

- **One HTML file**: the whole app lives in `index.html` as an ES module, with [three.js](https://threejs.org) loaded from jsDelivr. No framework, no bundler, no build step.
- **Hand-made 3D models**: each rifle and part was modelled from the public product photos and the manufacturer's dimensions, then stored as glTF with an embedded buffer (`*.json`). Large models are split into several parts so they load quickly.
- **Real scale**: all parts follow the manufacturer's measurements, so a long scope on a short rifle looks the way it would in real life.
- **Catalogue**: `cat.json` holds name, price and stock status of every accessory per system; the preview images come as sprite sheets (`cat_0…3.jpg`).
- **Hosting**: GitHub Pages, straight from the repository.

## 📁 Contents

| File | What it is |
|---|---|
| `index.html` | the whole page |
| `*.json` | 3D models as glTF with embedded buffers |
| `card_*.jpg` | images for the model picker |
| `p_*.jpg` | part thumbnails |
| `cat.json`, `cat_0…3.jpg` | accessory catalogue per system and preview sprites |

## 🚀 Run it locally

The page loads its models with `fetch`, so double-clicking `index.html` won't work. Start a small web server instead:

```bash
python3 -m http.server 8000
# then open http://localhost:8000
```

## ⚠️ Disclaimer

Fan project, **not affiliated with Novritsch**. The 3D models were recreated from the public product photos on [eu.novritsch.com](https://eu.novritsch.com) with Novritsch's permission. Prices are guide prices from the EU shop as of 26 Nov 2026, partly sale prices. Always check fit and price in the shop before you buy.

## 📄 License

All rights reserved. The source code is public so it can be viewed, but it may not be used, copied, modified or distributed without my written permission. Product photos, 3D models and the Novritsch brand are used with permission for this fan project only and may not be reused. Details: [LICENSE](LICENSE).


---

<p align="center"><sub>Built by <a href="https://github.com/PuffyBooy">Alexander Höbe</a> in Vienna</sub></p>
