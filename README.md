<p align="center">
  <a href="https://www.piloterr.com?utm_source=github&amp;utm_medium=referral&amp;utm_campaign=reklama5-scraper"><img src="images/banner.png" alt="Reklama5 Scraper API by Piloterr – scrape Reklama5 data as JSON" width="100%"></a>
</p>

# Reklama5 Scraper API

[![Discord](https://img.shields.io/badge/Discord-Join%20the%20community-5865F2?logo=discord&logoColor=white)](https://discord.gg/CFj3ph8aHU) [![Get API key](https://img.shields.io/badge/Piloterr-Get%20a%20free%20API%20key-111827)](https://app.piloterr.com/register?utm_source=github&utm_medium=referral&utm_campaign=reklama5-scraper) [![API docs](https://img.shields.io/badge/Docs-OpenAPI-0EA5E9)](https://app.piloterr.com/openapi) [![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)

The **Piloterr Reklama5 Scraper API** lets you extract public data from Reklama5 as **clean, structured JSON** — no proxies, headless browsers or HTML parsing to maintain. Endpoints available in production:

- **Reklama5 Ad API** — Read one Reklama5.mk ad as JSON: title, price, location, date, description, photos, categories, attributes and seller name.
- **Reklama5 Search API** — Search Reklama5.mk classifieds by keyword or search URL: title, price, location, category, date and image of each ad, with paging.

Use it for listing monitoring, price benchmarks, stock sourcing or market analytics on second-hand and vehicle marketplaces.

| Endpoint | Path | Credits | What you get |
|---|---|---|---|
| [Reklama5 Ad API](#reklama5-ad-api) | `/v2/reklama5/ad` | 200 | Read one Reklama5.mk ad as JSON |
| [Reklama5 Search API](#reklama5-search-api) | `/v2/reklama5/search` | 200 | Search Reklama5.mk classifieds by keyword or search URL |

## Table of contents

- [How it works](#how-it-works)
- [Reklama5 Ad API](#reklama5-ad-api)
- [Reklama5 Search API](#reklama5-search-api)
- [Code examples in other languages](#code-examples-in-other-languages)
- [Practical use cases](#practical-use-cases)
- [Why Piloterr?](#why-piloterr)
- [FAQ](#faq)
- [Official SDKs](#official-sdks)
- [Related scrapers](#related-scrapers)
- [Support](#support)

## How it works

1. **Create a free Piloterr account** and copy your API key from the [dashboard](https://app.piloterr.com/register?utm_source=github&utm_medium=referral&utm_campaign=reklama5-scraper).
2. **Send a `GET` (or `POST`) request** to `https://api.piloterr.com/v2/...` with the header `x-api-key: YOUR_API_KEY`.
3. **Receive structured JSON** — Piloterr handles rendering, proxies, retries and parsing.

```bash
export PILOTERR_API_KEY="your-api-key"
pip install requests        # Python
# TypeScript: Node.js 18+ (native fetch), run with `npx tsx file.ts`
```

> Every endpoint accepts both `GET` (query string) and `POST` (JSON body with the same fields).

## Reklama5 Ad API

Read one Reklama5.mk ad as JSON: title, price, location, date, description, photos, categories, attributes and seller name.

`GET | POST https://api.piloterr.com/v2/reklama5/ad` · **200 credits per request** · [Full reference](https://app.piloterr.com/openapi)

### Request parameters

| Parameter | Type | Required | Description |
|---|---|---|---|
| `query` | string | ✅ | URL of an ad on reklama5.mk (`/AdDetails?ad=` followed by the ad number). |

### Python example

```python
import json
import os
import requests

response = requests.get(
    "https://api.piloterr.com/v2/reklama5/ad",
    headers={"x-api-key": os.environ["PILOTERR_API_KEY"]},
    params={
        "query": "https://reklama5.mk/AdDetails?ad=5920306",
    },
    timeout=120,
)
response.raise_for_status()
data = response.json()

print(json.dumps(data, indent=2, ensure_ascii=False)[:2000])
```

### TypeScript example

```typescript
type Reklama5Ad = {
  id?: string;
  url?: string;
  name?: string;
  image?: string;
  price?: number;
  images?: string[];
  category?: string;
  location?: string;
  posted_at?: string;
  attributes?: {
    name?: string;
    value?: string;
  }[];
  categories?: string[];
  description?: string;
  seller_name?: unknown;
  price_display?: string;
};

const params = new URLSearchParams({
  "query": "https://reklama5.mk/AdDetails?ad=5920306",
});

const response = await fetch(`https://api.piloterr.com/v2/reklama5/ad?${params}`, {
  headers: { "x-api-key": process.env.PILOTERR_API_KEY! },
});
if (!response.ok) throw new Error(`Piloterr error ${response.status}: ${await response.text()}`);

const data = (await response.json()) as Reklama5Ad;

console.log(JSON.stringify(data, null, 2).slice(0, 2000));
```

<details>
<summary><b>POST variant</b></summary>

```http
POST https://api.piloterr.com/v2/reklama5/ad
x-api-key: YOUR_API_KEY
Content-Type: application/json

{"query": "https://reklama5.mk/AdDetails?ad=5920306"}
```
</details>

### Output example

Example response from the API reference, abridged — real values depend on the page you scrape.

```json
{
  "id": "5920306",
  "url": "https://reklama5.mk/AdDetails?ad=5920306",
  "name": "Се издава стан во Џевахир, Аеродром / apartment for rent",
  "image": "https://reklama5.mk/photos/xbig/6a7a651e-a888-4d5d-a7f8-3820a8c99331.jpg",
  "price": 600,
  "images": [
    "https://reklama5.mk/photos/xbig/6a7a651e-a888-4d5d-a7f8-3820a8c99331.jpg",
    "https://reklama5.mk/photos/xbig/9bcbc989-0ebe-4c01-b339-1509c0ce3f88.jpg"
  ],
  "category": "Станови",
  "location": "Аеродром / Скопје",
  "posted_at": "2026-12-05",
  "attributes": [
    {
      "name": "Површина (m²)",
      "value": "62 m²"
    },
    {
      "name": "Број на соби",
      "value": "3"
    }
  ],
  "categories": [
    "Недвижности",
    "Станови"
  ],
  "description": "Се издава наместен стан во Џевахир, Аеродром.\nПовршина 62 м2\nДневна со кујна, две спални, бања, поврзани со ходник.\nСе наоѓа на 18 кат, и…",
  "seller_name": null,
  "price_display": "600 €"
}
```

### Response fields

| Field | Type | Description |
|---|---|---|
| `id` | string | Ad number. |
| `url` | string | Ad URL. |
| `name` | string | Ad title. |
| `image` | string | First photo. |
| `price` | integer | Price as a number. |
| `images` | string[] | Photo links. |
| `category` | string | Last category of the path. |
| `location` | string | Place shown on the ad. |
| `posted_at` | string | Publication date, YYYY-MM-DD. |
| `attributes[]` | object[] | Features of the ad, each with name and value. |
| `attributes[].name` | string |  |
| `attributes[].value` | string |  |
| `categories` | string[] | Category path. |
| `description` | string | Ad text. |
| `seller_name` | null | Seller name shown on the ad. |
| `price_display` | string | Price as written on the ad. |

## Reklama5 Search API

Search Reklama5.mk classifieds by keyword or search URL: title, price, location, category, date and image of each ad, with paging.

`GET | POST https://api.piloterr.com/v2/reklama5/search` · **200 credits per request** · [Full reference](https://app.piloterr.com/openapi)

### Request parameters

| Parameter | Type | Required | Description |
|---|---|---|---|
| `query` | string | ✅ | A keyword, or a reklama5.mk search URL. A URL keeps its category, filters and page. |

### Python example

```python
import json
import os
import requests

response = requests.get(
    "https://api.piloterr.com/v2/reklama5/search",
    headers={"x-api-key": os.environ["PILOTERR_API_KEY"]},
    params={
        "query": "\u0441\u0442\u0430\u043d",
    },
    timeout=120,
)
response.raise_for_status()
data = response.json()

print(json.dumps(data, indent=2, ensure_ascii=False)[:2000])
```

### TypeScript example

```typescript
type Reklama5Search = {
  results?: {
    id?: string;
    url?: string;
    name?: string;
    image?: string;
    price?: number;
    category?: string;
    location?: string;
    promoted?: boolean;
    posted_at?: string;
    description?: string;
    price_display?: string;
  }[];
  pagination?: {
    next?: string;
    page?: number;
    per_page?: number;
    total_pages?: unknown;
    total_results?: number;
  };
};

const params = new URLSearchParams({
  "query": "\u0441\u0442\u0430\u043d",
});

const response = await fetch(`https://api.piloterr.com/v2/reklama5/search?${params}`, {
  headers: { "x-api-key": process.env.PILOTERR_API_KEY! },
});
if (!response.ok) throw new Error(`Piloterr error ${response.status}: ${await response.text()}`);

const data = (await response.json()) as Reklama5Search;

console.log(JSON.stringify(data, null, 2).slice(0, 2000));
```

<details>
<summary><b>POST variant</b></summary>

```http
POST https://api.piloterr.com/v2/reklama5/search
x-api-key: YOUR_API_KEY
Content-Type: application/json

{"query": "стан"}
```
</details>

### Output example

Example response from the API reference, abridged — real values depend on the page you scrape.

```json
{
  "results": [
    {
      "id": "5721369",
      "url": "https://reklama5.mk/AdDetails?ad=5721369",
      "name": "Статичен велосипед",
      "image": "https://reklama5.mk/photos/big/71c4ede3-4d0d-4ace-9fff-c6e742b19433.jpg",
      "price": 3000,
      "category": "Фитнес / Вежбање / Справи / Опрема / Собни велосипеди",
      "location": "Кисела Вода / Скопје",
      "promoted": false,
      "posted_at": "2026-12-28",
      "description": "Се продава статичен велосипед ( собен точак ) во добра состојба.",
      "price_display": "3.000 МКД"
    },
    {
      "id": "5940383",
      "url": "https://reklama5.mk/AdDetails?ad=5940383",
      "name": "Velosiped",
      "image": "https://reklama5.mk/photos/big/36b03db1-af75-44c9-bb76-8a44e746f32d.jpg",
      "price": null,
      "category": "Останато",
      "location": "Карпош / Скопје",
      "promoted": false,
      "posted_at": "2026-12-28",
      "description": "Se prodava velosiped DOOK 26\" Bukvalno kako nov",
      "price_display": "По Договор"
    }
  ],
  "pagination": {
    "next": "https://reklama5.mk/Search?q=%d0%b2%d0%b5%d0%bb%d0%be%d1%81%d0%b8%d0%bf%d0%b5%d0%b4&page=2",
    "page": 1,
    "per_page": 40,
    "total_pages": null,
    "total_results": 2664
  }
}
```

### Response fields

| Field | Type | Description |
|---|---|---|
| `results[]` | object[] | Ads of the page: id, name, url, price, price_display, location, posted_at, image, category, description and promoted. |
| `results[].id` | string |  |
| `results[].url` | string |  |
| `results[].name` | string |  |
| `results[].image` | string |  |
| `results[].price` | integer |  |
| `results[].category` | string |  |
| `results[].location` | string |  |
| `results[].promoted` | boolean |  |
| `results[].posted_at` | string |  |
| `results[].description` | string |  |
| `results[].price_display` | string |  |
| `pagination` | object | page, per_page, total_results, total_pages (null) and next (URL of the following page). |
| `pagination.next` | string |  |
| `pagination.page` | integer |  |
| `pagination.per_page` | integer |  |
| `pagination.total_pages` | null |  |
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
- **One API key, hundreds of sources** — Reklama5 plus many other e-commerce, search and company data endpoints in the [Piloterr library](https://www.piloterr.com/library?utm_source=github&utm_medium=referral&utm_campaign=reklama5-scraper).
- **Any language** — plain HTTPS + JSON, with examples for Python, TypeScript, cURL, PHP, C#, Go, Java, Ruby and Node.js.
- **Run it over a list** — [Piloterr Dataflow](https://github.com/piloterr/dataflow) calls this API for every row of a CSV or a list, once or on a schedule, and returns the results as a file, an alert or a webhook.

## FAQ

### Is it legal to scrape Reklama5?

Collecting publicly available data is generally allowed in many jurisdictions, but rules depend on your country, the data you collect and how you use it. Avoid personal data unless you have a lawful basis, respect the website's terms where they apply, and get legal advice for your specific use case. This is not legal advice.

### Do I need proxies or a headless browser?

No. Piloterr handles rendering, proxy rotation and retries on its side. You only send an HTTPS request with your `x-api-key` header and receive JSON.

### How much does a request cost?

Credits per call: `/v2/reklama5/ad` **200**, `/v2/reklama5/search` **200**. See the [Piloterr website](https://www.piloterr.com?utm_source=github&utm_medium=referral&utm_campaign=reklama5-scraper) for plans.

### What data does the Reklama5 API return?

Each endpoint returns structured JSON: **Reklama5 Ad** — `id`, `url`, `name`, `image`, `price`, `images`; **Reklama5 Search** — `results[]`, `results[].id`, `results[].url`, `results[].name`, `results[].image`, `results[].price`.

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
- 📚 Browse the [API reference (OpenAPI)](https://app.piloterr.com/openapi) and the [Piloterr library](https://www.piloterr.com/library?utm_source=github&utm_medium=referral&utm_campaign=reklama5-scraper).
- 🔑 [Get your API key](https://app.piloterr.com/register?utm_source=github&utm_medium=referral&utm_campaign=reklama5-scraper).

---

<p align="center">
  <a href="https://www.piloterr.com?utm_source=github&amp;utm_medium=referral&amp;utm_campaign=reklama5-scraper">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="images/logo-dark.svg">
      <img src="images/logo.svg" alt="Piloterr" height="32">
    </picture>
  </a>
  <br>
  <sub>Built by <a href="https://www.piloterr.com?utm_source=github&amp;utm_medium=referral&amp;utm_campaign=reklama5-scraper">Piloterr</a> — web scraping APIs for e-commerce, search, real estate and more, one API key.</sub>
</p>

<sub>Reklama5 is a trademark of its respective owner. This repository is not affiliated with or endorsed by Reklama5. Examples are released under the MIT license.</sub>
