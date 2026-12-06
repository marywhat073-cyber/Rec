# Canvas Studio

A single-file image editor that runs in your browser. Images and edits stay on your device.

## Run locally

Open `index.html` in a modern browser, or serve this folder with VS Code Live Server.

## Edit an image

1. Select **Open image** or drop an image onto the canvas.
2. Use **Fit / Reset view** and the zoom controls to manage the canvas view.
3. Add text layers. Edit text, font (including Noto Sans Myanmar), size, weight, color, alignment, and X/Y anchor position. Drag a selected layer on the canvas; new layers inherit the selected layer's style and position.
4. Choose **Brush** to draw or retouch. Set the brush color and size, or select **Pick canvas color** and sample a pixel from the image.
5. Choose **Copy** to copy the edited PNG to the clipboard, or **Save** to download it. Both export at 2× resolution.
6. Use **Undo** and **Reset edits** as needed. The theme and platform background have separate toggles.

## Publish with GitHub Pages

1. Push `index.html` and `README.md` to the repository's `main` branch.
2. In GitHub, open **Settings → Pages**.
3. Under **Build and deployment**, choose **Deploy from a branch**.
4. Select branch **main** and folder **/ (root)**, then click **Save**.
5. Wait for the Pages deployment to finish; GitHub will show the published site URL in the Pages settings.

The optional platform background checks `./image_f66726.jpg`, then `./bg.jpg`, and falls back to a gradient if neither file is present. Add either image to the repository root to use it. These relative paths also work for project GitHub Pages sites.
