# MediaVault — Chrome Extension to Download All Page Images & Videos in ZIP

**Download all images, videos, audio, and SVGs from any opened webpage as single files or a single organized ZIP archive — by Ashok Sharma.**

MediaVault is a lightweight Manifest V3 Chrome extension built for speed and privacy. It scans the active webpage locally, lets you search and filter media by type or filename, and downloads everything either one-by-one or packed into a clean `.zip` file with zero external servers.

---

## Key Features

- **Complete Page Media Scan:** Detects `<img>`, `srcset`, `<picture>`, `<video>`, `<audio>`, CSS `background-image`, inline `<svg>`, Open Graph tags, and direct media links.
- **Single or Bulk ZIP Download:** Save any individual image or video in one click, select specific files, or package all selected media into a `.zip` organized into `images/`, `videos/`, `audio/`, and `svgs/` folders.
- **Instant Search & Type Filters:** Filter by `All`, `Images`, `Videos`, or `Audio & SVG`, and search by filename, file extension (`.png`, `.webp`, `.mp4`), or URL.
- **Grid & List View:** Switch between a visual thumbnail grid and a compact list layout.
- **Offline & Private:** No analytics, no external CDNs, and no tracking. All scanning and ZIP creation runs locally inside your browser.

---

## Supported Media Formats

| Category | Supported Elements & Formats |
| :--- | :--- |
| Images | `.jpg`, `.jpeg`, `.png`, `.webp`, `.gif`, `.avif`, `.bmp`, CSS backgrounds, `srcset` |
| Videos | `.mp4`, `.webm`, `.mov`, `.m4v`, `<video>` and `<source>` tags, poster thumbnails |
| Audio | `.mp3`, `.wav`, `.ogg`, `.flac`, `<audio>` and `<source>` tags |
| Vector | Inline `<svg>` elements (exported cleanly as `.svg` files) |

---

## Installation (Chrome, Edge, Brave)

1. Download the repository ZIP or clone it:
   ```bash
   git clone [https://github.com/ashokkumar562002-coder/Chrome-extension-to-download-all-page-images-videos-in-ZIP.git
   ```
2. Open `chrome://extensions` in your browser.
3. Turn on **Developer mode** using the toggle in the top-right corner.
4. Click **Load unpacked** and select the project folder containing `manifest.json`.
5. Pin **MediaVault** from the extensions menu and click the icon on any webpage.

---

## Project Structure

```text
Chrome-extension-to-download-all-page-images-videos-in-ZIP/
├── manifest.json
├── popup.html
├── popup.css
├── popup.js
├── zip.js
├── background.js
├── README.md
└── icons/
    ├── icon16.png
    ├── icon48.png
    └── icon128.png
```

---

## Author

Created by **Ashok Sharma**
