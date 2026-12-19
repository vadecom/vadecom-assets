---
title: VadeCom logo files
topic: logo
version: 1.0.0
updated: 2026-12-19
status: authoritative
---

# VadeCom logo files

This file is the **single authority for the VadeCom logo**: which files are
official and how they may be used. Other repositories (for example
`vadecom/Vadecom-os`) keep byte-identical copies and point here; if a copy
differs, this folder wins. Colours used around the logo follow
[`brand/colors.md`](../colors.md).

## Usage rules

1. **Official files only.** Use only the files listed below. Never redraw,
   recreate, trace, recolour, stretch, crop, rotate, outline, add shadows or
   effects to, animate into a different form, or use the logo as a pattern.
   Never sample colours from the logo (see `brand/colors.md` §1).
2. **Background = palette surface.** The background behind a logo is
   `surface-white`, `surface-soft` or `blue-base` — nothing else, never a
   photo without a clean area, never navy.
3. **Right variant for the background.** *Light* artwork (white wordmark) on
   `blue-base`; *Dark* artwork (blue wordmark) on `surface-white` /
   `surface-soft`. One-colour variants only where the medium allows one colour
   (stamps, embossing, single-colour print).
4. **Clear and sharp.** Keep clear space around the logo, place it on a clean
   readable area, and keep it sharp and fully visible. Never use a low-resolution
   export (for example the old 250×49 website-header PNG) when a listed file
   exists.
5. **Blog article banners carry no logo** (and no text): the blog itself
   carries the brand.

## Files

| File | Variant | Size |
|------|---------|------|
| `VadeCom_Logo_Light_Horizontal_1200x400.png` | Light, horizontal (mark + wordmark) | 1200×400 |
| `VadeCom_Logo_Dark_Horizontal_1200x400.png` | Dark, horizontal (mark + wordmark) | 1200×400 |
| `VadeCom_Logo_Light_Square_600px.png` | Light, square | 600×600 |
| `VadeCom_Logo_Dark_Square_600px.png` | Dark, square | 600×600 |
| `VadeCom_Logo_Light_Circle_500px.png` | Light, circle (avatar) | 500×500 |
| `VadeCom_Logo_Dark_Circle_500px.png` | Dark, circle (avatar) | 500×500 |
| `VadeCom with text_Logo_Light_Circle_500px.png` | Light, circle with wordmark | 500×500 |
| `VadeCom with text_Logo_ Dark_Circle_500px.png` | Dark, circle with wordmark | 500×500 |
| `VadeCom_Logo_Light_Transparent.png` | Light, transparent background | — |
| `VadeCom_Logo_Dark_Transparent.png` | Dark, transparent background | — |
| `VadeCom_Logo_Light_OneColor_Transparent.png` | Light, one-colour | — |
| `VadeCom_Logo_Dark_OneColor_Transparent.png` | Dark, one-colour | — |
| `WhatsApp Image 2026-04-17 at 1.48.31 PM.jpeg` | Shield mark in blue circle (unnamed export) | 501×501 |

"Light" and "Dark" name the **colour of the logo artwork**: *Light* is the
white wordmark (for `blue-base` backgrounds), *Dark* is the blue wordmark (for
`surface-white` / `surface-soft` backgrounds). The "Light" horizontal/square/
circle PNGs ship with the blue background baked in; the "Dark" ones ship on
white.

## Open decisions

- Exact clear-space and minimum-size figures (rule 4 applies until set).
- Whether an SVG master is published here.
- Rename or remove the unnamed `.jpeg` export.

## Changelog

- **1.0.0 — 2026-12-19** — Usage rules published (official files only, palette
  backgrounds, variant per background, clear and sharp, no logo on blog
  banners), taken from the rules already in use in `Vadecom-os`
  (`design/vadecom-design-prompt-kit.md`) and on vadecom.net; this folder made
  the master copy for every repository. Variant rule for `blue-base` decided
  (Light artwork).

- **0.1.0 — 2026-09-21** — Index created (file was empty). Usage rules
  pending.
