# Gen Revolution

A Windows desktop app that turns a short idea written in plain language into
Danbooru-style tags with a local LLM, generates images with ComfyUI, and lets
you review each result one by one (Save / Hold / Discard). It also includes
img2img, WD14 auto-tagging of input images, presets, and a MiniMax H3 video
generation tab.

This repository contains only the installer. The source code is not public.

## Download

Get the latest `GenRevolution-Setup-*.exe` from
[Releases](../../releases/latest) and run it. Administrator rights are
required; the default install folder is `C:\Program Files\Gen Revolution`
(changeable during setup).

The installer is unsigned, so Windows SmartScreen may warn on first run.

## Requirements

- Windows 10/11 (x64)
- [Ollama](https://ollama.com/) for tag / video prompt conversion
  (any model you like; add one from inside the app)
- [ComfyUI](https://github.com/comfyanonymous/ComfyUI) for image and video
  generation, with your own checkpoints / models

Paths, URLs, GPU selection, and folders are all configurable in the app's
System tab. Nothing about your machine is hard-coded.

## Notes

- Settings, presets, and logs live in `data\` inside the install folder.
  Upgrading keeps them; uninstalling removes the whole folder.
- The default image/video save folder is `Pictures\Gen Revolution`, outside
  the install folder, so saved works survive uninstalling.
- English UI by default, Japanese selectable in the System tab.
