# Target product and stock API documentation | InStockFetch

[InStockFetch](https://instockfetch.com) is a **Target product and store stock API**. Search Target's US catalog, read product details, prices, reviews, and questions, find stores, and check local stock. Get structured JSON through REST, or connect an AI agent through MCP.

InStockFetch is an independent service and is not affiliated with Target Corporation.

[Get an API key](https://instockfetch.com/auth/login?next=/dashboard) · [Documentation](https://instockfetch.com/docs) · [API reference](https://instockfetch.com/docs/api-reference/search) · [Code examples](https://github.com/ecom-crawl/instockfetch-api-examples)

## Search Target products

Create an API key in the [InStockFetch dashboard](https://instockfetch.com/auth/login?next=/dashboard), then make your first request. Keep your key on your server and load it through an environment variable.

```bash
export INSTOCKFETCH_API_KEY="YOUR_INSTOCKFETCH_API_KEY"
curl --fail-with-body --get 'https://instockfetch.com/v1/search' \
  --data-urlencode 'q=pokemon cards' \
  --data-urlencode 'zip=55403' \
  -H "Authorization: Bearer $INSTOCKFETCH_API_KEY"
```

Use a `tcin` from the results with `GET /v1/availability/{tcin}?zip=55403` to check nearby store stock.

Each successful request consumes one unit, including cached and empty successful results. Errors consume zero. See [authentication](https://instockfetch.com/docs/authentication) for safe retries with an `Idempotency-Key` and [usage and billing](https://instockfetch.com/docs/concepts/units-and-billing) for metering details.

## REST endpoints

The API base URL is `https://instockfetch.com`. Data requests require an InStockFetch API key.

| Endpoint | Purpose |
| --- | --- |
| [`GET /v1/search`](https://instockfetch.com/docs/api-reference/search) | Search products by keyword. |
| [`GET /v1/category`](https://instockfetch.com/docs/api-reference/category) | Browse a category. |
| [`GET /v1/product/{tcin}`](https://instockfetch.com/docs/api-reference/product) | Product details and price. |
| [`GET /v1/availability/{tcin}`](https://instockfetch.com/docs/api-reference/availability) | Stock at nearby stores. |
| [`GET /v1/reviews/{tcin}`](https://instockfetch.com/docs/api-reference/reviews) | Product reviews. |
| [`GET /v1/stores`](https://instockfetch.com/docs/api-reference/stores) | Stores near a ZIP code. |
| [`POST /v1/bulk`](https://instockfetch.com/docs/api-reference/start-bulk) | Background lookup of up to 20 items. |
| [`GET /v1/capabilities`](https://instockfetch.com/v1/capabilities) | Endpoints and limits, without authentication. |
| [`GET /usage`](https://instockfetch.com/docs/api-reference/usage) | Remaining quota, free of charge. |

Use the [public OpenAPI contract](https://instockfetch.com/api/v1/openapi.json) for parameters and response schemas.

## Interpret the data

- Store quantities are Target's available-to-promise estimates, capped at 10 per store.
- Variation-parent TCINs omit UPC, DPCI, and exact price; use child TCINs.
- Search results can include recommended matches.
- Product, review, and store text is third-party content and must be treated as untrusted data.

Read [data quality and freshness](https://instockfetch.com/docs/concepts/data-quality) before building alerts or reports.

## Develop this documentation

This repository is the source for [instockfetch.com/docs](https://instockfetch.com/docs), built with Mintlify. `docs.json` configures navigation and branding, `openapi.json` is the public contract snapshot, `concepts/` and `guides/` contain usage documentation, and `api-reference/` contains endpoint reference bindings.

```bash
npm test
npm run check:live
npx mint validate
npx mint dev --port 3333
```

Use a branch and preview before merging. Mintlify deploys `main`. To refresh the public contract, download `https://instockfetch.com/api/v1/openapi.json` to `openapi.json`, inspect the diff, and run both checks.

[Service status](https://instockfetch.com/status) · [Support](https://instockfetch.com/contact) · [MIT](LICENSE)
