[Government Contract Award Monitor](https://apify.com/taroyamada/government-contract-award-monitor?fpr=data)

# Government Contract Award Monitor | Award & Competitor Watch

Stop manually digging through complex government websites and let this automated scraper deliver timely market intelligence straight to your team. The Government Contract Award Monitor is built for sales professionals, product managers, and operations teams who need to extract actionable data from public-sector filings without dealing with the typical noise of broad web crawling. By directly scraping official agency feeds like SAM.gov and Tenders Electronic Daily (TED), this tool allows you to monitor competitor signals and spot lucrative incumbent recompetes the moment they are announced. Users consistently rely on this api to run targeted keyword watchlists that filter out irrelevant results, capturing only the exact details they need to generate high-quality B2B leads. You can easily schedule the monitor to run daily or weekly digests, automatically pulling crucial fields such as the awarding agency name, publication date, precise docket number, document type, and direct source urls. Using this data, revenue teams can integrate fresh contact details and award histories straight into their CRM workflows, while legal and compliance departments receive instant webhook alerts for specific criteria matches. Rather than building custom scrapers from scratch, you can export structured, reliably scraped data directly into your analytics warehouses. Whether you are scouting for new wins or tracking complex procurement trends, this reliable tool transforms scattered public records into a streamlined pipeline of actionable business intelligence.

## Store Quickstart

What first success looks like:

## Key Features

- 🏛️ **Government-sourced** — Pulls directly from official agency feeds — no third-party aggregators
- ⏱️ **Timely digests** — Daily/weekly rollups of new filings, rulings, or actions
- 🔍 **Keyword watchlists** — Flag items matching your compliance/legal watch terms
- 📊 **Structured metadata** — Agency, date, docket, document type, link — all dataset-ready
- 📡 **Webhook alerts** — Push to legal/compliance teams the moment new items match watchlist

## Use Cases

| Who | Why |
| --- | --- |
| Developers | Automate recurring data fetches without building custom scrapers |
| Data teams | Pipe structured output into analytics warehouses |
| Ops teams | Monitor changes via webhook alerts |
| Product managers | Track competitor/market signals without engineering time |

## Input

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| feeds | array | **required** | One entry per watch target. Each feed produces one digest row in the output. At minimum, set id, name, and source. Add k |
| watchTerms | string | — | Company names, incumbents, or competitor terms to flag in award notices. Any award matching a watch term receives a watc |
| lookbackDays | integer | `14` | Fetch award notices published within this many days. Keep it short (7–30) for recurring runs to stay fast; widen it for |
| maxAwardsPerFeed | integer | `50` | Upper bound on awards fetched per feed per run. Increase for discovery runs; keep lower for recurring digest runs. |
| minValue | number | `0` | Skip awards below this value. Applied globally unless overridden per feed. Set 0 to include all. |
| delivery | string | `"dataset"` | dataset stores results in the Apify dataset. webhook posts the digest JSON to webhookUrl. |
| webhookUrl | string | — | POST target for award digest payload. Leave empty for dataset delivery. |
| datasetMode | string | `"all"` | all emits every feed digest row. action_needed emits only feeds that have new awards or watch-term hits. new_only emits |

### Input Example

```
{
  "lookbackDays": 14,
  "maxAwardsPerFeed": 50,
  "minValue": 0,
  "delivery": "dataset",
  "datasetMode": "all",
  "snapshotKey": "contract-award-monitor-state",
  "samApiUrl": "https://api.sam.gov/opportunities/v2/search",
  "tedApiUrl": "https://api.ted.europa.eu/v3/notices/search",
  "usaSpendingApiUrl": "https://api.usaspending.gov/api/v2/search/spending_by_award/",
  "requestTimeoutSeconds": 30,
  "notifyOnNoNew": true,
  "dryRun": false
}
```

## Output

When `delivery="dataset"`, the actor writes one dataset item per emitted feed digest and also saves the full payload to `output/results.json`.

| Field | Type | Description |
| --- | --- | --- |
| `meta` | object |  |
| `errors` | array |  |
| `digests` | array |  |
| `digests[].feedId` | string |  |
| `digests[].feedName` | string |  |
| `digests[].source` | string |  |
| `digests[].checkedAt` | timestamp |  |
| `digests[].status` | string |  |
| `digests[].newAwardCount` | number |  |
| `digests[].totalAwardCount` | number |  |
| `digests[].totalValue` | number |  |
| `digests[].currency` | string |  |
| `digests[].changedSinceLastRun` | boolean |  |
| `digests[].actionNeeded` | boolean |  |
| `digests[].recommendedAction` | string |  |
| `digests[].topAwardees` | array |  |
| `digests[].watchTermHits` | array |  |
| `digests[].signalTags` | array |  |
| `digests[].awards` | array |  |
| `digests[].error` | null |  |

### Output Example

```
{
  "meta": {
    "generatedAt": "2026-04-15T09:00:00.000Z",
    "now": "2026-04-15T09:00:00.000Z",
    "lookbackDays": 14,
    "feedCount": 2,
    "totalAwards": 6,
    "newAwards": 4,
    "watchTermHitCount": 2,
    "actionNeededCount": 1,
    "sourceCounts": {
      "ted_awards": 1,
      "usaspending": 1
    },
    "snapshot": {
      "key": "contract-award-monitor-sample",
      "loadedFrom": "local",
      "savedTo": "local"
    },
    "warnings": [],
    "executiveSummary": {
      "overallStatus": "action_needed",
      "brief": "1 feed(s) have competitor/incumbent watch-term hits requiring review.",
      "topAwardees": [
        {
          "name": "Accenture Federal Services",
          "awardCount": 2,
          "totalValue": 8500000,
          "isWatchTermHit": true
        },
        {
          "name": "Devoteam",
          "awardCount": 2,
          "totalValue": 3200000,
          "isWatchTermHit": false
        },
        {
          "name": "Leidos",
          "awardCount": 1,
          "totalValue": 12000000,
```

## API Usage

Run this actor programmatically using the Apify API. Replace `YOUR_API_TOKEN` with your token from [Apify Console → Settings → Integrations](https://console.apify.com/account/integrations).

### cURL

```
curl -X POST "https://api.apify.com/v2/acts/taroyamada~government-contract-award-monitor/run-sync-get-dataset-items?token=YOUR_API_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{ "lookbackDays": 14, "maxAwardsPerFeed": 50, "minValue": 0, "delivery": "dataset", "datasetMode": "all", "snapshotKey": "contract-award-monitor-state", "samApiUrl": "https://api.sam.gov/opportunities/v2/search", "tedApiUrl": "https://api.ted.europa.eu/v3/notices/search", "usaSpendingApiUrl": "https://api.usaspending.gov/api/v2/search/spending_by_award/", "requestTimeoutSeconds": 30, "notifyOnNoNew": true, "dryRun": false }'
```

### Python

```
from apify_client import ApifyClient

client = ApifyClient("YOUR_API_TOKEN")
run = client.actor("taroyamada/government-contract-award-monitor").call(run_input={
  "lookbackDays": 14,
  "maxAwardsPerFeed": 50,
  "minValue": 0,
  "delivery": "dataset",
  "datasetMode": "all",
  "snapshotKey": "contract-award-monitor-state",
  "samApiUrl": "https://api.sam.gov/opportunities/v2/search",
  "tedApiUrl": "https://api.ted.europa.eu/v3/notices/search",
  "usaSpendingApiUrl": "https://api.usaspending.gov/api/v2/search/spending_by_award/",
  "requestTimeoutSeconds": 30,
  "notifyOnNoNew": true,
  "dryRun": false
})

for item in client.dataset(run["defaultDatasetId"]).iterate_items():
    print(item)
```

### JavaScript / Node.js

```
import { ApifyClient } from 'apify-client';

const client = new ApifyClient({ token: 'YOUR_API_TOKEN' });
const run = await client.actor('taroyamada/government-contract-award-monitor').call({
  "lookbackDays": 14,
  "maxAwardsPerFeed": 50,
  "minValue": 0,
  "delivery": "dataset",
  "datasetMode": "all",
  "snapshotKey": "contract-award-monitor-state",
  "samApiUrl": "https://api.sam.gov/opportunities/v2/search",
  "tedApiUrl": "https://api.ted.europa.eu/v3/notices/search",
  "usaSpendingApiUrl": "https://api.usaspending.gov/api/v2/search/spending_by_award/",
  "requestTimeoutSeconds": 30,
  "notifyOnNoNew": true,
  "dryRun": false
});

const { items } = await client.dataset(run.defaultDatasetId).listItems();
console.log(items);
```

## Tips & Limitations

- Run daily for active watchlists; weekly for passive monitoring.
- Webhook delivery works well for compliance team Slack channels — include docket URL for 1-click access.
- Use `watchKeywords` generously — false positives are cheap to triage, false negatives miss filings.
- Pair with `regulatory-change-monitor` for cross-agency coverage.
- Archive Dataset rows weekly for long-term compliance evidence retention.

## FAQ

**How far back does history go?**

This actor monitors forward-only — new items since first run. For historical data, use the agency's own search tool.

**What timezones are used?**

All timestamps are UTC. Use your downstream pipeline to convert to agency-local time if needed.

**Does it translate non-English content?**

No — original language is preserved. Use downstream translation services if needed.

**Is the data official?**

Yes — sourced directly from official government websites and feeds. Not a third-party aggregator.

**Can I use this for legal research?**

For alerting and monitoring, yes. For litigation research, cross-verify with primary sources (agency websites) — this actor is a monitoring tool, not a legal database.

## Related Actors

Government & Regulatory cluster — explore related Apify tools:

- [EPA Enforcement Digest | ECHO Compliance Risk Monitor](https://apify.com/taroyamada/epa-enforcement-digest) — Monitor EPA ECHO all-media facility search, corporate compliance screener, and enforcement case feeds with one summary-first digest row per watched company, facility, or case feed.
- [FDA Warning Letters Digest | Summary-First Feed](https://apify.com/taroyamada/fda-warning-letter-digest) — Monitor public FDA warning letters with one summary-first digest row per configured feed.
- [Federal Register Digest | Agency Rule & Notice Monitor](https://apify.com/taroyamada/federal-register-digest) — Monitor Federal Register documents — rules, proposed rules, and notices — per configured agency feed.
- [Grants.gov Funding Digest | Opportunity Watch & Signal Digest](https://apify.com/taroyamada/grants-gov-funding-digest) — Monitor Grants.
- [NHTSA Vehicle Recall Digest | Recalls + Complaints Watch](https://apify.com/taroyamada/nhtsa-vehicle-recall-digest) — Monitor official NHTSA vehicle recall and complaint endpoints for watched model-family, VIN, and manufacturer feeds.
- [Product Safety Recall Digest | CPSC + openFDA Alerts](https://apify.com/taroyamada/product-safety-recall-digest) — Monitor CPSC saferproducts.
- [Regulatory Change Monitor API](https://apify.com/taroyamada/regulatory-change-monitor) — Monitor official regulator update feeds, government bulletin pages, and public compliance notices with one action-oriented digest row per monitored source.
- [OFAC Sanctions Change Digest | SDN List Monitor](https://apify.com/taroyamada/sanctions-change-digest) — Monitor the OFAC SDN (Specially Designated Nationals) sanctions list for additions and removals.
- [Tariff Trade Change Digest | Federal Register + HTS Monitor](https://apify.com/taroyamada/tariff-trade-change-digest) — Monitor U.
- [Treasury Fiscal Data Digest | Debt, Rates & Budget Monitor](https://apify.com/taroyamada/treasury-fiscal-data-digest) — Monitor the U.
- [USPTO Patent Monitor API | JSON + Webhook](https://apify.com/taroyamada/uspto-patent-scraper) — Search and monitor US patent filings with multi-source fallback.
- [Campaign Finance & Lobbying Digest | FEC + LDA Watch](https://apify.com/taroyamada/campaign-finance-lobbying-digest) — Monitor official FEC OpenFEC committee reports and LDA.

## Cost

**Pay Per Event**:

- `actor-start`: $0.01 (flat fee per run)
- `dataset-item`: $0.003 per output item

**Example**: 1,000 items = $0.01 + (1,000 × $0.003) = **$3.01**

No subscription required — you only pay for what you use.

 

## ⭐ Was this helpful?

If this actor saved you time, please [**leave a ★ rating**](https://apify.com/taroyamada/government-contract-award-monitor/reviews) on Apify Store. It takes 10 seconds, helps other developers discover it, and keeps updates free.

Bug report or feature request? Open an issue on the [Issues tab](https://apify.com/taroyamada/government-contract-award-monitor/issues) of this actor.