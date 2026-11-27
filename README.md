# Fictional receipt maker

Generates fictional thermal receipts (Bulgarian or English) and fakes a phone photo of them, with the ground truth JSON to compare against your OCR or receipt scanner.

Live: https://yivanov.com/receipt-maker/

- Receipt: language, payment, number of items, ink fade
- Photo: surface, tilt, skew, lighting, blur, camera shake, noise, resolution, JPEG quality
- Presets: clean scan, good photo, bad photo

All shops, addresses and tax numbers are made up.

## Run locally

Plain HTML + JS, no build step:

```bash
python3 -m http.server
```

Then open http://localhost:8000.

## License

Apache-2.0
