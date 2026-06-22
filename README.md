[Gfsstore Profile Scraper](https://apify.com/getdataforme/gfsstore-profile-scraper?fpr=data)

The Gfsstore Profile Scraper is a powerful tool designed to extract detailed product information from the Gfsstore website. This actor is ideal for businesses and researchers looking to gather comprehensive data on product listings, including pricing, inventory, and detailed descriptions.

## Features

- **Comprehensive Data Extraction**: Scrapes detailed product information including price, inventory status, and descriptions.
- **High Data Quality**: Ensures accurate and up-to-date data by leveraging robust scraping techniques.
- **Efficient Performance**: Optimized for fast data retrieval, minimizing wait times.
- **User-Friendly Interface**: Easy to configure and run, even for users with minimal technical expertise.
- **Scalable**: Capable of handling multiple URLs simultaneously for large-scale data collection.
- **Reliable**: Built with error handling to manage and recover from common scraping issues.

## Input Parameters

| Parameter | Type | Required | Description | Example |
| --- | --- | --- | --- | --- |
| startUrls | array | Yes | URLs to start with. | `["https://gfsstore.com/en-us/products/241939/"]` |

## Example Usage

### Example Input JSON

```
{
  "startUrls": [
    {
      "url": "https://gfsstore.com/en-us/products/241939/"
    }
  ]
}
```

### Example Output JSON

```
[
  {
    "url": "https://gfsstore.com/en-us/products/241939/",
    "productId": 16098,
    "sku": "241939",
    "reorderNumber": 241939,
    "upc": "",
    "brand": "Gordon Choice",
    "title": "Sign In",
    "location": "Aisle 7",
    "price": {
      "formatted": "$51.99",
      "value": 51.99,
      "unit": "case"
    },
    "inventory": {
      "quantity": 1,
      "store": "Colorado Springs",
      "inStock": true
    },
    "description": {
      "features": [
        "These tall fold, two-ply disposable dinner napkins are both stylish and practical. They measure 15 x 17 inches, and are always untouched and sanitary, ideal for high-volume applications.",
        "Enjoy a high-quality feel with an embossed, semi-crepe texture.",
        "Rest your silverware on these large napkins with little or no overhang.",
        "Poly-bag packaging ensures product quality and protection for unused napkins.",
        "Made from 100% recycled and 20% post-consumer fiber to conserve natural resources.",
        "This napkin is verified compostable by the Biodegradable Products Institute and is EcoLogo certified."
      ],
      "introduction": "Gordon Choice offers our widest variety of reliable, foundational products to help you serve your best. With more than 2,000 items, you can be confident any Gordon Choice product will bring quality, taste and value to your business. It's where everyday needs meet dependability and selection. It's Gordon Choice.",
      "fullDescription": "Product DescriptionThese tall fold, two-ply disposable dinner napkins are both stylish and practical. They measure 15 x 17 inches, and are always untouched and sanitary, ideal for high-volume applications.Enjoy a high-quality feel with an embossed, semi-crepe texture.Rest your silverware on these large napkins with little or no overhang.Poly-bag packaging ensures product quality and protection for unused napkins.Made from 100% recycled and 20% post-consumer fiber to conserve natural resources.This napkin is verified compostable by the Biodegradable Products Institute and is EcoLogo certified."
    },
    "details": {
      "caseQuantity": "28",
      "dimensions": "15 x 17 Inch"
    },
    "images": [
      {
        "full": "https://gfsstore.com/wp-content/uploads/2025/11c/241939-PNB-6-1762861732.jpg",
        "thumbnail": "https://gfsstore.com/wp-content/uploads/2025/11c/241939-PNB-6-1762861732-300x300.jpg",
        "alt": "Dinner Napkins | Styled"
      },
      {
        "full": "https://gfsstore.com/wp-content/uploads/2025/11c/241939-IPG-6-1762861736.jpg",
        "thumbnail": "https://gfsstore.com/wp-content/uploads/2025/11c/241939-IPG-6-1762861736-300x300.jpg",
        "alt": "Dinner Napkins | Packaged"
      },
      {
        "full": "https://gfsstore.com/wp-content/uploads/2025/11c/241939-PKG-6-1762861731.jpg",
        "thumbnail": "https://gfsstore.com/wp-content/uploads/2025/11c/241939-PKG-6-1762861731-300x300.jpg",
        "alt": "Dinner Napkins | Packaged"
      },
      {
        "full": "https://gfsstore.com/wp-content/uploads/2025/11c/241939-RAW-6-1762861729.jpg",
        "thumbnail": "https://gfsstore.com/wp-content/uploads/2025/11c/241939-RAW-6-1762861729-300x300.jpg",
        "alt": "Dinner Napkins | Raw Item"
      },
      {
        "full": "https://gfsstore.com/wp-content/uploads/2025/11c/241939-COR-6-1762861739.jpg",
        "thumbnail": "https://gfsstore.com/wp-content/uploads/2025/11c/241939-COR-6-1762861739-300x300.jpg",
        "alt": "Dinner Napkins | Corrugated Box"
      }
    ],
    "scrapedAt": "2026-04-10T06:43:19.794Z"
  }
]
```

## Use Cases

- **Market Research and Analysis**: Gather data for market trends and consumer preferences.
- **Competitive Intelligence**: Monitor competitor pricing and product offerings.
- **Price Monitoring**: Track price changes over time for strategic pricing decisions.
- **Content Aggregation**: Compile product information for content creation.
- **Academic Research**: Collect data for academic studies on retail and consumer behavior.
- **Business Automation**: Automate data collection for inventory management systems.

## Installation and Usage

1. Search for "Gfsstore Profile Scraper" in the Apify Store
2. Click "Try for free" or "Run"
3. Configure input parameters
4. Click "Start" to begin extraction
5. Monitor progress in the log
6. Export results in your preferred format (JSON, CSV, Excel)

## Output Format

The output is a JSON array where each object contains:

- **url**: The product page URL.
- **productId**: Unique identifier for the product.
- **sku**: Stock Keeping Unit.
- **reorderNumber**: Reorder number for the product.
- **brand**: Brand name.
- **title**: Product title.
- **location**: Store location.
- **price**: Object containing formatted price, value, and unit.
- **inventory**: Object with quantity, store, and in-stock status.
- **description**: Object with features, introduction, and full description.
- **details**: Object with case quantity and dimensions.
- **images**: Array of image objects with full and thumbnail URLs and alt text.
- **scrapedAt**: Timestamp of when the data was scraped.

## Support

For custom/simplified outputs or bug reports, please contact:

- Email: [support@getdataforme.com](mailto:support@getdataforme.com)
- Subject line: "custom support"
- Contact form: [https://getdataforme.com/contact/](https://getdataforme.com/contact/)

We're here to help you get the most out of this Actor!