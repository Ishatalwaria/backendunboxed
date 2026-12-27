# 📦 UNBOXED #13 · GOOGLE SEARCH
### Google ke paas internet ki copy hai? (Does Google have a copy of the internet?)

<p align="center">
  <img src="media/cover.png" width="300" alt="Reel cover: Google ke paas internet ki copy hai?!" />
</p>

▶️ **Watch the reel:** [media/reel.mp4](media/reel.mp4) (1 min 57 s, 1080×1920, Hinglish)
📲 **Instagram:** [@backendunboxed](https://www.instagram.com/backendunboxed/)

---

## TL;DR

**Not of the whole internet.** When you search, Google doesn't go out and look through websites. It looks in an **index** it prepared earlier, made from *selected* pages.

1. **Crawl:** a program called Googlebot visits pages and follows their links.
2. **Index:** Google records which words appear on which pages.
3. **Search:** it finds the matching pages in the index and ranks them.

Three backend lessons hide here: **precompute, priority queue and backpressure.**

> **Google isliye tez nahi ki woh tez dhoondhta hai… usne pehle hi dhoondh rakha hai.**
> Google isn't fast because it searches fast. It has already done the searching.

*This is about normal web results. AI answers and live data, such as scores, can work differently.*

---

## 1. The system in one picture

```
      BEFORE YOU SEARCH (all day, every day)                    WHEN YOU SEARCH
 ───────────────────────────────────────────────────           ────────────────
  links + sitemaps                                               "best chai"
        │                                                             │
        ▼                                                             ▼
  CRAWL QUEUE ─► GOOGLEBOT ─► RENDER ─► CANONICAL ─► INVERTED INDEX ─► RANKING ─► results
        ▲        robots.txt?  (headless) (1 per group)  best → 2, 5, 9
        │        site slow?                             chai → 5, 7, 9
        └─ new links ─┘                                    ∩ → 5, 9
```

<p align="center">
  <img src="media/frame-nahi.jpg" width="240" alt="An empty road under a sign that says Internet, with the words Gaya hi nahi" />
</p>

---

## 2. Crawl: Googlebot khud ghoomta hai

There is **no central list** of all web pages, so Google has to keep looking.

1. Googlebot takes an address from the **crawl queue**.
2. It checks the site's **robots.txt** to see where it may go.
3. It sends an **HTTP request** and downloads the page.
4. It reads the HTML, pulls out the **links** and adds new ones to the queue.
5. Repeat.

A website can also hand over its own list of pages, called a **sitemap**.

<p align="center">
  <img src="media/frame-noregistry.jpg" width="200" alt="A board titled Master List is stamped Khaali, meaning empty" />
  <img src="media/frame-links.jpg" width="200" alt="From page 2, three links lead to pages 5, 7 and 9" />
  <img src="media/frame-queue.jpg" width="200" alt="Page addresses ride on a conveyor belt called Crawl Queue" />
  <img src="media/frame-sitemap.jpg" width="200" alt="A website owner holds up a sitemap listing chai, menu and contact" />
</p>

### Being polite
If a site slows down, or answers with server errors or **429 Too Many Requests**, Google crawls it less.

<p align="center">
  <img src="media/frame-robots.jpg" width="240" alt="A robots.txt board: Allow /blog, Disallow /admin" />
  <img src="media/frame-slow429.jpg" width="240" alt="A server counter shows 429 Too Many Requests" />
</p>

---

## 3. Render: bina window ka Chrome

Many pages are almost empty until their JavaScript runs. So Google opens the page in **headless Chromium**, a browser with no visible window, and runs the JavaScript.

*Chromium is the open-source project that Chrome is built from.*

<p align="center">
  <img src="media/frame-render.jpg" width="240" alt="A blank house before its JavaScript runs" />
  <img src="media/frame-rendered.jpg" width="240" alt="After running JavaScript, the house becomes a chai shop" />
</p>

### Ek jaise pages: canonical
Similar pages are grouped into a **cluster**. One page, the **canonical**, represents the group. The others may still appear in some cases.

<p align="center">
  <img src="media/frame-cluster.jpg" width="240" alt="Ten identical houses are pulled into one cluster" />
  <img src="media/frame-canonical.jpg" width="240" alt="One house gets a gold star as the canonical page" />
</p>

---

## 4. Inverted index: kitaab ke peeche waala index

A normal page tells you which words it contains. An **inverted index** flips that: for each word, it tells you which pages contain it.

| Word | Postings list |
|---|---|
| best | 2, 5, 9 |
| chai | 5, 7, 9 |

To answer **best chai**, take the pages found in both lists: **5 and 9**. This is an **intersection**. Because the lists are sorted, one walk through both is enough.

<p align="center">
  <img src="media/frame-book.jpg" width="240" alt="The index of a book: chai is on pages 5, 7 and 9" />
  <img src="media/frame-postings.jpg" width="240" alt="A drawer marked chai holds cards 5, 7 and 9" />
  <img src="media/frame-intersection.jpg" width="240" alt="Cards 5 and 9 are common to the best and chai drawers" />
</p>

*Page numbers are examples. Real matching also handles spelling, synonyms and meaning.*

### Ranking: upar kaun?
Google says it uses **hundreds of factors**. Relevance and location matter. **PageRank**, which treats links as a sign of importance, is still one of its core systems, though it has changed a lot since it launched.

<p align="center">
  <img src="media/frame-ranking.jpg" width="240" alt="Pages 5 and 9 stand on a podium beside signals named PageRank, Relevance and Location" />
</p>

---

## 5. Our test: read everything, or look it up?

We made **1 lakh fake pages** of 200 words each and looked for one word.

| Method | Time for one search |
|---|---|
| **Full scan:** read every page | 110–200 ms over five runs |
| **Index lookup** | well under 1 ms |
| Building the index first | 4–8 s, once |

Both methods found exactly the same pages.

<p align="center">
  <img src="media/frame-fullscan.jpg" width="240" alt="A person runs along endless shelves as the stopwatch passes 100 milliseconds" />
  <img src="media/frame-lookup.jpg" width="240" alt="One drawer opens and the stopwatch shows under 1 millisecond" />
</p>

> **Limits:** this is a toy test in one computer's memory. It shows the idea, not Google's speed.

---

## 6. So, is there a copy?

**Poori nahi.** Google stores information from chosen pages, not the whole internet.

| Fact | Number |
|---|---|
| Google's index today | Hundreds of billions of pages (so "100 billion+" in the reel) |
| Unique URLs Google had already found by **2008** | 1 trillion, and it said it didn't index them all |

- Google doesn't crawl every page it discovers, and doesn't index every page it crawls.
- Pages **behind a login** and **low-quality** pages usually stay out.
- Google used to show a "Cached" link to its saved copy of a page. That was retired in 2024. It doesn't publish how much of each page it keeps today.

<p align="center">
  <img src="media/frame-index.jpg" width="240" alt="A giant wall of drawers with the sign Index, 100 billion plus pages" />
  <img src="media/frame-login.jpg" width="240" alt="A locked house marked Login is not in the index" />
</p>

---

## 7. The twist: robots.txt page ko chhupata nahi

You wrote `Disallow: /page`. The address can **still appear** in search.

`robots.txt` only asks crawlers not to **visit**. If another site links to your page, Google knows the address exists and may show it without a description.

<p align="center">
  <img src="media/frame-disallow.jpg" width="240" alt="Disallow slash page is painted on the robots.txt board" />
  <img src="media/frame-shown.jpg" width="240" alt="A neighbour's sign points to the page and its address shows up as a search result" />
</p>

### How to really keep a page out

| You want | Use | Watch out |
|---|---|---|
| Less crawling | `robots.txt` | Doesn't hide the address |
| Not in search results | `noindex` | Googlebot must be **allowed in** to read it |
| Private | A **password** or login | The only one of the three that protects the content |

> **The trap:** if you block a page in robots.txt *and* add `noindex`, Google never opens the page, so it never sees the `noindex`.

<p align="center">
  <img src="media/frame-noindex.jpg" width="240" alt="Googlebot walks up to the door and reads the noindex tag" />
  <img src="media/frame-blocked.jpg" width="240" alt="With the gate closed, Googlebot never sees the tag on the door" />
  <img src="media/frame-password.jpg" width="240" alt="A padlock and keypad on the door" />
</p>

And don't list secret paths in robots.txt. Anyone can read that file, and bad bots can ignore it.

---

## 8. Three backend lessons

### ① Precompute: kaam pehle karo
Pay once when you build the index, and every search after that is quick.

<p align="center">
  <img src="media/frame-precompute.jpg" width="240" alt="A cook chops vegetables before any order arrives" />
  <img src="media/frame-order.jpg" width="240" alt="The order arrives and the plate is ready at once" />
</p>

> 🧠 **System design idea:** if you read far more often than you write, do the work at write time. A database index is the same idea.
> **The cost:** extra storage, slower writes, and answers that can be slightly old.

### ② Priority queue: zaroori kaam pehle
Google can't crawl everything, so important pages go first. Google calls a site's share its **crawl budget**.

<p align="center">
  <img src="media/frame-priority.jpg" width="240" alt="A gold slip marked news moves ahead of the ordinary pages" />
</p>

> 🧠 **System design idea:** when work exceeds capacity, order it by importance, not by arrival time. Make sure low-priority work still gets a turn.

### ③ Backpressure: saamne waala thak raha hai, toh dheere
When a server struggles, sending more requests makes it worse.

<p align="center">
  <img src="media/frame-backpressure.jpg" width="240" alt="Request boxes pile up in front of a tired server" />
  <img src="media/frame-slowdown.jpg" width="240" alt="Fewer requests arrive and the light turns green" />
</p>

> 🧠 **System design idea:** treat `429` and slow replies as a signal. Slow down, wait longer between retries, and limit the size of your queues.

*"Priority queue" and "backpressure" are our names for what Google describes.*

---

## 9. What the reel left out

- **Googlebot reads only the first 2 MB** of a page's HTML. For a PDF, it's 64 MB.
- **Changes aren't instant.** A re-crawl can take a few days to a few weeks.
- **You can't pay** Google to crawl your site more often or rank it higher.
- **Check your own site:** search `site:yourwebsite.com` to get an idea of what is indexed. It isn't a complete count.

---

## 10. Interview answer in 30 seconds

> "A search engine has two parts. Offline, a crawler takes URLs from a queue, checks robots.txt, fetches and renders pages, removes duplicates and builds an inverted index from words to page IDs. Online, a query looks up the postings list for each word, intersects them and ranks the results. The index is split across many machines, so each one searches a small part and the results are merged. It is fast because the expensive work happens before the query."

**Likely follow-ups:** How do you avoid crawling the same URL twice? How do you split the index: by document or by word? How do you keep it fresh? How do you avoid overloading one website?

*Splitting the index across machines wasn't in the reel. It is standard search engine design.*

---

## 11. Glossary

| Term | Meaning |
|---|---|
| **Web crawler** | A program that visits pages by following links |
| **Googlebot** | Google's web crawler |
| **Crawl queue** | Addresses waiting to be visited |
| **Sitemap** | A site's own list of its pages |
| **robots.txt** | A file that tells crawlers where not to go |
| **429** | The HTTP code for "too many requests" |
| **Headless browser** | A browser that runs without a visible window |
| **Deduplication** | Grouping pages with the same content |
| **Canonical** | The page chosen to represent a group |
| **Inverted index** | A map from each word to the pages that contain it |
| **Postings list** | The list of pages for one word |
| **Intersection** | The pages found in every list |
| **PageRank** | A score that treats links as a sign of importance |
| **noindex** | A tag that asks search engines not to list a page |
| **Crawl budget** | How much Google can and wants to crawl on a site |
| **Backpressure** | Slowing down when the receiver can't keep up |

---

## 12. Sources

- Google Search Central: [How Search works](https://developers.google.com/search/docs/fundamentals/how-search-works) · [robots.txt introduction](https://developers.google.com/search/docs/crawling-indexing/robots/intro) · [noindex](https://developers.google.com/search/docs/crawling-indexing/block-indexing) · [Crawl budget](https://developers.google.com/crawling/docs/crawl-budget) · [JavaScript basics](https://developers.google.com/search/docs/crawling-indexing/javascript/javascript-seo-basics) · [Sitemaps](https://developers.google.com/search/docs/crawling-indexing/sitemaps/overview) · [Asking for a recrawl](https://developers.google.com/search/docs/crawling-indexing/ask-google-to-recrawl) · [Inside Googlebot, March 2026](https://developers.google.com/search/blog/2026/03/crawler-blog-post)
- Google: [Index size](https://www.google.com/intl/en_us/search/howsearchworks/how-search-works/organizing-information/) · [Ranking results](https://www.google.com/intl/en_us/search/howsearchworks/how-search-works/ranking-results/) · [Ranking systems guide](https://developers.google.com/search/docs/appearance/ranking-systems-guide) · [2008: 1 trillion URLs](https://googleblog.blogspot.com/2008/07/we-knew-web-was-big.html)
- Chromium: [Project home](https://www.chromium.org/Home/) · [Headless mode](https://developer.chrome.com/docs/chromium/headless)
- Standard: [Robots Exclusion Protocol, RFC 9309](https://www.rfc-editor.org/rfc/rfc9309.txt)
- Paper: [Brin and Page, 1998 (PDF)](https://research.google.com/pubs/archive/334.pdf)
- Reported: [Cached link retired](https://searchengineland.com/google-search-officially-retires-cache-link-437122)
- Timings: our own test, 23 December 2026

---

*Backend Unboxed is an independent educational series and is not affiliated with Google.*
