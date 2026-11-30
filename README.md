<div align="center">
  <img src="assets/cologne-neon.svg" width="100%" alt="COLOGNE in 1980s neon: glowing orange, red and purple rings around Cologne Cathedral">
  <br><br>
  <img src="assets/crt-profile.svg" width="100%" alt="AARON OS V28 boot screen: Aaron, 28, Cologne, marketing student, working student at REWE Group, into AI, digital sovereignty and self-hosting">
</div>

<img src="assets/neon-divider.svg" width="100%" alt="">

### ▸ ABOUT ME

I'm a creative person and I enjoy turning ideas into real projects, from a first sketch to something people actually use.

Digital sovereignty matters to me: I want to know where my data lives and who controls it. So I host things myself. A local AI server with 24 GB of VRAM handles the AI, and a Raspberry Pi 5 runs my apps.

### ▸ OPEN SOURCE

#### <a href="https://github.com/kliqtape/kliqtape"><img src="assets/icons/kliqtape.png" width="28" align="absmiddle" alt=""></a> [Kliqtape](https://github.com/kliqtape/kliqtape)

A social app for small, fixed groups of friends, without ads, algorithm or likes. Every group is a cassette: side A is the group's lasting archive, side B its ongoing group chat. Instead of likes you react with a few seconds of voice, and instead of an endless feed the tape simply ends. Communities can run their own server and still use the official app.

<sub>React 19 · TypeScript · Express · SQLite · installable PWA prototype, native app planned · 146 API tests with CI · AGPL-3.0</sub><br>
**[Repository →](https://github.com/kliqtape/kliqtape)** · [Concept](https://github.com/kliqtape/kliqtape/blob/main/docs/CONCEPT.md) · [kliqtape.de](https://kliqtape.de)

#### [Luna Sovereign Mesh](https://github.com/Guppy997/luna-sovereign-mesh)

My self-hosted infrastructure: a single-node Kubernetes cluster run strictly through GitOps. Argo CD syncs everything from Git, secrets are encrypted with SOPS and age before they touch the repo, and nothing is exposed to the internet. Nine postmortems document what actually broke and how it was fixed.

<sub>k3s · Argo CD · SOPS + age · Tailscale · Renovate · schema checks in CI · Apache-2.0</sub><br>
**[Repository →](https://github.com/Guppy997/luna-sovereign-mesh)** · [Postmortems](https://github.com/Guppy997/luna-sovereign-mesh#incident-postmortems) · [Security](https://github.com/Guppy997/luna-sovereign-mesh/blob/main/docs/security.md)

#### <a href="https://github.com/Guppy997/lern-pwa"><img src="assets/icons/lern-pwa.png" width="28" align="absmiddle" alt=""></a> [Lern-PWA](https://github.com/Guppy997/lern-pwa)

A study tracker for focused learning. Plan your day per project, learn in focus sessions (25/5, 52/17 or your own length) and write down what stuck right after each one. A learning calendar and weekly stats show when, how long and how well you studied.

<sub>React · Express · SQLite · Docker · installable PWA · 16 API tests with CI · MIT</sub><br>
**[Repository →](https://github.com/Guppy997/lern-pwa)** · [Features](https://github.com/Guppy997/lern-pwa#funktionen) · [Self-hosting](https://github.com/Guppy997/lern-pwa#selbst-hosten)

#### <a href="https://github.com/Guppy997/fitness-pwa"><img src="assets/icons/fitness-pwa.png" width="28" align="absmiddle" alt=""></a> [Fitness-PWA](https://github.com/Guppy997/fitness-pwa)

A workout tracker for home and gym. A short daily routine to tick off, plus gym workouts in rotation with set tracking, remembered weights and an automatic rest timer. Heatmap, weekly goal, streak and personal records show the progress.

<sub>React · Express · SQLite · Docker · installable PWA · 18 API tests with CI · MIT</sub><br>
**[Repository →](https://github.com/Guppy997/fitness-pwa)** · [Features](https://github.com/Guppy997/fitness-pwa#funktionen) · [Self-hosting](https://github.com/Guppy997/fitness-pwa#selbst-hosten)

<sub>Lern-PWA and Fitness-PWA are self-hosted on my Raspberry Pi 5: no account, no tracking. The interfaces and most READMEs are in German, each README starts with a short English summary.</sub>

### ▸ PROJECTS

#### <a href="https://github.com/Guppy997/weddingkids-showcase"><img src="assets/icons/weddingkids.png" width="28" align="absmiddle" alt=""></a> [WeddingKids](https://github.com/Guppy997/weddingkids-showcase)

Planning app for a small company that looks after children at weddings, in production since May 2026. Requests come in, the team answers yes, no or maybe, the owners assign staff, and everyone sees their own shifts in a calendar. Live updates and push notifications keep everyone in sync.

<sub>React 19 · TypeScript · Express · SQLite · roles checked on the server · 121 tests with CI · Apache-2.0</sub><br>
**[Repository →](https://github.com/Guppy997/weddingkids-showcase)** · [Security](https://github.com/Guppy997/weddingkids-showcase#sicherheit-und-datenschutz) · [Architecture](https://github.com/Guppy997/weddingkids-showcase#architektur)

<sub>The repository is a showcase with demo data, the production code stays private.</sub>

### ▸ BUILT WITH MY BROTHER [@LODLXD](https://github.com/LODLXD)

Hardware projects we build together for ourselves: Noah handles mechanics, wiring and testing on the real device, I write the firmware and software.

- **[Leitstand](https://github.com/LODLXD/Leitstand)**: a desk control panel for the Mac with an ESP32-S3, a 4.3" display, a rotary knob and mechanical keys, plus a menu bar app that tracks time per project. <sub>ESP32-S3 · PlatformIO · Tauri · Rust · React · MIT</sub>
- **[Rigobert](https://github.com/LODLXD/rigobert-showcase)**: ESP32 firmware for an automatic chicken coop door with a local web UI, tested with host unit tests and in QEMU. <sub>C · ESP-IDF · QEMU · MIT</sub>
- **[Riftsort](https://github.com/LODLXD/riftsort-showcase)**: a sorting machine for trading cards with a Raspberry Pi camera and an ESP32-S3, in an early stage. <sub>Python · FastAPI · React · ESP32-S3 · MIT</sub>

### ▸ TOOLKIT

<p>
  <img src="https://img.shields.io/badge/React-0b0710?style=for-the-badge&logo=react&logoColor=FFB02E" alt="React">
  <img src="https://img.shields.io/badge/TypeScript-0b0710?style=for-the-badge&logo=typescript&logoColor=FFB02E" alt="TypeScript">
  <img src="https://img.shields.io/badge/Vite-0b0710?style=for-the-badge&logo=vite&logoColor=FFB02E" alt="Vite">
  <img src="https://img.shields.io/badge/Tailwind_CSS-0b0710?style=for-the-badge&logo=tailwindcss&logoColor=FFB02E" alt="Tailwind CSS">
  <img src="https://img.shields.io/badge/PWA-0b0710?style=for-the-badge&logo=pwa&logoColor=FFB02E" alt="PWA">
</p>
<p>
  <img src="https://img.shields.io/badge/Node.js-0b0710?style=for-the-badge&logo=nodedotjs&logoColor=FFB02E" alt="Node.js">
  <img src="https://img.shields.io/badge/Express-0b0710?style=for-the-badge&logo=express&logoColor=FFB02E" alt="Express">
  <img src="https://img.shields.io/badge/SQLite-0b0710?style=for-the-badge&logo=sqlite&logoColor=FFB02E" alt="SQLite">
  <img src="https://img.shields.io/badge/Vitest-0b0710?style=for-the-badge&logo=vitest&logoColor=FFB02E" alt="Vitest">
</p>
<p>
  <img src="https://img.shields.io/badge/Docker-0b0710?style=for-the-badge&logo=docker&logoColor=FF3B3B" alt="Docker">
  <img src="https://img.shields.io/badge/k3s-0b0710?style=for-the-badge&logo=k3s&logoColor=FF3B3B" alt="k3s">
  <img src="https://img.shields.io/badge/Argo_CD-0b0710?style=for-the-badge&logo=argo&logoColor=FF3B3B" alt="Argo CD">
  <img src="https://img.shields.io/badge/Tailscale-0b0710?style=for-the-badge&logo=tailscale&logoColor=FF3B3B" alt="Tailscale">
  <img src="https://img.shields.io/badge/Raspberry_Pi-0b0710?style=for-the-badge&logo=raspberrypi&logoColor=FF3B3B" alt="Raspberry Pi">
  <img src="https://img.shields.io/badge/GitHub_Actions-0b0710?style=for-the-badge&logo=githubactions&logoColor=FF3B3B" alt="GitHub Actions">
</p>
<p>
  <img src="https://img.shields.io/badge/ESP32-0b0710?style=for-the-badge&logo=espressif&logoColor=B266FF" alt="ESP32">
  <img src="https://img.shields.io/badge/C-0b0710?style=for-the-badge&logo=c&logoColor=B266FF" alt="C">
  <img src="https://img.shields.io/badge/Claude-0b0710?style=for-the-badge&logo=claude&logoColor=B266FF" alt="Claude">
  <img src="assets/badges/openclaw.svg" alt="OpenClaw">
</p>

<div align="center">
  <sub>MADE IN COLOGNE · 50°56′29″N 6°57′30″E</sub>
</div>
