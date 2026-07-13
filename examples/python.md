# Python (apify-client) — Threads Scraper

Call the [Threads Scraper](https://apify.com/logiover/threads-scraper) from Python with the official `apify-client`.

## Install

```bash
pip install apify-client
```

## Run and read results

```python
from apify_client import ApifyClient

client = ApifyClient("YOUR_APIFY_TOKEN")

run = client.actor("logiover/threads-scraper").call(run_input={
    "usernames": ["zuck", "@mosseri"],
    "includeReplies": True,
    "maxResults": 0,
})

items = list(client.dataset(run["defaultDatasetId"]).iterate_items())
print(f"Got {len(items)} posts")

for post in items:
    author = (post.get("author") or {}).get("username")
    print(f"@{author} — {post.get('likeCount')} likes / {post.get('replyCount')} replies")
```

## Keyword / hashtag social listening

```python
run = client.actor("logiover/threads-scraper").call(run_input={
    "searchTerms": ["startup", "#travel", "ai"],
    "expandFromSearch": True,
    "maxResults": 0,
})
items = list(client.dataset(run["defaultDatasetId"]).iterate_items())
print(f"{len(items)} matching posts")
```

## Export posts to CSV (pandas)

```python
import pandas as pd

run = client.actor("logiover/threads-scraper").call(run_input={
    "usernames": ["natgeo"],
    "includeReplies": True,
})

rows = list(client.dataset(run["defaultDatasetId"]).iterate_items())
pd.DataFrame(rows).to_csv("threads_natgeo.csv", index=False)
print("Saved threads_natgeo.csv")
```

## Rank a profile's posts by likes

```python
run = client.actor("logiover/threads-scraper").call(run_input={
    "usernames": ["mosseri"],
    "includeReplies": True,
})

items = list(client.dataset(run["defaultDatasetId"]).iterate_items())
top = sorted(
    [p for p in items if not p.get("isReply")],
    key=lambda p: p.get("likeCount") or 0,
    reverse=True,
)[:20]
for p in top:
    print(p.get("url"), p.get("likeCount"), p.get("replyCount"))
```

> 📄 Documentation only. ▶️ Run it: https://apify.com/logiover/threads-scraper
