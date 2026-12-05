<p align="center">
  <a href="https://www.pricebell.dev"><img src="https://raw.githubusercontent.com/pricebelldev/.github/main/profile/banner.png" alt="PriceBell – Google Shopping Price Tracker API prices, sellers and alerts in 33 countries" width="100%"></a>
</p>

<p align="center">

[![Website](https://img.shields.io/badge/Website-pricebell.dev-111827)](https://www.pricebell.dev) [![Get API key](https://img.shields.io/badge/Get%20an%20API%20key-111827)](https://www.pricebell.dev/signup) [![API docs](https://img.shields.io/badge/Docs-API%20reference-0EA5E9)](https://www.pricebell.dev/docs)

</p>

**PriceBell** tracks **Google Shopping prices** in 33 countries: add a product to your watchlist, PriceBell checks it on schedule, keeps every check as price history, lists who sells it and for how much, compares its price from one country to another and emails you when the price drops or reaches your target. Everything in the app is available through a REST API and an MCP server.

### Why PriceBell?

- **A watchlist that runs on its own** — each product is checked on schedule, from every 5 minutes to every 24 hours depending on the plan.
- **33 Google Shopping countries** — from the US, the UK and the euro area to Canada, Brazil, India, Australia and the UAE, each priced in its own currency.
- **Every seller at once** — the offers of a product as sold new, cheapest first, with struck-through prices and the median price.
- **Compare countries** — track the same product in several countries and see where it's cheapest, converted at the day's reference rates.
- **Price history for any product ID** — read every price PriceBell has seen, free and without tracking the product.
- **Pay for what you check** — each price check costs 1 credit (about 30 credits a month for a product checked daily) and failed checks are refunded. Free for 5 products.
- **Copy-paste examples** — Python and TypeScript in each README, 7 more languages in `examples/`.

```bash
curl -G https://www.pricebell.dev/api/v1/search \
  -H "Authorization: Bearer $PRICEBELL_API_KEY" \
  --data-urlencode "query=airpods pro 2" \
  --data-urlencode "marketplace=us"
```

### Official SDKs

Use PriceBell from your own language with a typed client:

| SDK | Package | Install |
| --- | --- | --- |
| Node.js | [`@pricebell/sdk`](https://www.npmjs.com/package/@pricebell/sdk) | `npm install @pricebell/sdk` |
| Python | [`pricebell`](https://pypi.org/project/pricebell/) | `pip install pricebell` |
| Go | [`pricebell-go`](https://pkg.go.dev/github.com/pricebelldev/pricebell-go) | `go get github.com/pricebelldev/pricebell-go` |
| Ruby | [`pricebell`](https://rubygems.org/gems/pricebell) | `gem install pricebell` |
| PHP | [`pricebell/sdk`](https://packagist.org/packages/pricebell/sdk) | `composer require pricebell/sdk` |
| Java | [`pricebell-java`](https://github.com/pricebelldev/pricebell-java) | build from source, see its README |
| CLI | [`@pricebell/cli`](https://www.npmjs.com/package/@pricebell/cli) | `npm install -g @pricebell/cli` |
| MCP server | [`@pricebell/mcp`](https://www.npmjs.com/package/@pricebell/mcp) | `npx -y @pricebell/mcp` |

### Repositories

- [**Google Shopping Price Alerts API**](https://github.com/pricebelldev/google-shopping-price-alerts-api) — Get an email when a Google Shopping price drops or reaches your target
- [**Google Shopping Price Comparison API**](https://github.com/pricebelldev/google-shopping-price-comparison-api) — Compare a product's price across Google Shopping countries
- [**Google Shopping Price History API**](https://github.com/pricebelldev/google-shopping-price-history-api) — Every price PriceBell read for a product, with lowest, highest and average
- [**Google Shopping Price Tracker API**](https://github.com/pricebelldev/google-shopping-price-tracker-api) — A watchlist of Google Shopping products, checked on schedule
- [**Google Shopping Search API**](https://github.com/pricebelldev/google-shopping-search-api) — Find the product ID of any Google Shopping product by keyword
- [**Google Shopping Sellers API**](https://github.com/pricebelldev/google-shopping-sellers-api) — Every seller of a product on Google Shopping, cheapest first

### Tools

[MCP server](https://www.pricebell.dev/api/mcp) · [API docs](https://www.pricebell.dev/docs) · [OpenAPI](https://www.pricebell.dev/openapi.json)

---

📚 [API reference](https://www.pricebell.dev/docs) · 🔑 [Get your API key](https://www.pricebell.dev/signup) · 🌐 [www.pricebell.dev](https://www.pricebell.dev)
