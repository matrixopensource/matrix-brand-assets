## matrix-brand-assets

Public, org-owned home for Matrix OpenSource brand assets that need a plain,
unauthenticated URL — e.g. a logo referenced by another system's config
(icons, dashboards, catalog entries) rather than displayed on a webpage.

This repo is **public on purpose**: GitHub only serves raw file content
(`raw.githubusercontent.com/...`) to unauthenticated requests when the repo
is public, and things like a UI's `<img src="...">` can't send GitHub
credentials. Keep that in mind before adding anything here — only put files
that are meant to be publicly visible.

### Files

| File | What it is |
|------|------------|
| `Logo_matrix_open-color.png` | Full wordmark, color |
| `Logo_matrix_open-black.png` | Full wordmark, black (light backgrounds) |
| `Logo_matrix_open-white.png` | Full wordmark, white (dark backgrounds) — transparent, renders blank on a white viewer |
| `matrix_logo.jpg` | Source sprite sheet the icon-only crops below were cut from |
| `matrix-logo-main.png` | Icon mark only (glossy 3D spheres), transparent background — used as the OpenShift Virtualization catalog icon for [ocp-virt-workshop](https://github.com/matrixopensource/ocp-virt-workshop)'s Matrix-published VM templates |
| `matrix-logo-cyan.png` | Icon mark only (flat cyan dots), transparent background |
| `matrix-logo-white.png` | Icon mark only (flat white dots), transparent background |

### Getting a URL for a file

```
https://raw.githubusercontent.com/matrixopensource/matrix-brand-assets/main/<filename>
```

E.g. `matrix-logo-main.png`:
```
https://raw.githubusercontent.com/matrixopensource/matrix-brand-assets/main/matrix-logo-main.png
```

### Adding a new asset

Push it to `main` at the repo root — the raw URL above becomes live
immediately, no build/release step. Prefer PNG with a transparent background
for anything meant to render as an icon over a colored UI.
