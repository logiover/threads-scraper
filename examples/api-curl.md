# API / curl — Threads Scraper

Call the [Threads Scraper](https://apify.com/logiover/threads-scraper) over the Apify REST API. Replace `YOUR_APIFY_TOKEN` with your token from https://console.apify.com/account/integrations.

## Run synchronously and get dataset items

```bash
curl -X POST "https://api.apify.com/v2/acts/logiover~threads-scraper/run-sync-get-dataset-items?token=YOUR_APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
    "usernames": ["zuck", "@mosseri"],
    "includeReplies": true,
    "maxResults": 0
  }'
```

## Get results as CSV

```bash
curl -X POST "https://api.apify.com/v2/acts/logiover~threads-scraper/run-sync-get-dataset-items?token=YOUR_APIFY_TOKEN&format=csv" \
  -H "Content-Type: application/json" \
  -d '{ "searchTerms": ["#ai"], "expandFromSearch": true }' \
  -o threads.csv
```

## Keyword social listening (async run for large jobs)

```bash
# 1) Start the run
curl -X POST "https://api.apify.com/v2/acts/logiover~threads-scraper/runs?token=YOUR_APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{ "searchTerms": ["startup", "#travel", "ai"], "expandFromSearch": true, "maxResults": 0 }'
# → note the "id" and "defaultDatasetId" in the response
```

```bash
# 2) Poll run status
curl "https://api.apify.com/v2/actor-runs/RUN_ID?token=YOUR_APIFY_TOKEN"
```

```bash
# 3) Fetch dataset items once SUCCEEDED
curl "https://api.apify.com/v2/datasets/DATASET_ID/items?token=YOUR_APIFY_TOKEN&format=json"
```

## Single post + its reply thread

```bash
curl -X POST "https://api.apify.com/v2/acts/logiover~threads-scraper/run-sync-get-dataset-items?token=YOUR_APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{ "postUrls": ["https://www.threads.com/@zuck/post/EXAMPLECODE"], "maxRepliesPerPost": 100 }'
```

`format` accepts `json`, `csv`, `xlsx`, `xml` and `jsonl`.

> 📄 Documentation only. ▶️ Run it: https://apify.com/logiover/threads-scraper
