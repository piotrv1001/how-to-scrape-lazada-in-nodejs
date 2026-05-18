# How to Scrape Lazada in Node.js

A minimal Node.js example showing how to scrape Lazada product listings using the [Lazada Listings Scraper](https://apify.com/piotrv1001/lazada-listings-scraper) Apify actor. Instead of building a scraper from scratch (handling anti-bot protection, proxies, dynamic content, country variants, etc.), this example calls a hosted actor that does all the heavy lifting and returns clean, structured product data.

![Lazada scraping results](lazada_results.png)

## What this example does

- Connects to Apify using your API token
- Calls the `piotrv1001/lazada-listings-scraper` actor with a simple input (categories, search queries, or start URLs)
- Waits for the run to finish
- Fetches the dataset items from the completed run
- Prints each scraped Lazada product to the console

## Prerequisites

- Node.js 18 or later
- An [Apify account](https://console.apify.com/sign-up) (free tier works)
- An [Apify API token](https://console.apify.com/account/integrations)

## Installation

```bash
npm install
```

## Environment setup

Copy `.env.example` to `.env` and add your Apify API token:

```bash
cp .env.example .env
```

```env
APIFY_TOKEN=your_apify_token_here
```

## Usage

```bash
npm start
```

## Code example

`src/index.js`:

```js
import { ApifyClient } from 'apify-client';
import 'dotenv/config';

// Initialize the ApifyClient with your Apify API token
// Set APIFY_TOKEN in your .env file (copy .env.example to get started)
const client = new ApifyClient({
    token: process.env.APIFY_TOKEN,
});

// Prepare Actor input
const input = {
    "startUrls": [],
    "searchQueries": [],
    "categories": [
        "mobiles"
    ]
};

// Run the Actor and wait for it to finish
const run = await client.actor("piotrv1001/lazada-listings-scraper").call(input);

// Fetch and print Actor results from the run's dataset (if any)
console.log('Results from dataset');
console.log(`💾 Check your data here: https://console.apify.com/storage/datasets/${run.defaultDatasetId}`);
const { items } = await client.dataset(run.defaultDatasetId).listItems();
items.forEach((item) => {
    console.dir(item);
});

// 📚 Want to learn more 📖? Go to → https://docs.apify.com/api/client/js/docs
```

You can swap the input to scrape by search query or paste in specific Lazada product URLs:

```js
const input = {
    "startUrls": ["https://www.lazada.sg/products/pdp-i3179771414.html"],
    "searchQueries": ["wireless earbuds"],
    "categories": []
};
```

## Example output

See [`sample-output.json`](./sample-output.json) for a realistic example response. Each item typically includes:

- `itemId` / `skuId` — Lazada product identifiers
- `url` — direct product URL
- `countryCode` — Lazada marketplace (`sg`, `my`, `ph`, `th`, `id`, `vn`)
- `title`, `brand`, `category`, `breadcrumbs`
- `price`, `currency`, `discountPercent`
- `soldCount`, `reviewCount`, `ratingAverage`
- `images` — array of product image URLs
- `variants` — SKU variants with options
- `seller` — seller metadata
- `source` — `category`, `search`, or `pdp`
- `scrapedAt` — ISO timestamp

## Use cases

- **Price monitoring** — track competitor pricing across Lazada marketplaces in Southeast Asia
- **Product research** — gather catalogues for new product launches or market entry analysis
- **Review and rating analysis** — collect rating averages and review counts to identify trending or underperforming products
- **Affiliate and dropshipping** — build curated product feeds from Lazada categories
- **Market intelligence** — analyze category-level trends, seller distribution, and discount patterns

## Try the actor on Apify

**[Open the Lazada Listings Scraper on Apify](https://apify.com/piotrv1001/lazada-listings-scraper)**

## Related resources

- 📖 Full guide: [How to scrape Lazada product listings](https://www.falconscrape.com/blog/how-to-scrape-lazada-product-listings)
- 📚 [Apify Client for JavaScript docs](https://docs.apify.com/api/client/js/docs)

## License

MIT
