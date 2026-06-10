[Coolblue Scraper](https://apify.com/lexis-solutions/coolblue-scraper?fpr=data)

# Coolblue Scraper

---

![banner](https://images.apifyusercontent.com/ewkGtITcQFt8eEgvxj_b5JjHHqLG4F5P4tElEkoUmTU/w:1800/cb:1/aHR0cHM6Ly9pLmliYi5jby9jSzYzTDAyai9TY3JlZW5zaG90LTIwMjYtMDEtMDktYXQtNy0xMS0wNC1QTS5wbmc.webp)

---

This actor crawls **Coolblue sites** to extract detailed product information. It handles listing pages (search/categories) and individual product detail pages, capturing data such as titles, prices, descriptions, specifications, images, and availability. It is designed to be resilient, handling coolblue Netherlands, Belgium and Germany sites and various page layouts.

## Who should use this actor?

- **E-commerce**: Track product prices and availability over time.
- **Retail**: Monitor inventory and pricing changes.
- **Marketplace**: Analyze product data for competitive analysis.
- **Data Analysis**: Use the extracted data for market analysis, price comparison, or inventory management.

## Input

The actor accepts the following input options:

| Field | Type | Description | Default |
| --- | --- | --- | --- |
| `startUrls` | `array` | List of URLs to start scraping from. Can be search/category pages or direct product details. | `[]` |
| `maxItems` | `integer` | Maximum number of items to scrape **per start URL**. | `10` |
| `proxyConfiguration` | `object` | Proxy settings. | `{ "useApifyProxy": true }` |

### Example Input

```
{
  "maxItems": 10,
  "startUrls": [
    {
      "url": "https://www.coolblue.nl/en/search?query=phone+case"
    },
    {
      "url": "https://www.coolblue.nl/product/957673/apple-macbook-pro-16-inch.html"
    },
    {
        "url": "https://www.coolblue.be/nl/mobiele-telefoons/smartphones/apple/apple-iphone-17-pro-max"
    }
  ]
}
```

## Output

The scraper stores results in the default dataset. Each item represents a product.

### Example Output

```
{
  "url": "https://www.coolblue.nl/en/product/957673/apple-macbook-pro.html",
  "title": "Apple MacBook Pro 16 inch (M4 Pro) 14-core CPU 20-core GPU 24GB 1TB Space Black QWERTY",
  "price": 3299,
  "currency": "EUR",
  "description": "You can work in heavy programs like Final Cut Pro...",
  "specifications": {
    "Screen size": "16 inches",
    "Processor": "Apple M4 Pro",
    "RAM": "24 GB",
    "Total storage capacity": "1 TB"
  },
  "images": [
    "https://image.coolblue.nl/max/2048xauto/products/1433195",
    "https://image.coolblue.nl/max/700xauto/products/1433204"
  ],
  "inStock": true,
  "rating": 9.2,
  "reviewCount": 15
}
```

---

👀 Need help or want a custom solution?

Lexis Solutions is a certified Apify Partner. We can help you with custom data extraction projects.

Contact us via [Email](mailto:scraping@lexis.solutions) or [LinkedIn](https://www.linkedin.com/company/lexis-solutions)