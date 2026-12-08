# Drone Workbench

My DJI journey: a repair and build log for my drones. I'm currently flying (and fixing) a **DJI Mini 4 Pro**.

Each post is a photo record of what I did, what worked and what's still open. These are personal notes, not official DJI service procedures.

![Reassembled DJI Mini 4 Pro on the bench](posts/01-front-arm-hinge-replacement/images/hinge-02.jpg)

## Drones

| Drone | Status |
|---|---|
| DJI Mini 4 Pro | Boots, links to controller, live video, motors start. Gimbal-stuck warning open; not cleared to fly. |

## Posts

| # | Date | Post |
|---|---|---|
| 01 | 2026-12-08 | [Inside the DJI Mini 4 Pro: disassembly, front-arm hinge replacement and post-repair testing](posts/01-front-arm-hinge-replacement/README.md) |
| 02 | 2026-12-08 | [Top and bottom shell disassembly and reassembly](posts/02-shell-disassembly-reassembly/README.md) |

## Open items

- [ ] Fix the gimbal-stuck warning (check clearance and cable routing, then DJI Fly gimbal calibration)
- [ ] Inspect the damaged rear arm
- [ ] Verify vision sensors and IMU
- [ ] First test flight after all preflight checks pass

## Layout

```
posts/<nn>-<slug>/README.md   one post per folder
posts/<nn>-<slug>/images/     that post's photos
originals/                    the original Word documents
```

To add a post: create `posts/03-<slug>/README.md`, put photos in its `images/` folder, and add a row to the table above.
