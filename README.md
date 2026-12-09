# Boatboi's Commission Portfolio

My personal web development commission site and template showcase, built with vanilla HTML, CSS, and JavaScript. Designed as a lightweight, watermark-free alternative to Carrd that runs smoothly on both older phones and desktop browsers.

**Live Site:** [[Live Demo URL](https://solarsailssites.github.io/Boatbois-Commission-Portfolio/)]  

## About This Repository

This site serves as my main commission storefront where visitors can read my **Terms of Service**, compare **Pricing Tiers**, check **Client Reviews**, and test all 6 of my live bio and portfolio presets directly inside the **Preview** tab.

## How It Works

- **256x144 Wet Salt Flat Engine:** Renders a procedural pixel-art landscape directly into a downscaled HTML5 canvas (`ImageData` buffer) and upscales it with `image-rendering: pixelated`. Includes Gaussian-shaped mountain silhouettes, directional ridge shading, Voronoi-patterned submerged salt cracks, water reflections, horizon mist, and expanding elliptical drizzle ripples.
- **Locked 60 FPS Loop:** Uses a `requestAnimationFrame` delta-time accumulator with frame-spike clamping so animations stay consistent across different monitor refresh rates.
- **Pixel-Snapped Pointer Trails & Click Ripples:** Injects 4x4 grid-snapped pixel particles for desktop cursor movement, mobile touch drags, and circular click/tap bursts without blocking clicks on underlying buttons (`pointer-events: none`).
- **5-Tab Commission Hub:** Organizes **About**, **TOS**, **Prices**, **Preview**, and **Reviews** inside a single glassmorphic card with responsive mobile/PC scaling, an in-card image lightbox for reviews, and a click-to-hide focus toggle (`Space`, `Esc`, `H`, or background click).
- **Custom Pixel Art:** Browser tab phoenix icon drawn by hand in Aseprite.

## Connected Preset Repositories

All 6 preset repositories linked in the **Preview** tab are part of this commission system and share the same zero-dependency, 60 FPS architecture:

- **Basic Bio Presets (2-Tab: About & Gallery):** `Preset1-OceanSunset`, `Preset2-MidnightGalaxy`, `Preset3-FloweringMeadows`
- **Multi-Menu Portfolio Variants (5-Tab):** `PortfolioPreset1-OceanSunset`, `PortfolioPreset2-MidnightGalaxy`, `PortfolioPreset3-FloweringMeadows`

## Files

- `index.html` - 5-tab commission layout, preset preview grid, and review modal
- `style.css` - Glassmorphic card styling, responsive 2/3-column grid, and focus transitions
- `script.js` - Wet salt flat renderer, drizzle ripple simulation, pixel trails/click bursts, and tab logic

---
© 2026 SolarSailsSites. All Rights Reserved. Please keep the footer credit intact and do not resell or redistribute the raw code.
