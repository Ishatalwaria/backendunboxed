# 📦 UNBOXED #16 · BOOKMYSHOW
### Seat select ki… kisi aur ko kyun nahi mili? (You picked a seat. Why can't anyone else get it, even before you pay?)

<p align="center">
  <img src="media/cover.png" width="300" alt="Reel cover: BookMyShow Seat Lock, 1 seat, 2 ticket?!" />
</p>

▶️ **Watch the reel:** [media/reel.mp4](media/reel.mp4) (1 min 51 s, 1080×1920, Hinglish)
📲 **Instagram:** [@backendunboxed](https://www.instagram.com/backendunboxed/)

---

## TL;DR

**When you move on from seat selection, the seat is held for you under a lock that expires.**

1. **You pay in time:** the seat is booked.
2. **You don't:** the lock runs out and the seat is free again.
3. **Anyone else, meanwhile:** "seat gayi".

The twist: after a failed payment, the person blocking your seat **may be you**. Your own old lock is still running.

Three backend lessons hide here: **atomic operation, distributed lock and defence in depth.**

> **Seat chunna aasaan hai… use sirf tumhara rakhna, woh backend ka kaam hai.**
> Choosing a seat is easy. Keeping it only yours is the backend's job.

<p align="center">
  <img src="media/frame-locked.jpg" width="240" alt="A padlock with a sand timer on seat H7 while another person cannot take it" />
  <img src="media/frame-paid.jpg" width="240" alt="The user shows a wallet with zero rupees paid, but the seat is locked" />
  <img src="media/frame-payoff.jpg" width="240" alt="The curtain opens and shows the backend behind the cinema seats" />
</p>

---

## 1. The system in one picture

```
 rush ─► WAITING ROOM ─► pick H7 + next page
                              │
                              ▼
              DISTRIBUTED LOCK   one lock per seat + a timer
                 │ OK                     │ already locked
                 ▼                        ▼
   AVAILABLE ─► HELD                 "seat gayi"
       ▲          │
       │ timeout  │ payment arrives → token still mine?
       └──────────┤
                  ├─ yes ─► BOOKED   UNIQUE (show, seat) = last guard
                  └─ no, seat taken ─► REFUND
```

> **Be precise here:** this is the **standard design** for the problem. BookMyShow hasn't published how its seat locks work inside, so we don't claim it uses Redis or these exact steps.

---

## 2. The problem: a race condition

Two people want H7 at the same moment. Each request does two steps: **check** if the seat is free, then **book** it. If both checks happen before either booking, both see "free" and both get a ticket.

<p align="center">
  <img src="media/frame-two.jpg" width="240" alt="Two people walk to two counters for the same seat" />
  <img src="media/frame-khaali.jpg" width="240" alt="Server 1 and Server 2 both see seat H7 as free" />
  <img src="media/frame-sold.jpg" width="240" alt="Two tickets for the same seat H7, both stamped sold" />
</p>

### What we measured
A real SQLite database, 20 seats, and 20 people tapping each seat together. Three runs, 24 December 2026.

| Method | Double-booked seats | Tickets sold for 20 seats |
|---|---|---|
| Check, then book (up to 2 ms between the steps) | 20 of 20 every time | 392–393 |
| Same mistake, no added gap | 19–20 of 20 | 381–382 |
| **One atomic step** | **0** | **20** |
| Naive check + unique constraint | **0** | **20** |

This is a worst case on one laptop, where everyone taps at the same instant. It shows the bug, **not BookMyShow's failure rate**.

<p align="center">
  <img src="media/frame-crowd.jpg" width="240" alt="Twenty seats seen from above with twenty people around each" />
  <img src="media/frame-flood.jpg" width="240" alt="Tickets rain over red seats, the counter shows more than 380" />
</p>

---

## 3. Fix 1: an atomic operation

Make check and book **one step** that nothing can interrupt. The database marks the seat as held **only if it is still free**.

If the change goes through, the seat is yours. If nothing changed, someone was faster.

<p align="center">
  <img src="media/frame-step.jpg" width="240" alt="The Check and Book blocks joined under a sign that says 1 step" />
  <img src="media/frame-turnstile.jpg" width="240" alt="A turnstile lets the first person through and stops the second" />
  <img src="media/frame-twenty.jpg" width="240" alt="The same test again: 20 seats, 20 tickets" />
</p>

---

## 4. Fix 2: a distributed lock with a timer

Payment takes minutes, and there are many servers. They all need to look at **one shared lock**. A common tool for this is Redis. The lock holds four things:

| Part | Meaning |
|---|---|
| **Name** | Which seat, in which show |
| **Token** | A random value that proves the lock is yours |
| **Only if free** | The lock is set only if nobody holds it yet |
| **Timer** | The lock is deleted automatically after some time (8 minutes here, as an example) |

The lock and its timer are set in **one step**. If they were two, a crash in between could leave a lock that never opens.

<p align="center">
  <img src="media/frame-shared.jpg" width="240" alt="Three servers in front of one shared key board" />
  <img src="media/frame-taken.jpg" width="240" alt="The hook is already taken, so a second lock is refused" />
</p>

---

## 5. Why the lock must expire

If you close the app and fall asleep, nobody would ever get that seat. So the lock has a **timeout**.

BookMyShow's support page says that when a booking is incomplete, cancelled or fails, the seats stay blocked for **7 to 8 minutes** and are then released automatically. (That page was last changed in November 2021.)

<p align="center">
  <img src="media/frame-asleep.jpg" width="240" alt="The user has fallen asleep on the sofa and the phone is off" />
  <img src="media/frame-timer.jpg" width="240" alt="A sand timer attached to the padlock is running out" />
  <img src="media/frame-opened.jpg" width="240" alt="The lock has fallen off and seat H7 is free again" />
</p>

So a seat is a small **state machine**:

| State | Moves to | When |
|---|---|---|
| AVAILABLE | HELD | someone selects it and moves on |
| HELD | BOOKED | payment succeeds in time |
| HELD | AVAILABLE | the timer runs out |

<p align="center">
  <img src="media/frame-held.jpg" width="240" alt="Seat H7 standing on the Held platform" />
  <img src="media/frame-booked.jpg" width="240" alt="Payment moves the seat to Booked" />
  <img src="media/frame-timeout.jpg" width="240" alt="A timeout moves the seat back to Available" />
</p>

---

## 6. The twist: shayad tumne hi

Payment fails. You go back, and your seat is gone. Who took it?

Perhaps nobody. BookMyShow's support page gives this reason itself: your **earlier hold hasn't expired yet**. (It can also be another person, which is why we say "shayad", maybe.)

<p align="center">
  <img src="media/frame-failed.jpg" width="240" alt="A phone showing Payment Failed" />
  <img src="media/frame-gone.jpg" width="240" alt="The user finds seat H7 locked" />
  <img src="media/frame-you.jpg" width="240" alt="The padlock turns around and shows the word YOU" />
</p>

---

## 7. What if the money arrives late?

The lock ran out, someone else booked H7, and then your payment comes through.

1. The server compares **lock tokens**. Yours is A, the lock now holds B, so the seat isn't yours any more.
2. The seat has gone to someone else, so you get a **refund**.
3. If anything still slips through, the database has the last word: a **unique constraint** on (show, seat) refuses a second ticket.

BookMyShow says that when money is charged without a booking, the refund takes 24–48 hours for UPI and wallets, and 5–7 working days for cards and net banking. (That page was last changed in October 2022.)

<p align="center">
  <img src="media/frame-late.jpg" width="200" alt="A coin arrives after the seat has gone to someone else" />
  <img src="media/frame-token.jpg" width="200" alt="Tag A does not match tag B on the lock" />
  <img src="media/frame-refund.jpg" width="200" alt="The coin goes back to the user as a refund" />
  <img src="media/frame-constraint.jpg" width="200" alt="A database gate stops a second ticket for H7" />
</p>

---

## 8. A Coldplay-size rush

In September 2024, BookMyShow said **13 million (1.3 crore) fans** tried to buy Coldplay tickets. In January 2025 its CEO said much of the traffic was **bots**.

For a rush like that, seat locks aren't enough. A **virtual waiting room** queues people *before* the seat map, so the servers see a steady flow instead of a wave.

<p align="center">
  <img src="media/frame-fans.jpg" width="240" alt="A huge crowd on the red carpet outside a cinema" />
  <img src="media/frame-queue.jpg" width="240" alt="People wait in line under a Virtual Waiting Room sign" />
</p>

---

## 9. Three backend lessons

### ① Atomic operation: check + change = 1 step
Any "first check, then change" code is a race waiting to happen.

<p align="center">
  <img src="media/frame-vending.jpg" width="240" alt="A vending machine takes the coin and drops the can in one step" />
</p>

> 🧠 **System design idea:** the same bug sells the last item in stock twice, or uses one coupon twice. Checking and changing in one step fixes both.

### ② Distributed lock: one lock for everyone, always with a timeout
A lock inside one server's memory is invisible to the others.

<p align="center">
  <img src="media/frame-meeting.jpg" width="240" alt="A meeting room door marked In use, with a sand timer" />
</p>

> 🧠 **System design idea:** a lock can expire while its owner is still working. Check the token before you act or release it.

### ③ Defence in depth: lock in front, database behind
The lock keeps most people out early. The database constraint is there for the rare one that gets past.

<p align="center">
  <img src="media/frame-slip.jpg" width="240" alt="A ticket slips past the lock desk" />
  <img src="media/frame-gate.jpg" width="240" alt="The database gate stops it" />
</p>

> 🧠 **System design idea:** Redis's own docs advise **fencing tokens** when correctness matters, because a lock alone can fail in rare cases.

---

## 10. Go deeper

| Idea | In one line |
|---|---|
| **Pessimistic locking** | Lock first, then work. Good when many people fight for the same row |
| **Optimistic locking** | Don't lock; check a version number when saving. Good when clashes are rare |
| **Idempotency key** | A retried payment isn't processed twice |
| **Fencing token** | A number that only goes up, so storage can reject an old lock holder |
| **All-or-nothing hold** | For 4 seats, take all four or none, always in the same order, to avoid deadlocks |
| **Stale seat map** | The map on your screen is a hint. The lock decides |

---

## 11. Glossary

| Term | Meaning |
|---|---|
| **Race condition** | The result depends on who gets there first by a hair |
| **Atomic operation** | A step that happens fully or not at all, with nothing in between |
| **Distributed lock** | One lock that all servers respect |
| **Timeout** | The lock opens by itself after a set time |
| **State machine** | A fixed list of states and the allowed moves between them |
| **Lock token** | A random value that proves the lock is still yours |
| **Unique constraint** | A database rule that refuses duplicates |
| **Virtual waiting room** | A queue in front of the site during a rush |
| **Defence in depth** | More than one guard, in case the first one fails |

---

## 12. Sources

- BookMyShow Support: [Seats appeared to be blocked](https://support.bookmyshow.com/support/solutions/articles/4000159867) · [Charged, but no confirmation](https://support.bookmyshow.com/support/solutions/articles/4000188287)
- Locks: [Redis: distributed locks](https://redis.io/docs/latest/develop/clients/patterns/distributed-locks/) · [Martin Kleppmann: how to do distributed locking](https://martin.kleppmann.com/2016/02/08/how-to-do-distributed-locking.html) · [PostgreSQL: explicit locking](https://www.postgresql.org/docs/current/explicit-locking.html)
- Payments: [Stripe: idempotent requests](https://docs.stripe.com/api/idempotent_requests)
- Coldplay rush: [Onmanorama: BookMyShow's statement](https://onmanorama.com/entertainment/entertainment-news/2024/09/29/bookmyshow-clarifies-coldplay-concert-tickets-india.amp.html) · [Business Today: CEO on bots and the queue](https://www.businesstoday.in/india/story/we-were-underprepared-for-the-bots-bookmyshow-ceo-on-coldplay-ticketing-row-462362-2025-01-29)
- Measurements: our own test, 24 December 2026

---

*Backend Unboxed is an independent educational series and is not affiliated with BookMyShow, Coldplay or Redis.*
