# A4 Photo Print & Cut Studio

A fast, 100% client-side web app for arranging photos at **exact physical dimensions (cm/mm)** onto **A4 sheets (21.0 × 29.7 cm)** and exporting print-ready **300 DPI PDFs** with cutting guides.

**Live Website:** https://aneesh-1999.github.io/cutstudio/

---

## Features

- **Exact Physical Dimensions (cm / mm):** Default `7.0 × 6.0 cm` notebook photo layout, or set any custom width and height (`1.0` to `29.0 cm`).
- **Per-Photo Custom Sizes & Mixed Auto-Packing:** Give individual photos their own custom dimensions (e.g., `7.0 × 6.0 cm` alongside `5.0 × 4.0 cm` or `3.5 × 4.5 cm` passport photos) and automatically pack them onto A4 pages without overlap.
- **300 DPI True-Scale A4 PDF Export:** Generates an exact millimeter-accurate A4 PDF using `jsPDF` so printed photos match your chosen centimeter dimensions.
- **Direct Browser Print:** Built-in `@media print` styles for direct printing at 100% scale.
- **Per-Photo Framing & Controls:**
  - Drag and drop slots to reorder photos
  - Zoom (`100%–250%`), horizontal/vertical pan, and `90°` rotation
  - Duplicate or remove individual photos
  - **Fill Slot (Crop)** or **Fit Whole Photo** modes
- **Precision Cutting Guides:** Toggleable dashed cut lines, corner trim marks, and `#1, #2...` order tags, plus adjustable cutting gap (`0–8 mm`) and outer A4 margin (`0–15 mm`).
- **100% Private:** Everything runs locally in your browser—no images are ever uploaded to a server.

---

## How to Use

1. **Add Photos:** Drag & drop or select JPG, PNG, or WebP images (or click **Load 28 Sample Photos** to test the grid).
2. **Choose Size:** Set the default photo width & height in cm, pick a quick preset (`7×6`, `5×4`, `3.5×4.5`, `10×7.5 cm`), or click **Crop / Size** on any individual photo to give it a custom size.
3. **Adjust Layout:** Pick Portrait or Landscape A4, set your cutting gap and outer margin, and toggle cutting lines or corner trim marks.
4. **Download & Print:** Click **Download A4 PDF** and print at **100% / Actual Size** (make sure *"Fit to Page"* is turned off in your printer dialog).

---

## Local Development

This is a zero-build static web app—just open `index.html` in any modern browser, or serve the folder locally:

```bash
python3 -m http.server 8080
```

Then visit `http://localhost:8080`.

---

## Tech Stack

- HTML5 & Vanilla JavaScript
- [Tailwind CSS](https://tailwindcss.com/) (CDN)
- [Lucide Icons](https://lucide.dev/)
- [jsPDF](https://github.com/parallax/jsPDF)
