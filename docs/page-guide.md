# Customising the Filmica page

The repository landing page is [README.md](../README.md). It uses normal GitHub Markdown and local image assets, so the same content works on desktop and mobile without a separate website service.

## Brand assets

| File | Purpose |
| --- | --- |
| `assets/filmica-hero.gif` | Wide animated header; only the outlined camera’s lens rotates. |
| `assets/filmica-hero.png` | Still header used when reduced motion is requested. |
| `assets/filmica-wordmark.png` | Filmica’s original wordmark on a transparent background. |
| `assets/filmica-camera.png` | Transparent outlined camera artwork. |
| `assets/filmica-intro.gif` | Logo-to-camera intro, with no phone interface or viewfinder. |
| `assets/download-android.svg` | Olive download-button graphic. The clickable destination is in README.md. |
| `assets/release-notes-VERSION.svg` | Release-notes button graphic for the published stable version. |
| `assets/filmica-engine.svg` | Scalable explanation of the camera and rendering paths. A PNG copy is also included. |
| `assets/filmica-features.svg` | Compact feature strip. A PNG copy is also included. |

Brand colours: **Ink `#111610`**, **Cream `#EFEFE4`**, **Filmica Olive `#D3DB90`**. Keep the wordmark’s proportions. The main animation has a still-image fallback for reduced motion; the intro is tucked inside a collapsible section.

## Download buttons and releases

When publishing a new verified stable version, update the version text, primary APK URL, release-notes URL, checksum URL and “What’s new” section together. Always update the release-notes button’s visible text and SVG title, regenerate its PNG copy, and save a versioned copy as `assets/release-notes-VERSION.svg` and `.png`, and point the README image at that versioned filename. Use a new filename for each stable release; query strings alone may leave GitHub’s cached artwork unchanged. Keep the README’s direct APK link pointed at an existing release asset. The “All releases” link always opens the complete release list.

Mark the GitHub Release **Latest**, with **Pre-release unchecked**, only after validation. Upload the matching signed APK, `update.json` and `SHA256SUMS`. Filmica’s in-app updater reads the latest stable release; a prerelease is not offered there.

## Explain the engine accurately

[How Filmica works](how-filmica-works.md) contains a text walkthrough and an editable Mermaid diagram. Keep it consistent with the diagram asset when the app’s architecture changes. The live preview and native still photograph are separate paths; the original is kept and processing writes a separate copy.

This public repository is for the page, graphics and release downloads. Keep app source, signing keys, personal photographs, logs and private development reports in their existing private locations.
