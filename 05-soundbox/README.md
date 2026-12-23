# 📦 UNBOXED #05 · SOUNDBOX
### Dukaan ka dabba kaise jaanta hai paise aa gaye? (How does the shop's payment speaker know the money arrived?)

<p align="center">
  <img src="media/cover.png" width="300" alt="Reel cover: Dabba bola ₹50 mil gaye. Par phone se juda hi nahi!" />
</p>

▶️ **Watch the reel:** [media/reel.mp4](media/reel.mp4) (105 s, 1080×1920, Hinglish)
📲 **Instagram:** [@backendunboxed](https://www.instagram.com/backendunboxed/)

---

## TL;DR

The payment speaker on a shop counter (the "soundbox") **never talks to the customer's phone, and it isn't part of UPI.** It's a tiny 4G device with its **own SIM**, tied to **one shop's QR code**. All day it keeps **one connection open to its company's server** and just waits.

The customer pays through normal UPI: NPCI's switch → **customer's bank −₹50** → **shop's bank +₹50**. When the shop's side confirms the money landed, the success reaches the **company that issued that QR**. Its server looks up **which box belongs to that QR** and **pushes a tiny message** (amount + transaction ID) to that one box. The box plays **"₹50 prapt hue"** from audio **stored inside it**.

If the box is offline, **the money still arrives**. Only the announcement is missed, because the box is a messenger, not the bank.

> **Dabba sunta nahi… server bolta hai.**
> The box doesn't listen. The server speaks.

---

## 1. Who's involved

| Player | Role |
|---|---|
| **Customer** | Scans the shop's QR with **any UPI app** and pays |
| **Customer's UPI app + bank** | Normal UPI payment: PIN, debit (see [Episode 03](../03-upi/)) |
| **NPCI UPI switch** | Routes the payment between the two banks and reports success |
| **Shop's bank** | Credits the shop's account: the real record of the money |
| **The QR's company** | The payment company that gave the shop its QR and soundbox. Gets the success for that QR and runs the soundbox servers |
| **Soundbox** | A small speaker with a SIM, a screen on newer models, and stored audio. Listens **only to its own company's server** |

---

## 2. What the box actually is

<p align="center">
  <img src="media/frame-xray.jpg" width="260" alt="X-ray of the soundbox showing the board, speaker and SIM 4G card" />
</p>

- **A tiny phone, minus the screen and the apps:** a small board, a speaker, a battery and a **4G SIM**. It doesn't need the shop's Wi-Fi or the shopkeeper's phone.
- **Tied to one QR:** at setup, the box's device ID is mapped to the shop's QR / merchant account on the company's side.
- **Always connected:** once switched on, it opens **one long-lived connection** to its company's server and keeps it open. Status lights show when it can't reach the network.

The idea started because shopkeepers couldn't check SMS or the app for every ₹10 payment, and customers sometimes showed **fake "payment successful" screens**. The box gives a hands-free, independent confirmation. Paytm launched the first one in **2019**; PhonePe, Google and others followed. Paytm alone reports **~1.5 crore** shops with one.

---

## 3. The path: scan to "₹50 prapt hue"

```
 CUSTOMER'S PHONE        NPCI SWITCH          BANKS                     QR'S COMPANY SERVER          SOUNDBOX #88
 ────────────────        ───────────          ─────                     ───────────────────          ────────────
 scan QR, pay ₹50 ──►    route payment ──►    ① customer's bank −₹50                                 (waiting on its
                                              ② shop's bank     +₹50 ✓                                 open connection)
                         success      ◄──
                         ③ tell the QR's company ─────────────────►    QR #4521 → BOX #88?
                                                                         push {₹50, TXN 7731} ──────►  play "₹50 prapt hue"
 ✓ on screen
```

1. **Pay:** the customer scans the shop's QR with any UPI app. The normal UPI flow runs.
2. **Debit, credit:** NPCI's switch asks the customer's bank to debit and the shop's bank to credit.
3. **Success goes to the QR's company:** the company behind that QR gets the confirmation for that merchant account.
4. **Look up the box:** its server finds which device is mapped to that QR.
5. **Push:** it sends **only that box** a tiny message: the amount and the transaction ID.
6. **Speak:** the box plays the announcement from audio already stored inside it.

<p align="center">
  <img src="media/frame-push.jpg" width="260" alt="One packet ₹50 · TXN 7731 travels down the beam to one box among many" />
</p>

**The customer's app, the customer's bank and the shop's bank never talk to the box.** It only listens to its own company.

---

## 4. Why the voice doesn't come from the internet

Sending audio for every payment would be slow and heavy on a weak 2G/4G signal. Instead the **voice clips live on the box**, and the network carries **only the number**. The box turns "50" into speech locally, most likely by joining short stored clips ("₹" + "pachaas" + "prapt hue").

> 🧠 **System design idea:** *edge caching.* Keep the heavy, unchanging data (audio) at the edge; send only the small, changing data (the amount).

---

## 5. The twist: the box goes offline

<p align="center">
  <img src="media/frame-offline.jpg" width="260" alt="The box shows OFFLINE and stays silent while the customer's screen says Payment Successful" />
</p>

The box loses network, the customer pays, and **the box stays silent**. Did the money arrive?

**Yes.** The money travels the **UPI path**, not the box's path. The box only carries the **news**. The truth is the **shop's bank record (the ledger)**.

<p align="center">
  <img src="media/frame-ledger.jpg" width="260" alt="Shop's bank ledger shows +₹80 with the stamp LEDGER = TRUTH" />
</p>

So when the box is quiet, a shopkeeper should **check their own payments app or bank**, not the customer's screen, which can be faked.

> 🧠 **System design idea:** *the notification is not the transaction.* A side effect (the announcement) can fail without breaking the core action (the payment).

---

## 6. Three backend lessons

### ① Push, not poll
If crores of boxes asked the server "paisa aaya?" every second, the servers and the boxes' data plans would collapse under traffic that is almost always "no". Instead each box keeps **one open connection** and waits; the server **pushes** only when there's news. Systems like this are typically built on a lightweight **publish/subscribe** message broker (MQTT is the common choice for IoT devices; the companies don't publish which one they use), where each box listens on its own channel.

<p align="center">
  <img src="media/frame-poll.jpg" width="260" alt="A storm of ? pings from every box overloads the server tower, shown red" />
</p>

> 🧠 **System design idea:** *push over long-lived connections + pub/sub with per-device topics.*

### ② Idempotency
Networks retry. A message can reach the box **twice**. If the box announced both, the shopkeeper would hear "₹500" twice for one payment. So the box (and the server) remember **transaction IDs already played**, and a repeat of the same ID is ignored: **one payment, one announcement.**

<p align="center">
  <img src="media/frame-duplicate.jpg" width="260" alt="TXN 7731 already in the PLAYED list, so the retry is rejected as a duplicate" />
</p>

> 🧠 **System design idea:** *at-least-once delivery + idempotent consumers,* using the transaction ID as the idempotency key.

### ③ Source of truth
A notification can be missed, delayed or faked. The **ledger can't**: the bank's record is what counts. Design systems so that every screen, alert and speaker is a **view** of the source of truth, and when in doubt, read the source.

> 🧠 **System design idea:** *single source of truth;* derived views and notifications are best-effort.

---

## 7. More system design hiding in the soundbox

| Soundbox behaviour | System design concept |
|---|---|
| Each box has its own channel; 1 message reaches exactly 1 box | **Topic-based routing / fan-out** |
| QR → device lookup on the server | **Mapping / registry service** |
| Box keeps one connection instead of reconnecting per payment | **Long-lived connections, keep-alives** |
| Box with its own SIM, no shop Wi-Fi | **Isolated, self-contained edge device** |
| Status light when the network drops | **Health signalling** to the user |
| Monthly rental, payment data used for merchant loans | **Device as a service**, data as a product |

---

## 8. Glossary

| Term | Meaning |
|---|---|
| **Soundbox** | A shop counter speaker that announces payments received on that shop's QR |
| **QR / merchant QR** | The code tied to one shop's account with a payment company |
| **NPCI** | National Payments Corporation of India, which runs UPI |
| **Ledger** | The authoritative record of money in and out (here, the shop's bank account) |
| **Push / poll** | Server sends when there's news / client keeps asking "anything new?" |
| **Pub/sub** | Publish/subscribe: senders publish to a channel, subscribers on it receive |
| **MQTT** | A lightweight pub/sub protocol popular for IoT devices on weak networks |
| **Idempotency** | Doing the same operation twice has the same effect as doing it once |
| **Idempotency key** | A unique ID (here the transaction ID) used to spot repeats |
| **Edge caching** | Keeping data on the device near the user instead of fetching it each time |
| **Source of truth** | The one system whose record is trusted when others disagree |

---

## 9. Sources

- Paytm: [How we came up with the Soundbox](https://paytm.com/blog/investor-relations/how-we-came-up-with-the-groundbreaking-soundbox) · [How Paytm pioneered QR and Soundbox](https://paytm.com/blog/payments/how-paytm-pioneered-mobile-payments-qr-and-soundbox-in-india/) · [Q1 FY27 earnings call takeaways](https://paytm.com/support/investor-relations/paytm-q1-fy27-earnings-call-key-takeaways) · [How to buy and set up Soundbox](https://paytm.com/support/paytm-soundbox/how-to-buy-and-setup-paytm-soundbox)
- PhonePe: [Made in India SmartSpeaker (2025)](https://www.phonepe.com/press/phonepe-unveils-its-made-in-india-smartspeaker/) · [What is PhonePe SmartSpeaker?](https://cms.phonepe.com/en/mx/merchant-help/phonepe-smartspeaker/about-phonepe-smartspeaker/what-phonepe-smartspeaker)
- News: [TechCrunch: Indian fintechs amplify soundbox pitches (2023)](https://techcrunch.com/2023/09/04/indian-fintechs-amplify-sound-box-pitches-to-woo-merchants) · [YourStory: the soundbox race (2023)](https://yourstory.com/2023/09/fintech-startups-soundbox-payments-paytm-pine-labs-phonepe-card) · [YourStory: Paytm Q2 FY26](https://yourstory.com/2025/11/paytms-q2-ai-soundbox-cautious-postpaid-revival-bnpl-lending) · [YourStory: Google SoundPod (2024)](https://yourstory.com/2024/02/google-to-roll-out-soundpod-small-merchants)
- How such devices are built (vendors, not Paytm/PhonePe): [EazyPay Tech: soundbox architecture](https://eazypaytech.com/payment-soundbox-architecture/) · [EazyPay Tech: MQTT in a soundbox](https://eazypaytech.com/mqtt-in-payment-sound-box/)
- Fake payment screens: [Cashfree: fake payment screenshot scams](https://www.cashfree.com/blog/fake-payment-screenshot-scams/)

> Paytm, PhonePe and Google **don't publish their soundbox backend design**. The always-open connection, push messages, QR → device lookup and stored audio are the standard way such devices are built, as described by device vendors, not confirmed for any one company. The exact moment the box is triggered (payment-provider success vs bank credit posting) and what happens to announcements missed while offline aren't public. The ₹50, ₹80, QR #4521, BOX #88 and TXN 7731 in the reel are illustrative, and the box in the reel is a generic design, not any company's product.

---

*Backend Unboxed is an independent educational series and is not affiliated with Paytm, PhonePe, Google, NPCI or any bank or payment company.*
