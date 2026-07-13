# Threads Scraper — Posts, Profiles, Replies & Engagement (No Login, No API Key)

[![Apify Actor](https://img.shields.io/badge/Apify-Actor-00A67E?logo=apify&logoColor=white)](https://apify.com/logiover/threads-scraper)
![No login](https://img.shields.io/badge/No%20login-required-9333EA)
![No API key](https://img.shields.io/badge/No%20API%20key-required-2ea44f)
![Pay per result](https://img.shields.io/badge/Pricing-Pay%20per%20result-1C7ED6)
![Category](https://img.shields.io/badge/Category-Social%20Media-8B5CF6)
![Export](https://img.shields.io/badge/Export-JSON%20%7C%20CSV%20%7C%20Excel-F59E0B)

### ▶️ [Run the Threads Scraper on Apify »](https://apify.com/logiover/threads-scraper)

Scrape **Threads (threads.com / threads.net)** — Meta's text-based social network — by **username, post URL, or keyword/#tag**. Pull public posts with full engagement — **likes, replies, reposts and quotes** — plus text, hashtags, mentions, media (images & videos), language, author and date, into a clean structured dataset. It needs **no login, no cookies and no API key** — thousands of records per run, exportable to JSON, CSV or Excel.

Mix all three input modes in one run, and use reply-thread expansion to multiply the number of posts you collect per profile. This is the practical, unofficial **Threads API alternative** for content analysis, social listening and building post datasets.

> **Documentation repository.** This repo is the usage & integration guide. The Actor itself runs on the Apify platform — **[open it here](https://apify.com/logiover/threads-scraper)**.

---

## 📤 What you get (output fields)

Each item is one Threads post, written to an Apify dataset:

| Field | Description |
|-------|-------------|
| `postId` / `code` / `url` | Post identifiers and canonical link |
| `text` | Full post text |
| `createdAt` | ISO 8601 timestamp |
| `lang` | Detected post language |
| `likeCount` | Number of likes |
| `replyCount` | Number of replies |
| `repostCount` | Number of reposts |
| `quoteCount` | Number of quotes |
| `isReply` | Whether the post is a reply |
| `isPaidPartnership` | Paid-partnership flag |
| `hashtags` / `mentions` | Parsed from the post text |
| `media` | Array of `{ type, url }` for images and videos |
| `author` | Username, full name, verified status and avatar |
| `fromSource` | The username, post URL or search term this post came from |
| `scrapedAt` | Scrape timestamp (ISO 8601) |

## 💡 Use cases

- **Content & competitor analysis** — see which Threads posts and formats win in your niche.
- **Brand & creator monitoring** — archive an account's output with engagement over time.
- **Social listening** — track keywords and #tags across public Threads conversations.
- **Data science & ML** — build labelled post datasets for NLP, sentiment and trend analysis.
- **Campaign & hashtag tracking** — measure reach and engagement on a branded tag.
- **Influencer research** — evaluate creators by post volume and engagement before outreach.

## 🚀 Quick start — four ways to run it

### 1. Apify Console (no code)
Open the **[Threads Scraper](https://apify.com/logiover/threads-scraper)**, click **Try for free**, and run it. Provide at least one of `usernames`, `postUrls` or `searchTerms`, keep reply expansion on for maximum volume, and run.

### 2. Apify CLI
```bash
npm install -g apify-cli
apify login
apify call logiover/threads-scraper \
  --input='{ "usernames": ["zuck", "@mosseri"], "includeReplies": true, "maxResults": 0 }'
```

### 3. API / curl (run synchronously and get dataset items)
```bash
curl -X POST "https://api.apify.com/v2/acts/logiover~threads-scraper/run-sync-get-dataset-items?token=YOUR_APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{ "searchTerms": ["#ai", "startup"], "maxResults": 0 }'
```

### 4. apify-client (JavaScript & Python)
See **[examples/javascript.md](examples/javascript.md)** and **[examples/python.md](examples/python.md)**. In short:

```js
import { ApifyClient } from 'apify-client';
const client = new ApifyClient({ token: 'YOUR_APIFY_TOKEN' });
const run = await client.actor('logiover/threads-scraper').call({
  usernames: ['zuck'],
  includeReplies: true,
  maxResults: 0,
});
const { items } = await client.dataset(run.defaultDatasetId).listItems();
console.log(items);
```

## 📥 Input

Provide **at least one** of `usernames`, `postUrls` or `searchTerms`. Everything else is optional.

| Field | Type | Description | Default |
|-------|------|-------------|---------|
| `usernames` | array | Threads @handles or profile URLs (e.g. `["zuck", "@mosseri"]`). | – |
| `postUrls` | array | Threads post URLs (post + visible reply thread). | – |
| `searchTerms` | array | Keywords or #tags to search (e.g. `["ai", "#travel"]`). | – |
| `maxResults` | integer | Max posts per target (timeline + expanded replies). `0` = unlimited (recommended for volume). | `0` |
| `includeReplies` | boolean | Also collect each target post's reply thread. Main volume multiplier. | `true` |
| `expandFromProfiles` | boolean | Expand reply threads of posts collected from profiles. | `true` |
| `expandFromSearch` | boolean | Expand reply threads of posts returned by searches / tags. | `false` |
| `maxExpandPerTarget` | integer | How many of a target's own posts to expand. | `30` |
| `maxRepliesPerPost` | integer | Cap on replies kept per expanded post. | `50` |
| `proxyConfiguration` | object | Residential proxy recommended (default: Apify Proxy · RESIDENTIAL · US). | RESIDENTIAL · US |

> **Tip:** breadth wins — add many handles, tags and post URLs in one run; they aggregate and deduplicate by post id automatically. Prefix with `#` for tags, or use plain keywords for full-text search. Both `threads.com` and `threads.net` handles/URLs are accepted.

## 📦 Output — sample record (shape only)

Field names and types below; values are placeholders.

```json
{
  "postId": "...",
  "code": "...",
  "url": "https://www.threads.com/@username/post/...",
  "text": "...",
  "createdAt": "2026-05-27T14:02:00.000Z",
  "lang": "en",
  "likeCount": 0,
  "replyCount": 0,
  "repostCount": 0,
  "quoteCount": 0,
  "isReply": false,
  "isPaidPartnership": false,
  "hashtags": [],
  "mentions": [],
  "media": [{ "type": "image", "url": "..." }],
  "author": {
    "id": "...",
    "username": "...",
    "fullName": "...",
    "isVerified": true,
    "profilePicUrl": "..."
  },
  "fromSource": "...",
  "scrapedAt": "2026-07-06T12:00:00.000Z"
}
```

## 🔌 Integrations & automation

- **Schedules** — run daily or weekly on Apify to track handles, tags and conversations over time.
- **Webhooks** — trigger downstream systems when a run finishes.
- **Google Sheets / Amazon S3** — export dataset items directly.
- **Zapier · Make · n8n · Pipedream** — connect the Actor to thousands of apps through Apify, or call the REST API from any backend.
- **Apify API** — pull results programmatically in JSON, CSV, JSONL, Excel or XML.

## 📁 Export formats

Every run is stored in an Apify dataset, downloadable as **CSV, JSON, JSONL, Excel (XLSX) or XML**.

## ❓ FAQ

### Is this a Threads API alternative?
Yes. There is no public Threads data API, so this Actor is the practical way to export post data — give it usernames, post URLs or keywords and run, with no developer account or app keys.

### Does it need a Threads or Instagram login?
No. It reads public pages only — no login and no cookies you provide. There is no account involved.

### Can it scrape a Threads profile without an API key?
Yes. Point it at any @handle to collect a public profile's recent posts and engagement — no API key and no login.

### How do I search Threads posts by hashtag or keyword?
Put keywords or #tags in `searchTerms` and the Actor pulls matching public posts with full engagement — likes, replies, reposts and quotes.

### Can it scrape replies to a Threads post?
Yes — pass the post URL and it returns the post plus its visible reply thread. This also powers the profile volume multiplier via reply expansion.

### Which domains work — threads.com or threads.net?
Both. `threads.com` and `threads.net` handles and URLs are accepted interchangeably.

### How many results can I get per run?
Run many handles, tags and post URLs together and enable reply expansion to reach several thousand posts per run. Every post is deduplicated by id across the run.

### How do I export Threads data to CSV or Excel?
Run the Actor, then download the dataset as **CSV, JSON, Excel or XML**, or pull it via the Apify API.

### Do I need a proxy?
The Actor defaults to Apify Proxy (RESIDENTIAL, US), which is recommended — just keep the default configuration.

## 🔗 Related actors by logiover

- **[X / Tweet Scraper](https://apify.com/logiover/x-tweet-scraper)** — scrape X (Twitter) tweets & engagement.
- **[Substack Newsletter Scraper](https://apify.com/logiover/substack-newsletter-scraper)** — newsletter posts & authors.

Browse the full suite of **[180+ logiover scrapers on Apify Store](https://apify.com/logiover)** across social media, jobs, e-commerce, real estate and B2B data.

---

📄 **Documentation only** — the Actor runs on the Apify platform.
▶️ **Run it:** https://apify.com/logiover/threads-scraper

Licensed under the MIT License. Not affiliated with Meta Platforms, Inc. Use scraped public data in line with applicable laws (including GDPR/CCPA).
