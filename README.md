<div align="center">

<img src="assets/banner.svg" alt="Garv: a ball rolls through seven stations, one per project" width="100%">

**B.E. CSE student at Chandigarh University (2025-2029) · I build hackathon projects you can open and try**

[![OptiTrack live](https://img.shields.io/badge/OptiTrack-live_demo-d6336c?style=for-the-badge)](https://optitrack-red-demo.vercel.app)
[![SAARTHI live](https://img.shields.io/badge/SAARTHI-live-d9730d?style=for-the-badge)](https://saarthi-rouge.vercel.app)
[![Doodle Flight Lab live](https://img.shields.io/badge/Doodle_Flight_Lab-live-c2255c?style=for-the-badge)](https://doodle-flight-lab.vercel.app)
[![OptiTrack video](https://img.shields.io/badge/OptiTrack-video-ff0000?style=for-the-badge&logo=youtube&logoColor=white)](https://www.youtube.com/watch?v=LubwZ2suXzw)

</div>

## At a glance

| | |
|---|---|
| **Studying** | B.E. Computer Science & Engineering, Chandigarh University (2025-2029) |
| **Builds** | Computer-vision tracking, AI tools and simulations, each with a live demo or runnable code |
| **Competitions** | 2nd place, PokéSeek, TRYST'26 (IIT Delhi technical fest), as part of Team Codemon. I built the team's bot. |
| **Certifications** | Microsoft Azure Fundamentals (AZ-900) · Azure AI Fundamentals (AI-900) |

> [!NOTE]
> **How I work:** every number in my READMEs is labelled as simulated, measured or not verified, and simulations are never presented as hardware results.

## Projects

Click a card to open the repo. Each project has its own look.

<table>
<tr><td width="50%" valign="top"><a href="https://github.com/chananagarv95-netizen/optitrack-sih26169-complete"><img src="https://raw.githubusercontent.com/chananagarv95-netizen/optitrack-sih26169-complete/main/docs/banner.svg" alt="OptiTrack" width="100%"></a><br><b>OptiTrack</b><br>A phone camera on a gimbal follows a laser beacon so moving devices keep an optical link aligned. Built for ISRO's SIH 2026 problem SIH26169 (prototype).<br><a href="https://github.com/chananagarv95-netizen/optitrack-sih26169-complete">Repo</a> · <a href="https://optitrack-red-demo.vercel.app">Live demo</a> · <a href="https://www.youtube.com/watch?v=LubwZ2suXzw">Video</a></td><td width="50%" valign="top"><a href="https://github.com/chananagarv95-netizen/orbital-safety-one-hack"><img src="https://raw.githubusercontent.com/chananagarv95-netizen/orbital-safety-one-hack/main/docs/img/hero.svg" alt="Orbital Safety" width="100%"></a><br><b>Orbital Safety</b><br>Space-debris screening frontend where the VERIFIED SAFE label only appears when a backend decision gate allows it.<br><a href="https://github.com/chananagarv95-netizen/orbital-safety-one-hack">Repo</a></td></tr>
<tr><td width="50%" valign="top"><a href="https://github.com/chananagarv95-netizen/saarthi"><img src="https://raw.githubusercontent.com/chananagarv95-netizen/saarthi/main/docs/hero.svg" alt="SAARTHI" width="100%"></a><br><b>SAARTHI</b><br>Multilingual assistant that guides people through government services with verified links. Independent project, not affiliated with the Government of India.<br><a href="https://github.com/chananagarv95-netizen/saarthi">Repo</a> · <a href="https://saarthi-rouge.vercel.app">Live</a></td><td width="50%" valign="top"><a href="https://github.com/chananagarv95-netizen/PRProof"><img src="https://raw.githubusercontent.com/chananagarv95-netizen/PRProof/main/docs/img/hero.svg" alt="PRProof" width="100%"></a><br><b>PRProof</b><br>Two AI models review the same pull request; a plain program reports where they disagree; the result is hashed and anchored on Ethereum Sepolia.<br><a href="https://github.com/chananagarv95-netizen/PRProof">Repo</a></td></tr>
<tr><td width="50%" valign="top"><a href="https://github.com/chananagarv95-netizen/gpu-relay"><img src="https://raw.githubusercontent.com/chananagarv95-netizen/gpu-relay/main/docs/relay-hero.svg" alt="gpu-relay" width="100%"></a><br><b>gpu-relay</b><br>Run your project on a friend's GPU laptop. Nothing runs until they press Enter.<br><a href="https://github.com/chananagarv95-netizen/gpu-relay">Repo</a></td><td width="50%" valign="top"><a href="https://github.com/chananagarv95-netizen/doodle-flight-lab"><img src="https://raw.githubusercontent.com/chananagarv95-netizen/doodle-flight-lab/main/docs/hero.svg" alt="Doodle Flight Lab" width="100%"></a><br><b>Doodle Flight Lab</b><br>Sketch-style 3D drone simulation that runs in the browser.<br><a href="https://github.com/chananagarv95-netizen/doodle-flight-lab">Repo</a> · <a href="https://doodle-flight-lab.vercel.app">Live</a></td></tr>
<tr><td width="50%" valign="top"><a href="https://github.com/chananagarv95-netizen/-StudyGuardian-AI"><img src="https://raw.githubusercontent.com/chananagarv95-netizen/-StudyGuardian-AI/main/docs/img/hero.svg" alt="StudyGuardian AI" width="100%"></a><br><b>StudyGuardian AI</b><br>Parent and child Android apps for study-time awareness (Flutter + Firebase). v0.5.0, in development.<br><a href="https://github.com/chananagarv95-netizen/-StudyGuardian-AI">Repo</a></td><td width="50%" valign="top"><a href="https://github.com/chananagarv95-netizen/-pokemon-ai-battle-"><img src="https://raw.githubusercontent.com/chananagarv95-netizen/-pokemon-ai-battle-/main/docs/img/hero.svg" alt="Pokémon battle AI" width="100%"></a><br><b>Pokémon Battle AI</b><br>Battle bots for Pokémon Showdown, including a Random Forest model that picks moves from the battle state.<br><a href="https://github.com/chananagarv95-netizen/-pokemon-ai-battle-">Repo</a></td></tr>
</table>

## How OptiTrack works

```mermaid
flowchart LR
  A(["Scene / video / phone"]) --> B{{"Detect beacon"}} --> C["Adaptive tracker"] --> D["Search, lock, reacquire"] --> E["Pan-tilt control"]
  E -. "camera moves" .-> A
```

## Tech

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white)
![React](https://img.shields.io/badge/React-20232A?style=flat-square&logo=react&logoColor=61DAFB)
![Node.js](https://img.shields.io/badge/Node.js-339933?style=flat-square&logo=nodedotjs&logoColor=white)
![OpenCV](https://img.shields.io/badge/OpenCV-5C3EE8?style=flat-square&logo=opencv&logoColor=white)
![ESP32](https://img.shields.io/badge/ESP32-E7352C?style=flat-square&logo=espressif&logoColor=white)
![Flutter](https://img.shields.io/badge/Flutter-02569B?style=flat-square&logo=flutter&logoColor=white)
![Firebase](https://img.shields.io/badge/Firebase-FFCA28?style=flat-square&logo=firebase&logoColor=black)
![Vercel](https://img.shields.io/badge/Vercel-000000?style=flat-square&logo=vercel&logoColor=white)
![Azure](https://img.shields.io/badge/Azure-0078D4?style=flat-square&logo=microsoftazure&logoColor=white)

## Contact

Reach me through my GitHub profile: [@chananagarv95-netizen](https://github.com/chananagarv95-netizen)
