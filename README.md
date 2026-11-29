# Fictional receipt generator

Generates fictional thermal receipts (Bulgarian or English) and fakes a phone photo of them, with the ground truth JSON to compare against your OCR or receipt scanner.

Live: https://yivanov.com/receipt-generator/

- Receipt: language, payment, number of items, ink fade
- Items: edit name, quantity and unit price of each line, add or remove lines (ground truth follows)
- Photo: surface, tilt, skew, creases, curl, cut-off corner, glare, hand/phone shadow, lighting, blur, camera shake, noise, resolution, JPEG quality
- Presets: clean scan, good photo, bad photo, plus a Condition slider that blends between them
- Batch: download N random receipts at random or evenly stepped conditions as a zip, with a ground-truth JSON per image and a `manifest.json` of the photo settings used

All shops, addresses and tax numbers are made up.

## Run locally

Plain HTML + JS, no build step:

```bash
python3 -m http.server
```

Then open http://localhost:8000.

## License

Apache-2.0
