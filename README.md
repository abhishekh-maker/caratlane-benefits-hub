# CaratLane Sales Benefits Hub

Calculator for Jewellery Consultants: xCLusive Points, Birthday/Anniversary discount, side-by-side comparison, customer summary card, message generator and central usage log.

> GitHub stores the code. The app runs on **Google Apps Script**, and agents use the web-app URL.

## Structure
- `apps-script/` : `Code.gs`, `Index.html`, `appsscript.json` (deployed to Apps Script)
- `docs/` : Sheets backend template and setup guide
- `index.html` : optional launch page for GitHub Pages (edit `APP_URL`)

## Quick start
1. Import `docs/CaratLane_Benefits_Hub_Backend.xlsx` into Google Sheets. Share it with admins only.
2. Extensions > Apps Script. Add `Code.gs`, `Index.html`, and enable manifest `appsscript.json` (Project Settings > Show manifest file).
3. Deploy > New deployment > Web app: Execute as **Me**, access **Anyone within your organisation**.
4. Paste the `/exec` URL into `index.html` (`APP_URL`) and share the link with agents.

## Updating with clasp
```
npm i -g @google/clasp && clasp login
cd apps-script && clasp clone <SCRIPT_ID>   # then keep this folder's files
clasp push
```
Then Deploy > Manage deployments > Edit > New version, to keep the same URL.

## Business rule
1 point = ₹1. Redeemable = MIN(available points, jewellery value, MAX(value × %, floor)). Points and occasion discounts are never combined.

## Security
Keep this repo **private**. Never commit exported logs, because they contain customer mobile numbers.
