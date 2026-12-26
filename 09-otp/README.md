# 📦 UNBOXED #09 · OTP
### OTP 3 second mein kaise aata hai? (How does an OTP reach your phone in 3 seconds?)

<p align="center">
  <img src="media/cover.png" width="300" alt="Reel cover: OTP 3 second mein kaise aata hai?" />
</p>

▶️ **Watch the reel:** [media/reel.mp4](media/reel.mp4) (116 s, 1080×1920, Hinglish)
📲 **Instagram:** [@backendunboxed](https://www.instagram.com/backendunboxed/)

---

## TL;DR

Your OTP is **not made by the SMS company or your telecom operator.** The **app's own server** generates a random 6-digit code, stores only a **hash** of it with an **expiry timer (TTL)** and a **tries counter**, and hands the text to an **SMS gateway**. In India the message must pass a **DLT check** (registered sender + registered template). The gateway routes it to **your operator's SMS centre**, which finds your tower and pushes it to your phone, holding it and retrying if your phone is off.

When you type the code, the **app's server** (not the SMS) checks it: hash matches, not expired, not too many tries, not used before. Then it **deletes** the code and gives you a **session token**.

The twist: 6 digits are only **10 lakh (1,000,000) combinations**, so the code isn't hard to guess. What protects it is **attempt limits + expiry**. That's why attackers don't guess; they **ask you**.

> **OTP 3 second mein aata hai… par 5 minute mein mar jaata hai. Kisi ko mat batana.**
> An OTP arrives in 3 seconds… and dies in 5 minutes. Don't tell anyone.

---

## 1. Why this matters

- **Almost every Indian app uses it:** login, payments, KYC, delivery handovers. OTP is the default **second factor (2FA)**.
- **It's also what scammers want:** "OTP batao, refund aa jayega" calls, SIM-swap fraud and fake delivery messages all aim to get the code out of you.
- **The rules are changing:** RBI's 2025 authentication directions (in force from **1 April 2026**) still require two factors for digital payments, but **SMS OTP is no longer the only option**: PINs, biometrics and device-bound factors count too.

---

## 2. Who's involved

| Player | Role |
|---|---|
| **You (the user)** | Tap "Send OTP", read the SMS, type the code back |
| **The app's server** | Makes the code, stores its hash with a TTL, sends it, and later **verifies** it |
| **Cache (e.g. Redis)** | Fast key-value store holding `otp:<number> → hash, TTL, tries` |
| **SMS gateway** | A middleman company with connections to all operators; takes an API call, routes the SMS |
| **DLT platform (India)** | TRAI's registry; operators reject business SMS whose sender or template isn't registered |
| **Operator's SMS centre (SMSC)** | Finds which tower your phone is on and delivers the SMS; **stores and retries** if the phone is off |

---

## 3. Birth of a code (inside the app's server)

<p align="center">
  <img src="media/frame-born.jpg" width="240" alt="Redis drawer otp:98xx with hash 9f3a…, an hourglass TTL 300s and TRIES 0/5" />
</p>

```
POST /send-otp  { phone: "+91 98xx…" }
   │
   ├─ rate limiter: too many OTPs for this number / IP?  → 429
   ├─ code = CSPRNG 6 digits              (cryptographically secure random)
   ├─ store  otp:98xx → SHA-256(code)     (never the plain code)
   │         TTL 300 s · tries 0/5 · used = false
   └─ hand the SMS to the gateway
```

1. **Rate limiter first:** a cap per phone number and per IP stops spam and abuse before any SMS costs money.
2. **CSPRNG:** a *cryptographically secure* random generator, so the next code can't be predicted from the last one.
3. **Hash, not the code:** if the database leaks, the attacker gets `9f3a…` (a one-way fingerprint), not the OTP.
4. **TTL:** the key deletes itself after a few minutes (5 here as an example), so an old code is worthless.

> 🧠 **System design idea:** *ephemeral state with TTL.* Short-lived secrets belong in a fast store that forgets on its own.

---

## 4. The journey to your phone

<p align="center">
  <img src="media/frame-gateway.jpg" width="240" alt="OTP capsule on the SMS GATEWAY hub with cables to three operator towers" />
  <img src="media/frame-dlt.jpg" width="240" alt="DLT CHECK arch: a fake SENDER ? envelope is stamped REJECTED" />
  <img src="media/frame-phone.jpg" width="240" alt="SMS CENTRE holds the message (RAKH LIYA · RETRY) while the PHONE is OFF" />
</p>

```
APP SERVER ──API──► SMS GATEWAY ──► DLT CHECK ──SMPP──► OPERATOR SMSC ──SS7──► TOWER ──► 📱
                                    (India)                 │
                                    registered?             └─ phone off? store + retry
                                    ✕ → rejected
            ◄──────────────────── delivery receipt (DLR) ─────────────────────────────┘
```

| Step | What happens | Plain meaning |
|---|---|---|
| **Gateway** | Takes the app's API call and picks a route to your operator | *Beech ka dalaal*, connected to every network |
| **DLT check** | Operator checks the sender header and template against TRAI's registry | Only a **registered company's registered message** passes; fakes are rejected |
| **SMPP** | Standard protocol between gateways and operators | The "pipe" business SMS travels through |
| **SMSC** | Operator's SMS centre finds your tower over the signalling network (**SS7**) | If your phone is off, it **holds** the SMS and retries |
| **DLR** | Delivery receipt flows back to the app | "Sent" is not the same as "on your phone" until this arrives |

**How fast?** Gateway companies quote roughly **1–10 seconds** end to end. "3 seconds" is typical, not guaranteed.

> 🧠 **System design idea:** *store-and-forward + async acknowledgements.* The sender fires the message; delivery is confirmed later by a receipt.

---

## 5. Verifying the code

<p align="center">
  <img src="media/frame-verify.jpg" width="240" alt="VERIFY gate lamps: HASH MATCH, TTL 212s, TRIES 1/5, UNUSED all ticked" />
</p>

```
POST /verify-otp  { phone, code }
   ├─ hash(code) == stored hash?   ✓
   ├─ TTL left?                     ✓ 212 s
   ├─ tries < 5?                    ✓ 1/5
   ├─ not used before?              ✓
   └─ DEL otp:98xx  →  issue SESSION TOKEN  →  logged in
```

Deleting the key on success is what makes the OTP **one-time**.

---

## 6. The twist: 10 lakh guesses isn't many

<p align="center">
  <img src="media/frame-429.jpg" width="240" alt="Brute-force robot locked out: 429 TOO MANY REQUESTS and LOCKED" />
  <img src="media/frame-scam.jpg" width="240" alt="Scammer next to the user; card says OTP = PHONE ✓, PERSON ?" />
</p>

A 6-digit code has only **000000 → 999999 = 1,000,000** possibilities. A computer could try them all in moments. It can't, because:

- after **5 wrong tries** the server answers **`429 Too Many Requests`** and locks that code, and
- after the **TTL** the code is gone anyway.

So the strength of an OTP is **not the code**, it's the **limits around it**. Which is why attackers switch to **social engineering**: they call you and ask.

The deeper reason: an OTP is a **possession factor**. It proves **the phone is with someone**, not **who is typing**. Whoever has the code *is* you, as far as the server knows. Never share it, not with "the bank", not for a "refund".

> 🧠 **System design idea:** *security from limits, not secrecy.* A weak secret plus strict rate limits and expiry can still be strong.

---

## 7. Three backend lessons

### ① TTL: every secret should expire
OTPs, password-reset links, session tokens, signed URLs: anything that grants access should have a **short, enforced lifetime**. Expiry turns a leak into a small problem.

> 🧠 **System design idea:** *time-bound credentials.*

### ② Rate limiting: per number, per IP
Limit **sends** (resend cooldown, max per hour) and **attempts** (max wrong tries). Without send limits, bots request OTPs to thousands of fake or premium numbers and the company pays for every SMS. That attack is called **SMS pumping**.

<p align="center">
  <img src="media/frame-pumping.jpg" width="240" alt="RESEND WAIT 30s; a bot spraying OTP requests hits the LIMIT · PER NUMBER · PER IP wall, SMS PUMPING ✕" />
</p>

> 🧠 **System design idea:** *rate limiting protects both security and cost.*

### ③ Replay protection: single use
Once a code works, **delete it**. A copied code tried a second time should find nothing: `KEY NOT FOUND`. The same idea protects payment requests, webhooks and signed tokens (nonces, idempotency keys).

> 🧠 **System design idea:** *one-time tokens and idempotency.*

---

## 8. More system design hiding in an OTP

| OTP behaviour | System design concept |
|---|---|
| Code stored as a hash | **Never store secrets in plain text** |
| Key expires by itself | **TTL / ephemeral data in a cache** |
| 5 tries, then locked | **Attempt limiting, lockout** |
| Resend after 30 s | **Cooldowns, abuse cost** |
| Gateway routes to any operator | **Aggregators / brokers between many providers** |
| Phone off → SMSC retries | **Store-and-forward, retries with expiry** |
| Delivery receipt comes back later | **Async acknowledgements** |
| DLT registered templates | **Allow-listing, central registry** |
| Delete on success | **Replay protection, single-use tokens** |

---

## 9. Glossary

| Term | Meaning |
|---|---|
| **OTP** | One-Time Password: a short code valid for one use and a short time |
| **2FA** | Two-factor authentication: two different proofs, e.g. password + OTP |
| **CSPRNG** | Cryptographically secure pseudo-random number generator; output can't be predicted |
| **SHA-256** | A one-way hash function: easy to compute, practically impossible to reverse |
| **Redis** | A fast in-memory key-value store often used for short-lived data |
| **TTL** | Time To Live: how long a piece of data exists before it's deleted |
| **SMS gateway** | A company/service that takes SMS requests by API and routes them to operators |
| **DLT** | Distributed Ledger Technology platform where Indian businesses register SMS senders and templates (TRAI) |
| **SMSC** | Short Message Service Centre: the operator system that stores and delivers SMS |
| **SMPP / SS7** | Protocols for business SMS to operators, and for signalling inside telecom networks |
| **429** | HTTP status "Too Many Requests": the server is rate-limiting you |
| **Brute force** | Trying every possible value until one works |
| **Social engineering** | Tricking a person into giving away a secret instead of breaking the system |
| **Possession factor** | Proof based on something you *have* (your phone), not who you *are* |
| **SMS pumping** | Bots triggering lots of OTP SMS to fake/premium numbers so the company pays |
| **Session token** | A credential the server issues after login so you stay logged in |

---

## 10. Sources

- India rules: [TRAI DLT overview (Exotel)](https://developer.exotel.com/docs/sms-support/what-is-dlt) · [Plivo: DLT registration](https://www.plivo.com/docs/sms/concepts/dlt-registration-process) · [Infobip: DLT templates](https://www.infobip.com/docs/essentials/asia-registration/dlt-templates) · [MSG91: DLT scrubbing rules](https://msg91.com/help/MSG91/dlt-template-scrubbing-filtering-rules) · [Message Central: SMS guidelines India](https://www.messagecentral.com/en-in/sms-guideline/india)
- RBI 2FA: [RBI: Authentication Mechanisms for Digital Payment Transactions Directions, 2025](https://rbi.org.in/Scripts/BS_ViewMasDirections.aspx?id=12898) · [YourStory: RBI moves beyond OTP](https://yourstory.com/2025/09/rbi-to-end-otp-mandates-two-factor-authentication-digital-payments)
- OTP design and security: [NIST SP 800-63B-4](https://pages.nist.gov/800-63-4/sp800-63b.html) · [MDN: one-time passwords](https://developer.mozilla.org/en-US/docs/Web/Security/Authentication/OTP) · [Unkey: rate-limiting OTP](https://www.unkey.com/blog/ratelimiting-otp) · [Open Government Products: implementing email OTP](https://eng-curriculum.open.gov.sg/docs/authentication/guides/implementing-email-otp)
- Fraud: [WorkOS: SIM swapping](https://workos.com/guide/sim-swapping-attack) · [DSCI: OTPs and SIM binding](https://www.dsci.in/article/content/one-sim-rule-them-all-examining-otps-and-sim-binding-digital-security)

> Apps and banks don't publish their OTP backends, and operators don't publish their routing. The flow here is the standard A2P SMS path that gateway companies and regulators describe. The 5-minute TTL, 5 tries, 30 s resend and the values in the reel (`TTL 212s`, `TRIES 1/5`, `9f3a…`) are illustrative examples, not a standard. "3 seconds" is typical; gateways quote about 1–10 s. The phone, servers and screens in the reel are generic designs, not any company's product, and no real OTP or phone number is shown.

---

*Backend Unboxed is an independent educational series and is not affiliated with TRAI, RBI, any telecom operator, bank, SMS gateway, Redis or any other company mentioned.*
