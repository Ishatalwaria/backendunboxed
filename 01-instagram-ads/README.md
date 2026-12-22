# 📦 UNBOXED #01 · Instagram Ads
### Kya Instagram tumhari baatein sunta hai? (Is Instagram listening to you?)

<p align="center">
  <img src="media/cover.png" width="300" alt="Reel cover: Tumne BOLA. Ad AAYA." />
</p>

▶️ **Watch the reel:** [media/reel.mp4](media/reel.mp4) (65 s, 1080×1920, Hinglish)
📲 **Instagram:** [@backendunboxed](https://www.instagram.com/backendunboxed/)

---

## TL;DR

You talk about shoes with a friend, and a shoe ad shows up on Instagram. It feels like the phone was listening. It wasn't. **There's no evidence Instagram uses your microphone for ads, and it doesn't need to.** The ad came from a pipeline of *signals you had already given*: what you watched, what you browsed on other websites, and what advertisers asked for. A ranking model and an auction then picked that ad for you in milliseconds.

> **Phone tumhari baatein nahi sunta… tumhari harkatein dekhta hai.**
> Your phone doesn't listen to what you say. It watches what you do.

---

## 1. The myth: "the mic is always on"

| Evidence | What it says |
|---|---|
| **Northeastern University study (2018, "Panoptispy")** | Researchers tested **17,260 Android apps** and found **no app secretly turning on the mic** to send audio. (They did find some apps sending screenshots or screen recordings to third parties.) |
| **Meta's public statement (2024)** | Meta says it does not use your phone's microphone for ads. |
| **Mic indicators on your phone** | iPhone (iOS 14+) shows an orange dot and Android (12+) a green indicator whenever an app uses the mic. You can check it yourself. |

**Why always-on listening would be a bad design anyway:**
- **Battery and data:** recording, uploading and processing audio for billions of users all day would drain phones and be very expensive.
- **Easy to detect:** mic indicators and security researchers would catch it.
- **Unnecessary:** behaviour signals are cheaper, more structured and more accurate than raw audio.

> Limits of the study: Android only, automated testing. It shows no app was *found* doing it; it can't prove it never happens. That's why the reel says *"nahi mila"* (wasn't found).

---

## 2. The real system, end to end

```
 YOU (app)               SHOPPING SITE            SHOE BRAND
 watch / like / search    pixel fires              creates campaign
      │ event                 │ event                 │ target: "running shoes"
      ▼                       ▼                       ▼
 ┌──────────────── EVENT PIPELINE ────────────────┐   ┌── AD STORE ──┐
 │ huge streams of events → collected and stored   │   │ ads + bids   │
 └───────────────────┬─────────────────────────────┘   └──────┬───────┘
                     ▼                                         │
             USER PROFILE (interests)                          │
             running shoes: HIGH                               │
                     │        you open the app                 │
                     ▼                                         ▼
        ① RETRIEVE: pull matching ads from a huge pool
        ② RANK:     ML model predicts "will this user click / act?"
        ③ AUCTION:  bid + predicted action + ad quality → winner
                     │   (all in a fraction of a second)
                     ▼
                AD ON YOUR FEED ──► your reaction = a new event (the loop)
```

### Step ① Events: everything you do is an event
When you **pause for 3 seconds on a shoe reel**, the app records it: `{event: "watch", seconds: 3, topic: "shoes"}`. Likes, saves, shares, searches, profile visits and taps are all events too. Apps batch them and send them to the company's servers.

> 🧠 **System design idea:** *event tracking / telemetry.* Clients emit small structured events; the backend collects them at huge scale (think message queues and streaming pipelines such as Kafka).

### Step ② The pixel: events from outside the app
Many shopping websites install the **Meta Pixel**, a small piece of code (Meta also offers a server-to-server version called the Conversions API). When you view a product or add it to your cart, the site sends an event like `{event: "ViewContent", product: "running shoes"}` to Meta. In Meta's settings this shows up as **"Activity from other businesses"**.

> 🧠 **System design idea:** *third-party tracking / SDKs.* Data comes in from many sources into one pipeline.

### Step ③ The profile: events become interests
All these events flow through the **event pipeline** and update a **user profile**: a set of interest scores. After enough shoe-related events, `running shoes: HIGH`. The system also uses **similar users**: people whose behaviour looks like yours ("lookalikes").

> 🧠 **System design idea:** *feature store / user features.* Raw events are aggregated into features a model can use.

### Step ④ The advertiser: someone wants your attention
A shoe brand creates a **campaign**: *"Show this to people interested in running shoes"*, with a **bid** (how much it's willing to pay) and a budget. The ad goes into the **ad store** with lots of other ads.

### Step ⑤ Retrieve → Rank → Auction: picking one ad in milliseconds
When you open the app there's an ad slot to fill, and it has to be filled almost instantly.

1. **Retrieve:** from a huge pool, quickly pull a smaller set of ads whose targeting matches you.
2. **Rank:** a **machine-learning model** scores each one: *how likely is this user to click or act on this ad?* (For example 0.82 vs 0.41; the numbers in the reel are illustrative.)
3. **Auction:** Meta says the winner depends on three things combined: **the advertiser's bid, the estimated action rate (the prediction) and ad quality.** The exact formula and weights are not public.

<p align="center">
  <img src="media/frame-profile.jpg" width="240" alt="Profile card filling up" />
  <img src="media/frame-auction.jpg" width="240" alt="Auction stage with bid, prediction and quality meters" />
  <img src="media/frame-loop.jpg" width="240" alt="Full system loop view" />
</p>

> 🧠 **System design idea:** *multi-stage ranking (candidate generation → ranking → re-ranking/auction).* Cheap filters first, expensive models only on the shortlist, which keeps latency low.

### Step ⑥ The loop
You saw the ad and paused on it. **That's a new event**, and it goes straight back into the pipeline. The system keeps learning from your reactions, so the loop never stops.

> 🧠 **System design idea:** *feedback loops.* Model outputs change user behaviour, which becomes the model's next training data.

---

## 3. So why did it feel like it heard you?

- **You'd already given signals:** you searched, watched or browsed before (or right after) the conversation.
- **Your friends and similar people:** your friend searched for those shoes, and you're connected or alike.
- **You saw the ad first and forgot:** it may have shaped the conversation, not the other way round.
- **Coincidence and the frequency illusion (Baader-Meinhof effect):** you remember the one ad that matched, not the hundreds that didn't.

---

## 4. What you can do

- In **Accounts Center**, check **Ad preferences** and **"Activity from other businesses"** (menu names vary by country and app version).
- In your phone's **Settings**, check which apps have **microphone permission**.
- Watch for the **orange or green mic dot** at the top of your screen.

---

## 5. Glossary

| Term | Meaning |
|---|---|
| **Event** | One recorded user action (view, watch time, like, search…) |
| **Pixel / SDK** | Code on a website or app that sends events to an ad platform |
| **Event pipeline** | The system that collects, moves and stores event streams |
| **User profile / features** | Aggregated interests and signals about a user |
| **Lookalike audience** | People who behave like a target group |
| **Retrieval** | Fast first pass that narrows a huge pool to candidates |
| **Ranking model** | ML model that predicts how likely you are to act on each candidate |
| **Ad auction** | Picks the winner using bid + predicted action + ad quality |
| **Feedback loop** | Your reaction becomes new data for the system |

---

## 6. Full Hinglish script

| # | Scene | Voiceover |
|---|---|---|
| 1 | Hook | Dost se shoes ki baat ki… aur agle hi pal, Instagram pe shoes ka ad? |
| 2 | Myth | Mic se suna? 17,000 apps ki study mein ek bhi app chupke se mic on karta nahi mila. |
| 3 | Turn | Zaroorat hi nahi hai. System dekho. |
| 4 | ① Events | Step one: events. Shoe reel pe tum teen second ruke. App ne turant event bheja: watch time, shoes. |
| 5 | ② Pixel | Phir shopping site pe shoes dekhe. Wahan Meta ka pixel laga hai. Woh bhi event bhejta hai. |
| 6 | ③ Profile | Yeh saare events pipeline se hokar tumhari profile update karte hain. Interest: running shoes, high. |
| 7 | ④ Advertiser | Udhar shoe brand ne campaign banaya: mujhe running shoes waale log chahiye. |
| 8 | ⑤ Retrieve | Tumne app khola. Milliseconds mein hazaaron ads chune gaye. |
| 9 | ⑤ Rank | ML model ne predict kiya, tum kis pe click karoge. |
| 10 | ⑤ Auction | Phir auction: bid, prediction aur ad quality milake, jo jeeta, wahi ad tumhe dikha. |
| 11 | ⑥ Loop | Tumne ad dekha, ruke… woh bhi naya event. Loop chalta rehta hai. |
| 12 | Payoff | Matlab baat karne se pehle hi tum signals de chuke the. Phone tumhari baatein nahi sunta… tumhari harkatein dekhta hai. |
| 13 | Next | Kal: FASTag bina battery ke, toll se baat kaise karta hai? Follow karo. |

### Accuracy notes
- *"ek bhi app … nahi mila"* means none was **found**; the study can't prove it never happens.
- The auction line names the three inputs Meta has published but gives no formula, because none is public.
- *"Hazaaron ads"* and *"milliseconds"* describe how large ad systems work in general; they aren't official Meta numbers.
- The pixel sends an **event**; the reel doesn't claim Meta learns your name from it.

---

## 7. Sources

- [Is your smartphone spying on you? (Northeastern University, 2018)](https://news.northeastern.edu/2018/07/06/is-your-smartphone-spying-on-you/)
- [Panoptispy presentation (FTC PrivacyCon 2019, PDF)](https://www.ftc.gov/system/files/documents/public_events/1415032/privacycon2019_elleen_pan.pdf)
- [How Instagram ads use machine learning (Instagram Help)](https://help.instagram.com/119516847899397)
- [How Meta's ad auction works: bid, estimated action rates and ad quality (Rocketship HQ)](https://www.rocketshiphq.com/how-meta-ad-auction-works/)
- [Better personalization and changes to controls for your activity from other businesses (Meta newsroom, June 2026)](https://about.fb.com/news/2026/06/better-personalization-and-changes-to-controls-for-your-activity-from-other-businesses/)

---

## How this reel was made

- **Animation:** [HyperFrames](https://hyperframes.heygen.com/) (HTML + GSAP → video), 1080×1920 at 30 fps
- **Voice:** Google Gemini text-to-speech (AI voice, Hinglish)
- **Music:** original procedural bed, made in Python
- **Sound effects:** Pixabay (Pixabay Content License)
- No Instagram or Meta logos are used. Brand names appear only to explain how the system works.

*Backend Unboxed is an independent educational series and is not affiliated with Meta or Instagram.*
