# Dust Devil Offroad

A browser-based 3D off-road racing game built with **Three.js**. Drive through desert circuits, customize your vehicle, and race through changing atmospheric conditions.

> **Project status:** Personal / portfolio project. Features and performance may vary by browser and hardware. See [Known limitations](#known-limitations).

### Landing page

![Dust Devil Offroad landing page](assets/landing-page.webp)

### Garage preview

![Dust Devil Offroad garage](assets/garage-preview.webp)

## Features

- Real-time 3D scene rendered with Three.js.
- Off-road vehicle classes and garage customization.
- Desert circuits, changing weather and atmospheric effects.
- Racing HUD, camera modes and touch controls.
- Drift-style scoring and environmental presentation systems.
- Garage vehicle preview and visual customization.

The exact feature set is defined by the current `index.html` build. Some effects are visual-only and do not alter race rules.

## Play locally

This is a static web project. It does not require a build step or a backend.

### Option 1: VS Code Live Server
1. Download or clone this repository.
2. Open the project folder in VS Code.
3. Install the **Live Server** extension if it is not already installed.
4. Right-click `index.html` and choose **Open with Live Server**.

### Option 2: Python local server
Run this from the project root:

```bash
python -m http.server 8000
```

Then open `http://localhost:8000` in a modern browser.

Opening the HTML file directly may work in some browsers, but using a local web server is recommended for ES module compatibility.

## Controls

| Input | Action |
|---|---|
| `W` / `↑` | Accelerate |
| `S` / `↓` | Brake / reverse |
| `A` / `←` | Steer left |
| `D` / `→` | Steer right |
| `Space` | Drift |
| `Shift` | Nitro |
| `C` | Cycle race camera |
| `T` | Cycle atmosphere during a race |
| `R` | Reset vehicle position during a race |
| `P` / `Esc` | Pause or resume |

The garage supports dragging the preview to rotate the vehicle. On-screen touch controls are provided where displayed.

## Tech stack

- HTML5
- CSS
- JavaScript (ES modules)
- [Three.js](https://threejs.org/) `0.160.0`
- [Tailwind CSS Play CDN](https://tailwindcss.com/docs/installation/play-cdn)
- [Google Fonts](https://fonts.google.com/) — Bebas Neue and Inter

The current build loads Three.js, Tailwind CSS and fonts from third-party CDNs. An internet connection is required for those dependencies to load.

## Deploy

### Vercel
1. Push this repository to GitHub.
2. Sign in to [Vercel](https://vercel.com/) and choose **Add New → Project**.
3. Import the GitHub repository.
4. Keep the project as a static site. No build command is required.
5. Set the output directory to `.` (the repository root), if prompted.
6. Deploy.

### GitHub Pages
1. Push the repository to GitHub.
2. Open **Settings → Pages** in the repository.
3. Under **Build and deployment**, choose **Deploy from a branch**.
4. Select the `main` branch and `/ (root)` folder.
5. Save and wait for the Pages deployment to finish.

The `.nojekyll` file is included for GitHub Pages compatibility.

## Repository structure

```text
dust-devil-offroad/
├── index.html
├── README.md
├── CHANGELOG.md
├── CONTRIBUTING.md
├── SECURITY.md
├── .gitignore
├── .nojekyll
├── vercel.json
├── assets/
│   └── hero-placeholder.svg
└── docs/
    ├── CONTROLS.md
    └── DEPLOYMENT.md
```

## Known limitations

- This is a client-side browser game; there is no server-side account, leaderboard or multiplayer service in this repository.
- Three.js, Tailwind CSS and fonts are loaded from CDNs, so the first load requires internet access.
- Performance depends on browser, GPU, device resolution and graphics settings.
- The project should be tested on the target browsers and devices before being presented as a production release.

## Credits

Created as an independent game development project. Third-party libraries and services are credited in the [Tech stack](#tech-stack) section.

## License

No open-source license has been applied yet. Unless a license is added, the source remains under the copyright of its owner and others do not automatically receive permission to reuse, modify or redistribute it.
