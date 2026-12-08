MUSE Atelier – STL & SVG object update

Upload all files in this folder to the root of your GitHub Pages repository and replace existing files.
Keep index.html, manifest.webmanifest, sw.js, muse-logo.png, muse-icon-192.png and muse-icon-512.png together.

New features:
- Import STL as an independent 3D object (no bubbly conversion).
- Convert raster images to SVG, then use the vector as a relief or as a separate object.
- SVG object modes: rounded/bubbly, thin flat extrusion, or raised SVG layer on an imported STL.

Note: the STL relief mode currently places a flat raised layer at the top Z height of the imported model. It does not yet conform-wrap the relief to curved surfaces. Imported STL is normalized so its largest dimension is 100 mm. Verify dimensions and mesh integrity in your slicer before printing.
