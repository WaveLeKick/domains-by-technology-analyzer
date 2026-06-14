[Domains By Technology Analyzer](https://apify.com/opspilot.cc/domains-by-technology-analyzer?fpr=data)

Find websites using specific technologies (Shopify stores, WordPress sites, etc.)

## Features

- **Technology Search** - Find sites using any technology
- **5,000+ Technologies** - Shop, CMS, analytics, frameworks
- **Country Filter** - Narrow by location
- **Domain Metrics** - Include ranking data
- **Bulk Export** - Large result sets

## How It Works

1. Enter technology names to search
2. Filter by country if needed
3. Get list of domains using that technology

## Input

```
{
  "technologies": "Shopify\nWordPress",
  "country": "United States"
}
```

| Field | Required | Description |
| --- | --- | --- |
| Technologies | Yes | Tech to search for |
| Country | No | Filter by country |
| Limit | No | Max results (default: 100) |

## Output

```
{
  "domain": "example-store.com",
  "technologies": ["Shopify", "Google Analytics"],
  "country": "United States",
  "lastVisited": "2024-01-15"
}
```

Each result shows domain and detected technologies.

## How to Run

**On Apify:**

1. Go to the actor page
2. Fill in the input fields
3. Click "Start"

**Locally:**

```
npm install
APIFY_API_KEY=your_key node src/main.js
```

## Use Cases

- Lead generation
- Competitor research
- Technology market share
- Sales prospecting
- Industry analysis

## Limitations & Notes

- Results depend on technology detectability
- Some personal sites may be filtered
- Rate limits apply

## License

MIT License - Free to use and modify.