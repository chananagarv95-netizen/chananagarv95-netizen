<div align="center">

<img src="assets/banner.svg" alt="Hi, I am Garv - building trackers, relays and safety tools" width="100%">

**B.E. CSE student · hackathon builder · I like turning hard problems into things you can open and try**

[![OptiTrack live](https://img.shields.io/badge/OptiTrack-live_demo-d6336c?style=for-the-badge)](https://optitrack-red-demo.vercel.app)
[![Orbital Safety live](https://img.shields.io/badge/Orbital_Safety-live_demo-0b7285?style=for-the-badge)](https://optitrack-one-hack.vercel.app)
[![YouTube](https://img.shields.io/badge/OptiTrack-video-ff0000?style=for-the-badge&logo=youtube&logoColor=white)](https://www.youtube.com/watch?v=LubwZ2suXzw)

</div>

---

## Start here: three things you can open right now

| | Project | What it is | Try it |
|---|---|---|---|
| 🎯 | **OptiTrack** | A tracker that keeps a camera locked on a laser beacon while it moves, for coarse alignment in mobile free-space optical links. Simulator, benchmark, and a Python/ESP32 gimbal backend. Built for ISRO's SIH 2026 problem SIH26169. | [Live demo](https://optitrack-red-demo.vercel.app) · [Repo](https://github.com/chananagarv95-netizen/optitrack-sih26169-complete) |
| 🛰️ | **Orbital Safety** | Screens satellite conjunctions and only shows "verified safe" when a gated decision allows it. Mission-control style dashboard. | [Live demo](https://optitrack-one-hack.vercel.app) |
| 🔌 | **gpu-relay** | Run your project on a friend's GPU laptop: the first friend to press Enter runs it, and the results come back to you. Windows, macOS, Linux. | [Repo](https://github.com/chananagarv95-netizen/gpu-relay) |

## How OptiTrack works

```mermaid
flowchart LR
  A(["🎬 Scene / video / phone"]) --> B{{"🔍 Detect beacon"}} --> C["📐 Adaptive tracker"] --> D["🧭 Search · lock · reacquire"] --> E["⚙️ Pan-tilt control"]
  E -. "camera moves" .-> A
  classDef a fill:#e8f1ff,stroke:#2f6fed,stroke-width:2px,color:#0b2a66
  classDef b fill:#fff4e5,stroke:#e08a00,stroke-width:2px,color:#5c3500
  classDef c fill:#eefbf3,stroke:#1f9d55,stroke-width:2px,color:#0a3d1f
  classDef d fill:#f3ecff,stroke:#7c4dff,stroke-width:2px,color:#2c1a66
  class A a
  class B b
  class C,D c
  class E d
```

## What I work with

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white)
![Next.js](https://img.shields.io/badge/Next.js-000000?style=flat-square&logo=nextdotjs&logoColor=white)
![React](https://img.shields.io/badge/React-20232A?style=flat-square&logo=react&logoColor=61DAFB)
![Node.js](https://img.shields.io/badge/Node.js-339933?style=flat-square&logo=nodedotjs&logoColor=white)
![OpenCV](https://img.shields.io/badge/OpenCV-5C3EE8?style=flat-square&logo=opencv&logoColor=white)
![ESP32](https://img.shields.io/badge/ESP32-E7352C?style=flat-square&logo=espressif&logoColor=white)
![Vercel](https://img.shields.io/badge/Vercel-000000?style=flat-square&logo=vercel&logoColor=white)

## Also built

- **SAARTHI** — React + Node/Express app using the Groq API · [live](https://saarthi-rouge.vercel.app)
- **Doodle Flight Lab** — sketch-style 3D UAV simulation in the browser · [live](https://doodle-flight-lab.vercel.app)
- **PokéSeek bot (Team Codemon)** — 2nd place, TRYST'26, IIT Delhi

<div align="center">

<sub>I label what is simulated and what is measured, and I say so in every README.</sub>

</div>
