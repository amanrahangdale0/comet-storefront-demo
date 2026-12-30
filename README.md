# Comet Storefront Demo

<img src="frontend/brand.png" width="52" height="52" alt="">

[Live demo](https://comet-storefront-demo.vercel.app) · [Portfolio entry](https://amanrahangdale.vercel.app/comet/)

A portfolio storefront for browsing a sample sneaker catalog and trying an anonymous checkout. It does not take payments, collect personal information, send email, or fulfill orders.

## Run locally

```bash
npm install
npm start
```

Open http://localhost:3000. Express serves the storefront and the optional read-only catalog API.

## Project structure

- `frontend/` contains the storefront, sample receipt, and local assets.
- `backend/` contains the local Express server and catalog API.
- Vercel serves the static frontend directly. The demo checkout runs entirely in the browser.


## Rights

This repository is available for portfolio review. See [NOTICE](NOTICE) for attribution and rights.
