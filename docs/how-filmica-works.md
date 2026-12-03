# Inside Filmica

[← Filmica downloads](../README.md)

Filmica adds a film-inspired creative workflow to your phone’s camera. The phone still supplies the lens, sensor and native image-signal processing. Filmica manages capture controls, a live film preview, film rendering, textures, framing and original-based editing.

![Filmica’s capture and rendering pipeline](../assets/filmica-engine.svg)

## 1. Compose with a live film preview

CameraX/Camera2 connect the application to the supported camera configuration. Preview frames enter an OpenGL ES renderer, where the selected film transform and applicable texture controls are displayed in the viewfinder. That lets you compose with the intended film look before capture.

## 2. Keep the native camera photograph

Pressing the shutter requests a native still-camera JPEG. It does not save or upscale a viewfinder screenshot. Filmica keeps that JPEG separately from the film output. Sensor dimensions, orientation, available lenses and capture processing depend on the device’s camera APIs.

## 3. Render a film copy

The catalogue contains **54 adapted film-stock profiles**, packaged as **33 × 33 × 33 SDR sRGB colour lookup tables**, plus Filmica’s own Classic Chrome-inspired recipe. A colour table maps RGB input to a new RGB response; interpolation blends between entries. This can express changes in colour relationships and tonal response beyond one global saturation slider.

These tables are adapted, baked colour responses. They are not a live chemical-film simulation, and they do not reproduce every stage of their upstream engines. Other photographic tools also use 3D colour tables.

Grain, dust and light leaks are separate optional stages. Auto light leaks select a style once per capture, avoid the immediately previous style when alternatives exist, and store the chosen parameters with the photograph. Reopening it does not roll another random look.

The renderer works from the native source at the selected crop’s resolution. A chosen digital crop changes the retained image area; a border adds an outer canvas. Orientation and capture metadata are carried into the processed photograph. Preview and still output use the selected film profile, but different ISP processing, resolutions and preview limitations can affect their appearance.

## 4. Edit from the original

Gallery keeps Original and Film available for comparison. The editor builds new versions from the preserved native source, rather than repeatedly applying a film look to an already processed JPEG. Interactive previews use bounded working images; exports use source resolution unless the selected crop changes it. Edited and watermarked exports are separate copies.

## A compact view

```mermaid
flowchart TD
    A[Phone camera and native ISP] --> B[CameraX preview frames]
    B --> C[OpenGL ES film preview]
    C --> D[Live viewfinder]
    A --> E[Native JPEG still capture]
    E --> F[Preserved original and metadata]
    F --> G[Render a separate copy]
    G --> H[Selected film profile]
    H --> I[Optional texture, crop, border and watermark]
    I --> J[Processed film JPEG]
    F --> K[Local Gallery and original-based editor]
    J --> K
    K --> L[New edited or exported copy]
```

## What Filmica can and cannot change

Filmica controls only what the active Android camera configuration supports. Manual focus, ISO, exposure time, white balance, real lens access and stabilization vary by camera. A manufacturer’s stock camera can have access to processing and hardware paths that third-party applications do not receive.

The film renderer changes photographic appearance. It cannot recover detail the sensor did not capture, create optical magnification from a digital crop, or grant unsupported recording modes. Film-stock names describe inspiration rather than exact physical-film reproduction.

## Profile provenance

The adapted colour tables are based on [SpektraLab-Android](https://github.com/SAINTTaiYi/SpektraLab-Android) and [SpektraLab](https://github.com/JamesQiu2005/SpektraLab), with profiles from [Fotufilm](https://fotufilm.com) and [spektrafilm](https://github.com/andreavolpato/spektrafilm). The tables retain their CC BY-SA 4.0 licence. The APK includes full notices and adaptation records in **Film sources & licences**.

This repository publishes the download page, explanatory artwork and APK releases. Filmica’s application source and development records are private.
