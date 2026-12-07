# Jelvinth Lakshmanan | Portfolio

**AWS Data Engineer · Python · PySpark · SQL**

A responsive portfolio showcasing data engineering experience, selected projects, technical skills, and education. The visual design combines a premium liquid-glass aesthetic with a custom animated data-pipeline hero.

## ✨ Highlights

- **Modern interface** — layered glass surfaces, rich color accents, and responsive layouts.
- **Animated landing page** — an illustrative AWS-to-analytics pipeline, subtle transitions, and motion-aware reveals.
- **Resume-aligned content** — experience, skills, projects, and achievements based on the downloadable CV.
- **Accessible interactions** — responsive navigation, clear focus states, and reduced-motion support.
- **Lightweight stack** — plain HTML, CSS, and JavaScript with no build step.

## 🗂️ Project structure

```text
portfolio/
├── index.html                         # Portfolio content and page structure
├── README.md                          # Project guide
└── assets/
    ├── css/
    │   └── style.css                  # Theme, layout, responsive styles, and animations
    ├── js/
    │   └── script.js                  # Navigation, scroll effects, and reveal behavior
    ├── docs/
    │   └── Jelvinth Lakshmanan.pdf    # Downloadable resume
    └── images/
        ├── profile-pic.jpeg           # Profile photo
        └── projects/
            ├── customer-ticketing-trends.svg
            ├── data-lake-architecture.svg
            └── shipment-data-extractor.svg
```

## 🛠️ Built with

- **Structure:** HTML5
- **Design:** CSS custom properties, Grid, Flexbox, glass effects, and responsive media queries
- **Interactions:** Vanilla JavaScript, Intersection Observer, and Feather icons
- **Visual effects:** CSS animations and VanillaTilt
- **Typography:** Inter and Outfit via Google Fonts

The pipeline illustration is a visual summary of portfolio metrics, not a live monitoring dashboard. Google Fonts, Feather icons, and VanillaTilt are loaded from CDNs.

## 🚀 Run locally

No package installation or build command is needed. From the repository root:

```bash
cd portfolio
python -m http.server 8000
```

Open [http://localhost:8000](http://localhost:8000) in your browser.

## 🎨 Customize

- Edit page content and section order in `index.html`.
- Adjust colors, glass surfaces, layout, and motion in `assets/css/style.css`.
- Update navigation and scroll interactions in `assets/js/script.js`.
- Replace the resume or project illustrations in `assets/docs/` and `assets/images/`.
