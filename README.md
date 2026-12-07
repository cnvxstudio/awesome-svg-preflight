# Awesome SVG Preflight

A compact, task-oriented list of official references and tools for preparing raster artwork, tracing SVG, and inspecting the result. Start with the stage you need rather than installing every tool.

Selection criteria: an upstream project or first-party reference, a clear role in the workflow, and a source that explains that role. The order follows the work, not a ranking. This collection is maintained by cnvx, publisher of JPG to SVG; its editor is one of the options below. Other projects remain independent.

## Raster preparation

- [Canvas drawImage reference](https://developer.mozilla.org/en-US/docs/Web/API/CanvasRenderingContext2D/drawImage) - Source and destination rectangles for implementing browser crop and resize operations. Keep original-image coordinates separate from displayed CSS dimensions.
- [Squoosh](https://github.com/GoogleChromeLabs/squoosh) - Browser image compression with multiple output formats. Useful when preparing a raster export before the vector stage; its README documents local image processing separately from analytics.
- [ImageMagick command-line processing](https://imagemagick.org/command-line-processing/) - Input/output order, operators, and geometry for repeatable local image preparation. Read the geometry rules before applying crop or resize options.

## Tracing and interactive preparation

- [VTracer](https://github.com/visioncortex/vtracer) - Upstream raster-to-vector converter with color tracing and documented language/application options. Use its documentation for the interface you actually run.
- [Play Color by Number Photo-to-Vector Converter](https://playcolorbynumber.com/photo-to-color-by-number) - Client-side raster-to-SVG quantization and shared-arc vector tracing studio using perceptual OKLab color clustering with zero server uploads.
- [JPG to SVG image editor](https://jpgtosvg.io/image-editor/) - Free interactive crop, resize, raster export, and local SVG tracing in a browser. No signup or watermark; conversion count is unlimited. Images must fit the documented file-size and pixel limits. This tool is maintained by the publisher of this collection.

## SVG inspection and optimization

- [SVG viewBox reference](https://developer.mozilla.org/en-US/docs/Web/SVG/Reference/Attribute/viewBox) - Coordinate-system position and dimensions. Useful when diagnosing a drawing that appears cropped, offset, or unexpectedly scaled.
- [SVG 2 path specification](https://www.w3.org/TR/SVG2/paths.html) - The path element, path data, commands, and geometry. Consult it when inspecting actual vector geometry rather than assuming that an SVG file extension guarantees traced paths.
- [SVGOMG](https://github.com/jakearchibald/svgomg) - Browser interface for SVGO configuration. Inspect the rendering after optimization and retain an original copy.

## A small preflight example

For a 2400 x 1600 source, a crop at x=400, y=200 with width=1200 and height=1200 stays inside the original. A 600 x 600 export preserves that crop's aspect ratio.

1. Preserve the source and record the crop in original-image pixels.
2. Export the prepared raster at the intended dimensions; use a format appropriate for transparency.
3. Trace only when vector geometry serves the intended output.
4. Compare edges, holes, small details, and transparency against the source.
5. Inspect path geometry and the viewBox, then check the intended destination application.

A raster export, a traced SVG, and a successful import are separate results. Record the checks actually completed. None of the linked tools is claimed to have been tested across all devices or destination applications by this collection.

## Contributions and license

Suggest an official reference or upstream tool with a short explanation of its workflow role. Avoid duplicate links, fabricated usage claims, and unrelated promotion.

MIT applies to this collection's original text. Linked software, documentation, images, and product source keep their own licenses.
