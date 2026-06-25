[H1b Lca Salary Scraper](https://apify.com/fortuitous_pirate/h1b-lca-salary-scraper?fpr=data)

# H-1B/LCA Salary Database Scraper

## Overview

Scrape official H-1B visa salary data from DOL Labor Condition Applications (LCA). Get actual wages, employer names, job titles, work locations, and case numbers. Data sourced from official DOL disclosure files.

## Features

- Search by keywords to find specific results
- Filter results by category or type
- Export data in JSON, CSV, or Excel formats
- Includes location and address data
- Control output volume with configurable result limits

## Use Cases

- **Track** - Track job postings and hiring trends
- **Build** - Build salary benchmarking databases
- **Monitor** - Monitor competitor hiring and workforce expansion
- **Aggregate** - Aggregate job market data for career platforms

## Input Parameters

| Parameter | Type | Description | Default |
| --- | --- | --- | --- |
| `employer` | string | Filter by employer/company name. Use official legal names (e.g., 'GOOGLE LLC'... |  |
| `jobTitle` | string | Filter by job title (e.g., 'SOFTWARE ENGINEER', 'DATA SCIENTIST', 'PRODUCT MA... |  |
| `state` | string | Filter by US state code (e.g., CA, NY, TX, WA) |  |
| `city` | string | Filter by city name (e.g., 'SAN FRANCISCO', 'NEW YORK', 'SEATTLE') |  |
| `minSalary` | integer | Minimum annual base salary in USD |  |
| `maxSalary` | integer | Maximum annual base salary in USD |  |
| `fiscalYear` | string | DOL fiscal year (October 1 - September 30). Data available from 2014-2025. | `2024` |
| `maxItems` | integer | Maximum number of salary records to return | `1000` |

## Output Example

Each result contains structured data like this:

```
{
  "employer": "Sample employer",
  "jobTitle": "Sample jobTitle",
  "baseSalary": "Sample baseSalary",
  "city": "San Francisco",
  "state": "CA",
  "fiscalYear": "Sample fiscalYear",
  "caseNumber": "LIC-2025-001"
}
```

## Pricing

This actor uses pay-per-result pricing:

- **$0.001** per result
- **$1.00** per 1,000 results

No monthly fees. You only pay for what you scrape. [Apify Free plan](https://apify.com/pricing) includes $5/month in platform credits.

## How to Run

### Apify Console

1. Go to the [H-1B/LCA Salary Database Scraper](https://apify.com/fortuitous_pirate/h1b-lca-salary-scraper) actor page
2. Configure your input parameters
3. Click **Start** and wait for the results
4. Download data in JSON, CSV, or Excel format

### API

```
curl -X POST "https://api.apify.com/v2/acts/fortuitous_pirate~h1b-lca-salary-scraper/runs?token=YOUR_API_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"maxItems": 10}'
```

### Python SDK

```
from apify_client import ApifyClient

client = ApifyClient("YOUR_API_TOKEN")
run = client.actor("fortuitous_pirate/h1b-lca-salary-scraper").call(
    run_input={"maxItems": 10}
)

for item in client.dataset(run["defaultDatasetId"]).iterate_items():
    print(item)
```

## Integration

Connect H-1B/LCA Salary Database Scraper with your existing tools and workflows:

- **API access** - Programmatic access via [Apify API](https://docs.apify.com/api/v2)
- **Webhooks** - Get notified when scraping completes
- **Scheduling** - Set up recurring runs on any schedule
- **Zapier / Make** - Connect with 5,000+ apps via [Apify integrations](https://apify.com/integrations)
- **Python / Node.js SDKs** - Native client libraries for easy integration