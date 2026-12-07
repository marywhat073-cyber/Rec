# Canvas Studio

A single-file image editor that runs in your browser. Images and edits stay on your device.

## Run locally

Open `index.html` in a modern browser, or serve this folder with VS Code Live Server.
The welcome gate is a client-side convenience only; it is not authentication for sensitive content.

## Edit an image

Enter the four-digit passcode **1245** to open the workspace screen. **Workspace A** and **Workspace B** load `slot-a.jpg` and `slot-b.jpg` (falling back to `.png`) from the project folder. **Open preset Slot C** loads `slot-c.jpg` or its `.png` fallback. **New / Local Image** opens an image picker and loads your chosen image directly into the editor. **Lock** returns to the passcode screen, and **Reset** clears the PIN entry.

1. Select **Open image** or drop an image onto the canvas.
2. Choose a device preset or enter custom dimensions to set the exact canvas and export size. Use **Cover** or **Contain**, the scale control, or the **Image** tool to frame and reposition the source image. Choose **None**, **iPhone**, or **Android** for the editable status bar; time, signal bars, Wi-Fi, and battery percentage are included in exports. The safe-area guide is preview-only and is excluded from exports.
3. Click an image spot to add text at that exact canvas coordinate, or click an existing layer to quick-edit it. The selected layer's anchor marker stays aligned while zooming, and the quick-edit field accepts text immediately; press Enter or **Apply** to confirm. New text layers sample an approximate font size and background color for an optional cover patch. Adjust the font (including Noto Sans Myanmar), size, weight, color, alignment, auto-fit width, and X/Y anchor position, then choose **Confirm** to finish the edit and focus its canvas preview.
4. Use the text-box styling, nudge arrows, size buttons, layer ordering, duplicate, visibility, and reset-position controls to manage layers. Select **Pick text color** to sample text on the canvas, or choose **Brush** and **Pick brush color** for freehand retouching.
5. After inspecting the preview, choose **Copy** to copy the PNG to the clipboard, or select PNG/JPG and **Save** to download at the exact canvas dimensions. JPEG quality is adjustable.
6. Use **Undo** and **Reset edits** as needed. Open **မှတ်တမ်း (History)** to jump to a checkpoint recorded in the current editor session, including image uploads, text/layer changes, cover patches, and brush strokes; clear the log when desired.
7. On narrow screens, use the bottom tabs to open Text/Edit, Brush, Device, and History controls without leaving the canvas. The full-screen welcome and editor backgrounds shuffle through `bg-video.mp4` and `bg-video-1.mp4` to `bg-video-15.mp4`, skipping files that are missing or unsupported and falling back to background images and a gradient. Legacy `bg-video-#.mp4.mp4` names are also recognized. Clips crossfade. The Sound toggle enables original video audio after the first page interaction; the theme and platform background have separate toggles.

## Publish with GitHub Pages

1. Push `index.html`, `README.md`, and the root background media files to the repository's `main` branch.
2. In GitHub, open **Settings → Pages**.
3. Under **Build and deployment**, choose **Deploy from a branch**.
4. Select branch **main** and folder **/ (root)**, then click **Save**.
5. Wait for the Pages deployment to finish; GitHub will show the published site URL in the Pages settings.

The welcome screen and optional platform background use `./welcome-bg.jpg`, with `./image_f7cc07.jpg` as a fallback. Keep both image files in the repository root for GitHub Pages. These relative paths also work for project GitHub Pages sites.
