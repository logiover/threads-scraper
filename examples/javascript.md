# JavaScript (apify-client) — Threads Scraper

Call the [Threads Scraper](https://apify.com/logiover/threads-scraper) from Node.js with the official `apify-client`.

## Install

```bash
npm install apify-client
```

## Run and read results

```js
import { ApifyClient } from 'apify-client';

const client = new ApifyClient({ token: 'YOUR_APIFY_TOKEN' });

const run = await client.actor('logiover/threads-scraper').call({
  usernames: ['zuck', '@mosseri'],
  includeReplies: true,
  maxResults: 0,
});

const { items } = await client.dataset(run.defaultDatasetId).listItems();
console.log(`Got ${items.length} posts`);

for (const post of items) {
  console.log(`@${post.author?.username} — ${post.likeCount} likes / ${post.replyCount} replies`);
}
```

## Keyword / hashtag social listening

```js
const run = await client.actor('logiover/threads-scraper').call({
  searchTerms: ['startup', '#travel', 'ai'],
  expandFromSearch: true,
  maxResults: 0,
});

const { items } = await client.dataset(run.defaultDatasetId).listItems();
console.log(`${items.length} matching posts`);
```

## Rank a profile's posts by engagement

```js
const run = await client.actor('logiover/threads-scraper').call({
  usernames: ['natgeo'],
  includeReplies: true,
});

const { items } = await client.dataset(run.defaultDatasetId).listItems();
const top = items
  .filter((p) => !p.isReply)
  .sort((a, b) => (b.likeCount || 0) - (a.likeCount || 0))
  .slice(0, 20);

console.log(top.map((p) => ({ url: p.url, likes: p.likeCount, replies: p.replyCount })));
```

## Single post + its reply thread

```js
const run = await client.actor('logiover/threads-scraper').call({
  postUrls: ['https://www.threads.com/@zuck/post/EXAMPLECODE'],
  maxRepliesPerPost: 100,
});
```

> 📄 Documentation only. ▶️ Run it: https://apify.com/logiover/threads-scraper
