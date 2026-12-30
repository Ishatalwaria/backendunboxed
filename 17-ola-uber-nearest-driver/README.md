# 📦 UNBOXED #17 · OLA / UBER
### Ek second mein nearest driver kaise mila? (How does a cab app find the nearest driver so fast?)

<p align="center">
  <img src="media/cover.png" width="300" alt="Reel cover: Nearest Driver, 1 second mein kaise mila?!" />
</p>

▶️ **Watch the reel:** [media/reel.mp4](media/reel.mp4) (1 min 50 s, 1080×1920, Hinglish)
📲 **Instagram:** [@backendunboxed](https://www.instagram.com/backendunboxed/)

---

## TL;DR

**The server doesn't measure the distance to every driver. It cuts the map into boxes and looks only near you.**

1. **Find:** take the drivers in your box and the 8 boxes around it.
2. **Rank:** compare them by road time, not straight-line distance.
3. **Match:** look at several riders and drivers together, then pair them.

The twist: because of step 3, you **may not get the nearest driver, on purpose.**

Three backend lessons hide here: **spatial index, filter then rank, and global optimum.**

> **Tumhe lagta hai app ne ek driver dhoondha… asal mein usne poore ilaake ka hisaab lagaya.**
> You think the app found one driver. It worked out the whole area.

<p align="center">
  <img src="media/frame-found.jpg" width="240" alt="A green cab is found next to the rider, with the question: really the nearest?" />
  <img src="media/frame-nearest.jpg" width="240" alt="A city full of cabs seen from above, with one cab marked near the rider" />
  <img src="media/frame-payoff.jpg" width="240" alt="Many riders and cabs across the city are matched together" />
</p>

---

## 1. The system in one picture

```
 drivers ─ GPS ─► SPATIAL INDEX   box code → free drivers
                       │
 you: "book" ─► your box + 8 neighbours ─► shortlist
                                               │
                                               ▼
                                    ROAD ETA for each one
                                               │
              other riders nearby ─► BATCHED MATCHING ─► your driver
```

> **Be precise here:** this picture explains the **idea**. Uber has written about its own hexagon grid (H3) and batched matching. We don't claim that Uber uses geohash. We found no official explanation of Ola's matching, so nothing here describes Ola's system.

---

## 2. Drivers keep sending their location

The driver's app sends its GPS location again and again. In a 2015 talk, an Uber engineer said it was **every 4 seconds**. It may be different today.

<p align="center">
  <img src="media/frame-gps.jpg" width="240" alt="A location pin rises from the roof of a cab" />
  <img src="media/frame-pins.jpg" width="240" alt="Pins from many cabs fly to the server, labelled every 4 seconds" />
</p>

---

## 3. The slow way: a full scan

The simple idea is to measure the distance to every driver and keep the smallest. With 1,00,000 drivers, that is 1,00,000 calculations for **one** booking.

<p align="center">
  <img src="media/frame-scan.jpg" width="240" alt="A clerk starts measuring from the rider to each cab with a tape" />
  <img src="media/frame-count.jpg" width="240" alt="Lines run from the rider to every cab while the counter climbs" />
  <img src="media/frame-tape.jpg" width="240" alt="The tired clerk lies under a pile of measuring tape after one booking" />
</p>

---

## 4. Geohashing: every box gets a code

**Geohashing** cuts the map into boxes and gives each box a short code. The box around India Gate is `ttnfv2`.

How the code is made:

1. Cut the world in half by longitude. Right half = `1`, left half = `0`.
2. Cut that piece in half by latitude. Top = `1`, bottom = `0`.
3. Keep going, one cut each way in turn.
4. Turn every 5 bits into one character.

A longer code means a smaller box. Sizes near Delhi:

| Characters | Box size (width × height) |
|---|---|
| 5 | about 4.3 km × 4.9 km |
| **6** | **about 1.07 km × 0.61 km** |
| 7 | about 134 m × 153 m |

<p align="center">
  <img src="media/frame-grid.jpg" width="240" alt="White lines divide the city into boxes" />
  <img src="media/frame-codes.jpg" width="240" alt="Each box in the city shows its own code" />
  <img src="media/frame-gate.jpg" width="240" alt="A stone arch with a flip board showing the code ttnfv2" />
</p>

Now store the drivers **under their box code**. This is a **spatial index**: a list you search by place. Finding the drivers in one box becomes a direct look-up.

<p align="center">
  <img src="media/frame-shelf.jpg" width="240" alt="A drawer labelled ttnfv2 holds the cabs in that box" />
  <img src="media/frame-index.jpg" width="240" alt="A hand opens the ttnfv2 drawer, labelled spatial index" />
</p>

---

## 5. The catch: the edge of a box

Two points in Noida are only **20 metres** apart, but a box line runs between them:

| Point | Code |
|---|---|
| 28.57, 77.34365 | `ttnfxc` |
| 28.57, 77.34385 | `ttp481` |

If you search only your own box, you miss the driver standing in front of you. The fix is to search **your box and its 8 neighbours**.

<p align="center">
  <img src="media/frame-twenty.jpg" width="240" alt="A rider and a driver stand 20 metres apart under two different codes" />
  <img src="media/frame-wrong.jpg" width="240" alt="The rider's drawer is empty while the cab sits in the other drawer" />
  <img src="media/frame-nine.jpg" width="240" alt="The rider's box and the 8 boxes around it light up" />
</p>

### What we measured
1,00,000 simulated drivers in a Delhi-size area and 200 searches per run. Three runs on one laptop, 24 December 2026.

| Method | Drivers checked | Time per search | Wrong "nearest" |
|---|---|---|---|
| Full scan | 1,00,000 | about 40 ms | 0 |
| Own box only | fewer than 340 | not timed | 18, 26 and 24 out of 200 |
| **Own box + 8 neighbours** | **about 340** | **about 0.2 ms** | **0 out of 200, every run** |

These are straight-line distances and evenly spread drivers, **not Ola's or Uber's real numbers**. With very few drivers, even 9 boxes can miss, so a real system would search wider.

<p align="center">
  <img src="media/frame-check.jpg" width="240" alt="Only 340 drivers are checked and the nearest one turns green" />
</p>

---

## 6. Uber's grid: H3 hexagons

Uber built its own open-source grid, **H3**, mostly made of hexagons. The reason is the neighbours:

| Shape | Distance from the centre to its neighbours |
|---|---|
| Square | Two kinds: side = 1×, corner = about 1.4× |
| Hexagon | One kind: all six are about equal |

With equal distances, "one step away" means the same thing in every direction.

<p align="center">
  <img src="media/frame-h3.jpg" width="240" alt="The city covered with hexagons, labelled H3" />
  <img src="media/frame-square.jpg" width="240" alt="On square tiles the corner neighbour is 1.4 times farther than the side one" />
  <img src="media/frame-hex.jpg" width="240" alt="On hexagon tiles all six neighbours are equally far" />
</p>

---

## 7. ETA: near on the map isn't near by road

A cab is 200 metres away, but there is a divider between you and the U-turn is 2 km ahead. (These distances are our example.) So the shortlist is ranked by **ETA**, the time by road.

ETA takes more work than straight-line distance. That's why it runs on the short list and not on every driver.

<p align="center">
  <img src="media/frame-near.jpg" width="200" alt="The clerk looks at a short list of four cabs and asks what near means" />
  <img src="media/frame-divider.jpg" width="200" alt="A cab 200 metres away is on the other side of a divider" />
  <img src="media/frame-uturn.jpg" width="200" alt="The road route goes all the way to a U-turn 2 km ahead" />
  <img src="media/frame-eta.jpg" width="200" alt="A cab on the rider's side arrives, labelled ETA is road time" />
</p>

---

## 8. The twist: shayad nearest mila hi nahi

Uber says its matching goes beyond who is closest. It waits **a few seconds**, looks at nearby riders and drivers **in one batch**, and tries to cut the average wait for everyone. That is **batched matching**.

<p align="center">
  <img src="media/frame-twist.jpg" width="240" alt="The nearest cab has driven past the surprised rider" />
  <img src="media/frame-watch.jpg" width="240" alt="A stopwatch counts a few seconds" />
  <img src="media/frame-batch.jpg" width="240" alt="Lines connect several riders and several cabs at once" />
</p>

### A small example
Our own numbers, in minutes:

| | Driver A | Driver B |
|---|---|---|
| **You** | 2 | 4 |
| **Other rider** | 3 | 10 |

| Pairing | Total wait |
|---|---|
| You get A (your nearest), the other rider gets B | 2 + 10 = **12** |
| You get B, the other rider gets A | 4 + 3 = **7** |

You wait 2 minutes more, and the other rider waits 7 minutes less.

<p align="center">
  <img src="media/frame-minutes.jpg" width="240" alt="Two riders and two cabs joined by lines marked 2, 4, 3 and 10 minutes" />
  <img src="media/frame-twelve.jpg" width="240" alt="The first pairing adds up to 12 minutes" />
  <img src="media/frame-seven.jpg" width="240" alt="The swapped pairing adds up to 7 minutes" />
</p>

We also simulated 6 riders and 6 drivers, 3,000 times per run. Matching the whole batch cut the total straight-line distance by **13%** compared with giving each rider the closest free driver in turn.

---

## 9. Three backend lessons

### ① Spatial index: store data by place
A post office sorts letters by PIN code, so nobody searches the whole country for one street.

<p align="center">
  <img src="media/frame-post.jpg" width="240" alt="Post office shelves sorted by PIN code" />
</p>

> 🧠 **System design idea:** decide how you will search the data, then store it that way.

### ② Filter, then rank
Make the list small with a cheap check first. Do the costly work only on what is left.

<p align="center">
  <img src="media/frame-sieve.jpg" width="240" alt="A sieve lets only a few cabs through" />
  <img src="media/frame-rank.jpg" width="240" alt="The few cabs that are left get ranked" />
</p>

> 🧠 **System design idea:** search and recommendation systems often work this way too: a quick shortlist, then careful ranking.

### ③ Global optimum: the best for everyone
Taking the best choice for one person each time (**greedy**) can leave a bad choice for the next.

<p align="center">
  <img src="media/frame-wet.jpg" width="240" alt="One rider has the big umbrella while the rider with two suitcases gets wet" />
  <img src="media/frame-dry.jpg" width="240" alt="They swap umbrellas and both stay dry" />
</p>

> 🧠 **System design idea:** waiting a moment to collect more requests can give a better answer than replying at once.

---

## 10. Go deeper

| Idea | In one line |
|---|---|
| **Redis `GEOADD` / `GEOSEARCH`** | A ready-made version: Redis stores a 52-bit geohash number in a sorted set and finds what is nearby |
| **Google S2** | Another way to cut the globe into cells. The 2015 talk says Uber used it to find nearby drivers |
| **Assignment problem** | The maths name for pairing two groups at the lowest total cost |
| **Driver says no** | A driver can decline, so the offer has to move to someone else |
| **Moving drivers** | A driver who crosses a line must be removed from the old box and added to the new one |

---

## 11. Glossary

| Term | Meaning |
|---|---|
| **Full scan** | Checking every record to find one |
| **Geohashing** | Turning a box on the map into a short code |
| **Spatial index** | A list you can search by place |
| **Neighbour cells** | The 8 boxes around yours |
| **H3** | Uber's open-source hexagon grid |
| **ETA** | Estimated time of arrival, by road |
| **Batched matching** | Pairing several riders and drivers together |
| **Greedy** | Taking the best option right now, one at a time |
| **Global optimum** | The best result for the whole group |

---

## 12. Sources

- Uber: [How matching works](https://www.uber.com/in/en/marketplace/matching/) · [H3, the hexagon grid](https://www.uber.com/us/en/blog/h3/)
- 2015 talk: [High Scalability: how Uber scales its real-time platform](https://highscalability.com/how-uber-scales-their-real-time-market-platform/)
- Redis: [GEOADD](https://redis.io/docs/latest/commands/geoadd/) · [GEOSEARCH](https://redis.io/docs/latest/commands/geosearch/)
- Measurements: our own simulation, 24 December 2026

---

*Backend Unboxed is an independent educational series and is not affiliated with Ola, Uber, Redis or Google.*
