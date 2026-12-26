# 📦 UNBOXED #10 · WHATSAPP
### WhatsApp bhi tumhara message nahi padh sakta? (Your message passes through WhatsApp's server. Can the server read it?)

<p align="center">
  <img src="media/cover.png" width="300" alt="Reel cover: WhatsApp tumhara message padh sakta hai?!" />
</p>

▶️ **Watch the reel:** [media/reel.mp4](media/reel.mp4) (94 s, 1080×1920, Hinglish)
📲 **Instagram:** [@backendunboxed](https://www.instagram.com/backendunboxed/)

---

## TL;DR

**For personal chats, WhatsApp's design says no.** Your phone locks the message before it leaves, and only the receiver's devices have the key. The server in the middle carries a locked box.

The twist: **the letter is locked, but the envelope isn't.** WhatsApp can still see details *around* the message, such as your last seen, IP address and group names. Some things aren't covered at all: what you send to **Meta AI**, some **business chats**, and **cloud backups** unless you turn encryption on.

Three backend lessons hide here: **zero-knowledge design, acknowledgements and key rotation.**

> **Sabse safe server woh nahi jo raaz chhupata hai… woh hai jise raaz pata hi nahi.**
> The safest server isn't the one that keeps a secret. It's the one that never knew it.

---

## 1. What each tick means

| Tick | Meaning | Who confirms it |
|---|---|---|
| ✓ grey | Sent | WhatsApp's **server** has the message |
| ✓✓ grey | Delivered | One of the **receiver's devices** has it |
| ✓✓ blue | Read | The receiver's app, if **read receipts** are on |

In a **group**, two grey ticks mean everyone received it, and blue means everyone read it.

<p align="center">
  <img src="media/frame-one-tick.jpg" width="240" alt="One grey tick above the sender's phone after the server receives the locked message" />
  <img src="media/frame-ack.jpg" width="240" alt="The receiver's phone sends an ACK back to the sender" />
  <img src="media/frame-blue.jpg" width="240" alt="Two blue ticks above the sender's phone after the message is read" />
</p>

---

## 2. The journey of one "Hi"

```
  YOUR PHONE                  WHATSAPP SERVER                 THEIR PHONE
  ──────────                  ───────────────                 ───────────
  private key                 public keys only                private key

  "Hi" → lock ──────────────► ciphertext ───────────────────► unlock → "Hi"
                              (can't open it)                      │
  ✓    ◄───── sent ───────────────┘                                │
  ✓✓   ◄───── ACK: delivered ──────────────────────────────────────┤
  blue ◄───── read receipt ────────────────────────────────────────┘

  The server still sees: last seen · IP address · group name
```

1. **Persistent connection:** the app keeps one connection to the server open, so messages don't wait for a new one.
2. **Pre-keys:** for a first chat, your phone fetches the other person's **public** keys from the server. This works even if they're offline.
3. **Diffie-Hellman key exchange:** both phones work out the same secret key. The secret itself is never sent.
4. **AES-256 encryption:** the message is locked on your phone. The locked result is called **ciphertext**.
5. **Client fan-out:** your phone makes a separately locked copy for each device in the chat.
6. **One tick:** the server has the ciphertext.
7. **Store and forward:** if the receiver is offline, the server keeps the locked copy for **up to 30 days**.
8. **Two ticks:** their device unlocks the message and sends back an **ACK**. The server deletes its copy.
9. **Blue ticks:** they open the chat, and a **read receipt** comes back.

<p align="center">
  <img src="media/frame-keys.jpg" width="240" alt="Matching gold secret keys on both phones, with only blue public keys on the server" />
  <img src="media/frame-lock.jpg" width="240" alt="The message Hi being locked in a box on the phone with AES-256" />
  <img src="media/frame-offline.jpg" width="240" alt="A locked copy waiting on the server for up to 30 days while the receiver is offline" />
</p>

**Photos** take a slightly different route. The phone locks the photo with its own key, uploads the locked file, and sends that key inside a normal encrypted message.

---

## 3. Where does WebSocket fit in?

A normal web request works like this: the browser asks, the server answers. A **WebSocket** stays open, so **either side can send at any time**. That suits chat well.

<p align="center">
  <img src="media/frame-connection.jpg" width="240" alt="A pipe that stays open between the phone and the server" />
  <img src="media/frame-websocket.jpg" width="240" alt="A browser connected to the server through a WebSocket" />
</p>

> **Be precise here:** researchers have documented **WhatsApp Web** using a WebSocket. For the **phone app**, WhatsApp's paper describes long-running connections secured with **Noise Pipes** and doesn't mention WebSocket.

---

## 4. A new key for every message

WhatsApp uses the **Signal Protocol**, and one part of it is the **Double Ratchet**. A ratchet turns only one way: each message gets a new key, and old message keys can't be worked out again.

- **Forward secrecy:** if someone steals the current key, older messages they intercepted stay locked.
- **Break-in recovery:** after both sides exchange fresh keys, future messages are protected again.

<p align="center">
  <img src="media/frame-ratchet.jpg" width="260" alt="A ratchet wheel giving each message its own key" />
</p>

This protects messages caught **on the way**. Someone holding your unlocked phone can simply read the chat.

---

## 5. The twist: the envelope isn't locked

| | Can WhatsApp or Meta see it? |
|---|---|
| Text, photos, voice notes and calls in personal chats | **No**, by design |
| Last seen, IP address, phone model, how often you use the app | **Yes** |
| Group name, members, description and photo | **Yes** |
| What you send to **Meta AI** | **Yes**, Meta receives it |
| Chats with businesses that use Meta's **Cloud API** | **Not end-to-end encrypted.** The chat shows a notice |
| **Cloud backup** | **Not end-to-end encrypted** unless you turn it on |

These details are called **metadata**: data about the message, not the message itself. WhatsApp says it doesn't keep logs of who messages whom.

<p align="center">
  <img src="media/frame-metadata.jpg" width="260" alt="A sealed letter inside an envelope that shows last seen, IP address and group name" />
  <img src="media/frame-backup.jpg" width="260" alt="A cloud backup locked after the encrypted backup setting is turned on" />
</p>

---

## 6. So is it proven?

Our wording is **"design ke hisaab se"** (according to the design), and that's deliberate.

- **The claim:** lawsuits filed in the US in 2026 say Meta can read WhatsApp messages.
- **Meta's answer:** it says the claims are false and that the keys are on your phone.
- **An independent view:** cryptographer Matthew Green finds the claim very unlikely, because the app would have to behave in a way researchers could discover. He also points out that the app is closed source, so outsiders can't fully check it.

Nothing had been proven in the latest report we found, from September 2026.

---

## 7. Three backend lessons

### ① Zero-knowledge design: don't give the server the key
If the server can't open the data, a leak of its stored messages exposes only ciphertext.

<p align="center">
  <img src="media/frame-ciphertext.jpg" width="240" alt="The server scanning a locked box and seeing only scrambled text" />
  <img src="media/frame-leak.jpg" width="240" alt="A broken server spilling only scrambled characters" />
</p>

> 🧠 **System design idea:** the trade-off is recovery. If only the user has the key and loses it, you can't restore their data.

*We use "zero-knowledge" in the everyday sense: the server can't read the content. It isn't the same as a zero-knowledge **proof**. The leaking server is our example, not something that happened to WhatsApp.*

### ② Acknowledgement: sent isn't delivered
Networks drop things. Don't mark work as done because you sent it. Mark it when the other side confirms.

> 🧠 **System design idea:** track clear states, such as `sent → delivered → read`. If no ACK arrives, retry, and make sure a repeated message isn't processed twice.

### ③ Key rotation: don't use one key forever
Change keys regularly, and one stolen key opens only a small part of your data.

<p align="center">
  <img src="media/frame-rotation.jpg" width="260" alt="Many locks, of which one stolen key has opened only one" />
</p>

> 🧠 **System design idea:** limit the *blast radius*. The same thinking applies to API keys, database passwords and access tokens.

---

## 8. More system design hiding here

| In the system | System design concept |
|---|---|
| Locked copy waits while you're offline | **Store and forward** |
| Undelivered messages are deleted after 30 days | **TTL** (time to live) |
| A separate copy for each device | **Fan-out** |
| Public keys waiting on the server | **Asynchronous setup:** both sides needn't be online |
| One open connection per user | **Connection management at scale** |

---

## 9. How big is it?

| | Number |
|---|---|
| Monthly users (May 2025) | **300 crore+** (3 billion) |
| Messages a day (October 2020) | about 10,000 crore (100 billion) |
| Open connections on **one** server (January 2012) | over 20 lakh (2 million) |

These figures are from different years, and some are old. They're the latest we could trace back to the company.

---

## 10. Two settings worth checking

- **Encrypted backup:** Settings → Chats → Chat backup → End-to-end encrypted backup. Save the password or 64-digit key somewhere safe. **If you lose it, WhatsApp can't restore the backup.**
- **Security code:** open a contact → Encryption, then compare the **60 digits** with their phone or scan the QR code. A match means nobody has swapped the keys.

Menu names can change between versions. The backup details come from Meta's 2021 announcement.

---

## 11. Glossary

| Term | Meaning |
|---|---|
| **End-to-end encryption** | Only the people in the chat can unlock the message |
| **Ciphertext** | Locked, unreadable text |
| **Public key** | A key that's safe to share. The server stores these |
| **Private key** | The matching key that stays on your device |
| **Diffie-Hellman** | A way for two sides to reach the same secret without sending it |
| **AES-256** | A widely used encryption method with a 256-bit key |
| **Double Ratchet** | The method that changes the key with each message |
| **Forward secrecy** | A key stolen today doesn't open older messages |
| **ACK** | Acknowledgement: "I received it" |
| **Metadata** | Data about a message, such as time or IP address |
| **WebSocket** | An open connection where both sides can send at any time |
| **Noise Pipes** | The encryption WhatsApp uses between the app and its server |

---

## 12. Sources

- WhatsApp: [Encryption whitepaper (PDF)](https://www.whatsapp.com/security/WhatsApp-Security-Whitepaper.pdf) · [Read receipts](https://faq.whatsapp.com/665923838265756/?cms_platform=android) · [About end-to-end encryption](https://faq.whatsapp.com/820124435853543) · [Privacy questions](https://www.whatsapp.com/privacyquestions?lang=en) · [Privacy policy](https://www.whatsapp.com/legal/privacy-policy?lang=en) · [2 million connections, 2012](https://blog.whatsapp.com/1-million-is-so-2011)
- Meta engineering: [Multi-device](https://engineering.fb.com/2021/07/14/security/whatsapp-multi-device/) · [Encrypted backups](https://engineering.fb.com/2021/09/10/security/whatsapp-e2ee-backups/)
- Protocols: [Signal: Double Ratchet](https://signal.org/docs/specifications/doubleratchet/) · [MDN: WebSocket API](https://developer.mozilla.org/en-US/docs/Web/API/WebSockets_API)
- Research: [Careless Whisper: delivery receipts](https://arxiv.org/abs/2411.11194) · [Black Hat 2019: WhatsApp Web (PDF)](https://i.blackhat.com/USA-19/Wednesday/us-19-Zaikin-Reverse-Engineering-WhatsApp-Encryption-For-Chat-Manipulation-And-More.pdf)
- The debate: [Matthew Green, Feb 2026](https://blog.cryptographyengineering.com/2026/02/02/whatsapp-encryption-a-lawsuit-and-a-lot-of-noise/) · [Lawsuit tracker](https://openclassactions.com/lawsuits/privacy/whatsapp-encryption-privacy-class-action-lawsuit.php)
- Numbers: [TechCrunch: 3 billion users](https://techcrunch.com/2025/05/01/whatsapp-now-has-more-than-3-billion-users/) · [TechCrunch: 100 billion messages](https://techcrunch.com/2020/10/29/whatsapp-is-now-delivering-roughly-100-billion-messages-a-day)

---

*Backend Unboxed is an independent educational series and is not affiliated with WhatsApp, Meta or Signal.*
