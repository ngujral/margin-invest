# Margin Invest

Enter your yearly salary and monthly expenses. Margin Invest estimates your Ontario take-home pay, shows what's left over each month, and projects what that leftover could grow to in 5, 10 and 20 years if invested at the S&P 500's 10-year return in Canadian dollars.

## What it calculates

- 2026 federal and Ontario income tax (including the Ontario surtax)
- Ontario Health Premium
- CPP and CPP2, and EI
- Monthly leftover = take-home pay − expenses
- Future value of investing the leftover at the end of each month, compounded monthly

Default return: **15.5%**, the 10-year annualized total return of an unhedged S&P 500 index fund in CAD (iShares XUS) as of late November 2026. Presets for 10% and 6.5% are included.

Estimates only, not tax or financial advice. Past returns don't guarantee future ones.

## Tech

A single static page (`index.html`): plain HTML, CSS and JavaScript, no build step and no dependencies other than Google Fonts. Inputs are saved in the browser's localStorage.

## Deploy on Cloudflare Pages

1. Workers & Pages → Create → Pages → Connect to Git → select `margin-invest`.
2. Framework preset: **None**. Build command: *(leave blank)*. Build output directory: `/`.
3. Save and deploy. Every push to `main` redeploys automatically.

## Updating for a new tax year

All tax figures live in the `tax()` function in `index.html`: federal and Ontario brackets, basic personal amounts, Ontario surtax thresholds, CPP/CPP2 limits and EI maximums.

Live at **https://margininvest.ca**
