# Chiyo Film

English · **[한국어](README.md)**

**Free · Cull, develop RAW, add the film look and export in one app · Also inside Lightroom Classic & Photoshop · 154 film looks**

A film-emulation editor for Mac. Film looks built from real datasheet curves, plus photo adjustments, face retouching, frames and cinema looks. 2.0 adds a new menu-based editor and **virtual film rolls · time travel · restore**. From 1.7 it also works on its own as a **photo library**: open a folder, cull, develop RAW, finish like film and export.

![Before/after: N102 Warm snapshot · S102 Classic slide · C601 Cool night · N101 Natural portrait · N104 Soft portrait · M301 Classic B&W](img/00-before-after.jpg)

<sub>Left: original · Right: Chiyo Film (film + exposure, white balance, grain, halation). Example photos are CC0 (public domain) from Wikimedia Commons.</sub>

![Chiyo Film library](img/13-library-en.jpg)

![Chiyo Film editor in English](img/12-english-ui.png)

## Download

**[Get 2.0.1](../../releases/tag/v2.0.1)** → `ChiyoFilm-2.0.1.pkg` (about 225 MB — includes the learned models)

2.0.1: export is about 7× faster (about 3 s for a 66 MP photo) and JPEGs about 25% smaller at the same quality.

- macOS 13 or later, Apple Silicon (M1 or later)
- Lightroom Classic and/or Photoshop 2025 or later (optional — the library and editor work on their own)
- RAW: cameras macOS supports, plus Sony A7 V · A7R VI Compressed RAW 2, Phase One IIQ and other files macOS can't open properly (developed with the bundled LibRaw; no Adobe DNG Converter needed). Checked on Canon · Nikon · Sony · Fujifilm · Panasonic · OM System · Leica · Pentax · Ricoh · Phase One · phone DNG
- Manual: **[ChiyoFilm-Manual-EN.pdf](ChiyoFilm-Manual-EN.pdf)**
- Licence: **[LICENSE.en](LICENSE.en)** (English translation; the Korean [LICENSE](LICENSE) governs) — free test version for personal, non-commercial use; no redistribution; your output photos are yours to use freely.

The app follows your Mac's language. To switch: **Advanced › 언어 · Language** (Auto · 한국어 · English).

## Install

1. Quit Photoshop and Lightroom Classic (save your work first).
2. Open `ChiyoFilm-2.0.1.pkg`. If macOS says "unidentified developer", **right-click › Open** in Finder, or **System Settings › Privacy & Security › Open Anyway**.
3. The editor app (`/Applications/Chiyo Film.app`), the Photoshop plug-in and the Lightroom plug-in are installed together. Install straight over an earlier version; presets, favourites and edit history are kept, and edits saved in 1.x open as before.

### Lightroom Classic setup (once)

To send photos with **Photo › Edit In › Chiyo Film**, register Chiyo Film as the additional external editor and save it as a preset.

1. In Lightroom Classic choose **Lightroom Classic › Settings…** (⌘,) — "Preferences" in older versions.
2. Click the **External Editing** tab at the top. **Not the "Presets" tab** — the names are easy to mix up.
3. Leave "Edit in Adobe Photoshop" at the top as it is. In the **Additional External Editor** area below:
   - **Application › Choose…** → `/Applications/Chiyo Film.app`
   - **File Format**: TIFF (or PSD)
   - **Color Space**: ProPhoto RGB (or Adobe RGB if that is what you use)
   - **Bit Depth**: 16 bits/component
   - **Resolution**: leave it (300)
4. Open the **"Preset:" menu on the first line of that same area** (it shows "Custom") and choose **Save Current Settings as New Preset…**; name it **Chiyo Film**. Set step 3 first so the preset holds those settings.
5. Close the window. Right-click a photo › **Edit In › Chiyo Film** (⌥⌘E) is there now; the first time, choose **"Edit a Copy with Lightroom Adjustments"**.

> The Chiyo Film app's **Help › Getting started › Lightroom · Photoshop check** shows whether it is registered. Lightroom (the cloud version) has no external editing; only **Classic** works.

### Photoshop plug-in

After installing, **Plugins › Chiyo Film › Open Chiyo Film Editor** is in the menu (a **menu command**, not a panel). Photoshop 2025 or later.

**The "Permission request" the first time**: "Chiyo Film plugin wants to open: chiyofilm://…" is Photoshop's security check and is expected. **Check "Remember my choice" and click "Allow"** so it doesn't ask again (without the check it asks every time). "Block" keeps the editor from opening; run the menu command again and allow it.

**Not in the menu? In order:**
1. Quit Photoshop completely (⌘Q) and open it again — required if it was running during the install.
2. **Plugins › Manage Plugins…** (opens the Creative Cloud app) › installed plug-ins: make sure Chiyo Film is **On**.
3. In the Chiyo Film app choose **Help › Reinstall Photoshop Plug-in…**. It reinstalls with Adobe's plug-in installer, or hands the plug-in to Creative Cloud (click "Install" when asked). Then restart Photoshop.
4. Still missing: in Finder press ⇧⌘G, go to `/Library/Application Support/Chiyo Film/2.0.1/` and **double-click** `chiyo-film-2.0.1-photoshop.ccx`.

> Photoshop plug-ins are installed through the Creative Cloud app: if it is missing or signed out, install it and sign in first. The first time, if Photoshop asks for permission to launch the editor, turn on **"Remember my choice"** and allow it.

## Use

| Where | How |
|---|---|
| Lightroom Classic | Right-click a photo › Edit In › **Chiyo Film** (⌥⌘E) → edit → **Apply** (Return) → appears next to the original |
| Lightroom, many photos | File › Plug-in Extras › **Chiyo Film: Apply to Selected Photos…** (TIFF / JPEG / PSD, added to the catalogue) |
| Photoshop | Plugins › Chiyo Film › **Open Chiyo Film Editor** → Apply adds a new layer |
| **Photo library (new)** | Open `Chiyo Film.app` › Open Folder (⌘O) → rate and flag in Grid / Loupe (1–5 · P · X) → Enter to edit → ⌘E to export |
| Standalone | Drop JPEG · TIFF · PSD · RAW files on `Chiyo Film.app` |
| Batch in the editor | File › **Apply to Multiple Photos…** (⇧⌘B) |
| 2–4 photos on one canvas | File › **Create Multi-Photo Layout…** (⇧⌘L) |

> **Tip:** open RAW files in the library and start with **RAW Development** (exposure, white balance, highlight recovery). If you use Lightroom, developing there first and sending the photo to Chiyo Film still works as before.

## New in 2.0

- **New editor layout:** a menu rail at the right edge (Adjust · Film · Look · Effects · Masks · Frame, plus History · Advanced; ⌘1–⌘6). Every menu has **Simple · Detailed** views and **Reset (↺)**, with **Find a control (🔍)** anywhere. A histogram with clipping triangles and Auto adjust on Adjust, Film → Development → Print pages, 12 effect cards with in-card strength, captions edited right in the Frame menu and **23 caption fonts**. The left film list moved into the Film menu.
- **Virtual film rolls:** group photos into 12 · 24 · 36-frame rolls printed with one film and development — frame-to-frame variation, a first-frame light leak, frame numbers, a **contact sheet** view and export, and an optional delayed reveal (in an hour · next day).
- **Time travel:** Effects › Time ages a print 0–50 years by storage (album · by a window · drawer · original film) and print medium (colour paper turns red and yellow, print film pink, B&W browns and silvers out), with stains and faded edges.
- **Restore:** Adjust › Restore old photo diagnoses a scan, revives faded colour and removes yellowing, stains, dust, scratches, creases, torn corners and halftone, and sharpens. A **damage brush**, **B&W colourisation** (learned model — the colours are the model's guess) and **2× · 4× upscaling** (off in Photoshop). Large water stains and faint scratches are found too, while lines that belong to the scene, like paving joints, stay.
- **Camera spectral (RAW):** colour films expose from the camera sensor's spectral sensitivity (52 measured cameras, others estimated from the RAW's colour matrices). Look-match strength levels are now clearly different.
- **View at print size:** choose a print size (10×15 to 50×70) and a viewing distance and the photo shows at the size that print appears from there — judge grain and sharpness for the print.
- **Film cast:** colour films keep whites and greys neutral, as a lab scanner does (no red or yellow tint); a slider brings the film's own cast back.
- **Easier to use:** right-click menus throughout the library and editor, trackpad gestures (pinch · two-finger double tap · swipe to the next photo · pinch the grid), star and flag keys in the editor, ⇧⌘C / ⇧⌘V to copy and paste an edit, a View menu (⌘+ ⌘− ⌘0).
- Edits and presets saved in 1.x open and render as before. The installer is larger (about 224 MB) because it includes the learned models.

![Virtual film roll — contact sheet](img/20-roll.jpg)

![Restore](img/18-restore.jpg)

![Frame and fonts](img/19-frame-fonts.jpg)

## Highlights (1.8)

- **Match Set (new):** evens out brightness, white balance, skin colour (measured per face), contrast and saturation of a set against a reference photo, with per-photo changes, before/after previews, a strength slider and one-step ⌘Z.
- **RAW for every camera brand (new):** the ‘Like the camera JPEG’ profile learns each camera model's own brightness and colour (skin included) from the JPEG inside its RAWs — within ±0.07 EV and 0–4° of skin hue on Canon, Nikon, Fujifilm, Panasonic, OM System, Pentax and Sony samples. Auto chromatic aberration measured on the photo (no lens data needed); Fujifilm X-Trans in the built-in converter.
- **Photo library (new):** open a folder for Grid · Loupe · Compare · Auto Cull. Rate, flag and colour-label from the keyboard (1–5 · P · H · X · 6–9), filters and smart collections (edited, 4 stars & up, possibly blurry, eyes closed, bursts). Edits save next to each photo in a `.chiyo` file (no catalogue); RAW ratings and labels also go to `.xmp` for Lightroom and Bridge.
- **Auto-cull help (new):** burst grouping with a suggested best shot; blur, missed focus, closed eyes and exposure flags.
- **RAW Development (new):** exposure, white balance, highlight recovery and shadows with macOS's RAW engine, keeping up to 2 stops above white. Sony A7 V · A7R VI open too. RAW+JPG as two photos or one.
- **Many photos at once (new):** ⌘/⇧-click multi-select, **Sync** (choose parts) and **Auto sync**, copy / paste edits, apply the previous edit, **virtual copies** (⌘'), right-click menus.
- **Export (new):** presets for web / social, print TIFF, Instagram 4:5, original size and Photoshop PSD; JPEG · HEIC · TIFF · PSD with size estimate, naming templates and a background queue. Right from the editor and loupe (⌘E), or just the picks.
- **Black-and-white like film (1.9, new):** B&W films computed from their spectral sensitivity (panchromatic, cine, orthochromatic, extended red, blue-only), **B&W lens filters** (yellow, orange, red, green, blue — sky and skin change as with a real filter), and **paper grades** −1 to 5 on B&W papers. Earlier edits open unchanged.
- **1.8.1:** place the light leak with handles on the photo (like a linear gradient mask), and more natural dust and fibres.
- **Basic adjustments like Lightroom:** Highlights and Whites recover highlights naturally and sliders respond instantly; auto skin tone stays on the face.
- **Spectral film colour:** models each film layer's spectral sensitivity and, for print stocks (cinema print 2383, paper), the dyes printing onto each other. Reds and skin come out cleaner and less muddy; cinema print skies turn teal on their own. New edits use it by default; edits saved earlier open unchanged (Film › Detailed › Film › Color science).
- **English interface**
- **Picks for this photo:** suggests 3–5 looks for each photo from its colours, subject and mood, with a reason.
- **30 cinema looks:** moods inspired by Japanese, Korean and world cinema (e.g. "Seaside Sisters in Summer — Kore-eda Hirokazu · Our Little Sister feel"), tuned by measuring stills and reading cinematography notes. Interpretations only — not affiliated with any filmmaker or studio, and no film stills ship with the app.
- **Film frames:** 2.39 scope and 1.85 flat letterbox, subtitle scene.
- **Develop & print:** push/pull development, printer points R·G·B, preflash, print toe/shoulder shape, bleach bypass (creative model).
- **Texture & optics:** grain and halation scaled to film format (half frame → 4×5), datasheet-based grain, diffusion filters (Black mist, White mist, Glimmer, Cine bloom — maskable), lens chromatic aberration and coma.
- **154 film looks:** 59 rendered from characteristic curves digitised from manufacturers' datasheets. Own short codes (e.g. N101 · Natural portrait) with a small "~ feel" line naming the stock it references.
- **Photo adjustments like Lightroom:** Basic, Tone Curve (incl. Luminance), Color Mixer, Color Grading, Precision Color (lift/gamma/gain/offset, hue curves), Detail, Lens Corrections.
- **Face retouch & skin tone:** blemish removal (moles kept unless you choose), dark circles, even skin with texture kept, contouring; skin-tone uniformity with a colour wheel.
- **Masks:** radial, linear, brush, luminance, colour range, auto subject / person / sky.
- **Frames & layouts:** 26 frames (palette, captions with 23 fonts, film strip, contact sheet, deckle, textures), 2–4 photo layouts with carousel export.
- Reference-photo look matching, `.cube` LUT export, GPU real-time preview, histogram / waveform / RGB parade.
- Everything runs locally on your Mac — no account, no internet.

![Cinema looks](img/09-cinema-looks.jpg)

<sub>Cinema look examples on CC0 photos (not film stills). Left original · right look.</sub>

![Film frames](img/10-cinema-frames.jpg)

![Loupe](img/14-loupe.jpg)

![Syncing several photos](img/15-editor-sync.jpg)

## Changes

See [Releases](../../releases).

## Reporting problems

Create a report with **Advanced › Create Problem Report File…** and attach it to an [Issue](../../issues) with your macOS / Photoshop / Lightroom versions and the photo format. Please don't upload personal photos.

## Uninstall

```sh
sudo "/Library/Application Support/Chiyo Film/2.0.1/uninstall.sh"
```

Your presets and favourites (`~/Library/Application Support/Chiyo Film`) are kept.

---

Free test version, provided without any warranty (see the [licence](LICENSE.en)). Keep your originals backed up. Film looks are expressive models based on public characteristic curves, datasheets and scans; they are not guaranteed to match real film. Film and manufacturer names are trademarks of their respective owners and are used only to describe which stock a look references; Chiyo Film is not affiliated with them. Example photos are CC0.
