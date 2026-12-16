# 🎨 Team Graphics Library

A curated collection of logos, icons, and graphics for our team projects. Assets are exported from the team's internal Figma as PNG (all assets) and SVG (where a vector version exists).

## 📁 Repository Structure

```
📦 team-graphics-library-official
├── 📊 diagrams/        # Charts, flowcharts, and data visualizations
├── 🐝 ebees/           # All versions of eBee mascot
├── ❤️ icons/           # UI icons and symbols
├── 🎨 illustrations/   # Custom illustrations and artwork
├── 🍏 logos/           # Brand logos and marks
├── 📌 stickers/        # Fun stickers and decorative elements
├── 📄 templates/       # Design templates and layouts
├── 🖼️ .thumbnails/     # 256×256 PNG previews of every asset
└── 📋 metadata.json    # Asset index
```

## 🚀 Quick Access

- **Website**: [team-graphics.netlify.app](https://team-graphics.netlify.app/) — search, preview, copy SVG, download
- **Raycast**: [team-graphics-raycast-extension](https://github.com/vadim-ux/team-graphics-raycast-extension) — search PNG and copy SVG without leaving the keyboard

### For Developers
```javascript
const BASE = 'https://raw.githubusercontent.com/vadim-ux/team-graphics-library-official/main';

const library = await (await fetch(`${BASE}/metadata.json`)).json();

// Assets with a vector version
const svgAssets = library.assets.filter(asset => asset.hasSvg);

// Build file URLs from paths
const asset = library.assets[0];
const png = `${BASE}/${asset.pngpath}`;
const thumbnail = `${BASE}/${asset.thumbnailPath}`;
const svg = asset.hasSvg ? `${BASE}/${asset.svgpath}` : null;
```

## 🔧 Usage Examples

### Direct Image URLs
```
# PNG (all assets)
https://raw.githubusercontent.com/vadim-ux/team-graphics-library-official/main/logos/docker.png

# SVG (assets with "hasSvg": true)
https://raw.githubusercontent.com/vadim-ux/team-graphics-library-official/main/logos/docker.svg

# Thumbnail (all assets)
https://raw.githubusercontent.com/vadim-ux/team-graphics-library-official/main/.thumbnails/logos/docker-thumbnail.png
```

### metadata.json
```json
{
  "name": "Team Graphics Library",
  "version": "1.0.0",
  "updated": "2026-12-16",
  "totalAssets": 571,
  "categories": ["diagrams", "ebees", "icons", "illustrations", "logos", "stickers", "templates"],
  "assets": [
    {
      "id": "la1gymiq",
      "name": "docker",
      "tags": ["logos", "docker"],
      "category": "logos",
      "size": "1024x1024",
      "lastUpdated": "2025-07-05",
      "hasSvg": true,
      "pngpath": "logos/docker.png",
      "svgpath": "logos/docker.svg",
      "thumbnailPath": ".thumbnails/logos/docker-thumbnail.png",
      "visibility": "public"
    }
  ]
}
```

| Field | Description |
|---|---|
| `id` | Permanent unique ID (8 chars, `a-z0-9`). Never changes when an asset is renamed or moved — use it as a stable key |
| `name` | File name without extension |
| `category` | One of `categories` |
| `tags` | Search keywords |
| `size` | PNG size in pixels |
| `lastUpdated` | Date the asset was last exported |
| `hasSvg` | Whether an SVG version exists (always present) |
| `pngpath` | `<category>/<name>.png` |
| `svgpath` | `<category>/<name>.svg` — only when `hasSvg` is `true` |
| `thumbnailPath` | `.thumbnails/<category>/<name>-thumbnail.png` |
| `visibility` | Always `public` in this repo |

Paths are relative to the repository root.

## 🎯 Asset Guidelines

### Naming Convention
Assets are named `category / asset-name` in Figma, which maps to `category/asset-name.png` in this repo:
```
├── diagrams / user-flow
├── ebees / happy-version
├── icons / search
├── illustrations / hero-image
├── logos / company-name
├── stickers / rocket
└── templates / email-header
```

### Valid Categories
- `diagrams` - Charts, flowcharts, data visualizations
- `ebees` - eBee mascot variations
- `icons` - UI icons and symbols
- `illustrations` - Custom artwork and illustrations
- `logos` - Brand logos and marks
- `stickers` - Decorative elements and fun graphics
- `templates` - Design templates and layouts

### Formats

#### PNG — every asset
- **Resolution**: 1024px on the longest side
- **Format**: PNG with transparency
- **Use cases**: Presentations, social media, raster graphics tools

#### SVG — where a vector version exists
- **Format**: Scalable Vector Graphics
- **Use cases**: Web development, vector editing, high-resolution displays
- **Availability**: Marked with `"hasSvg": true`

#### Thumbnails — every asset
- **Resolution**: 256×256 PNG
- **Use cases**: Previews in search results and grids

---

**Made with ❤️ by the Design Team** | *Powered by Figma + GitHub + Raycast*
