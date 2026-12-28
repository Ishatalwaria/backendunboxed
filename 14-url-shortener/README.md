# 📦 UNBOXED #14 · URL SHORTENER
### India Gate ka link itna lamba… share kiya toh chhota? (How does a 168-character link become 41?)

<p align="center">
  <img src="media/cover.png" width="300" alt="Reel cover: URL Shortener, 168 akshar ka link, 41 mein kaise?!" />
</p>

▶️ **Watch the reel:** [media/reel.mp4](media/reel.mp4) (110 s, 1080×1920, Hinglish)
📲 **Instagram:** [@backendunboxed](https://www.instagram.com/backendunboxed/)

---

## TL;DR

Open India Gate on Google Maps and the link in the address bar is **168 characters** long. Tap **Share** and you get `maps.app.goo.gl/seDbftikyPLQMs4T7`: **41 characters**. Nothing was compressed.

- The short code is just a **key**. The server keeps a **key-value store**: code → long URL.
- Opening the link is a **look-up**, and the server answers **`302 Found`** with the long URL in the **`Location` header**. Your browser follows it.
- The interesting parts are **making the code** (hashing vs counter + base62), **serving lakhs of clicks** (cache), and **keeping codes unguessable**.

The twist: short codes are easy to **guess**. Researchers scanned old 5-character Maps links and found crores of them, some with driving directions starting at people's homes. So Google made the codes longer.

> **Short link chhota dikhta hai… par uske peeche ek poora database khada hai.**
> A short link looks tiny, but a whole database stands behind it.

---

## 1. Not compression: a look-up

<p align="center">
  <img src="media/frame-long-link.jpg" width="200" alt="A giant paper sheet over the road shows the long Google Maps URL for India Gate, with a 168 CHARACTERS tag" />
  <img src="media/frame-share.jpg" width="200" alt="Phone share sheet showing maps.app.goo.gl/seDbftikyPLQMs4T7, tagged 41 CHARACTERS" />
  <img src="media/frame-compress-no.jpg" width="200" alt="A press labelled COMPRESS? with a red cross: Nahi!" />
</p>

17 characters can't hold the information in a 168-character URL: the coordinates, the place ID and the map state. So the code doesn't *contain* the URL. It *points* to it.

| Link | Length |
|---|---|
| `https://www.google.com/maps/place/India+Gate/@28.612912,77.2295097,17z/data=!4m6!3m5!1s0x390ce2daa9eb4d0b:0x717971125923e5d!8m2!3d28.612912!4d77.2295097!16zL20vMDM1bWMz` | 168 |
| `https://maps.app.goo.gl/seDbftikyPLQMs4T7` | 41 |

---

## 2. The key-value store

<p align="center">
  <img src="media/frame-key.jpg" width="200" alt="A big brass key labelled KEY in front of the pigeonhole wall" />
  <img src="media/frame-kv-store.jpg" width="200" alt="A post-office wall of pigeonholes, each labelled with a short code: KEY-VALUE STORE" />
  <img src="media/frame-key-value.jpg" width="200" alt="The plate seDbftikyPLQMs4T7 (KEY · CODE) with the rolled-up long URL inside (VALUE · LONG URL)" />
</p>

```
  KEY (code)            VALUE (long URL)
  ───────────────────   ─────────────────────────────────────────────
  seDbftikyPLQMs4T7  →  https://www.google.com/maps/place/India+Gate/…
  a7Kq2Z             →  https://…
  4c92               →  https://…
```

The whole service is two operations:

| Operation | When | What it does |
|---|---|---|
| **Write** (shorten) | Once, when you tap Share | Make a new code, store `code → long URL` |
| **Read** (redirect) | Every time anyone opens it | Find the long URL by code, send the browser there |

> 🧠 **System design idea:** if every request is "get the value for this exact key", a key-value store (or any table with the code as primary key) is the simplest and fastest fit.

---

## 3. The redirect: `302 Found`

<p align="center">
  <img src="media/frame-lookup.jpg" width="200" alt="A clerk at the pigeonhole wall: LOOK-UP" />
  <img src="media/frame-302.jpg" width="200" alt="A signpost flips to 302 FOUND → GO THERE, with a tag LOCATION: google.com/maps/place/India+Gate/…" />
</p>

We opened the real short link (23 Dec 2026) and looked at the server's reply:

- **`302 Found`** means "the thing you want is over there, for now".
- **`no-store`** tells the browser not to remember the answer.
- **`Location`** carries the long URL. The browser goes there by itself; you never see this step.
- Change one letter of the code and you get **404**: the key doesn't exist.

---

## 4. Making the code, way 1: hashing

<p align="center">
  <img src="media/frame-mixer.jpg" width="200" alt="A HASH (MD5) mixer pushes out a fingerprint strip; scissors cut off the first 6 characters a7Kq2Z" />
  <img src="media/frame-collision.jpg" width="200" alt="Two different rolled URLs land in the same red pigeonhole a7Kq2Z: COLLISION" />
  <img src="media/frame-tally.jpg" width="200" alt="A chalkboard: 10,00,000 LINKS, hash → pehle 6 akshar, 6 COLLISIONS" />
  <img src="media/frame-check-db.jpg" width="200" alt="Before filing, the clerk checks the pigeonhole: CHECK DB ✓" />
</p>

Put the URL through a hash function (MD5, SHA-256…), which gives a fixed-size **fingerprint**, and keep the first few characters.

**Problem: collisions.** Two different URLs can get the same first few characters. We tested it: MD5 of 10 lakh different URLs, keeping the first *k* base62 characters.

| Code length | Possible codes | Collisions in 10 lakh URLs (measured) | Birthday-maths estimate *n²/2N* |
|---|---|---|---|
| 5 | 62⁵ ≈ 91.6 crore | **537** | ≈ 546 |
| 6 | 62⁶ ≈ 5,680 crore | **6** | ≈ 9 |
| 7 | 62⁷ ≈ 3.5 lakh crore | **0** | ≈ 0.14 |

Collisions grow with the **square** of the number of links (the birthday problem), so a busy service hits them all the time. Fix: **check the database before saving**, and on a clash, add something (a counter, a salt) and hash again.

---

## 5. Making the code, way 2: counter + base62

<p align="center">
  <img src="media/frame-counter.jpg" width="200" alt="A token machine showing 57: WAY 2: COUNTER" />
  <img src="media/frame-base62.jpg" width="200" alt="A BASE62 dial with rings 0-9, a-z, A-Z turns 10,00,000 into 4c92" />
</p>

Give every new link the **next number** from a counter, then write that number in **base62**: digits `0–9`, then `a–z`, then `A–Z`.

```
1,000,000 = 4·62³ + 12·62² + 9·62 + 2   →   "4" "c" "9" "2"   →   4c92
```

| | Hashing | Counter + base62 |
|---|---|---|
| Collisions | Possible, must check | **Never**: every number is used once |
| Same URL twice | Same code (can be a feature) | Two different codes |
| Code length | Fixed (you choose) | Grows slowly: 7 characters = 62⁷ ≈ **3.5 lakh crore** codes |
| Catch | Extra DB read on every write | The counter itself must be unique across servers, and codes are **guessable** (see §7) |

For many servers, each one can grab a **block of numbers** (say 1,000 at a time) from a central counter, so they don't fight over every single number.

---

## 6. Scale: read-heavy → cache, and 301 vs 302

<p align="center">
  <img src="media/frame-read-heavy.jpg" width="200" alt="A crowd at the counter: 1 WRITE, LAKHON READS" />
  <img src="media/frame-cache.jpg" width="200" alt="A front-desk drawer CACHE · MEMORY opens while the DATABASE archive shelves behind stay quiet" />
</p>

A link is written **once** and read **lakhs of times**: a **read-heavy** system. So put a **cache** (in-memory store like Redis or Memcached) in front of the database:

```
GET /seDbftikyPLQMs4T7
   │
   ├─ cache hit?  ── yes ──► 302 Location: <long URL>      (microseconds)
   │
   └─ no ─► database ─► put in cache ─► 302 Location: <long URL>
```

A few viral links get most of the clicks, so even a small cache answers most requests.

### 301 vs 302

<p align="center">
  <img src="media/frame-301.jpg" width="200" alt="A visitor walks away with a 301 · YAAD note; the click counter stays at 1" />
  <img src="media/frame-302-clicks.jpg" width="200" alt="Every visit comes back to the desk: 302 · NO-STORE, CLICKS: 2" />
</p>

| | **301 Moved Permanently** | **302 Found** |
|---|---|---|
| Browser | May **remember** it and skip the server next time | Asks the server **every time** |
| Server load | Lower | Higher |
| Click counting | Misses repeat clicks | **Counts every click** |
| Can change the target later? | Hard: browsers have cached it | Yes |
| Who uses it (we measured) | bit.ly test path: 301 + `max-age=90` | **Google Maps: 302 + `no-store`** |

> 🧠 **System design idea:** caching at the edge saves load but hides traffic from you. Pick based on what you need: fewer requests (301) or analytics and control (302).

---

## 7. The twist: short codes are guessable

<p align="center">
  <img src="media/frame-twist-lock.jpg" width="200" alt="A five-dial combination lock: 5 CHARS, 2016 · RESEARCH" />
  <img src="media/frame-scan.jpg" width="200" alt="A wall of lockers, many opened: 2.4 CRORE LINKS" />
  <img src="media/frame-directions.jpg" width="200" alt="A map slip with a dotted route starting at a house icon: 10% DIRECTIONS" />
</p>

A short code space is small enough to **scan**: just try every code.

- In **2016**, Cornell Tech researchers Vitaly Shmatikov and Martin Georgiev published *"Gone in Six Characters"*.
- Old `goo.gl/maps` links used **5 characters**. Scanning a random part of that space, they found **23,965,718 (~2.4 crore) live links**.
- About **10%** were **driving directions**, and many of those started at a single-family home: enough to guess who asked for directions to a clinic, a school or a shop.
- Google responded by making new Maps codes **11–12 characters** and limiting scanning.

<p align="center">
  <img src="media/frame-17-chars.jpg" width="240" alt="The ticket maps.app.goo.gl/seDbftikyPLQMs4T7: 17 CHARS · HUMARA LINK, ~3 × 10^30 COMBINATIONS" />
</p>

Our India Gate link today has **17 characters**: 62¹⁷ ≈ **3 × 10³⁰** combinations. Even trying a billion codes a second, you'd essentially never hit a real one.

---

## 8. Three backend lessons

### ① Unique ID generation
Either hash and **check for collisions**, or use a **counter + base62** that can't collide. At scale, hand out number ranges or use a distributed ID scheme (like Snowflake-style IDs).

<p align="center">
  <img src="media/frame-lesson-unique.jpg" width="240" alt="The token machine and the hash mixer side by side: UNIQUE ✓, CHECK DB ✓" />
</p>

> 🧠 **System design idea:** every system that hands out IDs (orders, payments, users) faces the same choice: random and checked, or sequential and guaranteed.

### ② Cache the hot path
The redirect is the hot path: it runs lakhs of times per write. Keep it in **memory**, and keep the database for misses and writes.

<p align="center">
  <img src="media/frame-lesson-cache.jpg" width="240" alt="The cache cabinet at the desk: HOT PATH → MEMORY" />
</p>

> 🧠 **System design idea:** find the one request that runs most often and make *that* fast. Everything else can be slower.

### ③ Unguessable IDs
Sequential codes (`…41, …42, …43`) are easy to walk through. For anything **private**, use **long, random** IDs, and add access checks where it matters.

<p align="center">
  <img src="media/frame-lesson-guessable.jpg" width="200" alt="Pigeonholes labelled …41, …42, …43 with a red GUESSABLE tag" />
  <img src="media/frame-lesson-unguessable.jpg" width="200" alt="One long random code seDbftikyPLQM… with a green UNGUESSABLE ✓ tag" />
</p>

> 🧠 **System design idea:** an unguessable URL is not real security, but if a link *is* the key to something private, it must at least be impossible to guess. This is the same idea as "insecure direct object reference" (IDOR) bugs.

<p align="center">
  <img src="media/frame-payoff.jpg" width="240" alt="Pulling back over the post office: Peeche poora database" />
</p>

---

## 9. Interview answer in 30 seconds

> "A URL shortener is a key-value store: short code → long URL. On write, I generate a unique code, either by hashing the URL and checking for collisions, or with a counter encoded in base62, where 7 characters give about 3.5 trillion codes. On read, I look up the code, ideally from a cache like Redis because the system is read-heavy, and return a 302 (or 301) with the long URL in the Location header. 302 lets me count every click and change targets later; 301 lets browsers cache it. For private links, codes should be long and random so nobody can scan them."

**Likely follow-ups:** How do you make the counter unique across many servers? What happens when the same long URL is shortened twice? How would you expire links? How do you stop abuse (spam, malware links)? 301 or 302, and why? How big does the database get for 10 crore links a month?

---

## 10. Glossary

| Term | Meaning |
|---|---|
| **URL shortener** | A service that maps a short code to a long URL and redirects to it |
| **Key-value store** | A database where you store and fetch a value by its exact key |
| **Redirect** | A server reply telling the browser to go to another URL |
| **`302 Found`** | Temporary redirect; the browser asks again next time |
| **`301 Moved Permanently`** | Permanent redirect; browsers may cache it and skip the server |
| **`Location` header** | The HTTP header holding the URL to redirect to |
| **Hash function** | Turns any input into a fixed-size fingerprint (MD5, SHA-256) |
| **Collision** | Two different inputs giving the same code |
| **Birthday problem** | Why collisions appear much sooner than you'd expect: they grow with *n²* |
| **Base62** | Writing numbers with 62 symbols: `0–9`, `a–z`, `A–Z` |
| **Read-heavy** | Far more reads than writes |
| **Cache** | A fast copy of hot data, usually in memory |
| **Hot path** | The code path that runs most often |
| **Brute-force scan** | Trying every possible code to find the real ones |
| **IDOR** | Insecure direct object reference: accessing someone else's data just by changing an ID |

---

## 11. Sources

- Our tests (23 Dec 2026): the replies of `maps.app.goo.gl/seDbftikyPLQMs4T7` (302, `Location`, `no-store`) and on a bit.ly path (301, `max-age=90`); a collision test hashing 10 lakh URLs with MD5.
- Research: [Georgiev & Shmatikov, "Gone in Six Characters: Short URLs Considered Harmful for Cloud Services" (arXiv 1604.02734)](https://arxiv.org/abs/1604.02734v1) · [Cornell PDF](https://www.cs.cornell.edu/~shmat/shmat_urls.pdf) · [Princeton CITP blog](https://blog.citp.princeton.edu/?p=11871)
- Coverage: [The Register (2016)](https://www.theregister.com/2016/04/15/google_url_shorteners_reveal_your_disease_clinics_shops/) · [Engadget (2016)](https://www.engadget.com/2016/04/15/short-url-weak-privacy/) · [Cornell Tech on Wired](https://tech.cornell.edu/news/wired-researchers-crack-microsoft-and-googles-shortened-urls-to-spy-on-peop)
- goo.gl today: [Google Developers Blog](https://developers.googleblog.com/en/google-url-shortener-links-will-no-longer-be-available/) · [blog.google, Aug 2025 update](https://blog.google/technology/developers/googl-link-shortening-update/): Google stopped making new goo.gl links in 2019; links made by Google's own apps (like Maps sharing) keep working.
- HTTP: [RFC 9110, HTTP Semantics: 301 and 302](https://www.rfc-editor.org/rfc/rfc9110#name-redirection-3xx)

---

*Backend Unboxed is an independent educational series and is not affiliated with Google. The reel uses no Google or Maps logos; how Google builds maps.app.goo.gl internally isn't public, so sections 2, 4–6 describe the standard URL-shortener design, and only the redirect, headers and code length were measured on the real link.*
