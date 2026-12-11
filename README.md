# Bodhirasa

Website for Bodhirasa: immersive cultural travel. *Depth over display.*

Live site: https://ramya-dotcom.github.io/bodhirasa/

## Pages

| File | What it is |
|------|------------|
| `index.html` | Homepage. All its CSS and JavaScript are inside the file. |
| `experiences.html` | Experiences page with the Wayanad itinerary. |
| `club.html` | Traveller's Club prototype (traveller, stakeholder and admin logins). Demo data is stored only in your browser. |
| `assets/` | Shared styles (`site.css`) and the emblem image used by the inner pages. |
| `docs/client-feedback.md` | Client feedback tracker and open questions. |

There is no build step and nothing to install. Edit the HTML files and refresh the browser.

## Work on it locally

### 1. Get the code

Install [Git](https://git-scm.com/downloads) if you don't have it, then:

```bash
git clone https://github.com/ramya-dotcom/bodhirasa.git
```

```bash
cd bodhirasa
```

### 2. Preview it

Pick whichever is easiest:

- **VS Code:** open the folder, install the **Live Server** extension, right-click `index.html` and choose **Open with Live Server**. The page reloads every time you save.
- **Python** (built into macOS and most Linux): run this in the `bodhirasa` folder, then open http://localhost:8000

  ```bash
  python3 -m http.server 8000
  ```

- **Node.js:** run this in the `bodhirasa` folder, then open the address it prints.

  ```bash
  npx serve .
  ```

Double-clicking `index.html` also works, but a local server is closer to the live site. For example, the club prototype's saved demo data and the hero's sunrise/sunset choice behave the same as they do online.

### 3. Publish your changes

The live site updates automatically from the `main` branch (GitHub Pages), usually within a minute or two of a push.

```bash
git pull
```

```bash
git add -A
```

```bash
git commit -m "Describe what you changed"
```

```bash
git push
```

Run `git pull` before you start each time, so you have the latest version.

## Content rule

All copy comes only from the client's own material (feedback notes, brand doc and beta-trip notes). Testimonials are quoted word for word. See `docs/client-feedback.md`.
