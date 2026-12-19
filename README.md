# Sophia Virtual Closet — Prototype

Interactive Three.js viewer for testing Sophia 3D models and clothing.

**Live demo** (enable GitHub Pages on main / root first): https://bvilleventures.github.io/sophia-virtual-closet/

## Current status
- Loads Sophia remeshed base + optimized Emerald Trench Coat from Google Drive
- Orbit controls, basic lighting, toggle visibility buttons
- Full multilayer cloth simulation is the next major step

## To make the models load
The GLBs are loaded from your Google Drive. For the links to work without login:
1. In Drive, set the two files (or the whole folder) to **Anyone with the link** (Viewer).
2. Refresh the page.

Files used:
- Sophia base remeshed: ID `1wvEQFx4d8kKs3Gf7M1-6pW5pbRAUvQkt`
- Emerald Trench optimized: ID `1ZuWhbtIziUMypL6XHc6N31uFA-7drnNT`

## Next steps
- Integrate three-drape / NeDO for real cloth simulation and layering
- Further mesh optimization and body/clothing separation
- More garments and a proper closet UI
