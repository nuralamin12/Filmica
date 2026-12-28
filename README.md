# Filmica

<p align="center">
  <picture>
  <source media="(prefers-reduced-motion: reduce)" srcset="assets/filmica-hero.png">
  <img src="assets/filmica-hero.gif" alt="Filmica — Your lens. Your film. Your frame. Cream and olive wordmark beside a vintage outlined camera with a slowly rotating lens." width="1000">
  </picture>
</p>

<p align="center">
  <strong>Film-inspired photography, from the first preview to the final frame.</strong><br>
  A camera, film library and original-preserving editor for Android.
</p>

<p align="center">
  <a href="https://github.com/nuralamin12/Filmica/releases/download/v1.4.5/Filmica-1.4.5-Android9plus.apk"><img src="assets/download-android.svg" alt="Download Filmica 1.4.5 for Android" width="370" height="51"></a>
  &nbsp;
  <a href="https://github.com/nuralamin12/Filmica/releases/tag/v1.4.5"><img src="assets/release-notes-1.4.5.svg" alt="Read what’s new in Filmica 1.4.5" width="240" height="51"></a>
</p>

<p align="center">
  <strong>Stable 1.4.5</strong> · Android 9+ · APK · ARM64 / ARMv7 / x86_64 · Version code 47<br>
  <a href="https://github.com/nuralamin12/Filmica/releases">All releases</a> · <a href="https://github.com/nuralamin12/Filmica/releases/download/v1.4.5/SHA256SUMS">Verify your download</a> · <a href="docs/how-filmica-works.md">Inside the engine</a>
</p>

---

## Choose the feeling before you press the shutter

See your selected film look in the viewfinder. Capture a native camera photograph, keep the original, and save a separate Filmica version. Come back later to compare the two or build a new edit from the original.

<p align="center">
  <img src="assets/filmica-features.svg" alt="54 adapted film profiles, live film viewfinder, original capture preserved, Android 9 and later" width="1000">
</p>

| Make the photograph yours | What you can do |
| --- | --- |
| **Film** | Choose from 54 adapted film-stock profiles plus Filmica’s own Classic Chrome-inspired recipe. Long-press your favourites to bring them to the front of the film strip. |
| **Camera** | Pinch or dial to zoom, switch supported physical lenses, tap to focus, and use flash, a timer or the volume-key shutter. Pro controls use the capabilities your camera actually exposes. |
| **Texture** | Adjust grain and dust. Choose Off, Auto or Custom light leaks; Auto chooses once per capture and remembers that photograph’s effect. |
| **Frame** | Compose with aspect ratios and grids, then choose a border and optional watermark. Photo crop and outer border proportions are independent. |
| **Gallery** | Swipe photographs, compare Original and Film, organise albums and favourites, and save edits as new copies. |
| **Video** | Record with supported film processing, resolutions, frame rates and stabilization. Availability varies by lens, device and recording configuration. |

## How Filmica works

The live viewfinder and the saved photograph are **separate pipelines**. Filmica saves the camera’s native JPEG first, then processes a copy using the selected film profile and creative settings. The original remains available for comparison and future edits.

<p align="center">
  <a href="docs/how-filmica-works.md"><img src="assets/filmica-engine.svg" alt="Filmica engine diagram: camera and native ISP feed a live OpenGL film preview and native JPEG capture. The original is preserved; a copy receives the film profile, optional textures and framing. Original and processed photographs meet in the Gallery, where edits export new copies." width="1000"></a>
</p>

[Read the engine walkthrough →](docs/how-filmica-works.md)

## Filmica, a basic colour filter and a stock camera

| | A basic colour filter | Your phone’s stock camera | Filmica |
| --- | --- | --- | --- |
| **Main job** | Change the appearance of an image. | Use the manufacturer’s capture and computational-photography pipeline. | Combine camera controls, a live film look and an original-preserving editing workflow. |
| **Colour** | Often adjusts tint, contrast or saturation; some filters also use advanced colour tables. | Uses the manufacturer’s colour and tone processing. | Applies adapted film profiles through a 3D colour table, or Filmica’s own colour recipe. |
| **Texture and framing** | Depends on the editor or preset. | Depends on the manufacturer and camera mode. | Separate grain, dust, light-leak, crop, border and watermark controls. |
| **Editing the original** | Depends on the app’s saving behaviour. | Depends on the app and capture format. | Keeps the native original and renders film/edited versions as separate copies. |
| **Hardware access** | Usually relies on an existing photograph. | May have exclusive access to vendor HDR, night modes and camera modules. | Uses the camera features Android exposes to third-party apps. |

**A 3D colour table is not exclusive to Filmica.** The difference is how Filmica brings the film look, camera interaction, textures, framing and original-based editing together. It does not turn a digital sensor into physical film or promise the same results as a manufacturer’s stock-camera processing.

## What’s new in 1.4.5

- **New Story-style animated tutorial on 1.4.5:** replaces the old text-heavy guide with a full-screen animated **Camera Guide | Gallery & Editor Guide** (story progress bars, non-overlapping header gesture labels, shown once automatically on first launch and replayable anytime in **Settings → Filmica Guides**).
- **Clear press-and-hold animations:** added a circular olive progress ring so holding gestures are unmistakable and never overlap camera icons.
- **Top-bar Border hold demo:** shows pressing and holding the real top-bar **Border** icon to open the bottom **Border Style** deck (`White · Paper · Instant · 35mm Film`).
- **Interactive rolling 3D White Balance sphere:** animates smoothly cool → warm → neutral inside the guide — and lets you roll it yourself with your finger.
- **Gallery drag-to-select showcase:** demonstrates holding a photo and dragging continuously across thumbnails with the **Originals safe** badge.

## Previously in 1.4.4

- **Redesigned Pro Mode & hardware-accurate controls:** clean centered `PRO` header, unobstructed viewfinder, live luminance histogram inside the frame, unclipped readout strip, slim hairline sliders, 45 ms Camera2 coalescing, and full supported shutter speed stops (up to `16 s` on compatible sensors).
- **Exact Golden Ratio & continuous Golden Spiral:** mathematically accurate φ (`1.618`) grid and smooth continuous Golden Spiral across all aspect ratios in portrait and landscape.
- **Telephoto colour balance & natural non-oversharpened rendering:** subtle skin-protected compensation matches telephoto richness to the main lens in both live preview and saved shots (zero extra pass), while `EDGE_MODE_OFF` (fallback `EDGE_MODE_FAST`) avoids aggressive digital oversharpening.
- **Faster Gallery editing & export on normal phones:** single-pass native C (`libfilmica_render.so`, `-O3`) `33³` baked cubes replace slow per-pixel Kotlin HSL loops and extra full-resolution bitmap copies.
- **Gallery drag-to-select:** touch and hold any photo or video, then drag up or down to continuously select/deselect across rows with edge auto-scrolling.

## Previously in 1.4.3

- **Reliable high-resolution editing & export:** fixed a false “Not enough memory” error that blocked large edits and PNG/JPEG exports (such as 50 MP photos) even on phones with plenty of free RAM.
- **Automatic safe fallback:** Filmica always attempts full resolution first and only steps down cleanly if a genuine out-of-memory condition occurs — preserving your untouched original and removing raw byte-count error popups.
- **Lower peak memory:** upright photographs (`orientation = 1`) are no longer duplicated unnecessarily in RAM during editing and export.
- **Full-screen camera & refined controls:** clean full-screen viewfinder with hidden status bar (swipe down to peek), split P2 top toolbar with dead-centered zoom pill, and updated **C8** film-roll icon.
- **12× faster native C film rendering:** optimized `libfilmica_render.so` cuts full-resolution capture processing down to under a second on supported devices.

## Previously in 1.4.2

- The Sky control offers Off, Balanced and Rich, with smoother sky colour and fewer artefacts in faint blue gradients.
- White balance offers Auto, scene presets, Kelvin and Tint. Filmica uses sensor controls when available and marks the software path otherwise.
- Live preview, video film mode, saved film photographs and Gallery Editor share the updated colour handling.
- A native film-rendering path improves processing performance on supported devices.
- New Camera and Gallery Guides help you explore Filmica’s controls and editing tools.

## Previously in 1.3.5

- Available updates stand out in Settings, with a clear Update available button.
- Release notes stay behind See what's new, keeping the installation controls visible.
- Update now downloads the verified APK; Install update and the Android permission control stay easy to reach.

## Previously in 1.3.4

- Choose AMOLED for true black backgrounds in Settings → Appearance & Editing. It’s the default on fresh installs, and System, Light, and Dark are still available.
- Tap the grid button to cycle through composition guides. Filmica remembers the last guide you selected.
- Updated the camera toolbar icons, including a film canister in Photo and a cinema reel in Video. Resolution and frame rate appear in the top toolbar.

## Included from 1.1.6

- Rear-to-selfie video switching recovers from stabilization options unavailable on the new lens.
- Video quality offers Native, 4K, 1080p and 720p where supported, with frame rate selected separately.
- Install Update opens Android’s supported installer, tracks its result and preserves existing app data.
- Background downloads recover across app closures. Every APK is checked for package, signature, checksum, version and device compatibility.
- Quiet online checks, reconnect retry, Wi-Fi-only downloads and an optional beta channel. Stable checks avoid GitHub’s shared REST API quota.

### Included from 1.1.5

- Continuous film-carousel scaling, center snapping and selection highlighting, with synchronized selection ticks and snap confirmation.
- Cached film lookup preparation and GPU textures; changing film no longer sends unnecessary camera zoom requests.
- Editor tone curves, eight-channel colour controls and finer grain/dust adjustments; imported photographs keep their original capture information and receive a separate import-order timestamp.
- Original-first capture with background film processing, plus camera/lens/encoder-aware video choices and exported frame-rate validation.
- In-app update checks continue using direct GitHub release downloads, avoiding the shared REST API quota.

**Known limitations:** Pixel 5 can still stutter with the live preview running. Filtered 4K60 failed frame-rate validation on the tested Pixel 5; Original video is the tested 4K60 path. A Pixel 5 AE/AF-lock check did not confirm focus lock. Full device/lens/FPS coverage and 120 Hz presentation are not claimed. [Read the release notes before updating →](https://github.com/nuralamin12/Filmica/releases/tag/v1.1.6)

### Included from 1.1.4

- Update checks read the latest stable release manifest directly, avoiding GitHub’s shared unauthenticated REST API quota.
- Successful manual checks are cached briefly; genuine download-server throttling still respects its retry time.
- Existing API-limit cooldowns no longer block the new update endpoint. APK checksum, signing identity, package and version verification remain active.

**If an older Filmica build cannot check for updates:** install the latest APK once using the download button. Future checks use the new update path. Install over the existing app to keep its data.

### Included from 1.1.3

- Native originals save first; film processing continues in a bounded background queue so the next capture can start sooner.
- Pro controls have clearer spacing, real focus/exposure locking, vertical exposure adjustment, and tap-or-hold EV buttons.
- The editor accelerates film and colour previews on the GPU, with coloured adjustment tracks and Film as the first tool.
- Gallery includes accessible device photos and videos, albums, favourites, and edits exported as separate copies.
- The film carousel snaps the selected film to the centre. Camera, Gallery and Settings navigation retain the current session; a fresh app session starts with the default camera controls.
- The original centred film-reel processing animation, shutter design and Filmica colour palette are preserved.

<details>
<summary>Watch the opening animation</summary>
<p align="center">
  <img src="assets/filmica-intro.gif" alt="The Filmica wordmark gently recedes and crossfades into the outlined vintage camera. No viewfinder or phone interface is shown." width="240">
</p>
</details>

## Install or update

1. Use the **Download Filmica** button above to get the latest stable APK.
2. Open the APK and approve Android’s installation prompt. If requested, allow installation from the app opening the file.
3. For future updates, open **Settings → App & General → App Updates → Check for Updates** inside Filmica.

Install updates over your existing compatible Filmica installation to retain your photographs and settings. Android may still require installation approval. Download the **APK** from Releases; GitHub’s “Source code” archives contain this public download page and artwork, not the camera app.

## Device support

Android **9 or later**. Android 10–16 have emulator regression coverage; physical camera checks for this update used the **Vivo X200 Pro**. Other phones need their own camera verification.

Lenses, ISO/shutter/focus controls, stabilization, video resolutions and frame rates depend on what the active camera and encoder expose. Some OEM lens switches still require a session handover. Filmica does not advertise universal 4K/60 support or claim access to every stock-camera feature.

<details>
<summary>Film sources, names and licences</summary>

Filmica’s adapted profiles come from [SpektraLab-Android](https://github.com/SAINTTaiYi/SpektraLab-Android), based on [SpektraLab](https://github.com/JamesQiu2005/SpektraLab), with film profiles from [Fotufilm](https://fotufilm.com) and [spektrafilm](https://github.com/andreavolpato/spektrafilm). The adapted tables are SDR sRGB colour responses with fixed exposure and print settings; they do not reproduce every spatial or image-adaptive stage of those upstream engines.

Profile adaptations retain their CC BY-SA 4.0 terms. Full notices and adaptation records are bundled in Filmica under **Film sources & licences**. Film and manufacturer names remain their owners’ trademarks; names identify inspiration and do not imply endorsement.

</details>

---

<p align="center">
  <img src="assets/filmica-wordmark.png" alt="Filmica" width="140"><br>
  <sub>Your lens. Your film. Your frame.</sub><br>
  <sub>Official APK downloads and artwork. Application source remains private.</sub><br>
  <sub><a href="PRIVACY_POLICY.md">Privacy policy</a></sub>
</p>
