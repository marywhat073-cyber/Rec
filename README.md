# Canvas Studio

A single-file image editor that runs in your browser. Images and edits stay on your device.

## Run locally

Open `index.html` in a modern browser, or serve this folder with VS Code Live Server.
The welcome gate is a client-side convenience only; it is not authentication for sensitive content.

## Edit an image

After entering the four-digit passcode, choose **Pay** for text-only slots labeled KBZPay, WavePay, AYA Pay, CB Pay, uabpay, MytelPay, and MPT Pay, or **Banking** for KBZ Bank, CB Bank, AYA Bank, uab bank, MAB Bank, and Yoma Bank. Add your own images to individual slots or use **＋ Add local images** for workspace uploads; selecting an uploaded image opens it in the editor. The slots include no bundled provider logos, templates, or sample artwork. Choose **New** to open a blank editor. **Lock** returns to the passcode screen, and **Reset** clears the PIN entry.

1. Select **Open image** or drop an image onto the canvas.
2. Choose a device preset or enter custom dimensions to set the exact canvas and export size. Use **Cover** or **Contain**, the scale control, or the **Image** tool to frame and reposition the source image. The safe-area guide is preview-only and is excluded from exports.
3. Click an image spot to add text at that exact canvas coordinate, or click an existing layer to quick-edit it. The selected layer's anchor marker stays aligned while zooming, and the quick-edit field accepts text immediately; press Enter or **Apply** to confirm. New text layers sample an approximate font size and background color for an optional cover patch. Adjust the font (including Noto Sans Myanmar), size, weight, color, alignment, auto-fit width, and X/Y anchor position, then choose **Confirm** to finish the edit and focus its canvas preview.
4. Use the text-box styling, nudge arrows, size buttons, layer ordering, duplicate, visibility, and reset-position controls to manage layers. Select **Pick text color** to sample text on the canvas, or choose **Brush** and **Pick brush color** for freehand retouching.
5. After inspecting the preview, choose **Copy** to copy the PNG to the clipboard, or select PNG/JPG and **Save** to download at the exact canvas dimensions. JPEG quality is adjustable.
6. Use **Undo** and **Reset edits** as needed. Open **မှတ်တမ်း (History)** to jump to a checkpoint recorded in the current editor session, including image uploads, text/layer changes, cover patches, and brush strokes; clear the log when desired.
7. On narrow screens, use the bottom tabs to open Text/Edit, Brush, Device, and History controls without leaving the canvas. The welcome and editor backgrounds randomly shuffle through the root `bg-video-1.mp4` to `bg-video-10.mp4` files and `bg-video.mp4` when available. The editor also recognizes existing `bg-video-#.mp4.mp4` names. Clips crossfade; missing or unsupported videos fall back to the background images and gradient. The Sound toggle attempts original video audio and resumes it after the first page interaction; the theme and platform background have separate toggles.

## Publish with GitHub Pages

1. Push `index.html`, `README.md`, and the root background media files to the repository's `main` branch.
2. In GitHub, open **Settings → Pages**.
3. Under **Build and deployment**, choose **Deploy from a branch**.
4. Select branch **main** and folder **/ (root)**, then click **Save**.
5. Wait for the Pages deployment to finish; GitHub will show the published site URL in the Pages settings.

The welcome screen and optional platform background use `./welcome-bg.jpg`, with `./image_f7cc07.jpg` as a fallback. Keep both image files in the repository root for GitHub Pages. These relative paths also work for project GitHub Pages sites.
