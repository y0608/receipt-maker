# Receipt OCR test image generator

Synthetic receipt images for testing and benchmarking OCR engines, receipt scanners and document AI. It draws fictional thermal receipts (Bulgarian or English), simulates a phone photo of them, and gives you the ground-truth JSON and word-level bounding boxes to score your results against. Runs entirely in the browser.

**Try it: https://yivanov.com/receipt-generator/**

![The generator with a synthetic receipt photo and its text boxes outlined](og.jpg)

- Receipt: language, payment, number of items
- Items: edit name, quantity and unit price of each line, add or remove lines (ground truth follows)
- Photo: surface, tilt, skew, ink fade, folds, crumple, curl, cut-off corner, glare, hand/phone shadow, lighting, blur, camera shake, noise, resolution, JPEG quality
- Presets: clean scan, good photo, bad photo, plus a Condition slider that blends between them
- Batch: download N random receipts at random or evenly stepped conditions as a zip, with a ground-truth JSON and a text-boxes JSON per image and a `manifest.json` of the photo settings used
- Text boxes: every printed line and word as a polygon and bounding box in output-image pixels, after curl, tilt, skew, crop and resolution, marked `full`, `partial` or `none` by how much is inside the frame. Toggle an overlay on the preview to check them

All shops, addresses and tax numbers are made up.

## Run locally

Plain HTML + JS, no build step:

```bash
python3 -m http.server
```

Then open http://localhost:8000.

## License

Apache-2.0
