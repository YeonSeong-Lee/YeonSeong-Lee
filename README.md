<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:0F2027,50:203A43,100:2C5364&height=200&section=header&text=YeonSeong%20Lee&fontColor=ffffff&fontSize=58&fontAlignY=38&desc=Software%20Engineer&descAlignY=60&descSize=22" width="100%" alt="YeonSeong Lee, Software Engineer" />

[![Typing SVG](https://readme-typing-svg.demolab.com?font=Fira+Code&weight=600&size=24&duration=3200&pause=800&color=36BCF7&center=true&vCenter=true&width=720&lines=Full-Stack+Product+Engineer;42+Seoul+%C2%B7+8-person+team+%E2%86%92+1%2C000%2B+users;AI+Workflow+with+Claude+Code;Build+%C2%B7+Ship+%C2%B7+Operate)](https://git.io/typing-svg)

<a href="https://github.com/YeonSeong-Lee"><img src="https://komarev.com/ghpvc/?username=YeonSeong-Lee&label=Profile%20views&color=0e75b6&style=flat" alt="profile views" /></a>
<a href="https://github.com/YeonSeong-Lee?tab=followers"><img src="https://img.shields.io/github/followers/YeonSeong-Lee?label=Followers&style=social" alt="followers" /></a>

**English** · [한국어](./README.ko.md)

</div>

---

## About Me

Full-stack engineer building operational tools and AI products. I like taking work people repeat every day and turning it into a system, then shipping it, running it, and refining it with real feedback.

- **AI products**: a contract-extraction workflow editor with human review built in ([Solar Canvas](#solar-canvas)), and a solo-built hackathon grand prize winner ([Sseuregi King](#sseuregi-king)).
- **Operations automation**: unattended checkout systems for a library ([Jiphyeonjeon](#jiphyeonjeon)) and shared umbrellas ([OpenUmbrella](#openumbrella)), each run in production for two years.
- **AI tooling for teams**: introduced Claude Code + SuperClaude + Serena to standardize pre-PR impact analysis and review, and documented codebase-specific anti-patterns as shared rules to stop the same class of bug from recurring.

---

## Featured Projects

### Solar Canvas

`Solo` · `Private repository, details on request`

An AI workflow editor that extracts parties, dates, amounts, and clauses from contracts, designed spec-first.

- **Catches wrong answers that score well**: alongside an adjustable confidence slider, arithmetic rules (unit price × quantity = total, 10% VAT, business-registration-number checksum) send suspicious fields to human review regardless of the model's score.
- **Preliminary evaluation** (20 synthetic contracts, live API): detected all 7 injected document errors. Those errors involved 11 fields that the automatic check alone had passed.
- **Editor**: node-based pipeline canvas, execution-monitoring dashboard, and real-time collaboration via Yjs.

![Next.js 16](https://img.shields.io/badge/-Next.js%2016-000?logo=nextdotjs&logoColor=white&style=flat-square)
![TypeScript](https://img.shields.io/badge/-TypeScript-3178C6?logo=typescript&logoColor=white&style=flat-square)
![React Flow](https://img.shields.io/badge/-React%20Flow-FF0072?logo=react&logoColor=white&style=flat-square)
![Yjs](https://img.shields.io/badge/-Yjs-000?style=flat-square)
![Postgres](https://img.shields.io/badge/-Postgres-4169E1?logo=postgresql&logoColor=white&style=flat-square)
![Vitest](https://img.shields.io/badge/-Vitest-6E9F18?logo=vitest&logoColor=white&style=flat-square)

### [Jiphyeonjeon](https://github.com/jiphyeonjeon-42/frontend)

`Full-stack` · `2023–2025` · `8-person team (3 FE / 5 BE)`

42 Seoul's official library checkout, return, and reservation system, serving 1,000+ users. I owned backend (2023–2024), then frontend (2024–2025).

- **Library hours from 6 to 24 a day**: replaced hours tied to librarian staffing (10am–4pm) with an unattended QR + 42 OAuth system. Weekly checkouts rose from 30 to 50 (+67%).
- **Stability**: migrated raw queries to TypeORM and introduced error-handling middleware, then [shared both in talks](#talks--knowledge-sharing).
- **Two years in production**, improved continuously on librarian and patron feedback.

![TypeScript](https://img.shields.io/badge/-TypeScript-3178C6?logo=typescript&logoColor=white&style=flat-square)
![React](https://img.shields.io/badge/-React-61DAFB?logo=react&logoColor=black&style=flat-square)
![Express](https://img.shields.io/badge/-Express-000?logo=express&logoColor=white&style=flat-square)
![MySQL](https://img.shields.io/badge/-MySQL-4479A1?logo=mysql&logoColor=white&style=flat-square)
![Jest](https://img.shields.io/badge/-Jest-C21325?logo=jest&logoColor=white&style=flat-square)
![Docker](https://img.shields.io/badge/-Docker-2496ED?logo=docker&logoColor=white&style=flat-square)
![Swagger](https://img.shields.io/badge/-Swagger-85EA2D?logo=swagger&logoColor=black&style=flat-square)

### [RallyLens](https://github.com/YeonSeong-Lee/rallylens)

`Solo` [![stars](https://img.shields.io/github/stars/YeonSeong-Lee/rallylens?style=flat-square&label=stars)](https://github.com/YeonSeong-Lee/rallylens/stargazers)

A CLI pipeline that automatically analyzes badminton match footage and writes a rally-by-rally report.

- YOLO11-pose estimates player poses, ByteTrack tracks multiple objects, and TrackNetV3 detects the shuttlecock's trajectory.
- A Kalman filter smooths the noise, and an LLM summarizes the results.

![Python](https://img.shields.io/badge/-Python-3776AB?logo=python&logoColor=white&style=flat-square)
![YOLO11-pose](https://img.shields.io/badge/-YOLO11--pose-00FFFF?logo=yolo&logoColor=black&style=flat-square)
![PyTorch](https://img.shields.io/badge/-PyTorch-EE4C2C?logo=pytorch&logoColor=white&style=flat-square)
![OpenCV](https://img.shields.io/badge/-OpenCV-5C3EE8?logo=opencv&logoColor=white&style=flat-square)

### [Sseuregi King](https://github.com/YeonSeong-Lee/sseuregi-king)

[`Live Demo`](https://sseuregi-king.vercel.app) · `Solo` · `Hackathon winner`

A waste-sorting guide for foreign residents. **1st place (grand prize) among 12 finalist teams at the Vibe Coding Hackathon**, built solo in 4 hours.

- **Two-stage Claude API pipeline**: object recognition and instruction generation are separate, so each stage can be verified independently.
- **Extends by adding data**: region-specific disposal rules are mapped by geocode, with four languages (EN, 中, 日, RU) via next-intl.

![Next.js 16](https://img.shields.io/badge/-Next.js%2016-000?logo=nextdotjs&logoColor=white&style=flat-square)
![React 19](https://img.shields.io/badge/-React%2019-61DAFB?logo=react&logoColor=black&style=flat-square)
![TypeScript](https://img.shields.io/badge/-TypeScript-3178C6?logo=typescript&logoColor=white&style=flat-square)
![Tailwind 4](https://img.shields.io/badge/-Tailwind%204-06B6D4?logo=tailwindcss&logoColor=white&style=flat-square)
![Claude API](https://img.shields.io/badge/-Claude%20API-D97757?logo=anthropic&logoColor=white&style=flat-square)

### [OpenUmbrella](https://github.com/YeonSeong-Lee/OpenUmbrella)

`Self-initiated` · `2 years in production` [![stars](https://img.shields.io/github/stars/YeonSeong-Lee/OpenUmbrella?style=flat-square&label=stars)](https://github.com/YeonSeong-Lee/OpenUmbrella/stargazers)

A shared-umbrella service for the 42 Seoul campus, with **1,656 checkouts over two years**.

- Identified the problem of lost umbrellas, pitched it to the Innovation Academy foundation, and secured about ₩1M worth of umbrella sponsorship.
- Built and operated the QR-based unattended checkout/return system.

![Angular](https://img.shields.io/badge/-Angular-DD0031?logo=angular&logoColor=white&style=flat-square)
![TypeScript](https://img.shields.io/badge/-TypeScript-3178C6?logo=typescript&logoColor=white&style=flat-square)
![FastAPI](https://img.shields.io/badge/-FastAPI-009688?logo=fastapi&logoColor=white&style=flat-square)

### Side Projects

- **[Bluebird Workshift Viewer](https://github.com/YeonSeong-Lee/bluebird_workshift_viewer)** — turned a work schedule that social-welfare-facility staff printed and checked on paper into a desktop viewer. Detects Excel changes with chokidar and auto-syncs to Google Drive. Built Oct–Dec 2024 and deployed to 32 staff (12 releases). `Electron` `JavaScript`
- **Codyssey evaluation extension** — a Chrome extension that automates evaluation applications, published on the Chrome Web Store.
- **[seonbi-talk](https://github.com/YeonSeong-Lee/seonbi-talk)** — an MCP server that suggests formal, persuasive KakaoTalk replies for conversations with superiors. `Python`
- **[42 Benefit](https://github.com/42Benefit/benefit)** — a site collecting benefits available to 42 Seoul students.
- **[tiny_render](https://github.com/YeonSeong-Lee/tiny_render)** — a software 3D renderer with no GPU dependency. `C++17` `CMake`
- **[HufsLifeAcademy_app](https://github.com/YeonSeong-Lee/HufsLifeAcademy_app)** — an Android app for an education community. `Java` `Android`
- **[RedKiKi](https://github.com/helloAlgorithms/RedKiKi)** — a Slack bot that manages a daily algorithm-practice study group. `Python` `GitHub Actions`

---

## Open Source & npm

#### npm Packages

- **[korean-random-names-generator](https://www.npmjs.com/package/korean-random-names-generator)** — generates Korean random nicknames like "똑똑한 호랑이" (clever tiger). **40,000+ downloads.**
  <a href="https://www.npmjs.com/package/korean-random-names-generator"><img src="https://img.shields.io/npm/v/korean-random-names-generator?style=flat-square&logo=npm&color=CB3837" alt="korean-random-names-generator version" /></a>
  <a href="https://www.npmjs.com/package/korean-random-names-generator"><img src="https://img.shields.io/npm/dt/korean-random-names-generator?style=flat-square&label=downloads" alt="korean-random-names-generator downloads" /></a>
- **[az-generator](https://www.npmjs.com/package/az-generator)** — generates Korean dad jokes.
  <a href="https://www.npmjs.com/package/az-generator"><img src="https://img.shields.io/npm/v/az-generator?style=flat-square&logo=npm&color=CB3837" alt="az-generator version" /></a>
  <a href="https://www.npmjs.com/package/az-generator"><img src="https://img.shields.io/npm/dt/az-generator?style=flat-square&label=downloads" alt="az-generator downloads" /></a>
- **[@yeonseong/magic-loading](https://www.npmjs.com/package/@yeonseong/magic-loading)** — a loading animation shaped like a fantasy magic circle, generated from input text.
  <a href="https://www.npmjs.com/package/@yeonseong/magic-loading"><img src="https://img.shields.io/npm/v/@yeonseong/magic-loading?style=flat-square&logo=npm&color=CB3837" alt="@yeonseong/magic-loading version" /></a>

#### Merged Contributions

- **[webgpufundamentals](https://github.com/webgpu/webgpufundamentals)** — the [official WebGPU learning resource](https://webgpufundamentals.org)
  - [#285](https://github.com/webgpu/webgpufundamentals/pull/285) Translated the project README into Korean and linked it into the language list
  - [#208](https://github.com/webgpu/webgpufundamentals/pull/208) Fixed awkward Korean phrasing and typos in the multisampling article, and unified technical terminology
  - [#207](https://github.com/webgpu/webgpufundamentals/pull/207) Translated the multisampling article into Korean
- **[playcanvas/editor](https://github.com/playcanvas/editor)** — the PlayCanvas 3D editor
  - [#1694](https://github.com/playcanvas/editor/pull/1694) Added an attribute reference to the texture inspector's Mipmaps field so its tooltip documentation shows up

---

## Talks & Knowledge Sharing

Things I've shared with teams.

| Talk | Topic |
| --- | --- |
| [Migrating from raw queries to TypeORM](https://github.com/YeonSeong-Lee/presentation_material/tree/main/migrate_raw_to_typeorm) | Incrementally moving a production service's raw SQL to TypeORM |
| [Error handling](https://github.com/YeonSeong-Lee/presentation_material/tree/main/error_handling) | A consistent backend error-handling strategy |
| [DB backups](https://github.com/YeonSeong-Lee/presentation_material/tree/main/db_backup) | Designing and operating database backups |
| [Inverse CDF sampling](https://github.com/YeonSeong-Lee/presentation_material/tree/main/inverse_cdf_method) | How to sample from a probability distribution |
| [CSG and HDR](https://github.com/YeonSeong-Lee/presentation_material/tree/main/csg_hdr) | CSG and HDR rendering in computer graphics |

#### Media
- [2024 Innovation Academy showcase conference (INNO-CON)](https://www.youtube.com/live/qcIf8i1QRio?t=2984s)
- [2022 INNO-CON (Platum article)](https://platum.kr/archives/198709)

---

## Tech Stack

#### Languages
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=for-the-badge&logo=typescript&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)
![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![C](https://img.shields.io/badge/C-00599C?style=for-the-badge&logo=c&logoColor=white)
![C++](https://img.shields.io/badge/C%2B%2B-00599C?style=for-the-badge&logo=cplusplus&logoColor=white)

#### Frontend
![React](https://img.shields.io/badge/React-61DAFB?style=for-the-badge&logo=react&logoColor=black)
![Next.js](https://img.shields.io/badge/Next.js-000000?style=for-the-badge&logo=nextdotjs&logoColor=white)
![Angular](https://img.shields.io/badge/Angular-DD0031?style=for-the-badge&logo=angular&logoColor=white)
![TailwindCSS](https://img.shields.io/badge/Tailwind-06B6D4?style=for-the-badge&logo=tailwindcss&logoColor=white)
![Electron](https://img.shields.io/badge/Electron-47848F?style=for-the-badge&logo=electron&logoColor=white)

#### Backend
![Node.js](https://img.shields.io/badge/Node.js-339933?style=for-the-badge&logo=nodedotjs&logoColor=white)
![Express](https://img.shields.io/badge/Express-000000?style=for-the-badge&logo=express&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=for-the-badge&logo=fastapi&logoColor=white)
![MySQL](https://img.shields.io/badge/MySQL-4479A1?style=for-the-badge&logo=mysql&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=for-the-badge&logo=postgresql&logoColor=white)
![Swagger](https://img.shields.io/badge/Swagger-85EA2D?style=for-the-badge&logo=swagger&logoColor=black)

#### AI / Data
![PyTorch](https://img.shields.io/badge/PyTorch-EE4C2C?style=for-the-badge&logo=pytorch&logoColor=white)
![OpenCV](https://img.shields.io/badge/OpenCV-5C3EE8?style=for-the-badge&logo=opencv&logoColor=white)
![YOLO](https://img.shields.io/badge/YOLO-00FFFF?style=for-the-badge&logo=yolo&logoColor=black)
![Claude](https://img.shields.io/badge/Anthropic%20Claude-D97757?style=for-the-badge&logo=anthropic&logoColor=white)

#### DevOps / Tools
![Docker](https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white)
![Git](https://img.shields.io/badge/Git-F05032?style=for-the-badge&logo=git&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub%20Actions-2088FF?style=for-the-badge&logo=githubactions&logoColor=white)

---

## Activity

<div align="center">

<img height="170" src="https://streak-stats.demolab.com/?user=YeonSeong-Lee&theme=tokyonight&hide_border=true" alt="GitHub contribution streak" />

[![Solved.ac profile](http://mazassumnida.wtf/api/v2/generate_badge?boj=dltjddus2)](https://solved.ac/dltjddus2)

[![wakatime](https://wakatime.com/badge/user/2f42ecac-18b3-4aea-9e84-70d3d28d0008.svg)](https://wakatime.com/@2f42ecac-18b3-4aea-9e84-70d3d28d0008)

</div>

---

## Contact

<a href="mailto:yeonseong.dev@gmail.com"><img src="https://img.shields.io/badge/Email-EA4335?style=for-the-badge&logo=gmail&logoColor=white" alt="Email" /></a>
<a href="https://www.youtube.com/@yeonseong42"><img src="https://img.shields.io/badge/YouTube-FF0000?style=for-the-badge&logo=youtube&logoColor=white" alt="YouTube" /></a>

<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:2C5364,50:203A43,100:0F2027&height=120&section=footer" width="100%" alt="" />

</div>
