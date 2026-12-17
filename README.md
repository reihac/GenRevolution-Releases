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

The installer is unsigned, so Windows SmartScreen may warn on first run
("More info" → "Run anyway").

## Requirements / dependencies

Gen Revolution itself is just the front end. Generation is done by two local
servers that you install and run yourself; no cloud service or account is
involved, and nothing leaves your PC.

| Component | Used for | Notes |
|---|---|---|
| Windows 10/11 (x64) | Running the app | |
| [Ollama](https://ollama.com/) | Converting ideas into tags / video prompts | Any chat model works. An instruction-tuned model of roughly 8B–14B parameters gives good tag quality. You can pull models from inside the app (Add Model). |
| [ComfyUI](https://github.com/comfyanonymous/ComfyUI) | Image and video generation | Bring your own checkpoints (SDXL-class models work well). The app talks to ComfyUI's HTTP API, default `http://127.0.0.1:8188`. |
| MiniMax H3 models in ComfyUI | Video generation tab only | Optional. Needs the H3 diffusion model, text encoder, and video/audio VAEs installed in ComfyUI's model folders. This is a large model set; expect tens of GB and long generation times. |
| WD14 tagger model | Auto-tagging input images | Downloaded automatically on first use (about 450 MB) into `data\wd14`, or point the app at an existing copy in the System tab. Runs on CPU. |

### VRAM note

The LLM and ComfyUI both want GPU memory. On a 16 GB card, a 14B LLM and an
SDXL checkpoint generally cannot stay loaded at the same time. Gen Revolution
handles this by running serially: it converts tags with the LLM, unloads it,
then generates with ComfyUI. If you use a smaller LLM or have more VRAM, this
is simply faster; no configuration is needed either way.

## First-time setup

1. Install Ollama and ComfyUI, and put at least one checkpoint in ComfyUI's
   `models\checkpoints` folder.
2. Install and start Gen Revolution.
3. Open the **System** tab and check:
   - **GPU** – auto-detected; leave on automatic unless you have several GPUs.
   - **Ollama** – URL (default `http://127.0.0.1:11434`), install folder, and
     model folder. Use **Test Connection** to verify.
   - **ComfyUI** – URL (default `http://127.0.0.1:8188`), how to start it
     (scheduled task / command / manual), output folder, and checkpoint
     folder. Use **Test Connection** to verify.
   - **Files** – log folder and preset file location.
   - **WD14 Tagger** – auto-tagging on/off, model folder, threshold.
   - **MiniMax H3 (Video)** – fallback model folders, only needed to list
     video models while ComfyUI is stopped.
4. Click **Save System Settings**. Settings are stored in
   `data\settings.json` inside the install folder.
5. On the **Image Generation** tab, pick an LLM model and an image model.
   If a list is empty, start the corresponding server and press **Refresh**;
   **Add Model** pulls an Ollama model or copies a checkpoint file in.

The **Start** button at the top starts Ollama and ComfyUI; **Release** unloads
models to free VRAM; **Shut Down All** stops both servers.

## Usage

### Image generation

1. Write your idea in plain language in **Idea** (Japanese works fine), pick
   a **Rating**, and press **✦ Generate Tags**. The LLM fills in the
   **Positive Prompt** and **Negative Prompt** as editable Danbooru-style
   tags. You can also skip the LLM and type tags directly.
2. Choose size, image count, steps, CFG, sampler, and scheduler. Typical
   SDXL starting point: 28 steps, CFG 6, Euler a, clip skip 2 — follow your
   checkpoint's recommendation.
3. Press **🪄 Generate**. Results appear in the viewer one at a time.
4. Judge each image with **Save**, **Hold**, or **Discard**. Files are moved
   into your image save folder (Hold/Discard go to `_hold` / `_discard`
   subfolders), and the last action can be undone.
5. **Load Existing Images** reloads earlier outputs from the ComfyUI output
   folder into the viewer.

With **LLM Variations** on, tag conversion prepares one proposal per image,
so a batch varies instead of repeating the same prompt.

### img2img and WD14 auto-tagging

Drop an image onto the input zone (or click it and paste with Ctrl+V;
double-click opens a file picker). The mode switches to Image to Image, the
output size follows the input aspect ratio, and a **Denoise** slider appears
(0.30–0.90; lower keeps more of the original).

When an input image is set, the built-in WD14 tagger (CPU, no VRAM) reads it
and fills the Positive Prompt with its tags automatically. Turn this off or
adjust the threshold in the System tab.

**Use as Input Image** in the viewer feeds the current result back in for
iterative generation. The ✕ button clears the input and returns to
Text to Image.

### Presets

**Save Preset** stores the current generation settings (model, size, steps,
prompts, denoise, and so on). The **Presets** tab lists them with Apply,
Rename, Copy, reorder, and Delete, plus Import / Export / Paste for sharing
preset files. Presets are stored in `data\presets.json` by default.

### Video generation (MiniMax H3)

1. On the **Video Generation** tab, write a video idea and press
   **✦ Generate Video Prompt**. The video LLM model (selectable separately
   from the image tab's model) writes a natural-language prompt including
   shot, camera, and audio description. You can also write the prompt
   directly.
2. Optionally drop a first-frame image (shared with the Image tab) for
   image-to-video.
3. Pick the diffusion model, text encoder, and video/audio VAEs, then size
   (864×480 default), duration (2–15 s), and steps.
4. Press **Generate Video**. Generation is slow — minutes to tens of minutes
   depending on GPU, size, duration, and steps. The result plays in the
   viewer and supports Save / Hold / Discard like images, into the separate
   video save folder.

### Language

English UI by default; switch to Japanese in the System tab.

## Important notes

- **Where things live.** Settings, presets, logs, and the WD14 model are in
  `data\` inside the install folder. Upgrading keeps `data\`; uninstalling
  removes the whole install folder including `data\`.
- **Your works are safe by default.** The default image/video save folder is
  `Pictures\Gen Revolution`, outside the install folder, so saved works
  survive uninstalling. If you point a save folder inside the install
  folder, its contents are removed on uninstall.
- **Unsigned installer.** SmartScreen may warn; this is expected for a
  small unsigned release. Verify the SHA256 in the release notes if unsure.
- **Local only.** The app talks only to your Ollama and ComfyUI servers.
  The one exception is the first-use WD14 model download from Hugging Face.
- **Adult content.** Tag conversion is instructed to depict adults only.
  What you generate with your own models is your responsibility; follow the
  licenses of your checkpoints, LoRAs, and LLM models.
- **Logs.** Daily logs are written to `data\logs\yyyy-MM-dd.log` (can be
  disabled or moved in the System tab) — check them first when something
  fails.

## Troubleshooting

- **Model list is empty** – the corresponding server is not running. Press
  **Start**, wait a few seconds, then **Refresh**.
- **Connection test fails** – check the URL/port in the System tab matches
  your Ollama / ComfyUI setup, and that no firewall prompt was dismissed.
- **Out of VRAM** – use a smaller LLM or checkpoint, lower the image size,
  or press **Release** to unload models before generating.
- **Video models missing** – confirm the MiniMax H3 model files are in
  ComfyUI's `diffusion_models`, `text_encoders`, and `vae` folders, then
  press **Refresh Models** with ComfyUI running.
- **First WD14 tagging is slow** – the model is being downloaded once;
  later runs are local.
