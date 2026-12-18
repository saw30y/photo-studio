# Photo Studio PWA

A responsive, installable photo editor that runs locally in the browser. It does not upload selected photos to a server.

## Features
- Resize by pixel width/height, with optional aspect-ratio lock
- Presets for India-style 35×45 mm passport/visa photos, US 2×2 inch, stamp, signature and social square
- Centre crop ratios, fit-to-box, print DPI selection
- JPG, PNG and WebP export
- Target size / maximum size in KB (quality search; may reduce dimensions if required)
- Brightness, contrast, saturation, sepia, grayscale, rotate and flip
- Solid canvas background and padding
- Repeated-photo print sheet for 4×6, A4 and Letter paper
- Offline app shell after first visit; installable on Android/desktop

## GitHub Pages hosting
1. Create a public GitHub repository, e.g. `photo-studio`.
2. Upload the contents of this folder directly into the repository root (not the folder itself).
3. Open **Settings → Pages**.
4. Under **Build and deployment**, choose **Deploy from a branch**, branch `main`, folder `/(root)`, then Save.
5. Wait for deployment. Open `https://YOUR-USERNAME.github.io/photo-studio/` in Chrome.
6. On Android, use Chrome menu → **Install app** or **Add to Home screen**.

## Notes
- GitHub Pages publishes the app code publicly. Do not put personal photos or personal records in the repository.
- Images are processed in the browser and are not sent to GitHub Pages.
- A target file size is a best-effort constraint. Some dimensions/formats cannot achieve a particular KB limit. PNG is lossless; use JPG/WebP for aggressive compression.
- Passport and visa requirements vary by country, application and issuing authority. Confirm exact dimensions, background, head positioning, DPI and file-size requirements before submitting.
- Background colour selection fills transparent canvas areas; it does not perform AI background removal.
