# Broken URL Monitor

A stateful, sitemap-based URL monitoring Actor designed for the Agentic Economy, automated QA, and continuous SEO auditing. 

Unlike standard link scrapers that dump static status codes and require manual diffing, this tool performs **stateful comparisons over time** against a baseline snapshot. It reports only meaningful regressions, link rot, and deployment errors, making it highly token-efficient for LLM and Web-Agent consumption.

## 🚀 Key Features

- **Stateful Monitoring:** Automatically stores a baseline on the first run and generates a delta/diff on subsequent runs.
- **Deep Sitemap Ingestion:** Parses standard XML sitemaps and complex nested sitemap indexes.
- **Smart Fallback Engine:** Validates URLs using lightning-fast HTTP `HEAD` requests, with an automatic fallback to `GET` if a server or CDN blocks the initial request.
- **Diff Classification:** Automatically categorizes delta data by severity (`critical`, `warning`, `info`) so AI workflows can filter noise.

## 🛠 Usage & Integration

This tool runs as a managed Actor on the Apify platform. 
**[Run on Apify Store →](https://apify.com/datawinder/broken-url-monitor)**

### Input Parameters

| Field | Type | Required | Default | Description |
| :--- | :--- | :--- | :--- | :--- |
| `sitemapUrl` | String | ✅ | – | Entry point URL of a sitemap or sitemap index |
| `requestMethod` | String | ❌ | `head` | Primary HTTP method (`head` or `get`) |
| `followRedirects` | Boolean | ❌ | `true` | Follow HTTP redirects during audit |
| `timeoutMs` | Number | ❌ | `10000` | Individual request timeout in milliseconds |
| `maxConcurrency` | Number | ❌ | `10` | Simultaneous URL checking limit |

---

## 📊 Streamlined Schema Output

### First Run (Baseline Establishment)
Initializes state tracking. No diffs are generated on the seed run.
```json
{
  "baseline": true,
  "summary": {
    "total": 84,
    "ok": 84,
    "redirect": 0,
    "clientError": 0,
    "serverError": 0
  },
  "message": "Baseline stored. Monitoring is now active."
}
```
Subsequent Runs (Stateful Delta)
Only meaningful regressions or structural upgrades are returned. Unchanged URLs are omitted from payload tracking.

```json
{
  "baseline": false,
  "summary": { "total": 84, "ok": 82, "errors": 2 },
  "changes": {
    "critical": [
      {
        "url": "[https://example.com/target-page](https://example.com/target-page)",
        "previous": { "status": 200 },
        "current": { "status": 404 }
      }
    ],
    "warning": [],
    "info": []
  },
  "unchangedCount": 82
}
```
🔔 Webhooks & Automation Lookups
Easily wire this tool directly into automated notification lines. Use the following condition filter to catch environment breaks immediately:
```
payload.OUTPUT.baseline === false && payload.OUTPUT.changes.critical.length > 0
```
