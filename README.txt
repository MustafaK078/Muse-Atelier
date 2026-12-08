MUSE Atelier – 3MF import fix

Upload all files in this folder to the root of your GitHub Pages repository and replace the existing files. Keep index.html, manifest.webmanifest, sw.js, muse-logo.png, muse-icon.svg, muse-icon-192.png and muse-icon-512.png together.

3MF import improvements:
- Reads standard 3MF ZIP packages.
- Supports Bambu Studio / MakerWorld project files where the mesh is stored in an external 3D/Objects/*.model file.
- Resolves component references and applies 3MF build/component transforms.
- Applies model units before the app normalizes the imported object for numeric X/Y/Z sizing.
- Combines mesh parts into one geometry for the existing scaling and SVG-relief workflow.

The imported mesh geometry is combined; separate material/color assignments and slicer-specific settings (such as fuzzy-skin profiles) are not retained. JSZip is loaded as an ES module from jsDelivr, so an internet connection is required when the app loads.
