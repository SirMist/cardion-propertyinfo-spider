[Cardion Propertyinfo Spider](https://apify.com/getdataforme/cardion-propertyinfo-spider?fpr=data)

The Cardion Propertyinfo Spider is a powerful tool designed to extract detailed property information from Caridon Estates' website. This actor is ideal for real estate professionals, market analysts, and anyone interested in gathering comprehensive property data efficiently and reliably.

## Features

- **Comprehensive Data Extraction**: Retrieves detailed property information including price, location, and agent details.
- **High Data Quality**: Ensures accurate and up-to-date information from Caridon Estates.
- **Efficient Performance**: Optimized for fast and reliable data scraping.
- **User-Friendly Configuration**: Easy setup with minimal input requirements.
- **Scalable**: Capable of handling multiple URLs for batch processing.
- **Customizable Outputs**: Export data in various formats like JSON, CSV, and Excel.

## Input Parameters

| Parameter | Type | Required | Description | Example |
| --- | --- | --- | --- | --- |
| StartUrls | Array | No | The start URLs for the spider. | `["https://www.caridonestates.co.uk/property/5-bed-terraced-in-london-united-kingdom"]` |

## Example Usage

### Example Input JSON

```
{
  "StartUrls": [
    "https://www.caridonestates.co.uk/property/5-bed-terraced-in-london-united-kingdom"
  ]
}
```

### Example Output JSON

```
[
  {
    "url": "https://www.caridonestates.co.uk/property/5-bed-terraced-in-london-united-kingdom",
    "price": "Offers in excess of £650,000",
    "title": "5 Bedroom Terraced",
    "location": "London, United Kingdom",
    "bedrooms": "5",
    "bathrooms": "2",
    "description": "Welcome to Colegrave Road, a beautifully presented five-bedroom family home...",
    "agent": {
      "name": "Caridon Estates",
      "email": "enquiries@caridonestates.co.uk",
      "phone": "020 3727 5889"
    },
    "actor_id": "1kcdBArvCm8YSuTpm",
    "run_id": "hjnmtEALHB0V6eqNY"
  }
]
```

## Use Cases

- **Market Research and Analysis**: Gather data for market trends and property valuations.
- **Competitive Intelligence**: Monitor competitor listings and pricing strategies.
- **Price Monitoring**: Track property price changes over time.
- **Content Aggregation**: Compile property listings for websites or applications.
- **Academic Research**: Analyze real estate market dynamics for studies.
- **Business Automation**: Automate data collection for real estate agencies.

## Installation and Usage

1. Search for "Cardion Propertyinfo Spider" in the Apify Store.
2. Click "Try for free" or "Run".
3. Configure input parameters.
4. Click "Start" to begin extraction.
5. Monitor progress in the log.
6. Export results in your preferred format (JSON, CSV, Excel).

## Output Format

The output is a JSON array where each object contains:

- **url**: The URL of the property listing.
- **price**: The listed price of the property.
- **title**: The title of the property listing.
- **location**: The geographical location of the property.
- **bedrooms**: Number of bedrooms.
- **bathrooms**: Number of bathrooms.
- **description**: Detailed description of the property.
- **agent**: Contact information of the listing agent.

## Support

For custom/simplified outputs or bug reports, please contact:

- Email: [support@getdataforme.com](mailto:support@getdataforme.com)
- Subject line: "custom support"
- Contact form: [https://getdataforme.com/contact/](https://getdataforme.com/contact/)

We're here to help you get the most out of this Actor!