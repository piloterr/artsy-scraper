<p align="center">
  <a href="https://www.piloterr.com?utm_source=github&amp;utm_medium=referral&amp;utm_campaign=artsy-scraper"><img src="images/banner.png" alt="Artsy Scraper API by Piloterr – scrape Artsy data as JSON" width="100%"></a>
</p>

# Artsy Scraper API

[![Discord](https://img.shields.io/badge/Discord-Join%20the%20community-5865F2?logo=discord&logoColor=white)](https://discord.gg/CFj3ph8aHU) [![Get API key](https://img.shields.io/badge/Piloterr-Get%20a%20free%20API%20key-111827)](https://app.piloterr.com/register?utm_source=github&utm_medium=referral&utm_campaign=artsy-scraper) [![API docs](https://img.shields.io/badge/Docs-OpenAPI-0EA5E9)](https://app.piloterr.com/openapi) [![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)

The **Piloterr Artsy Scraper API** lets you extract public data from Artsy as **clean, structured JSON** — no proxies, headless browsers or HTML parsing to maintain. Endpoints available in production:

- **Artsy Ad API** — Read one Artsy artwork by URL: title, artist, price and currency, year, medium, dimensions and image, returned as JSON.
- **Artsy Search API** — Search artworks on Artsy by keyword or listing URL: title, artist, displayed price and currency, year, image and the next page.

Use it for listing monitoring, price benchmarks, stock sourcing or market analytics on second-hand and vehicle marketplaces.

| Endpoint | Path | Credits | What you get |
|---|---|---|---|
| [Artsy Ad API](#artsy-ad-api) | `/v2/artsy/ad` | 200 | Read one Artsy artwork by URL |
| [Artsy Search API](#artsy-search-api) | `/v2/artsy/search` | 200 | Search artworks on Artsy by keyword or listing URL |

## Table of contents

- [How it works](#how-it-works)
- [Artsy Ad API](#artsy-ad-api)
- [Artsy Search API](#artsy-search-api)
- [Code examples in other languages](#code-examples-in-other-languages)
- [Practical use cases](#practical-use-cases)
- [Why Piloterr?](#why-piloterr)
- [FAQ](#faq)
- [Official SDKs](#official-sdks)
- [Related scrapers](#related-scrapers)
- [Support](#support)

## How it works

1. **Create a free Piloterr account** and copy your API key from the [dashboard](https://app.piloterr.com/register?utm_source=github&utm_medium=referral&utm_campaign=artsy-scraper).
2. **Send a `GET` (or `POST`) request** to `https://api.piloterr.com/v2/...` with the header `x-api-key: YOUR_API_KEY`.
3. **Receive structured JSON** — Piloterr handles rendering, proxies, retries and parsing.

```bash
export PILOTERR_API_KEY="your-api-key"
pip install requests        # Python
# TypeScript: Node.js 18+ (native fetch), run with `npx tsx file.ts`
```

> Every endpoint accepts both `GET` (query string) and `POST` (JSON body with the same fields).

## Artsy Ad API

Read one Artsy artwork by URL: title, artist, price and currency, year, medium, dimensions and image, returned as JSON.

`GET | POST https://api.piloterr.com/v2/artsy/ad` · **200 credits per request** · [Full reference](https://app.piloterr.com/openapi)

### Request parameters

| Parameter | Type | Required | Description |
|---|---|---|---|
| `query` | string | ✅ | URL of an artsy.net artwork, under /artwork/. |

### Python example

```python
import json
import os
import requests

response = requests.get(
    "https://api.piloterr.com/v2/artsy/ad",
    headers={"x-api-key": os.environ["PILOTERR_API_KEY"]},
    params={
        "query": "https://www.artsy.net/artwork/rosemary-burn-cut-iris",
    },
    timeout=120,
)
response.raise_for_status()
data = response.json()

print(json.dumps(data, indent=2, ensure_ascii=False)[:2000])
```

### TypeScript example

```typescript
type ArtsyAd = {
  id?: string;
  url?: string;
  name?: string;
  year?: number;
  image?: string;
  price?: number;
  artist?: string;
  medium?: string;
  currency?: string;
  artist_url?: string;
  dimensions?: string;
  description?: unknown;
  price_display?: string;
};

const params = new URLSearchParams({
  "query": "https://www.artsy.net/artwork/rosemary-burn-cut-iris",
});

const response = await fetch(`https://api.piloterr.com/v2/artsy/ad?${params}`, {
  headers: { "x-api-key": process.env.PILOTERR_API_KEY! },
});
if (!response.ok) throw new Error(`Piloterr error ${response.status}: ${await response.text()}`);

const data = (await response.json()) as ArtsyAd;

console.log(JSON.stringify(data, null, 2).slice(0, 2000));
```

<details>
<summary><b>POST variant</b></summary>

```http
POST https://api.piloterr.com/v2/artsy/ad
x-api-key: YOUR_API_KEY
Content-Type: application/json

{"query": "https://www.artsy.net/artwork/rosemary-burn-cut-iris"}
```
</details>

### Output example

Example response from the API reference, abridged — real values depend on the page you scrape.

```json
{
  "id": "rosemary-burn-cut-iris",
  "url": "https://www.artsy.net/artwork/rosemary-burn-cut-iris",
  "name": "Cut Iris",
  "year": 2026,
  "image": "https://d32dm0rphc51dk.cloudfront.net/ZFI7gVHa3D_8mRk6wMPJxw/square.jpg",
  "price": 520,
  "artist": "Rosemary Burn",
  "medium": "Oil on Board",
  "currency": "GBP",
  "artist_url": "https://www.artsy.net/artist/rosemary-burn",
  "dimensions": "26 × 31 × 0.2 cm",
  "description": null,
  "price_display": "£520"
}
```

### Response fields

| Field | Type | Description |
|---|---|---|
| `id` | string | Artwork slug taken from the URL. |
| `url` | string | URL of the artwork. |
| `name` | string | Title of the artwork. |
| `year` | integer | Year of the work. |
| `image` | string | URL of the main image. |
| `price` | integer | Listed price as a number. |
| `artist` | string | Name of the artist. |
| `medium` | string | Technique or material. |
| `currency` | string | GBP, EUR or USD. |
| `artist_url` | string | Artist page on Artsy. |
| `dimensions` | string | Size in centimetres. |
| `description` | null | Not filled at present (null). |
| `price_display` | string | Price as shown on the page. |

## Artsy Search API

Search artworks on Artsy by keyword or listing URL: title, artist, displayed price and currency, year, image and the next page.

`GET | POST https://api.piloterr.com/v2/artsy/search` · **200 credits per request** · [Full reference](https://app.piloterr.com/openapi)

### Request parameters

| Parameter | Type | Required | Description |
|---|---|---|---|
| `query` | string | ✅ | A keyword, or the URL of a listing of artworks on artsy.net. An artwork URL is not accepted. |

### Python example

```python
import json
import os
import requests

response = requests.get(
    "https://api.piloterr.com/v2/artsy/search",
    headers={"x-api-key": os.environ["PILOTERR_API_KEY"]},
    params={
        "query": "banksy",
    },
    timeout=120,
)
response.raise_for_status()
data = response.json()

print(json.dumps(data, indent=2, ensure_ascii=False)[:2000])
```

### TypeScript example

```typescript
type ArtsySearch = {
  results?: {
    id?: string;
    url?: string;
    name?: string;
    year?: number;
    image?: string;
    price?: number;
    artist?: string;
    currency?: string;
    price_display?: string;
  }[];
  pagination?: {
    next?: string;
    page?: number;
    per_page?: number;
    total_pages?: number;
    total_results?: number;
  };
};

const params = new URLSearchParams({
  "query": "banksy",
});

const response = await fetch(`https://api.piloterr.com/v2/artsy/search?${params}`, {
  headers: { "x-api-key": process.env.PILOTERR_API_KEY! },
});
if (!response.ok) throw new Error(`Piloterr error ${response.status}: ${await response.text()}`);

const data = (await response.json()) as ArtsySearch;

console.log(JSON.stringify(data, null, 2).slice(0, 2000));
```

<details>
<summary><b>POST variant</b></summary>

```http
POST https://api.piloterr.com/v2/artsy/search
x-api-key: YOUR_API_KEY
Content-Type: application/json

{"query": "banksy"}
```
</details>

### Output example

Example response from the API reference, abridged — real values depend on the page you scrape.

```json
{
  "results": [
    {
      "id": "banksy-bomb-love-96",
      "url": "https://www.artsy.net/artwork/banksy-bomb-love-96",
      "name": "Bomb Love",
      "year": 2003,
      "image": "https://d32dm0rphc51dk.cloudfront.net/L9ZvhEcKqAN6x3bQTiBaNw/larger.jpg",
      "price": 20200,
      "artist": "Banksy",
      "currency": "EUR",
      "price_display": "€20,200"
    },
    {
      "id": "banksy-dumbo-11",
      "url": "https://www.artsy.net/artwork/banksy-dumbo-11",
      "name": "Dumbo",
      "year": 2014,
      "image": "https://d32dm0rphc51dk.cloudfront.net/nhSWDFHo91qUIbmeTBIJ-A/larger.jpg",
      "price": null,
      "artist": "Banksy",
      "currency": null,
      "price_display": "Price on request"
    }
  ],
  "pagination": {
    "next": "https://www.artsy.net/search?page=2&term=banksy",
    "page": 1,
    "per_page": 30,
    "total_pages": 100,
    "total_results": 6607
  }
}
```

### Response fields

| Field | Type | Description |
|---|---|---|
| `results[]` | object[] | Artworks of the page: id, name, url, artist, price, price_display, currency, year and image. |
| `results[].id` | string |  |
| `results[].url` | string |  |
| `results[].name` | string |  |
| `results[].year` | integer |  |
| `results[].image` | string |  |
| `results[].price` | integer |  |
| `results[].artist` | string |  |
| `results[].currency` | string |  |
| `results[].price_display` | string |  |
| `pagination` | object | page, per_page (artworks returned), total_results, total_pages and next (URL of the next page, or null). |
| `pagination.next` | string |  |
| `pagination.page` | integer |  |
| `pagination.per_page` | integer |  |
| `pagination.total_pages` | integer |  |
| `pagination.total_results` | integer |  |

## Code examples in other languages

Ready-to-run examples live in the [`examples/`](examples) folder. Each one reads your key from the `PILOTERR_API_KEY` environment variable.

| Language | Ad | Search |
|---|---|---|
| cURL (Bash) | [`ad`](examples/curl/ad.sh) | [`search`](examples/curl/search.sh) |
| PHP | [`ad`](examples/php/ad.php) | [`search`](examples/php/search.php) |
| C# | [`ad`](examples/csharp/Ad.cs) | [`search`](examples/csharp/Search.cs) |
| Go | [`ad`](examples/go/ad.go) | [`search`](examples/go/search.go) |
| Java | [`ad`](examples/java/AdExample.java) | [`search`](examples/java/SearchExample.java) |
| Ruby | [`ad`](examples/ruby/ad.rb) | [`search`](examples/ruby/search.rb) |
| Node.js | [`ad`](examples/nodejs/ad.mjs) | [`search`](examples/nodejs/search.mjs) |

## Practical use cases

- **Listing monitoring** — Get alerted when new ads matching your criteria are published.
- **Price benchmarks** — Compute market prices per model, category or location.
- **Sourcing** — Find stock, vehicles, parts or equipment faster than manual browsing.
- **Market analytics** — Measure supply, turnover and pricing trends over time.
- **Data products** — Feed valuation models and dashboards with structured listings.

## Why Piloterr?

- **No infrastructure** — no proxies, headless browsers or CAPTCHA solving to run yourself.
- **Structured JSON** — stable, documented fields instead of brittle HTML selectors.
- **Pay per request** — transparent credit cost per endpoint, failed requests are retried for you.
- **One API key, hundreds of sources** — Artsy plus many other e-commerce, search and company data endpoints in the [Piloterr library](https://www.piloterr.com/library?utm_source=github&utm_medium=referral&utm_campaign=artsy-scraper).
- **Any language** — plain HTTPS + JSON, with examples for Python, TypeScript, cURL, PHP, C#, Go, Java, Ruby and Node.js.
- **Run it over a list** — [Piloterr Dataflow](https://github.com/piloterr/dataflow) calls this API for every row of a CSV or a list, once or on a schedule, and returns the results as a file, an alert or a webhook.

## FAQ

### Is it legal to scrape Artsy?

Collecting publicly available data is generally allowed in many jurisdictions, but rules depend on your country, the data you collect and how you use it. Avoid personal data unless you have a lawful basis, respect the website's terms where they apply, and get legal advice for your specific use case. This is not legal advice.

### Do I need proxies or a headless browser?

No. Piloterr handles rendering, proxy rotation and retries on its side. You only send an HTTPS request with your `x-api-key` header and receive JSON.

### How much does a request cost?

Credits per call: `/v2/artsy/ad` **200**, `/v2/artsy/search` **200**. See the [Piloterr website](https://www.piloterr.com?utm_source=github&utm_medium=referral&utm_campaign=artsy-scraper) for plans.

### What data does the Artsy API return?

Each endpoint returns structured JSON: **Artsy Ad** — `id`, `url`, `name`, `year`, `image`, `price`; **Artsy Search** — `results[]`, `results[].id`, `results[].url`, `results[].name`, `results[].year`, `results[].image`.

### Which languages are supported?

Any language that can make an HTTP request. This README shows Python and TypeScript; the [`examples/`](examples) folder contains cURL, PHP, C#, Go, Java, Ruby and Node.js.

## Official SDKs

Use Piloterr from your own language with a typed client:

| SDK | Package | Install |
| --- | --- | --- |
| Node.js | [`@piloterr/sdk`](https://www.npmjs.com/package/@piloterr/sdk) | `npm install @piloterr/sdk` |
| Python | [`piloterr`](https://pypi.org/project/piloterr/) | `pip install piloterr` |
| Go | [`piloterr-go`](https://pkg.go.dev/github.com/piloterr/piloterr-go) | `go get github.com/piloterr/piloterr-go` |
| .NET | [`Piloterr`](https://www.nuget.org/packages/Piloterr) | `dotnet add package Piloterr` |
| Ruby | [`piloterr`](https://rubygems.org/gems/piloterr) | `gem install piloterr` |
| PHP | [`piloterr/sdk`](https://packagist.org/packages/piloterr/sdk) | `composer require piloterr/sdk` |
| Java | [`piloterr-java`](https://github.com/piloterr/piloterr-java) | build from source, see its README |
| CLI | [`@piloterr/cli`](https://www.npmjs.com/package/@piloterr/cli) | `npm install -g @piloterr/cli` |
| MCP server | [`@piloterr/mcp`](https://www.npmjs.com/package/@piloterr/mcp) | `npx -y @piloterr/mcp` |

## Related scrapers

- [Agriaffaires Scraper API](https://github.com/piloterr/agriaffaires-scraper)
- [AllKeyShop Scraper API](https://github.com/piloterr/allkeyshop-scraper)
- [Amber Scraper API](https://github.com/piloterr/amberstudent-scraper)
- [Aqar Scraper API](https://github.com/piloterr/aqar-scraper)
- [Arabam Scraper API](https://github.com/piloterr/arabam-scraper)
- [Artnet Scraper API](https://github.com/piloterr/artnet-scraper)
- [All Piloterr scrapers on GitHub](https://github.com/piloterr)

## Support

- 💬 Join the [Piloterr Discord](https://discord.gg/CFj3ph8aHU) to ask questions and share what you build.
- 📚 Browse the [API reference (OpenAPI)](https://app.piloterr.com/openapi) and the [Piloterr library](https://www.piloterr.com/library?utm_source=github&utm_medium=referral&utm_campaign=artsy-scraper).
- 🔑 [Get your API key](https://app.piloterr.com/register?utm_source=github&utm_medium=referral&utm_campaign=artsy-scraper).

---

<p align="center">
  <a href="https://www.piloterr.com?utm_source=github&amp;utm_medium=referral&amp;utm_campaign=artsy-scraper">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="images/logo-dark.svg">
      <img src="images/logo.svg" alt="Piloterr" height="32">
    </picture>
  </a>
  <br>
  <sub>Built by <a href="https://www.piloterr.com?utm_source=github&amp;utm_medium=referral&amp;utm_campaign=artsy-scraper">Piloterr</a> — web scraping APIs for e-commerce, search, real estate and more, one API key.</sub>
</p>

<sub>Artsy is a trademark of its respective owner. This repository is not affiliated with or endorsed by Artsy. Examples are released under the MIT license.</sub>
