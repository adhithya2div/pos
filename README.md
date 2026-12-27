# Fresh POS

Fresh POS is a browser-based point-of-sale system for Ishwariya Flour Mill. Staff can sell products and services, track stock, print receipts, and review sales in Indian rupees (₹).

## Features

| Page | What you can do |
| --- | --- |
| [Billing](index.html) | Search the catalog, adjust quantities, apply a rupee discount, and save or print an invoice. |
| [Inventory](products.html) | Add products or services, assign categories and images, enable stock tracking per item, and configure invoice numbering. |
| [Reports](report.html) | Filter sales by date, compare items and categories, view charts, export CSV files, and reprint bills. |

Checkout records cash, UPI/card, or split cash and UPI payments. Payment collection happens separately. Supported units include kilograms, grams, litres, packets, and pieces.

## Run a local demo

You need Git, Python 3, and a modern browser. The frontend uses HTML, CSS, and vanilla JavaScript with no build step. Report charts load Chart.js from a CDN.

1. Clone the repository.

   ```sh
   git clone https://github.com/adhithya2div/pos.git
   cd pos
   ```

2. **Before opening the app**, edit [app.js](app.js) in your local copy. The repository includes a Google Apps Script URL. Pages read from that endpoint on load, and edits or test sales can write to it. To keep demo data local, replace the existing URL declaration with this line.

   ```js
   const GOOGLE_SCRIPT_URL = "data:application/json,%7B%7D";
   ```

   This returns an empty JSON object for reads and keeps requests inside the browser. It is a demo workaround. The app may still display “Cloud Synced” even though nothing is saved remotely.

3. Start a local server from the repository folder.

   ```sh
   python -m http.server 8000 --bind 127.0.0.1
   ```

   On Windows, use `py` in place of `python` if needed. Open [Fresh POS](http://127.0.0.1:8000/). Press Ctrl+C in the terminal to stop the server.

## Try a sale

1. Open [Inventory](http://127.0.0.1:8000/products.html). Add a sample product called **Ragi Flour** at ₹80 per kg. Enable stock tracking and enter 10 kg.
2. Open [Billing](http://127.0.0.1:8000/), add 2 kg of Ragi Flour, and apply a ₹10 discount at checkout.
3. Select cash and save the bill. The expected total is **₹150**, with **8 kg** remaining in inventory.
4. Open [Reports](http://127.0.0.1:8000/report.html) and check the invoice. You can reprint it from the sales history.

## Storage and Google Sheets sync

The browser stores products, sales, and invoice settings in `localStorage` under `pos_products`, `pos_sales`, and `pos_settings`. Use the same browser profile and address to return to your data. Clearing site data removes the local copy.

For Google Sheets integration, deploy your own Google Apps Script web app and set `GOOGLE_SCRIPT_URL` to its deployment URL. The backend script is separate from this repository. The frontend expects these operations.

| Request | Expected behavior |
| --- | --- |
| GET | Return JSON with `products`, `settings`, and `sales`. Each sale should include a date and an array of line items in `cartItems` or `items`. |
| POST with `action: "syncFullState"` | Store the product list and invoice settings. |
| POST with `action: "saveSale"` | Record the invoice, totals, payment mode, serialized line items in `rawJson`, and updated stock in `updatedProducts`. |

**Sync limitations** — Nonempty cloud product and sales lists can replace local records on page load. Failed writes are logged without an automatic retry queue. Check that sales reached the backend before clearing browser data or switching devices.

## Customize the shop

- Update the receipt header and shop details in both [index.html](index.html) and [report.html](report.html) so new and reprinted bills match.
- Set the invoice prefix and next bill number on the Inventory page. The defaults produce `INV-0001`.
- Edit [style.css](style.css) for presentation and [app.js](app.js) for checkout, inventory, reporting, and sync logic.
