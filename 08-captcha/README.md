# 📦 UNBOXED #08 · CAPTCHA
### Robot ho ya insaan, website ko kaise pata? (How does a website know if you're a bot or a human?)

<p align="center">
  <img src="media/cover.png" width="300" alt="Reel cover: Robot ho ya insaan? Website ko kaise pata?" />
</p>

▶️ **Watch the reel:** [media/reel.mp4](media/reel.mp4) (113 s, 1080×1920, Hinglish)
📲 **Instagram:** [@backendunboxed](https://www.instagram.com/backendunboxed/)

---

## TL;DR

By the time you see "Select all images with buses", **the website has usually already judged you.** When the page loads, a small **script** quietly collects signals: is this a **real browser**, does the **mouse move like a human**, does this visitor have a **history**? A model turns those signals into a **risk score from 0 to 1**.

The browser **doesn't decide**. The score travels in a **token** to the **website's own server**, which checks it with the provider and acts: **good score → let in, unsure → extra step (OTP / puzzle), bad score → block.**

The twist: **bots solve classic puzzles better than humans do** (~100% vs 50–84% on distorted text). So the puzzle is only the **last resort**. The real catch is **consistency**: a bot can fake one signal, but faking every signal at once, all agreeing with each other, is hard.

> **Puzzle tumhe nahi parakhta… tumhara har move parakhta hai.**
> The puzzle doesn't test you. Your every move does.

---

## 1. Why this matters

- **More than half the web is bots:** a 2024 industry report measured **51% of all web traffic as automated**, the first time in a decade it passed humans. "Bad" bots alone were **37%**.
- **In India the clearest example is train tickets:** when Tatkal opens, scripts can fill a booking form in under a second. In 2025 Indian Railways reported **deactivating 2.5 crore+ suspicious user IDs** with AI-based bot mitigation, and from **1 July 2025** Tatkal requires Aadhaar-verified users.

---

## 2. Who's involved

| Player | Role |
|---|---|
| **You (the visitor)** | Open a page, move, scroll, click |
| **The browser** | Runs the website's page **and** the bot-check script |
| **Bot-check script** | Loaded from a bot-detection provider; collects signals silently, then asks for a token |
| **Bot-detection provider** | Runs the scoring model; issues a signed token carrying the score |
| **The website's server** | Receives the token with your form, **verifies it with the provider**, decides allow / challenge / block |

---

## 3. The silent checks

<p align="center">
  <img src="media/frame-browser.jpg" width="240" alt="Real browser window with GPU tick vs headless browser with NO SCREEN and SOFTWARE GPU" />
  <img src="media/frame-mouse.jpg" width="240" alt="Wobbly human mouse path taking 1.4 s vs a straight bot line in 0.02 s" />
</p>

| # | Signal | Human | Bot |
|---|---|---|---|
| ① | **Browser / device** | Real screen, real graphics card, normal browser features | Often a **headless browser** (no screen), **software-rendered graphics**, automation traces |
| ② | **Behaviour** | Mouse curves, pauses, overshoots; typing has rhythm | Straight lines, perfectly even timing, click in **0.02 s** |
| ③ | **History / network** | Existing cookies, a known good record, home or mobile network | Brand-new browser, no history, an IP from a **data centre** |

Real systems use many more signals, including request rate, **TLS fingerprints** (JA3/JA4: how the connection itself is set up), cookies, and device attestation, but these three groups capture the idea.

---

## 4. Score → token → server

<p align="center">
  <img src="media/frame-score.jpg" width="240" alt="Rings feed a model crystal; score meter shows needles at 0.1 = BOT and 0.9 = HUMAN" />
  <img src="media/frame-lanes.jpg" width="240" alt="Three lanes from the gate: ALLOW 0.9, OTP 0.5, BLOCK 0.1" />
</p>

```
 BROWSER                         PROVIDER                      WEBSITE SERVER
 ───────                         ────────                      ──────────────
 page loads, script runs
 collect signals ───────────►    model → score 0.9
                 ◄─────────────  signed TOKEN
 submit form + token ─────────────────────────────────────►   verify token with provider ──► "valid, score 0.9"
                                                               0.9 → ALLOW
                                                               0.5 → extra step (OTP / puzzle)
                                                               0.1 → BLOCK
```

1. **Collect:** the script gathers signals while you use the page.
2. **Score:** the provider's model returns a score (for example **0 = almost certainly a bot, 1 = almost certainly human**).
3. **Token:** the score comes back inside a **signed, short-lived token**.
4. **Verify on the server:** the website's backend sends the token to the provider to check it is genuine, fresh and for this site.
5. **Decide:** the **website** sets its own thresholds per action (login, signup, payment), so a risky action can demand a higher score.

---

## 5. The twist: bots beat the puzzle

<p align="center">
  <img src="media/frame-twist.jpg" width="240" alt="Two puzzle grids: bot ~100% vs human 50–84%, study UC Irvine distorted text" />
  <img src="media/frame-mismatch.jpg" width="240" alt="Robot wearing an iPhone mask passes three checks but HANDSHAKE: SCRIPT shows MISMATCH, score 0.05" />
</p>

A 2023 study (UC Irvine, USENIX Security) tested ~1,400 people on real CAPTCHAs. On **distorted-text** puzzles, **humans got 50–84% right; bots got almost 100%**, and bots were faster. Paid **solving farms** also solve puzzles cheaply for scripts.

So modern systems treat the visible puzzle as a **fallback**, not the main defence. What actually catches bots is **inconsistency between signals**: a script claims to be an iPhone browser, moves the mouse plausibly and passes the speed check, but its **network handshake says Python script**. Each signal alone looks fine; together they don't match. **Mismatch → very low score → blocked.**

> 🧠 **System design idea:** *cross-signal consistency.* One forged attribute is cheap; a forged *identity* where every layer agrees is expensive.

---

## 6. Three backend lessons

### ① Never trust the client
The browser is in the **attacker's hands**: they can edit JavaScript, fake responses and forge tokens. So the **real check happens on the server**: verify every token with the provider, check it hasn't expired or been reused, and never accept "bot check passed: true" from the browser.

> 🧠 **System design idea:** *server-side validation.* The client is for experience; the server is for truth.

### ② Risk score, not yes/no
A yes/no gate either annoys every human or lets clever bots through. A **score** lets you respond in proportion: most people pass silently, **only suspicious traffic gets an extra step**, and only clear bots are blocked. Thresholds can differ per action.

> 🧠 **System design idea:** *risk-based (adaptive) authentication* with tunable thresholds.

### ③ Defence in depth
No single wall stops everything. Stack **many small layers**: history, behaviour, fingerprint, rate limits, and for high-value actions identity checks like Aadhaar-verified accounts. A bot that slips past one layer hits the next.

<p align="center">
  <img src="media/frame-walls.jpg" width="240" alt="Robot clears the HISTORY wall but is stopped by BEHAVIOUR, FINGERPRINT and RATE walls" />
</p>

> 🧠 **System design idea:** *layered security.* Each layer can be imperfect if the stack isn't.

---

## 7. More system design hiding in a CAPTCHA

| Bot-check behaviour | System design concept |
|---|---|
| Token is signed and short-lived | **Signed tokens, TTL, replay protection** |
| Score thresholds set per action | **Policy configuration, tunable risk** |
| Too many attempts from one IP / account | **Rate limiting** |
| Same bot-check served to millions of sites | **Shared reputation across a network** |
| Devices proving they're genuine without a puzzle (Private Access Tokens) | **Attestation, privacy-preserving tokens** |
| Old reCAPTCHA used puzzle answers to digitise books | **Human computation**, turning a cost into useful work |

---

## 8. Glossary

| Term | Meaning |
|---|---|
| **CAPTCHA** | "Completely Automated Public Turing test to tell Computers and Humans Apart": a challenge meant to be easy for humans, hard for bots |
| **Bot** | A program that uses a website automatically, like a person would |
| **Headless browser** | A real browser engine running with no visible window, often used for automation |
| **Fingerprint** | A combination of device, browser and network traits that identifies a visitor |
| **TLS fingerprint (JA3/JA4)** | A fingerprint of how a client sets up its encrypted connection; scripts often look different from real browsers |
| **Risk score** | A number (here 0 to 1) estimating how likely a visitor is human |
| **Token** | A signed, short-lived proof of the check that the website's server verifies |
| **Threshold** | The score cut-off where the site switches between allow, challenge and block |
| **Rate limiting** | Capping how many requests one client can make in a time window |
| **Defence in depth** | Using several independent security layers instead of one |
| **CAPTCHA farm** | A paid service where people (or software) solve puzzles for bots |

---

## 9. Sources

- Bot detection, scores and tokens: [Google reCAPTCHA v3 docs](https://developers.google.com/recaptcha/docs/v3) · [reCAPTCHA: interpreting scores](https://docs.cloud.google.com/recaptcha/docs/interpret-assessment-website) · [Cloudflare: bot score](https://developers.cloudflare.com/bots/concepts/bot-score/) · [Cloudflare: detection engines](https://developers.cloudflare.com/bots/concepts/bot-detection-engines/) · [Cloudflare: JA3/JA4 fingerprints](https://developers.cloudflare.com/bots/additional-configurations/ja3-ja4-fingerprint/) · [Cloudflare Turnstile docs](https://developers.cloudflare.com/turnstile/) · [Cloudflare: how CAPTCHAs work](https://www.cloudflare.com/learning/bots/how-captchas-work/)
- Puzzle-free checks: [Apple WWDC22: Private Access Tokens](https://developer.apple.com/videos/play/wwdc2022/10077/) · [Cloudflare: eliminating CAPTCHAs on iPhones and Macs](https://blog.cloudflare.com/eliminating-captchas-on-iphones-and-macs-using-new-standard)
- Studies: [UC Irvine: CAPTCHA findings (USENIX Security 2023)](https://ics.uci.edu/2023/09/14/new-findings-on-captchas-attract-worldwide-attention/) · [Motoyama et al., "Re: CAPTCHAs" (solving economics)](https://css.csail.mit.edu/6.566/2018/readings/captcha-econ.pdf) · [FP-Inconsistent: fingerprint inconsistencies in bot traffic (arXiv 2024)](https://arxiv.org/html/2406.07647v3)
- Bot traffic: [Imperva 2025 Bad Bot Report](https://www.imperva.com/resources/resource-library/reports/2025-bad-bot-report/)
- India / Railways: [PIB: Ministry of Railways, AI bot mitigation (2025)](https://pib.gov.in/PressReleasePage.aspx?PRID=2133796) · [Business Standard: 2.5 crore IDs blocked](https://www.business-standard.com/india-news/irctc-blocks-25-million-user-ids-reason-ticket-fraud-prevention-125072600601_1.html)
- History: [CMU: stop spam, read books](https://www.cmu.edu/homepage/practical/2007/spring/stop-spam-read-books.shtml)

> The 51% figure is from one security vendor's own network. The 50–84% vs ~100% result applies to **distorted-text** CAPTCHAs in that study, not every puzzle type. Later reports put the Railways total above 3 crore; this page uses PIB's "2.5 crore+". Providers don't publish their exact models or signal lists; the three signal groups, the 0–1 score and the scores in the reel (0.9, 0.5, 0.1, 0.05) are illustrative. The gate, puzzles and screens in the reel are generic designs, not any company's product.

---

*Backend Unboxed is an independent educational series and is not affiliated with Google, Cloudflare, Apple, Imperva, Indian Railways, IRCTC or any other company mentioned.*
