# Shibui Calendar

**Shibui Calendar** is a minimalist web studio for generating and downloading 12 calendar wallpapers for **2027** in true **4K lossless PNG**, precisely calibrated for the **Google Pixel 11 Pro** and modern smartphones.

**Live Demo:** `https://didi-gp.github.io/shibui-calendar/`

## What does *Shibui* (渋い) mean?

In Japanese aesthetics, **shibui** refers to a quiet, understated, and effortless beauty. Rather than seeking attention through loud colors or unnecessary ornamentation, it finds elegance in restraint, balanced proportions, muted tones, and subtle details that reveal themselves through everyday use.

That same philosophy guides this 12-wallpaper collection:

* Muted, timeless seasonal color palettes (Northern Hemisphere).
* Clean editorial typography with no motivational quotes or visual clutter.
* Generous breathing room so the lock screen clock, date, and fingerprint sensor sit naturally without overlapping.

## Features

* **Accurate 2027 Calendars:** Dynamically generated in JavaScript with Monday as the first day of the week, automatic leap-year support, and smart layout scaling for 6-row months (May and August 2027).
* **12 Seasonal Palettes:** From January's icy slate blue and light spring tones in April and June, to December's deep wine red (`#621622`).
* **5 Built-in Languages:** English, Español, Català, Deutsch, and 日本語 (with native typography support via `Noto Sans JP` and `Noto Serif JP`).
* **Realistic Lock Screen Preview:** Optional Google Pixel lock screen overlay (with automatic dark-ink adaptation on light months) and a `+10%` system zoom simulator.
* **100% Local Lossless Export:**
  * Single-month export in **4K PNG (`2160 × 4820 px`)** or native Pixel resolution (`1280 × 2856 px`).
  * Full-year export of all **12 months in a single `.ZIP` archive**, generated entirely in the browser with no servers and no watermarks.

## How to Use

1. Open the web app in your browser (desktop or mobile).
2. Select a **month of 2027** and your preferred **language**.
3. *(Optional)* Fine-tune the serif typeface, side margins, or vertical alignment under **Fine-tuning**.
4. Click **Download PNG 4K** for the current month or **Download all 12 months (.ZIP)** to grab the full collection at once.

## Tech Stack

A self-contained static web app built in a single `index.html` file using **HTML5 Canvas 2D**, **CSS3**, and **vanilla JavaScript** (including a zero-dependency native ZIP archiver with CRC-32)—no backend, no build step, and no external frameworks required.

## Credits

**Made by [Diana Gallardo](https://github.com/didi-gp) · Vibe coded with Google Gemini**

## License

Distributed under the [MIT License](LICENSE).
