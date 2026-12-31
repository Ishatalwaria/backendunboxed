# 📦 UNBOXED #18 · ZOMATO
### 31 December, raat 8 baje. Tumhara order kitchen se pehle kahan jaata hai? (Where does your order go before the kitchen?)

<p align="center">
  <img src="media/cover.png" width="300" alt="Reel cover: Zomato Order, ghar pahunchne se pehle kya hua?!" />
</p>

▶️ **Watch the reel:** [media/reel.mp4](media/reel.mp4) (1 min 49 s, 1080×1920, Hinglish)
📲 **Instagram:** [@backendunboxed](https://www.instagram.com/backendunboxed/)

---

## TL;DR

**Before the kitchen, your order waits in a line: an event queue.**

1. **You pay:** an event is written, "order placed".
2. **Each service picks it up** at its own speed: restaurant, rider, notification.
3. **A service crashes:** the order is still in the queue, so it comes back.

The twist: the same order can then arrive **twice**. A unique order ID makes sure the work happens once.

Three backend lessons hide here: **loose coupling, ack last and effectively once.**

> **App crash ho sakta hai… tumhari biryani nahi.**
> The app can crash. Your biryani won't be lost.

<p align="center">
  <img src="media/frame-chef.jpg" width="240" alt="A chef takes ticket 7731 from the rail" />
  <img src="media/frame-ack.jpg" width="240" alt="Ticket 7731 is still on the rail, its ACK box has a red cross" />
  <img src="media/frame-payoff.jpg" width="240" alt="The rider hands over the biryani with fireworks behind" />
</p>

---

## 1. The system in one picture

```
 you pay
    │
    ▼
 EVENT  "order placed · #7731"
    │
    ▼
 EVENT QUEUE ──┬─► restaurant service
 (the rail)    ├─► rider service ──► rider's phone
               └─► notification service
                      │
                      ├─ work done ─► ACK ("mil gaya") ─► finished
                      └─ no ACK ────► the message is delivered again
                                         │
                                         ▼
                              seen this order ID before? ─► SKIP
```

> **Be precise here:** Zomato's engineers say order placement to fulfilment runs on an event-driven design built on **Kafka and SQS**. The exact steps above are the **standard design**. How Zomato assigns riders and acknowledges messages inside isn't public.

---

## 2. A real rush: 8:06 pm

On New Year's Eve 2023, Zomato's Deepinder Goyal posted a peak of **8,422 orders in one minute** at 8:06 pm. That is about **140 every second**. Zomato's own blog rounds it to 8,400, and mentions 300+ microservices and 450+ million Kafka messages a minute that night.

<p align="center">
  <img src="media/frame-clock.jpg" width="240" alt="A kitchen clock showing 8:06" />
  <img src="media/frame-city.jpg" width="240" alt="Order tickets rise over a city at night, 8,422 orders a minute" />
  <img src="media/frame-printer.jpg" width="240" alt="A kitchen printer throws out tickets, 140 orders a second" />
</p>

---

## 3. The problem: a synchronous call

Imagine the server phones everyone, one after another, and waits for each answer. One service doesn't pick up, and **the whole line stops**.

<p align="center">
  <img src="media/frame-calls.jpg" width="240" alt="A manager calls everyone one by one from a single phone" />
  <img src="media/frame-noanswer.jpg" width="240" alt="A phone on the kitchen wall that nobody answers" />
  <img src="media/frame-sync.jpg" width="240" alt="Riders and a customer stuck in a line" />
</p>

---

## 4. The fix: microservices and an event queue

**Microservices** are small services with one job each. The **event queue** sits between them. The payment side only writes the event and moves on. It doesn't wait for the others.

<p align="center">
  <img src="media/frame-stations.jpg" width="240" alt="Four kitchen stations: payment, restaurant, rider, notify" />
  <img src="media/frame-placed.jpg" width="240" alt="Ticket 7731, order placed, on the rail" />
  <img src="media/frame-speed.jpg" width="240" alt="Each station picks up its ticket at its own speed" />
</p>

> A queue doesn't make the kitchen faster. It keeps orders **safe** while a service is slow or down.

| Tool | What happens after a message is read |
|---|---|
| **Kafka** | It stays for a set time. Each group of readers remembers its own place |
| **SQS** | It is hidden for a while, then deleted when the reader confirms the work |

<p align="center">
  <img src="media/frame-queue.jpg" width="240" alt="A close view of the ticket rail with the words event queue" />
  <img src="media/frame-kafka.jpg" width="240" alt="A long ticket rail with the label Kafka and SQS" />
</p>

---

## 5. How the scooter moves on your map

Zomato's rider app sends its location over **MQTT**: one light connection that stays open. The older way was to ask the server again and again over HTTP.

<p align="center">
  <img src="media/frame-scooter.jpg" width="240" alt="A delivery scooter on a market street at night" />
  <img src="media/frame-map.jpg" width="240" alt="A live map on the customer's phone" />
  <img src="media/frame-mqtt.jpg" width="240" alt="A signal line rises from the rider's phone, labelled MQTT" />
</p>

---

## 6. The twist: the rider's app crashes

This part is an **example**. We found no report of such a crash on New Year's Eve.

1. The order reaches the rider's app, and the app crashes.
2. No **acknowledgement** ("mil gaya") was sent.
3. So the queue still counts the order as not done.
4. The app comes back, and so does the order.

<p align="center">
  <img src="media/frame-neworder.jpg" width="200" alt="A new order on the rider's phone" />
  <img src="media/frame-crash.jpg" width="200" alt="The rider's app has crashed" />
  <img src="media/frame-gone.jpg" width="200" alt="The rider wonders if the order is gone" />
  <img src="media/frame-back.jpg" width="200" alt="The app restarts and the order is back" />
</p>

The queue lives on the **server**, never inside the crashed phone.

---

## 7. The new problem: one biryani, two riders

What if the rider **accepts** the order and the crash comes just before "mil gaya"? The work is done, but the queue doesn't know. It sends the order again. This is called **at-least-once delivery**.

<p align="center">
  <img src="media/frame-twice.jpg" width="240" alt="A second ticket 7731 slides onto the rail" />
  <img src="media/frame-riders.jpg" width="240" alt="Two riders pull the same bag of biryani" />
</p>

### The cure: idempotency
Give every order a **unique ID** and write it down when the work is done. If the ID is already there, skip.

The first message with that ID gets the work. Any repeat is ignored.

<p align="center">
  <img src="media/frame-register.jpg" width="240" alt="A repeat ticket is checked against the register of order IDs" />
  <img src="media/frame-skip.jpg" width="240" alt="The repeat ticket lands in the skip tray" />
  <img src="media/frame-ten.jpg" width="240" alt="Ten messages, one piece of work" />
</p>

---

## 8. What we measured

A simulation of 1,000 orders. Each try has a 5% chance of a crash before the work, and 5% after the work but before the acknowledgement. Three runs, 24 December 2026.

| Setup | Orders lost | Orders done twice |
|---|---|---|
| Direct call, no retry | 57, 51, 49 | 0 |
| Queue + acknowledgement | **0** | 55, 54, 46 |
| **Queue + acknowledgement + idempotency** | **0** | **0** |

The "about 50" comes from the 5% **we chose**. It is **not Zomato's failure rate**. The pattern is the lesson, not the number.

<p align="center">
  <img src="media/frame-lost.jpg" width="240" alt="Without a queue, tickets fall off the rail" />
  <img src="media/frame-double.jpg" width="240" alt="With a queue, nothing is lost but some tickets are doubled" />
  <img src="media/frame-clean.jpg" width="240" alt="With a queue and an ID, nothing is lost or doubled" />
</p>

---

## 9. Three backend lessons

### ① Loose coupling: one service stops, the rest keep going
Services share events, not phone calls.

<p align="center">
  <img src="media/frame-loose.jpg" width="240" alt="The notify station is dark while the others work" />
</p>

> 🧠 **System design idea:** if notifications are down, the food should still be cooked. Ask which services your user can live without for ten minutes.

### ② Ack last: work first, then "mil gaya"
Say "done" before the work, and a crash loses the order for good.

<p align="center">
  <img src="media/frame-acklast.jpg" width="240" alt="The chef puts the biryani down first, then rings the bell" />
</p>

> 🧠 **System design idea:** choose which mistake you can handle. Ack first risks a **lost** order. Ack last risks a **repeat**, and a repeat can be skipped.

### ③ Effectively once: retry + idempotency
Exactly-once delivery is very hard when machines and networks fail. Retry until it's done, and make repeats harmless.

<p align="center">
  <img src="media/frame-once.jpg" width="240" alt="The repeat ticket is skipped while the packed order waits" />
</p>

> 🧠 **System design idea:** payments work this way too. Razorpay warns that the same event can arrive more than once, and gives each one a unique ID.

---

## 10. Go deeper

| Idea | In one line |
|---|---|
| **Dead-letter queue** | After several failed tries, a message moves to a side queue for people to check |
| **Visibility timeout** | How long SQS hides a message while someone works on it |
| **Outbox pattern** | Save the order and its event in one database step, so neither goes missing |
| **Consumer lag** | How far the readers are behind. The number to watch on a busy night |
| **Backpressure** | Slow the senders down when the queue grows too long |
| **Chaos testing** | Break things on purpose before the big night. Zomato does this |
| **Kill switch** | Turn off extra features quickly to protect ordering |

---

## 11. Glossary

| Term | Meaning |
|---|---|
| **Synchronous call** | Ask, then wait for the answer before doing anything else |
| **Microservice** | A small service with one job |
| **Event** | A note that something happened, such as "order placed" |
| **Event queue** | The line where events wait until they are handled |
| **MQTT** | A light protocol that keeps one connection open |
| **Acknowledgement (ack)** | "Mil gaya": the reader confirms the message |
| **At-least-once delivery** | A message will arrive, perhaps more than once |
| **Idempotency** | Doing it again changes nothing |
| **Loose coupling** | Services don't depend on each other being up |

---

## 12. Sources

- The night: [Zomato: behind the scenes, NYE 2023](https://blog.zomato.com/a-tale-of-scale-behind-the-scenes-at-zomato-tech-for-nye-2023) · [Storyboard18: 8,422 orders at 8:06 pm](https://www.storyboard18.com/how-it-works/zomato-shattered-nye-orders-record-delivery-partners-got-over-rs-98-lakh-in-tips-deepinder-goyal-revealed-19473.htm)
- Zomato's design: [Zomato engineers: Worker Controller, Kafka and SQS](https://hasgeek.com/rootconf/platform-engineering-meet-up-mar-7/sub/worker-controller-a-multi-tenant-consumer-proxy-fo-A9yKwTN1k3pytUXta4Xqur) · [Eternal: Pulse, MQTT at Zomato](https://www.eternal.com/blog/pulse)
- Queues: [Amazon SQS: visibility timeout](https://docs.aws.amazon.com/AWSSimpleQueueService/latest/SQSDeveloperGuide/sqs-visibility-timeout.html) · [Apache Kafka: introduction](https://kafka.apache.org/intro)
- Repeated events: [Razorpay: webhook best practices](https://razorpay.com/docs/webhooks/best-practices)
- Measurements: our own simulation, 24 December 2026

---

*Backend Unboxed is an independent educational series and is not affiliated with Zomato, Apache Kafka, Amazon or Razorpay.*
