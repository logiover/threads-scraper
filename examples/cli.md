# Apify CLI — Threads Scraper

Run the [Threads Scraper](https://apify.com/logiover/threads-scraper) from your terminal. These snippets call the hosted Actor; nothing runs locally.

## Install & log in

```bash
npm install -g apify-cli
apify login   # paste your API token from https://console.apify.com/account/integrations
```

## Run: profiles (max volume with reply expansion)

```bash
apify call logiover/threads-scraper --input='{
  "usernames": ["zuck", "@mosseri"],
  "includeReplies": true,
  "maxResults": 0
}'
```

## Run: a single post + its reply thread

```bash
apify call logiover/threads-scraper --input='{
  "postUrls": ["https://www.threads.com/@zuck/post/EXAMPLECODE"],
  "maxRepliesPerPost": 100
}'
```

## Run: keyword / hashtag social listening

```bash
apify call logiover/threads-scraper --input='{
  "searchTerms": ["startup", "#travel", "ai"],
  "expandFromSearch": true,
  "maxResults": 0
}'
```

## Run: mixed input (handles + tag)

```bash
apify call logiover/threads-scraper --input='{
  "usernames": ["natgeo"],
  "searchTerms": ["#ai"],
  "includeReplies": true
}'
```

## Read input from a file

```bash
cat > input.json <<'JSON'
{
  "usernames": ["mosseri", "zuck"],
  "includeReplies": true,
  "maxExpandPerTarget": 30,
  "maxRepliesPerPost": 50
}
JSON

apify call logiover/threads-scraper --input="$(cat input.json)"
```

Export formats available from the Console or API: **CSV, JSON, JSONL, Excel, XML**.

> 📄 Documentation only. ▶️ Run it: https://apify.com/logiover/threads-scraper
