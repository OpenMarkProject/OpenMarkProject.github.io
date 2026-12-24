# OpenMarkProject.github.io

Static documentation and downloads site for the [OpenMark](https://github.com/OpenMarkProject)
project, served via GitHub Pages.

## Pages

| File | Content |
| --- | --- |
| `index.html` | Landing page: overview, component cards, screenshots, pipeline |
| `downloads.html` | Download links and verification steps for the public releases |
| `slicer.html` | OpenMark Slicer install, first slice, fibre inlay, upload, troubleshooting |
| `printer.html` | Printer image contents, flash steps, first boot, access, rollback |
| `touch-ui.html` | Touch UI screen-by-screen user guide, scroll arrows, panel keys |
| `reference.html` | Architecture, controller HTTP API, compat routes, serial and `.mfp` formats |
| `faq.html` | Frequently asked questions about downloads, image, Touch UI, Slicer |

Shared assets live in `assets/` (`site.css`, `logo.svg`, `screenshots/`). There is
no build step and no JavaScript dependency: edit the HTML, commit, push, and
GitHub Pages rebuilds automatically. `.nojekyll` disables Jekyll processing.

## Brand and content rules

- Palette: `#080D12` background, `#F7FAFC` text, `#16C6D5` accent.
- Logo assets: `assets/logo-mark.svg` (icon mark only, used in header,
  footer and favicon), `assets/logo-name.svg` (Open/white + Mark/cyan
  wordmark, shown next to the mark in the header and footer), and the full
  stacked `assets/logo.svg` (used in the home-page hero).
- Visible brand text is wrapped as
  `<span class="om">Open<span class="om-mark">Mark</span></span>` so the
  wordmark stays white + cyan everywhere outside code blocks.
- Link only public destinations: the releases repository
  `https://github.com/OpenMarkProject/resources/releases` (compiled Slicer
  builds for Windows and Linux plus the printer eMMC image) and this site's
  own source. Development repositories are private and must not be linked.
- Do not invent release asset filenames; link to the releases page instead.
- Touch UI screenshots are captured against the mock controller with demo data
  (see `openmark-touch-ui/mock/server.py` and `shoot_ui.py` in scratch space).
  Caption them as demo/mock captures. Slicer screenshots are unretouched
  captures from an early Mark Two test project and include its validation
  warnings, which the captions note.

## Local preview

```bash
python3 -m http.server 8000
# then open http://127.0.0.1:8000/
```

Check internal links and anchors with any static link checker, or a short
Python/HTML parser pass. No secrets, serial numbers or private repository URLs
belong in this repo.
