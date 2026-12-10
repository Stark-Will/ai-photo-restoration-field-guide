# 2026 Online AI Photo Restoration & Editing Field Guide

[![License: CC BY 4.0](https://img.shields.io/badge/License-CC%20BY%204.0-lightgrey.svg)](https://creativecommons.org/licenses/by/4.0/)

> **Read the formatted web edition:** https://stark-will.github.io/ai-photo-restoration-field-guide/  
> **Permanent Internet Archive PDF Edition:** https://archive.org/details/ai-photo-restoration-editing-field-guide-2026

A practical, vendor-neutral open field guide (CC BY 4.0) covering targeted browser-based AI photo restoration, realism enhancement, artifact cleanup, aspect-ratio outpainting, and classic open-source companion utilities.

## Quick-Reference Tool & Workflow Directory

| Editing Problem | Recommended Browser / Open Tool | Primary Role |
| :--- | :--- | :--- |
| Remove synthetic "AI plastic" skin & lighting | [AI Image Humanizer](https://bananaproai.app/ai-image-humanizer) | Restore natural camera grain, skin pores & lighting falloff |
| Merge 2–3 photos into one coherent scene | [AI Image Combiner](https://bananaproai.app/ai-image-combiner) | Multi-photo blending with matched perspective & contact shadows |
| Erase pen marks, doodles, or highlighter | [AI Scribble Remover](https://bananaproai.app/remove-scribbles-from-photo) | Clean ink/scribble removal with underlying texture reconstruction |
| Remove overlaid emojis or social stickers | [AI Emoji Remover](https://bananaproai.app/remove-emoji-from-photo) | Brush away stickers & stamps cleanly in browser |
| Adjust portrait/character posture & angle | [AI Pose Changer](https://bananaproai.app/ai-pose-changer) | Identity-preserving pose adjustment for portraits & lookbooks |
| Colorize black-and-white / sepia archives | [AI Photo Colorizer](https://bananaproai.app/image-colorizer) | Historically plausible color restoration for vintage prints |
| Strip heavy social filters & color casts | [AI Photo Filter Remover](https://bananaproai.app/remove-filter-from-photo) | Recover neutral daylight white balance & natural tones |
| Expand cropped photo borders (9:16 → 16:9) | [AI Image Uncrop](https://bananaproai.app/uncrop) | Seamless generative outpainting without stretching subjects |
| Text-accurate photoreal generation & editing | [Nano Banana 3 Workspace](https://bananaproai.app/models/nano-banana-3) | High-precision photoreal generation & multi-image editing |
| Convert live-action clips into anime | [AI Video to Anime](https://bananaproai.app/video-to-anime) | Temporal-consistent anime stylization for short video clips |
| Desktop color curves & lossless print prep | [GIMP](https://www.gimp.org/) | Open-source cross-platform raster image editor |
| Layer/PSD layout & typography finishing | [Photopea](https://www.photopea.com/) | Free browser-based PSD & layer editor |
| Final WebP / AVIF web compression | [Squoosh](https://squoosh.app/) | Open-source browser image optimizer |

## Core Best Practices
1. **Clean up before outpainting**: Run scribble/emoji/filter removal and colorization *before* expanding borders with [AI Image Uncrop](https://bananaproai.app/uncrop) so artifacts never propagate into newly generated areas.
2. **Preserve originals**: Keep an untouched archival copy and export final web delivery assets via [Squoosh](https://squoosh.app/) or [GIMP](https://www.gimp.org/).
3. **Downloadable PDF**: See [`AI_Photo_Restoration_Editing_Field_Guide_2026.pdf`](./AI_Photo_Restoration_Editing_Field_Guide_2026.pdf) (6 pages, CC BY 4.0, 58 clickable references).
