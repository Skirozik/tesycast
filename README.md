# Tesycast 🚗📱

**Mirror your iPhone screen to your Tesla's browser. No hotspot required.**

### 🌐 [tesycast.com](https://tesycast.com)

Tesycast streams your iPhone's screen to the Tesla's built-in web browser over the internet. Your phone uploads over its **own** cellular or WiFi connection and the Tesla pulls the stream over **its own** connection, so you never turn on your phone's Personal Hotspot. Park, open a video on your phone, and watch it on the car's screen.

> **You need:** a Tesla with its own internet (Premium Connectivity LTE or WiFi). No software can deliver a stream to a car with no network path. Tesycast just means that path no longer has to be your phone's hotspot.

> **About the source.** The app and the relay are in a private repo. Tesycast is a live product with a domain and a beta, so I don't publish the code, but I'm happy to add you to the repo if you're reviewing my work. Email zacharyinyan [at] gmail [dot] com, or read how it was built on [zachinyang.com/work](https://zachinyang.com/work).

---

## Why images, not video

Tesla's in-car browser **will not play video while the car is in Drive**. Even a plain `.mp4` opened directly in the browser plays one frame and then freezes. So Tesycast doesn't send "video" at all. It sends the screen as a fast stream of **JPEG stills painted to a `<canvas>`**, which the browser draws as ordinary images and never routes through its (blocked) video decoder. That's the whole trick, and it's why it plays on the car.

- **Audio** rides **Bluetooth** from the phone to the car speakers (the image stream is video only), so pair your phone as you would for music.
- **Quality self-tunes.** The broadcast extension times how fast each frame clears your uplink and adapts resolution and quality on the fly. Sharper on WiFi, smoother and lower-latency on LTE, with no knobs to touch.
- **The car never falls behind.** If the car's connection or CPU is slower than the phone, it is always handed the *freshest* frame rather than a growing backlog.

---

## How it works

```
 iPhone                              tesycast.com  (Cloudflare Worker + Durable Object)   Tesla browser
 ┌──────────────────────┐           ┌──────────────────────────────────────┐            (own internet)
 │ ReplayKit broadcast  │  JPEG     │  /ingest/<code>  (publisher socket)  │  JPEG      /watch/<code>
 │ extension            ├──frames──►│  /view/<code>    (viewer fan-out)    ├──frames──►  <canvas>
 │ (JPEG encode +       │  over WS  │  /watch/<code>   (player page)       │  over WS    latest-frame
 │  adaptive quality)   │           │  /status/<code>  (LIVE badge)        │◄──acks───   draw loop
 └──────────────────────┘           └──────────────────────────────────────┘
        audio ───────────────────────── Bluetooth ─────────────────────────────►  car speakers
```

1. **Setup, once per install.** The app generates a random 12-character **stream code** (public, it's in the watch URL) and a random 24-character **publish secret** (private, it proves the right to publish and is never part of the watch URL). Both are shared with the broadcast extension through the App Group.
2. **Phone: start a broadcast.** The ReplayKit extension opens a WebSocket to the relay and keeps **one frame in flight at a time**. A screen frame that arrives while the previous one is still uploading is dropped, never queued. Each frame that passes is JPEG-encoded at the current quality preset and sent. Audio goes over Bluetooth.
3. **Adaptive quality.** The extension times how long each frame takes to clear the socket and keeps a moving average. Six presets run from 420 px wide at JPEG quality 0.34 to 1200 px at 0.52. Two slow sends step the ladder *down* one rung, a single stall drops a rung immediately, and twenty fast sends in a row step it *up* one rung. Back off fast, probe slowly, the same asymmetry TCP uses. Any encoded frame over 900 KB drops a rung and is re-encoded, because the Cloudflare Workers runtime closes a socket on any message over 1 MiB.
4. **Relay: fan-out.** One Durable Object per stream code holds the publisher socket and every viewer socket. Each viewer gets an **8-frame window** and acks as frames arrive, so a car whose connection is slower than the phone's never has more than 8 frames queued toward it. A viewer that is out of credit is skipped and, when it acks, receives only the **latest** frame. Idle rooms hibernate and cost nothing.
5. **Tesla: paint.** `/watch/<code>` serves a page that draws each JPEG onto a full-screen canvas, decoding off the main thread where the browser allows it, one frame at a time, and keeps only the freshest one if frames arrive faster than the car can draw. A `LIVE` badge shows while frames flow.
6. **Keepalive and reconnect.** Both ends ping, the relay pongs without waking the room, and both ends reconnect on their own with backoff and jitter. A handshake that hasn't completed within 3 s is abandoned and the deadline doubles after two timeouts in a row, so a slow but working link still connects.

> **Latency note:** the phone and the Tesla both talk through the relay, so every frame makes a cloud round-trip even though the two devices sit in the same car. Cloudflare routes each side to its nearest edge, and that round-trip is the baseline delay.

---

## Security model

- The **stream code** is public but unguessable (12 alphanumeric characters, about 71 bits).
- The **publish secret** is required to publish into a code. The first secret presented for a code claims it. A different secret is refused. The claim is released only 24 hours after the last authenticated publisher request and never while a publisher socket is open, so nobody who knows a watch code can free it by opening and closing a viewer socket. The original relay had exactly that hole; this one doesn't.
- Empty secrets can never claim a code. Secrets are compared in constant time.
- Viewers can only receive. Anything a viewer sends other than `ack` or `ping` is ignored, so a viewer cannot inject frames.

---

## Tech stack

- **iOS:** SwiftUI · ReplayKit · Core Image (JPEG encode) · URLSession WebSocket
- **Backend:** [Cloudflare Workers](https://workers.cloudflare.com) + Durable Objects with WebSocket hibernation
- **Tests:** 70 end-to-end checks run against the live deployment

## Status

Live at **[tesycast.com](https://tesycast.com)**, running entirely on free tiers. Early beta: the image path is the working transport, audio is over Bluetooth, and quality adapts to your connection. Best experienced parked.

---

Copyright © 2026 Zach Inyang. All rights reserved.
