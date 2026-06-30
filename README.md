# WyWaste

A real-time communication system between a city waste-management operation and
its residents. A sensor-equipped garbage truck reports its GPS position and logs
pickup problems (a skipped can, a brush-removal issue) with a photo; residents
see, on a live map, where collection happened, where it didn't, and why.

Built for the **City of Knoxville** at a hackathon, where it took **1st place**.

_Originally developed in the repo `WyTrash` (demo domain: whyismytrashstillhere.com)._

> **Team project.** This was a team build, not a solo one. Full credit to the
> team — see [Contributors](#contributors) and the original repository at
> [`the-sides/WyTrash`](https://github.com/the-sides/WyTrash). This repo preserves
> the complete commit history, so authorship for every commit is intact. The
> [My contribution](#my-contribution) section below scopes what I personally built.
>
> _(Event name and date: VolHacks / HackUTK 2019 — confirm before publishing.)_

## What it does

- A **Raspberry Pi** on the truck captures GPS position, takes a photo, and
  accepts operator input (the reason a house was skipped), then posts a
  "trash report" to the cloud in seconds.
- An **Arduino** with a rotary encoder + button gives the operator a physical
  control surface for logging events without a screen.
- A **web app** plots those reports as pins on a map of the Knoxville area, so a
  resident can see exactly why their pickup was missed and what to do about it.

## Architecture

```
[ Garbage truck ]
  Raspberry Pi  ── camera, GPS, operator input ─┐
  Arduino       ── rotary encoder + button ──────┘
        │  HTTP POST (photo + GPS + reason)
        ▼
[ Node/Express API ] ── trash-report schema ──▶ [ MongoDB Atlas ]
        │
        ▼
[ Web client ] ── Maps API renders pickup/missed-pickup pins
```

**Stack:** Node.js / Express, MongoDB, a web Maps API, Materialize CSS;
Raspberry Pi + Arduino (C/C++) on the hardware side.

## My contribution

I owned the **backend and the device-to-cloud data path**:

- Built the **Node/Express + MongoDB** backend — the trash-report schema and the
  REST endpoints the truck posts to.
- Implemented the **image-upload pipeline from the Raspberry Pi to MongoDB** —
  getting photos off the device and into the cloud reliably.
- Hardened the **database layer** — async connection handling and closing dead
  connections so the service didn't leak connections under load.
- Did the **map frontend integration** (Microsoft Maps implementation) plus
  responsive logo and light/dark theming.

Hardware bring-up (Pi camera/GPS, Arduino sensors) and a large share of the
application code were the work of my teammates — credited below.

## Contributors

- **Jacob Sides** ([@the-sides](https://github.com/the-sides)) — original repo
  owner and primary contributor.
- **Matthew DeMorat** — hardware (Raspberry Pi, GPS, Arduino sensors).
- **Michael Gifford** ([@MichaelPGifford](https://github.com/MichaelPGifford)) —
  backend, device-to-cloud pipeline, map frontend (this contribution).

## Status

A 2019 hackathon project, published as a record of the build and my contribution.
Not actively maintained.
