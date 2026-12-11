# Solana Trades API

> Query and export historical Solana trades with the Vybe Solana API: SPL and Token-2022 filters for programs, markets, quote mints, wallets and CSV exports.

This is a free demo that showcases the Vybe trades endpoints. Open it in the browser to test and demo them. Nothing to install. The linked docs pages are the Markdown versions.

## What this demo shows
Filter Solana trades by mint, wallet, program, market, or quote mint, then page the rows and export the loaded set as CSV. Programs are labeled, and wallets can match holder names.

- Trade filters: mint, wallet, program, market, and quote mint narrow the query.
- Program labels: program addresses in the rows are matched to known account labels.
- Holder names: wallets in the trades can take a name from that mint's top holders.
- CSV export: the trades loaded for the current filters export as CSV.

## Endpoints this demo calls
- Historical Trades API: `GET /v4/trades`
- Token Details API: `GET /v4/tokens/{mintAddress}`
- Top Token Holders API: `GET /v4/tokens/{mintAddress}/top-holders`
- Labeled Programs API: `GET /v4/programs/labeled-program-accounts`

The demo page is free to use. Historical Trades is on the Free plan, the lowest tier. A free API key starts the first calls. Paid plans raise the rate limit.

## Demo
- [Solana Trades API](https://solana-trades-api.vybenetwork.com/): Free browser demo of the trades endpoints. Filter, page, and export historical trades.

## Docs
- [Fetch Historical Trades](https://docs.vybenetwork.com/docs/fetch-historical-trades.md)
- [Historical Trades API](https://docs.vybenetwork.com/reference/get_trade_data_program_v4.md)
- [Token Details API](https://docs.vybenetwork.com/reference/get_token_details_v4.md)
- [Top Token Holders API](https://docs.vybenetwork.com/reference/get_top_holders_v4.md)
- [Labeled Programs API](https://docs.vybenetwork.com/reference/get_known_program_accounts_v4.md)

Source: https://solana-trades-api.vybenetwork.com/index.md
This file is the markdown version of the demo homepage.
