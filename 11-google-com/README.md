# 📦 UNBOXED #11 · GOOGLE.COM
### Enter dabaya, 100ms mein kya-kya hua? (What happens after you type google.com and press Enter?)

<p align="center">
  <img src="media/cover.png" width="300" alt="Reel cover: google.com likha, Enter dabaya, phir kya hua?!" />
</p>

▶️ **Watch the reel:** [media/reel.mp4](media/reel.mp4) (97 s, 1080×1920, Hinglish)
📲 **Instagram:** [@backendunboxed](https://www.instagram.com/backendunboxed/)

---

## TL;DR

In our test, **100 milliseconds after Enter, the page hadn't even started to arrive.** That time went into getting a secure connection ready. The first byte of the page came at about **300 ms**.

Three systems do the heavy lifting:

1. **DNS** turns the name `google.com` into an IP address.
2. **TCP** opens a reliable connection, and **TLS** locks it.
3. A **load balancer** picks one healthy machine out of many.

Three backend lessons hide here: **delegation, connection reuse and no single point of failure.**

> **Fast website woh nahi jo tez bhaagti hai… woh hai jise kam chakkar lagane padte hain.**
> A fast website isn't the one that runs faster. It's the one that needs fewer round trips.

---

## 1. The whole journey

```
  YOU                    DNS                         GOOGLE
  ───                    ───                         ──────
  Enter
   │
   ├── "google.com?" ──► cache / resolver
   │ ◄── IP address ───┘                                          ~15 ms
   │
   ├── SYN ─────────────────────────────► load balancer ─► machine
   │ ◄── SYN-ACK ──────────────────────────────────────────┤
   ├── ACK ───────────────────────────────────────────────►│      ~40 ms
   │
   ├── TLS: agree on keys, check certificate ─────────────►│     ~100 ms
   │
   ├── GET / ─────────────────────────────────────────────►│
   │ ◄── first byte of the page ───────────────────────────┘     ~300 ms
   ▼
  the browser starts building the page
```

<p align="center">
  <img src="media/frame-enter.jpg" width="240" alt="Hands press the Enter key while the laptop page is still empty" />
  <img src="media/frame-ready.jpg" width="240" alt="A stopwatch at about 100 milliseconds with DNS, TCP and TLS ticked off" />
  <img src="media/frame-first-byte.jpg" width="240" alt="A stopwatch at about 300 milliseconds as the first byte of the page arrives" />
</p>

> **The reel explains the load balancer third, but it works from the start.** Even your first SYN passes through it.

---

## 2. Our timing test

We opened fresh connections to `https://www.google.com/` from one home connection in India.

| Median time after the start | Round 1 (10 runs) | Round 2 (25 runs) | In the reel |
|---|---|---|---|
| Secure connection ready | 96 ms | 79 ms | **~100 ms** |
| First byte of the page | 330 ms | 253 ms | **~300 ms** |

In round 1, the DNS answer took about 19 ms and TCP was open at about 43 ms.

- We also typed plain `google.com` 12 times. In **0 of all 47 runs** did the page start within 100 ms.
- **Limits:** one computer, one connection, one evening. Your phone, network and city will give different numbers. A page already in your cache can feel instant.

---

## 3. DNS: internet ki phone book

You type a name, but the network needs an **IP address**.

1. **Check the cache.** The browser, your computer and the DNS resolver may each remember the answer. If one does, it comes back quickly.
2. **Otherwise, the resolver asks around.** The resolver is often run by your internet provider, or by a public service.
3. **Root server:** "I don't know google.com, but these servers handle `.com`."
4. **.com server:** "Google's own name servers are here."
5. **Google's name server:** "Here's the IP address."

<p align="center">
  <img src="media/frame-cache.jpg" width="200" alt="A cache drawer holding the saved address for google.com" />
  <img src="media/frame-root.jpg" width="200" alt="The resolver asks at the root server desk" />
  <img src="media/frame-com.jpg" width="200" alt="The resolver asks at the .com desk" />
  <img src="media/frame-nameserver.jpg" width="200" alt="The resolver gets the address from Google's name server desk" />
</p>

**Usually the root isn't asked at all**, because part of the answer is already cached.

### The address depends on where you are
Google's paper says its DNS picks a site using your location and how busy each site is. We asked on behalf of six networks in five countries, and each got a different address for `google.com`.

`www.google.com` was different: all six got the **same** eight addresses. That suggests **anycast**, where one address exists in many places and the network takes you to a nearby one. That's our reading, not something we found confirmed by Google.

### TTL: how long to remember
Every DNS answer carries a **TTL** (time to live). For Google we saw up to about **300 seconds**. A short TTL lets a company move traffic soon after changing the answer.

<p align="center">
  <img src="media/frame-location.jpg" width="240" alt="Two cards showing different example addresses for India and America" />
  <img src="media/frame-ttl.jpg" width="240" alt="An hourglass beside an address card with the label TTL = 300 sec" />
</p>

*`192.0.2.10` and `198.51.100.20` in the reel are reserved for examples. They aren't Google's addresses.*

---

## 4. TCP: pehle haath milao, phir data

### The three-way handshake

| Step | Who sends it | Meaning |
|---|---|---|
| **SYN** | You | "Sun rahe ho?" |
| **SYN-ACK** | Server | "Haan, tum?" |
| **ACK** | You | "Haan, shuru karo." |

Now both sides know the other can hear them. This costs **one round trip** before you can send your request.

<p align="center">
  <img src="media/frame-syn.jpg" width="240" alt="SYN: the first part of the bridge is placed" />
  <img src="media/frame-synack.jpg" width="240" alt="SYN-ACK: the other side of the bridge is placed" />
  <img src="media/frame-ack.jpg" width="240" alt="ACK: the bridge is complete and connected" />
</p>

### What TCP does with your data
- **Splits it** into small packets and tracks their order with **sequence numbers**.
- **Sends again** whatever is lost.
- **Restores the order** if packets arrive jumbled.

*Real sequence numbers count bytes. The boxes marked 1, 2, 3, 4 are a simplification.*

<p align="center">
  <img src="media/frame-packets.jpg" width="240" alt="Trucks carry numbered boxes across the bridge" />
  <img src="media/frame-lost.jpg" width="240" alt="Box number 3 falls into the river" />
  <img src="media/frame-order.jpg" width="240" alt="Boxes arrive in the wrong order: 2, 1, 4, 3" />
</p>

### TLS: the lock on top
TCP gives you a connection, not privacy. **TLS** agrees on secret keys and checks the site's **certificate**, which shows you're really talking to that domain. TLS 1.3 needs one more round trip on a first visit.

<p align="center">
  <img src="media/frame-tls.jpg" width="240" alt="A padlock on the bridge with the label TLS lock" />
</p>

---

## 5. Load balancer: ek IP, bahut saari machines

One IP address can stand for many machines. This shared address is called a **virtual IP (VIP)**. Google's own load balancer design is called **Maglev**. It runs as software on ordinary Linux servers and has been in use since 2008.

```
                        ┌─► Maglev 1 ─┐      ┌─► machine 1 ✅
  you ─► router ────────┼─► Maglev 2 ─┼──────┼─► machine 2 ❌ skipped
          (ECMP)        └─► Maglev 3 ─┘      └─► machine 3 ✅
```

| Idea | What it does |
|---|---|
| **Health check** | Keeps testing each machine. If one fails, new traffic goes to the others |
| **Consistent hashing** | Keeps packets of one connection on the same machine, and moves few connections when the list of machines changes |
| **ECMP** | The router spreads traffic across many Maglev machines |

<p align="center">
  <img src="media/frame-machines.jpg" width="240" alt="Rows of identical servers behind one signboard" />
  <img src="media/frame-health.jpg" width="240" alt="Server 2 shows a red light after failing its health check" />
  <img src="media/frame-hashing.jpg" width="240" alt="Four numbered trucks of one connection go to the same server" />
</p>

### The twist: who balances the load balancer?
If it were a single machine, its failure would stop everything. So there are **many**, and the router shares traffic between them.

<p align="center">
  <img src="media/frame-closed.jpg" width="240" alt="A single Maglev booth goes dark and a van is stuck at the barrier" />
  <img src="media/frame-many-maglevs.jpg" width="240" alt="A router sends traffic through several Maglev booths to the servers" />
</p>

> **Be precise here:** this comes from Google's 2016 paper. Nobody outside Google can see which machine served your request. Connections already open on a failed machine can still break.

---

## 6. What the reel left out

**① TCP is only half the story.** Google also uses **HTTP/3 over QUIC**, which runs on **UDP**.

| First visit | Round trips before you can send the request |
|---|---|
| TCP + TLS 1.3 | **2** |
| QUIC | **1**, because connection and security happen together |

A reply can carry a note, `Alt-Svc: h3`, meaning "I speak HTTP/3 too". In one browser test, the first page came over TCP, and then **33 of 44 files** came over HTTP/3.

**② "Duniya mein sirf 13 DNS servers hain" is a myth.** There are 13 root server **names**, run by 12 organisations. Behind them were **2,060 machines** when we checked on 23 December 2026.

**③ `google.com` isn't the final address.** It redirects you to `www.google.com`. That detour pushed our first byte to about 426 ms.

**④ Chrome may start before you press Enter.** If it's fairly sure where you're going, it can connect early (**preconnect**) or even load the page in the background (**prerender**).

**⑤ There's a middleman.** The **Google Front End** is a **reverse proxy**. It handles your secure connection and passes the request to the right service inside.

---

## 7. Three backend lessons

### ① Delegation: know who to ask
The root server doesn't know every website. It only knows who handles `.com`. That keeps its job small, even though the internet is huge.

<p align="center">
  <img src="media/frame-delegation.jpg" width="240" alt="The root register holds one line: .com, ask there" />
</p>

> 🧠 **System design idea:** split ownership into levels. Let each level know only the next one, and cache the answers.

### ② Connection reuse: don't shake hands every time
Each new connection costs extra round trips. Keep one open and use it again.

<p align="center">
  <img src="media/frame-reuse.jpg" width="240" alt="One road rebuilds its bridge for each van while the other keeps the bridge open" />
</p>

> 🧠 **System design idea:** use **keep-alive** between services and a **connection pool** for databases.

### ③ No single point of failure
If one part's failure stops everything, that part shouldn't be alone.

<p align="center">
  <img src="media/frame-pillars.jpg" width="240" alt="One pillar collapses but the flyover stays up on the others" />
</p>

> 🧠 **System design idea:** for every box in your diagram, ask "agar yeh band ho gaya, toh?" That includes the load balancer.

---

## 8. Interview answer in 30 seconds

> "The browser checks its cache, then DNS resolves the name, going from root to `.com` to the site's own name server if nothing is cached. The browser opens a TCP connection with a three-way handshake and secures it with TLS. A load balancer sends the connection to a healthy server. The browser sends an HTTP request, the server replies with HTML, and the browser builds the page and asks for the CSS, JavaScript and images it needs. With HTTP/3, QUIC over UDP replaces the TCP and TLS steps."

**Likely follow-ups:** What does TTL change? Why three steps and not two? What if a server dies mid-connection? How do you avoid a single point of failure at the load balancer?

---

## 9. Glossary

| Term | Meaning |
|---|---|
| **IP address** | A machine's address on the network |
| **DNS** | The system that turns names into IP addresses |
| **Resolver** | The helper that finds the DNS answer for you |
| **Name server** | A server that holds the official answer for a domain |
| **TTL** | How long an answer may be remembered |
| **TCP** | Reliable, ordered delivery between two machines |
| **SYN / ACK** | "Let's connect" / "I received it" |
| **TLS** | The encryption behind `https` |
| **Round trip** | One message there and one reply back |
| **Load balancer** | Shares traffic between many machines |
| **VIP** | One public address shared by many machines |
| **Consistent hashing** | Choosing a machine so that few choices change when machines come or go |
| **ECMP** | A router spreading traffic over several equal paths |
| **Reverse proxy** | A server that receives requests on behalf of the servers behind it |
| **QUIC** | A newer connection method over UDP, used by HTTP/3 |
| **First byte (TTFB)** | The moment the reply starts to arrive |

---

## 10. Sources

- Google: [Maglev paper (PDF)](https://research.google.com/pubs/archive/44824.pdf) · [SRE book: load balancing at the frontend](https://sre.google/sre-book/load-balancing-frontend/) · [Security design: Google Front End](https://cloud.google.com/docs/security/infrastructure/design) · [Public DNS performance](https://developers.google.com/speed/public-dns/docs/performance)
- Chrome: [Prerender and preconnect](https://developer.chrome.com/docs/web-platform/prerender-pages)
- Standards: [TCP, RFC 9293](https://www.rfc-editor.org/rfc/rfc9293.txt) · [TLS 1.3, RFC 8446](https://www.rfc-editor.org/rfc/rfc8446.txt) · [QUIC, RFC 9000](https://www.rfc-editor.org/rfc/rfc9000.txt) · [HTTP/3, RFC 9114](https://www.rfc-editor.org/rfc/rfc9114.txt)
- DNS root: [Root servers, IANA](https://www.iana.org/domains/root/servers) · [Root server count](https://root-servers.org/)
- Browser: [web.dev: time to first byte](https://web.dev/articles/ttfb) · [MDN: how browsers work](https://developer.mozilla.org/en-US/docs/Web/Performance/Guides/How_browsers_work)
- Timings: our own tests, 23 December 2026

---

*Backend Unboxed is an independent educational series and is not affiliated with Google.*
