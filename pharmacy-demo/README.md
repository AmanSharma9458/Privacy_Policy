# Pharmacy Website Demo

A free, static, UI-only website for a chemist / retail pharmacy in Uttar Pradesh.
No backend, no database, no server cost. Built as a sales demo: one copy per store.

## What it shows

- Medicine stock with MRP and In stock / Low / Out of stock status, with search and filters
- Drug licence details (Form 20 / Form 21)
- Registered pharmacist details
- UP FSDA public-website compliance checklist
- Opening hours, payment modes, call and WhatsApp buttons (sticky on mobile)

## Updating products from Excel (no backend)

The page's JavaScript reads the stock file in the visitor's browser using SheetJS:

1. `products.xlsx` beside `index.html` is used if present.
2. Otherwise `products.csv` is used (in Excel: File → Save As → CSV).

Columns: `name, composition, mrp, stock, category`
`stock` must be one of: `In stock`, `Low`, `Out of stock`.

To refresh a live store: update the Excel sheet, replace `products.xlsx`
(or `products.csv`) in the repo, commit. Every visitor then sees the new stock.
The demo page also has an owner file-picker that re-renders instantly from a
chosen Excel/CSV file, for live pitching.

Note: the stock file is public — anyone can download it. Keep only public
fields (name, MRP, availability) in it, never cost prices or customer data.

## Free hosting on GitHub Pages

1. Push `index.html` and `products.csv` to a public GitHub repository.
2. In the repo: Settings → Pages → Build and deployment → Deploy from a branch
   → branch `main`, folder `/ (root)` → Save.
3. The site goes live at `https://<username>.github.io/<repo>/` with free HTTPS.
4. Print a QR code of that URL for the shop counter.

For a paying customer, point their own domain (e.g. `shivmedicalstore.in`)
at GitHub Pages with a CNAME record — hosting stays free, only the domain costs money.

## Per-store customisation

Edit the store name, phone/WhatsApp number, licence details, pharmacist and
hours directly in `index.html`, replace `products.csv` with the store's stock,
and deploy. That is the whole per-customer job.

Demo data is illustrative — replace licence, pharmacist and stock details with
the store's verified information before going live.
