# 📦 UNBOXED #03 · UPI
### UPI payment 2 second mein kaise hota hai? (How does a UPI payment happen in 2 seconds?)

<p align="center">
  <img src="media/cover.png" width="300" alt="Reel cover: Tick aa gaya ✓ Par paisa gaya hi nahi?" />
</p>

▶️ **Watch the reel:** [media/reel.mp4](media/reel.mp4) (82 s, 1080×1920, Hinglish)
📲 **Instagram:** [@backendunboxed](https://www.instagram.com/backendunboxed/)

---

## TL;DR

When you tap **Pay**, your UPI app never moves money. It sends an **encrypted request** to **NPCI's UPI switch**, a central router. The switch finds the receiver's bank from the **UPI ID**, asks **your bank** to check your PIN and debit you, then asks **their bank** to credit them. Every step is a real-time API call with a **strict deadline**.

The "2 seconds" is how it usually feels, not an official number. The **official limit is 15 seconds** for a payment.

And the twist: **the real money hasn't moved between the banks yet.** Your balance and theirs update immediately (strong consistency), but the banks square up with each other later, in **10 settlement batches a day** through RBI (eventual consistency). Three backend lessons hide in this design: **a central switch, timeouts + reversal, and rate limiting.**

> **Do second ka jaadu speed nahi… design hai.**
> The 2-second magic isn't speed. It's design.

---

## 1. Who's involved

| Player | Role |
|---|---|
| **You (payer)** | Scan a QR or type a UPI ID, enter your UPI PIN |
| **UPI app** | The front end. Third-party apps work through a **sponsor PSP bank** |
| **Payer PSP** (Payment Service Provider) | Connects your app to NPCI and handles **device binding** |
| **Your bank** (remitter) | Holds your money, **verifies your PIN**, debits you |
| **NPCI UPI switch** | The central router: resolves the UPI ID, routes the debit and credit, tracks status, runs settlement |
| **Payee PSP** | Resolves the receiver's UPI ID or QR to their bank account |
| **Their bank** (beneficiary) | Credits the receiver and confirms success |
| **RBI** | The regulator. Holds the banks' settlement accounts and sets the rules for failed transactions |

---

## 2. Before your first payment (one-time setup)

1. **Device binding:** the app sends an **automated encrypted SMS** from your phone, tying your **mobile number to this device**. That's the "something you have" factor.
2. **UPI PIN:** set inside NPCI's **Common Library (CL)**, a secure component built into every UPI app. That's the "something you know" factor.
3. **UPI ID** (like `name@bank`) is an **alias**. The person you pay never sees your account number.

---

## 3. The PIN: why your app can't read it

You type the PIN into the **Common Library's secure screen**, not the app's own screen. It's **encrypted on your phone**, and only **your bank** can decrypt and check it. The app, the PSP and even NPCI pass along a locked box they can't open.

<p align="center">
  <img src="media/frame-pin.jpg" width="260" alt="The PIN goes into a locked NPCI CL box on the phone" />
</p>

> 🧠 **System design idea:** *end-to-end encryption + least privilege.* Every hop in the middle carries the secret without being able to read it.

---

## 4. The payment path: tap to ✓

```
  YOUR PHONE         PAYER PSP          NPCI UPI SWITCH                YOUR BANK         THEIR BANK
  ──────────         ─────────          ───────────────                ─────────         ──────────
  tap Pay + PIN ──►  forwards    ──►    "chai@bank → which bank?"
                                        (asks payee PSP: directory)
                                        debit request          ──►    check PIN
                                                                       debit −₹50
                                        credit request         ──────────────────────►  credit +₹50
  ✓ Payment     ◄──  response    ◄──    both said yes          ◄──────────────────────  confirmed
  successful
                                               │
                                 later: SETTLEMENT nets bank-to-bank
                                 positions, 10 cycles a day, via RBI
```

1. **Scan / type:** the QR or UPI ID gives the receiver's address, the amount and merchant info.
2. **PIN:** locked on the phone, as above.
3. **Request:** app → payer PSP → NPCI switch, a signed request with a **unique transaction ID**.
4. **Resolve:** the switch asks the payee PSP which bank and account sit behind the UPI ID.
5. **Debit:** the switch asks **your bank** to verify the PIN, check the balance and debit you.
6. **Credit:** the switch asks **their bank** to credit the receiver.
7. **Confirm:** both say yes, the responses flow back, and both apps show ✓.
8. **Settle later:** the banks don't move real money per payment. NPCI totals up what each bank owes and settles through **RBI** in batches.

Steps 3–7 are **synchronous**: your app waits for the final answer.

---

## 5. "2 seconds": the honest answer

**NPCI doesn't publish an average.** What it does set are **maximum response times**, cut on **16 June 2025** (as reported from NPCI's April 2025 circular):

| API | Old limit | New limit |
|---|---|---|
| Request / Response Pay | 30 s | **15 s** |
| Check Transaction Status | 30 s | **10 s** |
| Transaction Reversal | 30 s | **10 s** |
| Validate Address | 15 s | **10 s** |

Most payments finish well before the limit, which is why it *feels* like two seconds.

**If an answer doesn't come back in time, the switch doesn't guess.** It calls **Check Transaction Status** on the same transaction ID (an older NPCI circular allows up to 3 status checks) and acts on what the bank actually says.

---

## 6. The twist: strong vs eventual consistency

The payment has two layers, and they follow different rules.

| Layer | When it's settled | Consistency |
|---|---|---|
| **Your account and theirs** | Immediately. The ✓ appears only after your bank has debited **and** their bank has credited | **Strong:** both balances agree the moment you see ✓ |
| **Bank to bank** | Later. NPCI nets each bank's position and settles through RBI in **10 cycles a day** (disputes in 2 separate cycles since Nov 2025) | **Eventual:** the banks' books match after the next settlement cycle |

<p align="center">
  <img src="media/frame-consistency.jpg" width="260" alt="Balances flip −₹50 / +₹50 while the coins stay at the bank" />
</p>

> NPCI doesn't use the words "strong" or "eventual consistency". This is a system-design reading of the official flow.

> 🧠 **System design idea:** *real-time authorisation, batch settlement.* Give the customer a fast, correct answer now; move the bulk money later in efficient batches.

---

## 7. Three backend lessons

### ① A central switch: one router instead of a web
With hundreds of banks, connecting every bank to every other bank would mean **N × N links**. Instead, every bank and app connects **once**, to NPCI's switch, and the switch routes everything. The UPI ID works like an **address** that the switch resolves to a bank account, much like DNS turns a website name into a server address.

> 🧠 **System design idea:** *hub-and-spoke routing + a directory / name-resolution service.*

### ② Timeout + reversal: undo the whole step
Every hop has a deadline. If your bank debited you but the credit to their bank failed or timed out, the system doesn't leave your money in limbo: the **whole step is reversed**. RBI's rule: failed transactions must be **auto-reversed by T+1** (the next working day), or the bank pays you **₹100 per day** of delay.

<p align="center">
  <img src="media/frame-reversal.jpg" width="260" alt="The credit link breaks with TIMEOUT and the money goes back" />
</p>

> 🧠 **System design idea:** *timeouts on every call + saga with compensating transactions.* A multi-step operation that can't finish undoes what it already did.

### ③ Rate limiting: keep the payment lane clear
Apps used to hit the **check balance** API constantly, and at peak hours that slowed down payments. Since **1 August 2025** (as reported from NPCI's circular): an app can check your balance at most **50 times a day**, banks send your updated balance with every payment notification, and **autopay** runs only outside peak hours (peak = 10 am–1 pm and 5–9:30 pm).

<p align="center">
  <img src="media/frame-ratelimit.jpg" width="260" alt="Balance checks stopped at a 50/50 turnstile while payments flow" />
</p>

> 🧠 **System design idea:** *rate limiting + load shedding + push instead of poll.* Protect the critical path by limiting the non-critical traffic around it.

---

## 8. More system design hiding in UPI

| UPI behaviour | System design concept |
|---|---|
| Device binding SMS + PIN | **Two-factor authentication** (have + know) |
| Unique transaction ID on every payment and status check | **Idempotency keys**: a retry never becomes a second payment |
| Check status before deciding | **Status polling** instead of guessing |
| Updated balance pushed with each notification | **Push instead of poll** |
| Autopay moved off peak | **Scheduling non-urgent work** away from peak load |
| ~25 billion payments a month (Oct 2026), roughly 8,500 a second on average | **Horizontal scale**, with peaks far above the average |
| P2P "collect request" removed from 1 Oct 2025 | **Removing an abused feature** instead of filtering it |

---

## 9. Glossary

| Term | Meaning |
|---|---|
| **UPI** | Unified Payments Interface, NPCI's real-time bank-to-bank payment system |
| **NPCI** | National Payments Corporation of India, which runs UPI |
| **PSP** | Payment Service Provider: the bank connecting an app to UPI |
| **UPI ID / VPA** | Virtual Payment Address, an alias like `name@bank` |
| **Common Library (CL)** | NPCI's secure component inside UPI apps where the PIN is entered |
| **Remitter / beneficiary bank** | The payer's bank / the receiver's bank |
| **Settlement** | Moving the actual money between banks, done in batches |
| **Strong consistency** | Every reader sees the same, latest value immediately |
| **Eventual consistency** | Copies may differ briefly but agree after some time |
| **Reversal** | Undoing a debit when the payment couldn't complete |
| **Rate limiting** | Capping how many requests a client can make in a period |

---

## 10. Sources

- NPCI: [UPI product booklet (PDF)](https://www.npci.org.in/PDF/npci/upi/Product-Booklet.pdf) · [UPI settlement process (PDF)](https://www.npci.org.in/PDF/npci/others/UPI-Settlement-Process.pdf) · [UPI OC 45: reducing deemed-approved transactions (PDF)](https://www.npci.org.in/PDF/npci/upi/circular/2018/UPI%20OC%2045%20-%20Solutions%20to%20reduce%20deemed%20approved%20transaction.pdf) · [OC 95: guideline on usage of UPI APIs (PDF)](https://www.npci.org.in/PDF/npci/upi/circular/2020/OC95-GuidelineonUsageofUPIAPIs.pdf)
- RBI: [Harmonisation of TAT and customer compensation for failed transactions (2019)](https://rbi.org.in/Scripts/NotificationUser.aspx?Id=11693&Mode=0)
- [UPI procedural guidelines (PDF mirror)](https://www.yashada.org/yashada_2019/pdfs/e_library_cit/edpri_UPI_Procedural_Guidelines.pdf): device binding, Common Library
- [Oracle Banking Payments: India UPI](https://docs.oracle.com/cd/G33184_01/RHTML/India_UPI/Responsive%20HTML5/UPI/UPI/UPI.htm): API names used by bank software
- Timeouts: [Business Today](https://www.businesstoday.in/personal-finance/banking/story/faster-upi-is-here-payments-refunds-status-updates-will-now-take-seconds-as-npci-slashes-api-response-time-480707-2025-06-17) · [Business Standard](https://www.business-standard.com/finance/personal-finance/npci-s-new-rules-speed-up-upi-how-it-impacts-your-daily-transactions-125061700367_1.html)
- Balance-check and autopay limits: [Business Standard](https://www.business-standard.com/finance/personal-finance/upi-apps-to-limit-balance-checks-autopay-from-aug-1-how-changes-help-you-125072900572_1.html) · Collect ban: [Business Today](https://www.businesstoday.in/personal-finance/banking/story/npci-to-tighten-upi-rules-peer-to-peer-collect-feature-to-end-in-october-489244-2025-08-13) · Settlement change: [Business Today](https://www.businesstoday.in/personal-finance/news/story/upi-users-on-alert-settlement-rules-to-change-from-november-3-heres-what-can-be-expected-495471-2025-09-24)
- Scale: [Entrackr, Oct 2026 volumes](https://entrackr.com/news/upi-hits-record-2547-bn-transactions-in-october-daily-value-crosses-rs-1-lakh-crore-12772871)

> The 2025 timeout and API-limit figures come from news reports citing NPCI circulars; the circular PDFs themselves weren't found. The ₹50, `chai@bank` and the stopwatch in the reel are illustrative. The exact order of address lookup and debit inside the switch isn't public; the reel shows lookup → debit → credit.

---

*Backend Unboxed is an independent educational series and is not affiliated with NPCI, RBI or any bank or payment app.*
