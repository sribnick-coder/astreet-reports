# astreet-reports

Static HTML competitive research reports. No build step, no dependencies — open files directly in a browser.

## Files

- `brilliant-research.html` — Brilliant.org market map: competitive landscape, pressure matrix, battlecards for AoPS/Beast Academy, Cuemath, and IXL, plus talk-track guidance.
- `index.html` — AI math tutoring peers "touch and feel" brief: six AI-native competitors (Goblins, Thinkverse, Third Space Learning / Skye, StarSpark, Tegore, MathGPT.ai) with product screenshots, direct links, and diligence notes.

## Working with these files

All styling is inline `<style>` blocks. All interactivity is vanilla JS at the bottom of each file. No external dependencies.

To preview: open the file in a browser, or run a local server:
```
python3 -m http.server 8080
```

## Conventions

- Keep all CSS in the `<style>` block at the top of each file.
- Keep all JS in a `<script>` block at the bottom of each file.
- Do not introduce external frameworks or build tools.
- Color tokens and layout classes are defined as CSS custom properties in `:root` — reuse them rather than hardcoding values.
