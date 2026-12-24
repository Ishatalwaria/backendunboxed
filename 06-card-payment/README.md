# 📦 UNBOXED #06 · CARD PAYMENT
### Card tap… beech mein chaar companiyan. Kaun kaun? (Who sits between your card and "APPROVED"?)

<p align="center">
  <img src="media/cover.png" width="300" alt="Reel cover: Card tap, approved. Beech mein 4 companiyan. Kaun kaun?" />
</p>

▶️ **Watch the reel:** [media/reel.mp4](media/reel.mp4) (91 s, 1080×1920, Hinglish)
📲 **Instagram:** [@backendunboxed](https://www.instagram.com/backendunboxed/)

---

## TL;DR

The shop's card machine doesn't talk to your bank directly. Your request usually passes through **four companies**: the **machine company**, the **shop's bank**, the **card network** and **your bank**. Only your bank decides yes or no, and the answer comes back along the same path.

"APPROVED" isn't money yet. The shop gets a **yes** in seconds and its **money** a day or two later.

And the twist: **your bank can be down and the payment may still go through.** The network can decide on the bank's behalf, using rules set in advance. This is called **stand-in processing**. Three backend lessons hide here: **routing, authorise then settle, and fallback.**

> **Teen second mein paisa nahi chalta… bharosa chalta hai.**
> In those three seconds, money doesn't move. Trust does.

---

## 1. Kaun kaun? The four companies

| # | Company | Technical name | Its job |
|---|---|---|---|
| 1 | **Machine company** | POS provider | Runs the card machine and passes the request to the shop's bank |
| 2 | **Shop's bank** | Acquirer | Works for the shop and gets it paid |
| 3 | **Card network** (RuPay, Visa, Mastercard) | Scheme | Connects the two banks and finds yours |
| 4 | **Your bank** | Issuer | Gave you the card, checks the request, says yes or no |

<p align="center">
  <img src="media/frame-four-companies.jpg" width="260" alt="Four labelled towers joined by one green line: machine company, shop's bank, card network and your bank" />
</p>

**Four is the usual case, not a rule.** If the shop's bank supplies its own machine, or one bank serves both you and the shop, there are fewer. An extra processor can make it more.

Textbooks also describe a "four-party model", but they count differently: cardholder, shop, acquirer and issuer.

---

## 2. From tap to APPROVED

```
  YOUR CARD      MACHINE       ① MACHINE CO.    ② SHOP'S BANK    ③ NETWORK        ④ YOUR BANK
  ─────────      ───────       ─────────────    ─────────────    ─────────        ───────────
        ◄── amount ──
  one-time code ──►  request ──►  pass on  ──────►  pass on ──────►  first digits ──►  code ok?
                                                                     = which bank?     PIN ok?
                                                                                       limit ok?
                                                                                       stolen?
                 APPROVED ◄──────────────────────────────────────────────────────────  YES / NO

  Later:  your bank ── money ──► shop's bank ── money ──► shop   (often 1–2 working days)
```

1. **Tap or insert:** the machine sends the chip the amount, the date and a random number.
2. **One-time code:** the chip answers with a fresh code (section 3).
3. **PIN:** RBI allows a tap of up to **₹5,000** without a PIN. Above that, you need the PIN.
4. **Pass it on:** the machine company sends the request to the shop's bank, which sends it to the network.
5. **Find the bank:** the network reads the **first digits** of the card number to know which bank to ask.
6. **Decide:** your bank checks the code, the PIN if used, your balance or limit, the stolen-card list and fraud risk.
7. **Answer:** yes or no returns the same way.

**Is it really three seconds?** We found no official figure for the whole trip, so the reel says "lagbhag". Visa says its own network answers in milliseconds; the rest depends on the machine, the connection and the banks.

**And "swipe"?** It's mostly just a word now. RBI doesn't allow chip cards to start as a magnetic-stripe payment, so you tap or insert.

---

## 3. The secret inside the chip

The chip holds a **secret key** that it never sends out. It uses the key, the payment details and a counter to make a **new code for every payment**. Your bank can check that code.

So an old code is useless for the next payment. A magnetic stripe has no such protection: it gives the same data every time.

<p align="center">
  <img src="media/frame-chip-key.jpg" width="260" alt="Inside the chip: a glowing secret key locked behind glass while the amount waits below" />
  <img src="media/frame-old-code.jpg" width="260" alt="An old code thrown back from a closed gate, marked PURANA CODE" />
</p>

> This doesn't make chip cards impossible to attack. A 2012 Cambridge paper showed a trick against machines whose "random" numbers could be predicted.

*The codes and the card number in the reel are made up.*

---

## 4. APPROVED is not "paid"

| | Authorisation | Clearing and settlement |
|---|---|---|
| **When** | While you wait | Later, usually many payments together |
| **What moves** | A yes or no | The money |
| **Who waits** | You | The shop, often 1–2 working days |

The shop also pays a fee, called **MDR**, on many card payments. For **RuPay debit** it's reported to be **zero**. RBI caps it for other debit cards; its 2026 card directions set no cap for credit cards.

---

## 5. The twist: your bank is down

Your bank doesn't answer in time. Does the payment fail? **Not always.**

The card network can **stand in** for the bank. It follows rules set beforehand, such as spending limits and risk checks, and sends an answer. Your bank gets the record later.

<p align="center">
  <img src="media/frame-bank-down.jpg" width="260" alt="Your bank's tower is dark and the request waits at the door while a timer runs out" />
  <img src="media/frame-stand-in.jpg" width="260" alt="The card network checks its preset rules, small amount and low risk, while your bank stays dark" />
</p>

Two things to remember:
- Stand-in can also say **no**. It isn't a guarantee.
- We found no public figures on how often it's used for Indian banks, or RuPay's exact rules for it.

---

## 6. Three backend lessons

### ① Routing: read the address, don't ask everyone
The network doesn't ask every bank "is this your customer?". The first digits of the card number already say whose card it is, like a pincode on a parcel.

<p align="center">
  <img src="media/frame-routing.jpg" width="260" alt="Parcels sorted into the right bank's chute by the first digits on them" />
</p>

> 🧠 **System design idea:** *prefix routing.* Put enough information in the ID itself to know where a request should go.

### ② Authorise, then settle: split the fast part from the slow part
The customer needs a quick yes. Moving the money can wait. Because the two are separate, nobody stands at the counter while banks do their accounts.

> 🧠 **System design idea:** *two-phase flow.* Reserve now, complete later. Hotel bookings and cab payments work in a similar way.

### ③ Fallback: have a plan B before you need it
If a service is silent, don't wait forever. Set a time limit, then do something safe that was decided in advance.

> 🧠 **System design idea:** *timeout + fallback.* Plan B should be careful: small amounts and low risk, not "yes to everything".

---

## 7. More system design hiding in a card payment

| Card system | System design concept |
|---|---|
| A new code and a rising counter each time | **Replay protection:** an old message can't be used again |
| The bank hears about stand-in decisions later | **Store and forward** |
| Reversing money when a payment breaks midway | **Compensating transaction** |
| Every bank connects to the network, not to every other bank | **Hub and spoke** |

---

## 8. How big is it in India?

RBI figures for September 2026:

| | Count |
|---|---|
| Card machines | ~1.04 crore |
| Credit cards | 12.5 crore |
| Debit cards | 104 crore |
| Card payments at shops that month | ~36.9 crore |

That's about **140 payments a second** on average (our own maths).

---

## 9. Money cut, but no confirmation?

For a card payment at a shop where your account was debited but the machine didn't confirm it, RBI's rule is:

- The money should come back automatically within **T+5 days** (T is the payment day).
- After that, the bank owes you **₹100 for each day** of delay, without you having to ask.

Keep the SMS and the date. If the money doesn't return, contact your bank.

---

## 10. Glossary

| Term | Meaning |
|---|---|
| **POS** | Point of Sale: the card machine |
| **Acquirer** | The shop's bank |
| **Issuer** | Your bank, the one that gave you the card |
| **BIN** | The first digits of the card number, which identify the bank |
| **Cryptogram** | The one-time code made by the chip |
| **Authorisation** | The yes or no for a payment |
| **Settlement** | The actual movement of money between banks |
| **MDR** | Merchant Discount Rate: the fee a shop pays |
| **Stand-in processing (STIP)** | The network deciding when your bank can't |

---

## 11. Sources

- RBI: [Card-based transaction Directions, 27 Nov 2026](https://rbi.org.in/Scripts/BS_ViewMasDirections.aspx?id=13760) · [Payment System Indicators, Sep 2026](https://rbi.org.in/Scripts/PSIUserView.aspx?Id=64) · [Failed transactions: T+5 and ₹100 a day](https://rbi.org.in/Scripts/NotificationUser.aspx?Id=11693&Mode=0)
- Card networks: [Visa: inside VisaNet](https://corporate.visa.com/en/sites/visa-perspectives/security-trust/inside-visa-global-commerce-engine.html) · [Visa: smarter stand-in processing](https://investor.visa.com/news/news-details/2020/Visa-Harnesses-Real-Time-Deep-Learning-to-Enhance-Transaction-Processing/default.aspx) · [Mastercard Processing docs](https://developer.mastercard.com/mastercard-processing-debit/documentation/)
- How the flow works: [Pine Labs: payments terminology](https://www.pinelabs.com/blog/payments-101-a-beginners-guide-to-payments-terminology) · [Cashfree: acquirer vs issuer](https://www.cashfree.com/blog/acquirer-in-payments/) · [Stripe: clearing vs settlement](https://stripe.com/resources/more/clearing-vs-settlement-in-payments) · [Zoho: settlement timing](https://www.zoho.com/payments/academy/payment-basics/payment-settlement.html) · [Marqeta: stand-in processing](https://www.marqeta.com/blog/keeping-transactions-moving-the-critical-role-of-stand-in-processing-stip-in-modern-card-payments)
- Chip security: [Cambridge: Chip and Skim, 2012 (PDF)](https://arxiv.org/pdf/1209.2531)
- RuPay debit fee: [Medianama](https://www.medianama.com/2026/09/223-upi-mdr-rs-2000-threshold/) · [Entrackr](https://entrackr.com/news/govt-specifies-no-charges-on-upi-rupay-debit-card-payments-up-to-rs-2000-12533397)

---

*Backend Unboxed is an independent educational series and is not affiliated with RBI, NPCI, RuPay, Visa, Mastercard or any bank or payment company.*
