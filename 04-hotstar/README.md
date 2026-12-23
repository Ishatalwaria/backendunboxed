# 📦 UNBOXED #04 · HOTSTAR
### IPL final, crores log ek saath live… match rukta kyun nahi? (How does Hotstar stream a live final to crores of people at once?)

<p align="center">
  <img src="media/cover.png" width="300" alt="Reel cover: 5.5 crore log live. Match rukta kyun nahi?" />
</p>

▶️ **Watch the reel:** [media/reel.mp4](media/reel.mp4) (76 s, 1080×1920, Hinglish)
📲 **Instagram:** [@backendunboxed](https://www.instagram.com/backendunboxed/)

---

## TL;DR

Hotstar doesn't send the match from one server to crores of phones. The video is cut into **small chunks**, and copies of each chunk sit on **CDN servers near viewers**. One nearby copy serves many people, so the main servers stay calm.

The harder problem is **how fast the crowd arrives**. New servers take minutes to start, but lakhs of people can join within seconds. So extra servers are started **before the match**.

And the twist: **a wicket can be dangerous even when people leave.** Viewers press back and land on the **home page**, which runs on different servers. If the load gets risky, Hotstar can **switch off its own extras**, like recommendations, to protect the match. Three backend lessons hide here: **CDN, pre-scaling and graceful degradation.**

> **Match isliye nahi rukta… kyunki baaki cheezein rukne ko taiyaar hain.**
> The match doesn't stop because everything else is ready to.

*The service is now called JioHotstar. Many of the engineering details below come from its Hotstar years (2018–2019), so treat them as how it was done then, not proof of today's exact setup.*

---

## 1. How big is "crores at once"?

This is **peak concurrency**: people watching at the same moment, not total views.

| Event | Peak at once | Where the number comes from |
|---|---|---|
| IPL 2018 final | 1 crore+ | Hotstar engineer's slides |
| World Cup 2019 semi-final, India v NZ | 2.53 crore | Notes from a Hotstar talk |
| **IPL 2025** (used in the reel) | **5.5 crore** | Write-up of a talk by JioStar's CTO |
| **T20 World Cup 2026** (record) | **7.25 crore** | Akash Ambani, Reliance AGM |

**What about "82.1 crore"?** News reports called it the concurrent audience for the T20 World Cup 2026 final. It's over 11 times the company's own 7.25 crore record, and more than the app's 45.1 crore average monthly users. It's probably a total-views counter, though no source confirms that, so we don't use it.

---

## 2. Why one server can't do it

A rough estimate, assuming 5 Mbps per viewer:

```
5.5 crore viewers × 5 Mbps ≈ 275 Tbps
```

No single server or data centre can send that much. The only way out is to **avoid sending it all from one place**.

---

## 3. The video path: stadium to your phone

```
  STADIUM        ORIGIN (main servers)        CDN EDGE (near you)         YOUR PHONE
  ───────        ─────────────────────        ───────────────────         ──────────
  live feed ──►  make several qualities
                 cut into small chunks  ──►   keep a copy of each    ──►  play chunk 1
                                              chunk                  ──►  play chunk 2
                                                │                         ...
                                                └─ one copy serves
                                                   many viewers nearby

  Separate backend APIs: login · subscription · scorecard · home page · recommendations
```

1. **Feed:** the match feed reaches the streaming platform.
2. **Transcode:** one feed becomes several qualities, so a slow network gets a lighter version.
3. **Chunk:** each version is cut into short pieces.
4. **Edge:** the pieces are cached on CDN servers near viewers.
5. **Play:** your player fetches one chunk after another, changing quality to suit your network.

Steps 1, 3 and 5 are the standard way live streaming works, not something Hotstar has spelled out.

No single CDN can take a crowd this big. JioStar reportedly mixes **several public CDNs** with servers placed **inside telecom networks**.

<p align="center">
  <img src="media/frame-cdn.jpg" width="260" alt="Main server sending copies to nearby CDN servers, each serving its own crowd" />
</p>

---

## 4. The real problem: how fast the crowd arrives

| Who said it | How fast viewers join |
|---|---|
| Hotstar slides, 2018 | **+5 lakh per minute**, with about 90 seconds to react and about 4 minutes for the app to start |
| Hotstar talk notes, 2019 | **10 lakh+ per minute** |
| JioStar CTO interview write-up, 2026 | **40–50 lakh within seconds** at big moments |

Normal autoscaling sees the load rise, then adds servers. Here the crowd arrives **before the new servers are ready**. The cloud can also run short of machines at that moment.

**The fix:** start servers before the match, keep a **buffer** for spikes, and scale on **viewer and request counts**.

<p align="center">
  <img src="media/frame-prescale.jpg" width="260" alt="Rows of servers already running before the match, marked SAB READY" />
</p>

---

## 5. The twist: a wicket sends the crowd to the home page

When a big wicket falls, many people press **back**. They aren't gone: they land on the **home page**.

- **Watching video** is mostly CDN work: the same chunk goes to everyone.
- **The home page** calls backend APIs, and parts of it, like recommendations, can be **different for each person**. Those can't simply be copied to everyone.

So video load drops while home page load suddenly jumps.

<p align="center">
  <img src="media/frame-homepage.jpg" width="260" alt="The crowd swings from the VIDEO server to the overloaded HOME PAGE server" />
</p>

> This story is usually told with M.S. Dhoni's wicket in the 2019 semi-final and exact viewer numbers. We found those numbers only in blogs, not from a Hotstar engineer, so the reel explains the idea without them.

---

## 6. Three backend lessons

### ① CDN: keep data close to the user
One copy near the viewers answers many requests, so most of them never reach the main server. The trip is shorter and the main server stays free for work only it can do.

> 🧠 **System design idea:** *edge caching.* Anything that's the same for everyone should be served from a copy.

### ② Pre-scaling: be ready before the crowd
A match has a start time, so the rush is predictable. If starting a server takes minutes and the crowd takes seconds, reacting is too late.

> 🧠 **System design idea:** *capacity planning for known peaks.* Autoscaling handles slow growth; pre-scaling handles a crowd with a schedule. The same goes for sale days, exam results and ticket openings.

### ③ Graceful degradation: save what matters most
There's no time to debug in the middle of an over. Notes from a 2019 Hotstar talk describe turning off **recommendations and personalisation** to protect **video and subscriptions**.

<p align="center">
  <img src="media/frame-switches.jpg" width="260" alt="Recommendations and Personalised switched off while Live Match stays on" />
</p>

> 🧠 **System design idea:** *decide what can fail before it does.* Rank your features, and build an off switch for the less important ones.

---

## 7. More system design hiding in Hotstar

| Hotstar behaviour | System design concept |
|---|---|
| Several CDNs plus servers in telecom networks | **Redundancy:** no single point of failure |
| Scaling on viewers and requests | **Leading metrics:** act before the servers are already struggling |
| Ads and personalisation in their own clusters | **Bulkhead / isolation:** one failure doesn't sink the rest |
| Scorecard cached for everyone, your session not | **Shared vs per-user data** |
| "Panic mode": apps retry with growing gaps | **Exponential backoff** |
| Project HULK: a fake crowd attacks the system before the season (36,000 CPUs in 2018) | **Load testing** |

---

## 8. Glossary

| Term | Meaning |
|---|---|
| **Peak concurrency** | The most people using something at the same moment |
| **CDN** | Content Delivery Network: servers in many places that keep copies close to users |
| **Edge server** | A CDN server near the viewer |
| **Origin** | The main server the copies come from |
| **Chunk / segment** | A short piece of the video |
| **Transcoding** | Converting video into different qualities |
| **Autoscaling** | Adding servers automatically as load rises |
| **Pre-scaling** | Starting servers before the load arrives |
| **Graceful degradation** | Switching off less important features so the main one keeps working |
| **Exponential backoff** | Waiting longer after each failed retry |

---

## 9. Sources

- Hotstar engineer: [Gaurav Kamboj, Scaling Hotstar.com for 10 million concurrent viewers (slides)](https://www.slideshare.net/AWSUsersGroupBengalu/scaling-hotstarcom-for-10-million-concurrent-viewers) · [Rootconf 2019 talk page](https://hasgeek.com/rootconf/2019-pune/sub/scaling-hotstar-com-for-25-million-concurrent-view-MjkchhLMLRkf2E64gJgUGT)
- Talk and interview write-ups: [Classmethod: AWS re:Invent 2019, CMY302](https://dev.classmethod.jp/articles/reinvent-2019-cmy302/) · [Broadpeak: lessons from JioStar](https://broadpeak.tv/blog/streaming-cricket-at-scale-lessons-from-jiostar/)
- Viewer numbers: [Indian Television: 72.5 million record](https://indiantelevision.com/iworld/jiohotstar-clocks-451-million-monthly-users-in-fy26-says-ambani/) · [StartupTalky](https://startuptalky.com/news/jiohotstar-fy26-revenue-31048-crore-maus-ipl-growth/) · [ETV Bharat / PTI: the 82.1 crore claim](https://www.etvbharat.com/en/sports/india-nz-t20-wc-final-logs-record-concurrent-viewership-of-82-crore-enn26030900283)
- Engineering write-ups: [ByteByteGo](https://blog.bytebytego.com/p/how-disney-hotstar-now-jiohotstar) · [System Design Newsletter](https://newsletter.systemdesign.one/p/hotstar-scaling) · [Obsium: CDN caching](https://obsium.io/blog/jiohotstar-live-streaming-infrastructure-at-scale/)
- The Dhoni wicket story (blogs): [DEV / TechLogStack](https://dev.to/techlogstack/when-ms-dhoni-got-out-how-hotstar-survived-25-million-concurrent-users-1gec) · [OpenGenus](https://iq.opengenus.org/deal-with-traffic-spike/)

> No published figure for the IPL 2026 final's peak concurrency was found. The 275 Tbps figure is our own estimate, and the number of servers shown in the reel is illustrative.

---

*Backend Unboxed is an independent educational series and is not affiliated with JioHotstar, JioStar, the IPL or any team.*
