[Case Mate Scraper](https://apify.com/lexis-solutions/case-mate-scraper?fpr=data)

# Case-Mate.com Scraper

![banner](https://images.apifyusercontent.com/PtaDHZESNhaLaEuq4U-JP8fN_p1zG4Sja3g2YPq0H08/w:1800/cb:1/aHR0cHM6Ly9pLmliYi5jby9NRENxUkJtci9TY3JlZW5zaG90LTIwMjYtMDItMjYtYXQtMy0xOC0yNC1QTS5wbmc.webp)

---

This Apify actor extracts product data from **Case-Mate.com**, a leading online store for premium phone cases and tech accessories featuring brands like Case-Mate, Kate Spade, Pelican, and Coach.

Scrape phone case listings by collection, search query, or individual product page — and get structured product details including pricing, availability, SKU, images, ratings, and device compatibility.

---

## 🚀 Key Features

- ✅ Scrape **product collections**
- ✅ Search pages
- ✅ Extract **individual product pages** directly
- ✅ Captures **pricing, SKU, availability**, and compare-at prices
- ✅ Collects **product images**, ratings, reviews, color, and device info
- ✅ Supports **maxItems** limiting per start URL

---

## 👤 Who Is This Actor For?

- 📊 **Market researchers** tracking phone accessory pricing and trends
- 🛒 **E-commerce competitors** benchmarking against Case-Mate products
- 💰 **Resellers** monitoring inventory and availability
- 📈 **Analysts** comparing product catalogs and pricing across brands

---

## Input 📥

The actor accepts the following input parameters:

- **startUrls** (required): One or more Case-Mate URLs. Supports collection pages, search results, and individual product pages.
- **maxItems** (optional): Maximum number of items to scrape per start URL (default: 5).
- **proxyConfiguration** (optional): Proxy settings.

### Example Input

```
{
  "startUrls": [
    { "url": "https://case-mate.com/collections/iphone-17-pro-max-phone-cases" },
    { "url": "https://case-mate.com/search?q=magsafe" }
  ],
  "maxItems": 5,
  "proxyConfiguration": {
    "useApifyProxy": false
  }
}
```

### Supported URL Types

| URL Pattern | Example |
| --- | --- |
| Collection page | `https://case-mate.com/collections/iphone-17-pro-max-phone-cases` |
| Search results | `https://case-mate.com/search?q=wallet` |
| Product page | `https://case-mate.com/products/jelly-pop-magsafe-iphone-17-pro-max` |

---

## Output 📤

Each scraped product includes the following fields:

```
{
  "url": "https://case-mate.com/products/jelly-pop-magsafe-iphone-17-pro-max",
  "title": "Jelly Pop Soap Bubble® MagSafe - iPhone 17 Pro Max",
  "brand": "Case-Mate",
  "sku": "CM057286-00",
  "gtin": "840171753073",
  "price": 50,
  "compareAtPrice": null,
  "currency": "USD",
  "availability": "InStock",
  "description": "Say hello to the Jelly Pop Soap Bubble® MagSafe Phone Case for the iPhone 17 Pro Max...",
  "color": "Jelly Pop Iridescent",
  "device": "iPhone 17 Pro Max",
  "images": [
    "https://cdn.shopify.com/s/files/1/0347/8496/8840/files/cmi_iPhone_Alaska_Pro_Max_Soap_Bubble_Jelly_Pop_Magsafe_CM057286-00_PDP2.jpg?v=1757079844",
    "https://cdn.shopify.com/s/files/1/0347/8496/8840/files/cmi_iPhone_Alaska_Pro_Max_Soap_Bubble_Jelly_Pop_Magsafe_CM057286-00_PDP4.jpg?v=1758562855"
  ],
  "breadcrumbs": ["Home", "Jelly Pop Soap Bubble® MagSafe - iPhone 17 Pro Max"],
  "rating": 5,
  "reviewCount": 3
}
```

### Output Fields

| Field | Description |
| --- | --- |
| `url` | Canonical product page URL |
| `title` | Product name |
| `brand` | Brand name (Case-Mate, FUEL, Kate Spade, etc.) |
| `sku` | Product SKU identifier |
| `gtin` | Global Trade Item Number (if available) |
| `price` | Current price in numeric format |
| `compareAtPrice` | Original price before discount (if on sale) |
| `currency` | Price currency (USD) |
| `availability` | Stock status (InStock, OutOfStock) |
| `description` | Product description text |
| `color` | Product color or variant name |
| `device` | Compatible device (e.g., iPhone 17 Pro Max) |
| `images` | Array of product image URLs |
| `breadcrumbs` | Navigation breadcrumb trail |
| `rating` | Average customer rating |
| `reviewCount` | Number of customer reviews |

---

## 💡 Use Cases

### 1. Competitive Price Monitoring

Track Case-Mate phone case prices across different device models and compare with competing brands.

### 2. Product Catalog Research

Build a structured database of all available phone cases organized by device, brand, and price range.

### 3. Inventory and Availability Tracking

Monitor which products are in stock and track new product launches across collections.

### 4. Market Trend Analysis

Analyze pricing trends, popular colors, and product ratings to identify consumer preferences in the phone accessories market.

---

## 🌍 Currency and Proxies

Case-Mate serves different regions, and the currency/pricing may vary based on the visitor's location (IP address).

### Data Center Proxies (Default)

By default, the actor is configured to use **Data Center proxies**. These are cost-effective and work well for general scraping. However, they usually default to **USD** pricing.

### Residential Proxies (Recommended for specific currencies)

If you need to scrape pricing in a specific local currency (e.g., EUR, GBP, CAD) or if you encounter sophisticated blocking, we highly recommend using **Residential Proxies**.

- **Why?** Residential proxies provide IPs from specific countries, allowing you to see the site exactly as a local user would.
- **How?** In the `proxyConfiguration`, select "Residential" and choose the target country.

---

## FAQ

- **What is Case-Mate?**

Case-Mate is a premium phone case and tech accessories brand offering stylish and protective cases for iPhone, Samsung Galaxy, and Google Pixel devices. They also carry brands like Kate Spade, Pelican, and Coach.
- **How many products can I scrape?**

You can scrape as many products as needed. Use the `maxItems` parameter to control how many items are extracted per start URL.
- **What types of URLs are supported?**

The scraper supports collection pages (e.g., `/collections/...`), search result pages (e.g., `/search?q=...`), and individual product pages (e.g., `/products/...`).

---

👀 p.s.

Got feedback or need an extension?

Lexis Solutions is a [certified Apify Partner](https://apify.com/partners/find). We can help you with custom solutions or data extraction projects.

Contact us over [Email](mailto:scraping@lexis.solutions) or [LinkedIn](https://www.linkedin.com/company/lexis-solutions)

## Support Our Work 💝

If you're happy with our work and scrapers, you're welcome to leave us a company review [here](https://apify.com/partners/find/lexis-solutions/review) and leave a review for the scrapers you're subscribed to. It will take you less than a minute but it will mean a lot to us!

## Image Credit

Image credit: [case-mate.com](https://www.case-mate.com/)