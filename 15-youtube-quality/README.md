# 📦 UNBOXED #15 · YOUTUBE
### Net slow hua, video 144p. Ye magic kaise? (Your internet slows down and the video turns blurry, but it doesn't stop. How?)

<p align="center">
  <img src="media/cover.png" width="300" alt="Reel cover: Net slow par video ruka nahi?!" />
</p>

▶️ **Watch the reel:** [media/reel.mp4](media/reel.mp4) (1 min 42 s, 1080×1920, Hinglish)
📲 **Instagram:** [@backendunboxed](https://www.instagram.com/backendunboxed/)

---

## TL;DR

**YouTube doesn't shrink the video when your net slows down. Smaller copies already exist.**

1. **Copies:** after an upload, the video is converted into many qualities.
2. **Segments:** each copy is cut into short pieces, at the same points in every quality.
3. **Switching:** an **adaptive bitrate (ABR)** algorithm picks which copy the next piece comes from.

The twist: in the video we measured, the **sound was more than twice as heavy as the 144p picture.**

Three backend lessons hide here: **feedback loop, buffering and headroom.**

> **YouTube tumhara net tez nahi karta… woh video ko halka kar deta hai.**
> YouTube doesn't make your internet faster. It makes the video lighter.

<p align="center">
  <img src="media/frame-payoff.jpg" width="240" alt="A scooter passes the stuck trucks, with the words Net tez nahi, video halka" />
</p>

---

## 1. The system in one picture

```
 UPLOAD ─► TRANSCODING ─► BITRATE LADDER (same cuts in every copy)
                          1080p  ▇▇▇│▇▇▇│▇▇▇│▇▇▇
                           480p  ▅▅▅│▅▅▅│▅▅▅│▅▅▅
                           144p  ▁▁▁│▁▁▁│▁▁▁│▁▁▁
                                      │ next segment: which copy?
                                      ▼
      THROUGHPUT? ──────────►  ABR ALGORITHM  ◄────────── BUFFER?
                                      │
                                      ▼
                1080p │ 1080p │ 480p │ 144p │ 480p │ 1080p  ─► screen
                               ▲ net slow       ▲ net back
 AUDIO: separate track ───────────────────────────────────► speaker
```

<p align="center">
  <img src="media/frame-blurry.jpg" width="240" alt="A phone showing a blurry 144p video with the words Ruka nahi" />
  <img src="media/frame-user.jpg" width="240" alt="A bus passenger holding a phone, thinking: I didn't press any button" />
</p>

---

## 2. One video, many copies

Converting an upload into other sizes and formats is called **transcoding**. The set of copies, from light to heavy, is the **bitrate ladder**.

**Bitrate** means how much data one second of video needs.

<p align="center">
  <img src="media/frame-transcoding.jpg" width="240" alt="A transcoding machine turning one film reel into 720p, 480p and 144p reels" />
  <img src="media/frame-ladder.jpg" width="240" alt="Five buildings of rising height labelled 144p to 4K under the sign Bitrate Ladder" />
  <img src="media/frame-bitrate.jpg" width="240" alt="A box marked 1 second next to a gauge showing how much data it needs" />
</p>

### What we measured
One video: *Big Buck Bunny 60fps 4K*, 10 min 35 s, on 23 December 2026.

| Copy (H.264) | Total size | Compared with 144p |
|---|---|---|
| 144p | 4.33 MB | 1× |
| 240p | 9.37 MB | 2× |
| 360p | 18.92 MB | 4× |
| 480p | 30.69 MB | 7× |
| 720p (30 fps) | 90.43 MB | 21× |
| 1080p (60 fps) | 269.13 MB | **62×** |
| **Audio only** (129 kbps) | **9.79 MB** | **2.3×** |

Other videos will give different numbers. Here, 1 MB = 1024 × 1024 bytes.

<p align="center">
  <img src="media/frame-small.jpg" width="240" alt="A scooter carries the 144p copy: 4 MB" />
  <img src="media/frame-big.jpg" width="240" alt="A truck carries the 1080p copy: 269 MB" />
</p>

---

## 3. Segments: the trick that makes switching possible

Each copy is cut into short pieces called **segments**. In our test video, every picture quality had **123 segments, cut at exactly the same points**, about 5 seconds each on average.

Because the cuts line up, segment 4 of the 144p copy fits exactly where segment 4 of the 1080p copy would go.

<p align="center">
  <img src="media/frame-segments.jpg" width="240" alt="Three film strips side by side: 1080p, 480p and 144p" />
  <img src="media/frame-cut.jpg" width="240" alt="All three strips cut into six numbered segments at the same places" />
  <img src="media/frame-swap.jpg" width="240" alt="Segment 4 of the 144p copy placed into the 1080p strip" />
</p>

---

## 4. How the next segment is chosen

Players commonly use two signals:

| Signal | Question it answers |
|---|---|
| **Throughput** | How fast did the recent segments arrive? |
| **Buffer** | How many seconds of video are already stored? |

If throughput falls and the buffer starts to empty, the next segment comes from a lighter copy.

<p align="center">
  <img src="media/frame-desk.jpg" width="200" alt="A dispatch desk named ABR Algorithm with a throughput gauge and a buffer gauge" />
  <img src="media/frame-throughput.jpg" width="200" alt="A 1080p truck passing a throughput speed board" />
  <img src="media/frame-buffer.jpg" width="200" alt="Numbered parcels waiting on a shelf marked Buffer, below a TV" />
  <img src="media/frame-drop.jpg" width="200" alt="The road narrows and 1080p trucks slow down while the video at home still plays" />
</p>

<p align="center">
  <img src="media/frame-small-copy.jpg" width="240" alt="Scooters with small copies ride past parked 1080p trucks" />
</p>

> **Be precise here:** YouTube says quality depends on your internet speed, your screen size and the original upload. Its exact algorithm **isn't public**. Many explainers say your phone decides, but developers who study YouTube's traffic report that its **server** may now choose, using what the player tells it. YouTube hasn't confirmed that.

---

## 5. Our simulation

We used the real segment sizes from above, a made-up network and a simple ABR rule. **This isn't YouTube's algorithm.**

The net runs at 8 Mbps, drops for 60 seconds, then recovers:

| Net drops to | Locked at 1080p: time stuck | Adaptive: time stuck |
|---|---|---|
| 0.3 Mbps | 18.8 s | 0.9 s |
| **0.5 Mbps (in the reel)** | **14.6 s** | **0 s** |
| 0.8 Mbps | 10.3 s | 0 s |
| 1.0 Mbps | 5.2 s | 0 s |

In the 0.5 Mbps run, adaptive only had to drop to **240p**. At 0.3 Mbps, even adaptive got stuck for a moment.

<p align="center">
  <img src="media/frame-narrow.jpg" width="240" alt="Seen from above, trucks queue where the road narrows from 8 Mbps to 0.5 Mbps" />
  <img src="media/frame-lock.jpg" width="240" alt="A 1080p truck stuck at the barrier; the stopwatch shows 14 seconds" />
  <img src="media/frame-adaptive.jpg" width="240" alt="A scooter passes the barrier; the stopwatch stays at 0 seconds" />
</p>

---

## 6. Why does it stay blurry after the net comes back?

The blurry segments were **already downloaded** and are waiting in the buffer. They often play first, and then the sharp ones follow.

Not always: some players throw away the blurry segments and download better ones.

<p align="center">
  <img src="media/frame-old-segments.jpg" width="240" alt="Older blurry parcels wait ahead of a big sharp parcel on the buffer shelf" />
  <img src="media/frame-sharp.jpg" width="240" alt="The old parcels are gone and the TV picture is sharp" />
</p>

---

## 7. The twist: at 144p, the sound is heavier

In our test video:

- 144p picture: **4.33 MB**
- Normal audio track: **9.79 MB**

The audio is a **separate track**, so the picture can drop to 144p while the sound often stays clear.

A lighter audio track also exists (about 49 kbps), and it may be used on a poor connection.

<p align="center">
  <img src="media/frame-scale.jpg" width="240" alt="A weighing scale: the audio box at 9.8 MB outweighs the 144p picture box at 4.3 MB" />
  <img src="media/frame-audio-track.jpg" width="240" alt="A yellow audio van and a small picture scooter travel in separate lanes" />
</p>

---

## 8. Three backend lessons

### ① Feedback loop: naapo, badlo, phir naapo
Measure, adjust, then measure again. Conditions keep changing, so one decision at the start isn't enough.

<p align="center">
  <img src="media/frame-feedback.jpg" width="240" alt="A hand tests shower water while a display says Garam, hot" />
</p>

> 🧠 **System design idea:** autoscaling works this way. It watches the load, adds or removes servers, and checks again.

### ② Buffering: keep a small stock ready
A buffer absorbs short shocks, so the user doesn't feel them.

<p align="center">
  <img src="media/frame-tank.jpg" width="240" alt="A rooftop water tank marked Stock beside the supply pipe" />
  <img src="media/frame-tap.jpg" width="240" alt="The kitchen tap still runs after the supply stops" />
</p>

> 🧠 **System design idea:** a message queue does this between services. The trade-off is that a bigger buffer means older data, which is why live streams keep theirs small.

### ③ Headroom: don't run at 100%
If capacity is 100, plan for less. The open-source player **dash.js** uses only **90%** of the speed it measures.

<p align="center">
  <img src="media/frame-headroom.jpg" width="240" alt="A lift with a limit of 100 closes its doors at 90" />
</p>

> 🧠 **System design idea:** servers running near full capacity slow down sharply when traffic jumps. Spare room gives you time to react.

---

## 9. Glossary

| Term | Meaning |
|---|---|
| **Transcoding** | Converting a video into other sizes and formats |
| **Bitrate** | Data needed for one second of video |
| **Bitrate ladder** | The set of copies, from light to heavy |
| **Segment** | A short piece of the video, a few seconds long |
| **Adaptive bitrate streaming (ABR)** | Choosing the quality piece by piece, as conditions change |
| **Throughput** | How fast data is actually arriving |
| **Buffer** | Video already downloaded but not yet played |
| **Rebuffering** | The video stops because the buffer is empty |
| **Headroom** | Capacity you leave unused on purpose |

---

## 10. Sources

- YouTube and Google: [Change the quality of your video](https://support.google.com/youtube/answer/91449?hl=en) · [Media Capabilities case study](https://web.dev/case-studies/youtube-media-capabilities) · [Reimagining video infrastructure](https://blog.youtube/inside-youtube/new-era-video-infrastructure/)
- How ABR works: [dash.js: ABR logic](https://github.com/Dash-Industry-Forum/dash.js/wiki/ABR-Logic) · [BOLA (paper)](https://www.arxiv.org/pdf/1601.06748) · [Netflix and Stanford: buffer-based adaptation (PDF)](https://web.stanford.edu/class/cs244/papers/sigcomm2014-video.pdf)
- Reports about YouTube's server choosing (community, not official): [PipePipe developer docs](https://priveetee.github.io/Docs-PipePipe/developer-guide/introduction.html)
- Our test: [Big Buck Bunny 60fps 4K](https://www.youtube.com/watch?v=aqz-KE-bpKQ)

---

*Backend Unboxed is an independent educational series and is not affiliated with YouTube or Google.*
