# MUDween: Repository Structure

```
mudween/
├── index.html        # The entire game: markup, CSS and JavaScript (~1,800 lines)
├── cover-manor.jpg   # Header cover image (1920x1280); also the og:image / twitter:image
├── grimalkin.jpg     # NPC portrait, shown in the "Who Is Here" panel
├── widow-morwen.jpg  # NPC portrait
├── pumpkin-king.jpg  # NPC portrait
├── README.md         # Short project description, how to play, features
├── LICENSE           # MIT
└── .kiro/steering/   # Steering files: product.md, tech.md, structure.md
```

## Notes

- Images are referenced by relative filename from `index.html` (`cover-manor.jpg` in the cover `<img>`, and `NPCS.<name>.img` in the script). Keep them in the repo root, next to `index.html`, or update those references.
- Inside `index.html`, in order: `<head>` (meta tags, fonts, one `<style>` block), `<body>` (masthead, cover figure, terminal plus sidebar panels, "About" section, help modal), then one `<script>` with the world data, engine and UI wiring. See `tech.md` for the script breakdown.
- There is no `package.json`, build output, `node_modules`, tests or CI. GitHub Pages serves the repo root from `main`.
- Image files are large (roughly 0.5-0.7 MB each). Keep any new art similarly sized, or smaller.
