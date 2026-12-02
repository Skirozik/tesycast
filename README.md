# tesycast

[tesycast.com](https://tesycast.com) · live, early beta

mirrors your iphone screen to a tesla's in-car browser, with the phone and the car each on their own connection, so you don't need a hotspot. park, open a video on your phone, and watch it on the car's screen. the car needs its own internet (premium connectivity or wifi) and audio goes over bluetooth, the same way music does.



https://github.com/user-attachments/assets/5ed57e76-26cd-4819-9ec4-99069184edf9



> the app and the relay are in a private repo. tesycast is a live product with a domain and a beta, so i don't publish the source, but if you're looking at my work i'll add you to the repo the same day. zacharyinyan [at] gmail [dot] com. the hard parts are written up on [zachinyang.com/work](https://zachinyang.com/work). the commit log is in [history.md](history.md).

## why it sends pictures

tesla's browser won't play video while the car is in drive. even a plain mp4 plays one frame and freezes. so tesycast doesn't send video. the replaykit extension on the phone jpeg-encodes each frame and pushes it over a websocket to a cloudflare worker, which fans the stills out to a canvas player in the car. the browser draws them as ordinary images and never touches its video decoder.

## how it works

```
 iPhone                              tesycast.com  (cloudflare worker + durable object)   tesla browser
 ┌──────────────────────┐           ┌──────────────────────────────────────┐            (own internet)
 │ replaykit broadcast  │  jpeg     │  /ingest/<code>  (publisher socket)  │  jpeg      /watch/<code>
 │ extension            ├──frames──►│  /view/<code>    (viewer fan-out)    ├──frames──►  <canvas>
 │ (jpeg encode +       │  over ws  │  /watch/<code>   (player page)       │  over ws    latest frame
 │  adaptive quality)   │           │  /status/<code>  (live badge)        │◄──acks───   draw loop
 └──────────────────────┘           └──────────────────────────────────────┘
        audio ───────────────────────── bluetooth ─────────────────────────────►  car speakers
```

the phone keeps one frame in flight at a time. a frame that arrives while the last one is still uploading is dropped, never queued, so the car always sees the newest picture and the delay stays flat.

quality adjusts itself. the extension times how long each frame takes to clear the uplink and keeps a running average. there are six presets, from 420 px wide at jpeg quality 0.34 up to 1200 px at 0.52. two slow sends step down a rung, one bad stall drops a rung on its own, and twenty quick sends in a row step up a rung. back off fast, probe slowly, the same asymmetry tcp uses. any frame over 900 kb drops a rung and is re-encoded, because workers close a socket on any message over 1 mib.

the relay is one durable object per stream code, with websocket hibernation, so an idle room costs nothing. every viewer gets an 8-frame window and acks as frames arrive. a car on a slower connection than the phone is skipped when it's out of credit and handed only the freshest frame when it acks, so it stays current instead of building a backlog.

in the car, `/watch/<code>` draws each jpeg onto a full-screen canvas, decoding off the main thread where the browser allows it, and keeps only the newest frame if they arrive faster than it can draw. both ends ping, reconnect on their own with backoff and jitter, and a handshake that hasn't completed in 3 seconds is abandoned with the deadline doubling after two misses, so a slow link still gets through.

every frame makes a round trip through cloudflare even though the phone and the car are in the same seat. that round trip is the baseline delay.

## security

the stream code is public but unguessable, 12 alphanumeric characters. publishing into a code takes a separate 24-character secret that only the phone knows. the first secret to claim a code owns it, and the claim is released only 24 hours after the last authenticated publish and never while a publisher socket is open. the original relay released the claim when sockets closed, which meant anyone with a watch code could open and close a viewer socket and then publish into someone else's room. that hole is fixed. viewers can only receive, anything they send other than an ack or a ping is ignored, and secrets are compared in constant time.

## built with

swift and swiftui, replaykit, core image for the jpeg encode, cloudflare workers and durable objects. 70 end-to-end checks run against the live deployment.

i rebuilt it solo, replacing the rtmp prototype my co-developer wrote before he left. it runs entirely on free tiers. early beta means the image path is the working transport and it's best experienced parked.

---

copyright © 2026 zach inyang. all rights reserved.
