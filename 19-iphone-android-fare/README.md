# 📦 UNBOXED #19 · OLA / UBER
### Same cab, same route. iPhone pe zyada kiraya? (Does an iPhone pay more for the same ride?)

<p align="center">
  <img src="media/cover.png" width="300" alt="Reel cover: Cab Fare, same cab, same route, iPhone pe zyada?!" />
</p>

▶️ **Watch the reel:** [media/reel.mp4](media/reel.mp4) (1 min 30 s, 1080×1920, Hinglish)
📲 **Instagram:** [@backendunboxed](https://www.instagram.com/backendunboxed/)

---

## TL;DR

**It isn't proven.** People have complained, the government sent notices, and Ola and Uber both deny it.

1. **The normal fare** comes from distance, time and traffic.
2. **Your area matters:** the map is cut into small zones.
3. **Demand moves the price:** many riders and few drivers push it up.

So two phones can show two fares **even when the pricing never looks at the phone**.

Three backend lessons hide here: **dynamic pricing, logs, and changing one thing at a time.**

> **Shikayatein hain… par saboot abhi tak saamne nahi aaya.**
> There are complaints. Proof hasn't come out so far.

<p align="center">
  <img src="media/frame-hook.jpg" width="240" alt="An Android phone and an iPhone side by side with the same ride and hidden fares" />
  <img src="media/frame-iphone.jpg" width="240" alt="A closer look at the iPhone" />
  <img src="media/frame-ask.jpg" width="240" alt="A red scan line passes over both phones" />
</p>

*The app screens in the reel are recreations, not real screenshots.*

---

## 1. The system in one picture

```
 KM + TIME + TRAFFIC ──► normal fare ──┐
                                       ├──► your fare ──► log: why this fare?
 your zone: riders vs drivers ─────────┘

 phone type?   Ola and Uber: "not used"
```

> **Be precise here:** the inputs come from Uber's own pages. The exact formula isn't public, for Uber or for Ola.

---

## 2. The normal fare

Uber says a fare starts from the expected **distance, time and traffic**.

<p align="center">
  <img src="media/frame-meter.jpg" width="240" alt="A brass taxi meter showing zero" />
  <img src="media/frame-gears.jpg" width="240" alt="Three gears in the meter: KM, TIME and TRAFFIC" />
</p>

---

## 3. Where are you standing? Geohashing

A city is too big for one price, so the map is cut into small zones. **Geohashing** gives each box on the map a short code. Nearby places usually share the start of the code.

<p align="center">
  <img src="media/frame-here.jpg" width="240" alt="A pin marks the rider in a city at night" />
  <img src="media/frame-grid.jpg" width="240" alt="Blue lines cut the city into boxes" />
  <img src="media/frame-geohash.jpg" width="240" alt="The rider's box lights up green, labelled Geohashing" />
</p>

> Geohashing is the **idea**. Uber's own grid is called **H3** and uses hexagons. Ola's method isn't public.

---

## 4. Dynamic pricing

Imagine 40 people in your zone want a cab and only 10 drivers are free. The fare goes **up**. More drivers arrive, and it comes **down**. (40 and 10 are our example.)

<p align="center">
  <img src="media/frame-crowd.jpg" width="200" alt="People with umbrellas wait for a cab in the rain" />
  <img src="media/frame-up.jpg" width="200" alt="Riders outweigh drivers on a scale, fare up" />
  <img src="media/frame-down.jpg" width="200" alt="More cabs arrive on the scale, fare down" />
  <img src="media/frame-dynamic.jpg" width="200" alt="The street with the words Dynamic pricing" />
</p>

There is a limit too. The Centre's July 2025 guidelines were reported to allow up to **2x the base fare** at peak time. States can set their own rules.

---

## 5. The twist: notices and denials

| Date | What happened |
|---|---|
| January 2025 | The consumer authority (CCPA) sends **notices** to Ola and Uber after complaints of different fares on iPhone and Android |
| January 2025 | **Both deny it.** They say the phone type doesn't set the fare |
| March 2025 | Parliament is told the matter has gone for a **detailed investigation** |
| 24 December 2026 | We found **no published final result**. That doesn't prove there isn't one |

<p align="center">
  <img src="media/frame-letters.jpg" width="200" alt="Complaint letters on an office desk" />
  <img src="media/frame-notice.jpg" width="200" alt="An envelope to Ola and Uber stamped NOTICE" />
  <img src="media/frame-nahi.jpg" width="200" alt="Ola and Uber desks, both replies stamped NAHI" />
  <img src="media/frame-jaanch.jpg" width="200" alt="The file goes into a drawer marked JAANCH, investigation" />
</p>

---

## 6. And the battery?

In a 2016 interview, Keith Chen, then a researcher at Uber, said people with a **low battery accept a higher fare more easily**. He also said Uber **doesn't use this to raise prices**. Uber's pricing page says battery level isn't used.

<p align="center">
  <img src="media/frame-radio.jpg" width="240" alt="A radio studio microphone under an ON AIR sign" />
  <img src="media/frame-battery.jpg" width="240" alt="A phone at 5 percent battery, a thumb taps to book" />
  <img src="media/frame-notused.jpg" width="240" alt="The BATTERY gear sits loose, outside the meter" />
</p>

---

## 7. Two public checks, two answers

| Who | What they reported |
|---|---|
| A Delhi user, January 2025 | The iPhone fare was higher **every time** |
| Digit, December 2024 (one route) | Ola: **₹156** on Android, **₹157** on iPhone. Uber: ₹229.99 and ₹229.94 |

<p align="center">
  <img src="media/frame-delhi.jpg" width="240" alt="Four phones on a table, the iPhones are raised" />
  <img src="media/frame-digit.jpg" width="240" alt="Two phones showing 156 and 157 rupees" />
  <img src="media/frame-coin.jpg" width="240" alt="A one rupee coin between the two phones" />
</p>

A few checks can't settle it, in either direction.

<p align="center">
  <img src="media/frame-saboot.jpg" width="240" alt="A folder marked SABOOT, proof, between two phones on a taxi" />
  <img src="media/frame-khaali.jpg" width="240" alt="The folder opens and it is empty" />
</p>

---

## 8. So why do two fares differ?

Uber gives these reasons:

1. **Demand** keeps changing.
2. **GPS** isn't exact, so a phone can appear in the next zone.
3. **Timing:** even a small delay in opening the app can change the price.

<p align="center">
  <img src="media/frame-demand.jpg" width="240" alt="A crowd grows on one side of a painted line" />
  <img src="media/frame-gps.jpg" width="240" alt="A map pin slides across the line into the red zone" />
  <img src="media/frame-timing.jpg" width="240" alt="Two phones on a bench, one is still loading its fare" />
</p>

---

## 9. Three backend lessons

### ① Dynamic pricing: the price follows demand
The same trip can cost different amounts a minute apart.

<p align="center">
  <img src="media/frame-lesson1.jpg" width="240" alt="A scale tips towards riders, demand up, fare up" />
</p>

> 🧠 **System design idea:** set a cap and a floor before launch. A formula without limits will find a very bad day.

### ② Log: save the reason for every fare
A **log** is a written record of what the system did and why.

<p align="center">
  <img src="media/frame-log.jpg" width="240" alt="A fare log lists KM, time, traffic, demand and the reason" />
</p>

> 🧠 **System design idea:** if someone asks "why ₹321?", you should be able to answer from the log and not by guessing.

### ③ Change one thing, keep the rest the same
To test the phone, everything else must match: same place, same second, same account history. Compare **two Androids first**. If those differ too, the phone isn't the reason.

<p align="center">
  <img src="media/frame-case.jpg" width="240" alt="Two identical phones, only one case has changed colour" />
</p>

> 🧠 **System design idea:** this is how A/B tests work. Change two things together and you can't tell which one mattered.

---

## 10. Go deeper

| Idea | In one line |
|---|---|
| **H3** | Uber's open-source grid of hexagons |
| **Surge pricing** | Uber's name for dynamic pricing at busy times |
| **Audit log** | A log that is kept safe so others can check it later |
| **A/B test** | Show two groups two versions, change only one thing |
| **Price lock** | Hold the shown fare for a short time so it doesn't jump while booking |

---

## 11. Glossary

| Term | Meaning |
|---|---|
| **Geohashing** | Turning a place on the map into a short code for its box |
| **Zone** | One small area with its own demand |
| **Dynamic pricing** | "Demand ke hisaab se daam": the price follows demand |
| **Log** | A saved record of what happened and why |
| **CCPA** | India's Central Consumer Protection Authority |

---

## 12. Sources

- How fares work: [Uber: pricing](https://www.uber.com/gb/en/marketplace/pricing/) · [Uber India: know your fares](https://www.uber.com/en-IN/blog/know-your-fares-3) · [Uber: H3](https://www.uber.com/blog/h3/)
- The notices: [DD News](https://ddnews.gov.in/en/ccpa-issues-notices-to-ola-uber-over-differential-pricing-apple-also-under-scrutiny/) · [Outlook Business: both companies deny it](https://www.outlookbusiness.com/news/after-uber-ola-denies-claims-of-price-disparities-on-iphone-android) · [Inc42: detailed probe](https://inc42.com/buzz/govt-orders-detailed-probe-into-ola-uber-over-differential-pricing/)
- Public checks: [Digit](https://www.digit.in/news/mobile-phones/android-vs-iphone-we-compared-prices-on-zomato-blinkit-myntra-uber-and-other-apps.html) · [Business Today: the Delhi user](https://www.businesstoday.in/technology/news/story/delhi-mans-experiments-reveal-ubers-pricing-algorithm-disparities-461386-2025-01-20)
- Battery: [Engadget, 2016](https://www.engadget.com/2016-05-20-uber-surge-pricing-battery-life.html)
- Surge limit: [Outlook Business](https://www.outlookbusiness.com/explainers/surge-pricing-explained-why-your-ola-uber-or-rapido-ride-might-cost-twice-as-much)

---

*Backend Unboxed is an independent educational series and is not affiliated with Ola, Uber, Apple, Google or Digit.*
