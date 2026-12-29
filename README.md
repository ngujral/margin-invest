# Margin Invest

Enter your yearly salary and monthly expenses. Margin Invest estimates your take-home pay in Ontario, Alberta or British Columbia, shows what's left over each month, and projects what that leftover could grow to in 5, 10 and 20 years if invested at the S&P 500's 10-year return in Canadian dollars.

## What it calculates

- 2026 federal income tax
- 2026 provincial income tax: Ontario (with surtax and the Ontario Health Premium), Alberta, or British Columbia (with the B.C. tax reduction credit)
- CPP and CPP2, and EI
- Monthly leftover = take-home pay − expenses
- Future value of investing the leftover at the end of each month, compounded monthly

Default return: **15.5%**, the 10-year annualized total return of an unhedged S&P 500 index fund in CAD (iShares XUS) as of late November 2026. Presets for 10% and 6.5% are included.

Estimates only, not tax or financial advice. Past returns don't guarantee future ones.

## Tech

A single static page (`public/index.html`), served by a Cloudflare Worker with static assets (`wrangler.jsonc`): plain HTML, CSS and JavaScript, no build step and no dependencies other than Google Fonts. Inputs are saved in the browser's localStorage.

## Deploy on Cloudflare Pages

Deployed as a Cloudflare Worker connected to this repo. `wrangler.jsonc` tells it to serve the files in `public/`. Every push to `main` redeploys automatically. Custom domains: `margininvest.ca` and `www.margininvest.ca`.

## Updating for a new tax year

Federal figures, CPP/CPP2 and EI live in the `tax()` function in `public/index.html`. Provincial brackets and basic personal amounts live in the `PROV` table just above it (Ontario surtax/Health Premium and the B.C. tax reduction credit are in `tax()`). Note: B.C. froze its brackets and credits at 2026 levels for 2027–2030.

Live at **https://margininvest.ca**
