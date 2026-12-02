# history

the code lives in a private repo. this is its log, newest first, so you can see the work and when it happened without the source. ask and i'll add you to the repo the same day.

| date | commit | what changed |
|---|---|---|
| 2026-09-28 | `8cb78a6` | Cut the car's frozen-picture time: fix viewer flow control, reconnect fast |
| 2026-09-21 | `cfa6f26` | Move the backend to Cloudflare Workers; ship the JPEG transport the car can play (#1) |
| 2026-09-21 | `c8dbdc1` | Rewrite the README around how Tesycast actually works, fact-checked |
| 2026-09-16 | `44b6ef1` | Bound MJPEG fan-out per viewer and keep the room's mode between broadcasts |
| 2026-09-16 | `668f1f1` | Document the JPEG transport as the shipping path |
| 2026-09-16 | `08ca9c8` | Make the JPEG-over-WebSocket path the app's transport |
| 2026-09-16 | `bf81c54` | Remove the dead MJPEG compatibility mode from the app |
| 2026-09-15 | `14d101d` | Move the backend to Cloudflare Workers + LiveKit Cloud |
| 2026-08-19 | `b7d545b` | Add GitHub source link to the landing page |
| 2026-07-02 | `b59ce03` | Rebrand to Tesycast + fix LIVE badge/timer |
| 2026-07-02 | `7aa02d6` | Add project README (overview, architecture, tesycast.com) |
| 2026-07-02 | `e73fadb` | Rebuild as CarCast: cloud relay + WebRTC streaming (no hotspot) |
| 2026-03-02 | `0d0d30a` | Set up multi-user streaming with unique stream keys and configurable server IP |
| 2026-03-02 | `8169473` | Fix 8 broadcast bugs: stream key mismatch, hardcoded IP, dead state, timer leaks |
| 2026-02-24 | `8356d89` | Revert to stable SampleHandler - black bars accepted for now |
| 2026-02-24 | `c1c07e5` | Add retry logic to prevent stream timeout |
| 2026-02-24 | `2599a91` | WORKING - iPhone screen streaming to browser |
| 2026-02-23 | `7f2e081` | Broadcast extension working - screen capture confirmed |
| 2026-02-23 | `68971ce` | StreamManager working - real IP showing |
| 2026-02-23 | `e72a74d` | Initial Commit |

20 commits on main from 23 february to 28 september 2026, 46 files, about 6,100 lines added. the branches not shown are the march 2026 rtmp prototype, kept as an archive, and a july feature branch that was folded into the cloudflare pull request.
