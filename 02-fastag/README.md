# 📦 UNBOXED #02 · FASTag
### FASTag bina battery ke toll se baat kaise karta hai? (How does FASTag talk to the toll without a battery?)

<p align="center">
  <img src="media/cover.png" width="300" alt="Reel cover: Battery nahi. Network nahi. Toll phir bhi kata?" />
</p>

▶️ **Watch the reel:** [media/reel.mp4](media/reel.mp4) (82 s, 1080×1920, Hinglish)
📲 **Instagram:** [@backendunboxed](https://www.instagram.com/backendunboxed/)

---

## TL;DR

FASTag is a **passive RFID sticker**. It has **no battery**: the toll reader's own radio wave powers the chip for a few milliseconds, and the chip answers by **reflecting** that wave back (backscatter). All it says is **an ID number**. No money, no balance, no name. Everything else happens in the backend: the plaza, the acquirer bank, **NPCI** and your bank work out who you are, what to charge and where to take it from.

And the surprising part: **if the toll's network goes down, the barrier still opens.** The plaza checks a local copy of the blacklist, lets you through, and sends the charge later. That one design hides three classic backend lessons: **cache, queue + async processing, and idempotency.**

> **Asli jaadu sticker mein nahi… backend mein hai.**
> The real magic isn't in the sticker. It's in the backend.

---

## 1. Who's involved

| Player | Role |
|---|---|
| **You** | Buy the tag, link a wallet or bank account, stick it on the windshield |
| **Issuer bank** | Issues the tag, holds your money, registers the tag and your vehicle class with NPCI, debits you |
| **Toll plaza** | Runs the lane: reader antenna on the gantry, camera, boom barrier, plaza server |
| **Acquirer bank** | The plaza's bank: receives its transactions, validates them, works out the fare, sends the debit request |
| **NPCI** (National Payments Corporation of India) | Runs **NETC** (National Electronic Toll Collection): the switch that routes requests, the **mapper** (tag → issuer, vehicle class, status) and settlement. NPCI does not issue tags. |
| **NHAI / IHMCL** | Own the FASTag programme and write the tag and lane specifications |

---

## 2. The sticker: how it works with no battery

The tag is a **passive UHF RFID** tag following the global **EPC Gen 2 / ISO 18000-6C** standard. It stores **IDs only** (a factory chip ID and an ID written by the issuer). India's licence-free band for this kind of device is 865–867 MHz.

1. The reader antenna on the gantry **keeps sending a radio wave**.
2. The tag's antenna catches a little of that energy, which is **enough to wake the chip** for a few milliseconds.
3. The chip doesn't transmit with its own power. It switches its antenna on and off so the **reader's wave is reflected back in a pattern**, like signalling with a mirror. This is called **backscatter**.
4. The reader decodes the pattern and gets the tag ID.

<p align="center">
  <img src="media/frame-backscatter.jpg" width="260" alt="Radio rings from the reader wake the tag; the tag reflects them back (backscatter)" />
</p>

---

## 3. The money path: car to SMS

```
  CAR (tag)        TOLL PLAZA            ACQUIRER BANK          NPCI (NETC)              YOUR BANK (issuer)
  ─────────        ──────────            ─────────────          ───────────              ──────────────────
  backscatter ──►  reads tag ID   ──►    validates tag   ──►    MAPPER: whose tag?  
                   + camera, lane        calculates fare        which vehicle class?
                                         sends debit     ──►    SWITCH routes it   ──►   debits ₹ from you
                   barrier opens  ◄──    "approved"      ◄──    response           ◄──   sends you an SMS
                                                                       │
                                                         later: SETTLEMENT moves money
                                                         between banks in batches
```

1. **Read:** the reader gets the tag ID; a camera captures the number plate.
2. **Status check:** the lane checks the tag against the **exception list** (blacklisted, low balance, closed or replaced tags are declined).
3. **Plaza → acquirer:** the plaza server sends the read (tag ID, plaza, lane, time, image) to its acquirer bank.
4. **Validate + fare:** the acquirer asks the **NPCI mapper**: whose tag is this and what class of vehicle? It calculates the fare for that class.
5. **Debit:** the request goes through the **NETC switch** to your **issuer bank**, which debits your account.
6. **Barrier + SMS:** the plaza is told it's approved, the barrier opens, and you get an SMS.
7. **Settlement:** later, NPCI settles money between the banks in batches (2 cycles a day).

> The vehicle class used for the fare comes from the **mapper**, not the lane sensor: *"the mapper vehicle class will override the AVC vehicle class."* The central system is the single source of truth.

---

## 4. The twist: what if the toll has no network?

The official NETC rulebook splits the system into two halves:

- **Plaza ↔ acquirer bank:** can be **online or offline** (online preferred).
- **Acquirer → NPCI → issuer bank:** **always online.**

So the plaza is built to keep working on its own:

| What happens | Rule |
|---|---|
| The plaza keeps a **local copy of the exception list** (blacklist) | Updated **every 10 minutes**, sent as a diff file with only the changes |
| Network down? The lane **decides from its local list** and the barrier opens | The vehicle never waits for the bank |
| The transaction is **queued** at the plaza and sent when the network comes back | It should reach NPCI **within 15 minutes** |
| Arrives between 15 minutes and 3 days | Still processed, but the issuer can raise a **chargeback** if your balance was too low |
| Arrives **after 3 days** | **Declined** |
| The bank blocks a tag, but plazas still have the old list | The **issuer is liable for 20 minutes** after blocking: the system accepts that caches lag, and decides who pays for it |

All the deadlines are measured from the **reader read time** (when the antenna read your tag), not from when the bank processed it.

<p align="center">
  <img src="media/frame-offline.jpg" width="260" alt="Network down at the plaza, barrier still opens" />
</p>

---

## 5. Three backend lessons

### ① Cache: keep the answer close to where it's needed
Asking the bank about every car would mean a network round trip per vehicle, and a long queue at the toll. Instead, the plaza **keeps the list locally** and gets only the changes every 10 minutes, so the answer comes back instantly.

> 🧠 **System design idea:** *edge caching + delta sync.* Copy the data you need to the edge, sync only changes, and accept a known staleness window.

### ② Queue + async processing: do the urgent part now, the rest later
The **barrier opens now; the money is taken later.** The plaza stores the transaction and forwards it when it can. Even online, the bank's payment API works asynchronously: the acquirer sends the request, gets an **"accepted"** reply, and later **polls a Check Transaction API** for the result.

> 🧠 **System design idea:** *store-and-forward / outbox pattern* and *async request → acknowledge → poll.* The critical path (letting the car through) never waits on a slow or broken dependency.

### ③ Idempotency: retrying must not charge you twice
The network comes back and the plaza resends a request. But what if the first one actually went through and only the reply was lost? Sending it blindly could **debit you twice**. So the rule is: **before retrying, ask the bank whether this transaction already happened.** Requests with the same transaction number from the same plaza are rejected, and a duplicate toll charge has its own dispute code.

> 🧠 **System design idea:** *idempotency keys + safe retries.* Every request carries a unique ID; the server does the work once, however many times it's asked.

<p align="center">
  <img src="media/frame-idempotency.jpg" width="260" alt="Retry of TXN #4821 stopped by a status check: already done" />
</p>

---

## 6. More system design hiding in FASTag

| FASTag behaviour | System design concept |
|---|---|
| 15-minute / 3-day windows | **TTL and deadlines** on messages |
| Issuer liable for 20 min after blocking a tag | **Eventual consistency** with a defined window |
| Every rule uses "reader read time"; a time-sync API | **Event time vs processing time**, clock synchronisation |
| Mapper class overrides the lane sensor | **Single source of truth** |
| 2 settlement cycles a day | **Batch processing / netting** |
| Chargebacks with reason codes | **Compensating transactions / reconciliation** |
| Heartbeat messages between systems | **Health checks / failure detection** |

---

## 7. Glossary

| Term | Meaning |
|---|---|
| **Passive RFID** | A radio tag with no battery, powered by the reader's signal |
| **Backscatter** | Replying by reflecting the reader's wave instead of transmitting |
| **NETC** | National Electronic Toll Collection, NPCI's FASTag network |
| **Mapper** | NPCI's registry: tag ID → issuer bank, vehicle class, status |
| **Acquirer bank** | The toll plaza's bank |
| **Issuer bank** | The bank that issued your tag and holds your money |
| **Exception list** | Tags that must be declined (blacklisted, low balance, closed…) |
| **Cache** | A local copy of data kept close to where it's used |
| **Async processing** | Accept the work now, finish it later in the background |
| **Idempotency** | Doing the same request twice has the same effect as doing it once |
| **Chargeback** | A bank reversing or disputing a processed transaction |

---

## 8. Sources

- [NETC Procedural Guidelines v2.1 (NPCI / IHMCL, Dec 2025, PDF)](https://ihmcl.co.in/wp-content/uploads/2025/12/NETC_PG_V2.1.pdf): offline mode, 10-minute list sync, 15-minute / 3-day windows, retries and duplicate checks
- [NETC ICD Manual v2.5 (IHMCL, PDF)](https://ihmcl.co.in/wp-content/uploads/2021/07/ICD-2-5-Document.pdf): message interfaces, heartbeat and time sync
- [NETC FASTag product overview (NPCI)](https://npci.org.in/what-we-do/netc-fastag/product-overview) · [FAQs (NPCI)](https://npci.org.in/what-we-do/netc-fastag/faqs)
- [Rule for declining tags in exception, NETC 004A FY24-25 (NPCI, PDF)](https://npci.org.in/PDF/npci/netc/2024/NETC-004A-FY-24-25-Changes-to-the-rule-for-declining-transactions-from-tags-in-exception.pdf)
- [RFID tag specifications (IHMCL, PDF)](https://ihmcl.co.in/wp-content/uploads/2017/02/rfid-tag-specifications.pdf)
- [FASTag FAQ (NHAI, PDF)](https://nhai.gov.in/nhai/sites/default/files/mix_file/FAQ-FASTag.pdf)
- [EPC UHF Gen2 air interface standard (GS1)](https://ref.gs1.org/standards/gen2)

> Amounts, tag IDs and transaction numbers shown in the reel (₹125, TXN #4821) are illustrative. The exact message formats between plaza, banks and NPCI are not public.

---

*Backend Unboxed is an independent educational series and is not affiliated with NPCI, NHAI, IHMCL or any bank.*
