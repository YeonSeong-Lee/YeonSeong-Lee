<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:0F2027,50:203A43,100:2C5364&height=200&section=header&text=YeonSeong%20Lee&fontColor=ffffff&fontSize=58&fontAlignY=38&desc=Software%20Engineer&descAlignY=60&descSize=22" width="100%" alt="YeonSeong Lee, Software Engineer" />

[![Typing SVG](https://readme-typing-svg.demolab.com?font=Fira+Code&weight=600&size=24&duration=3200&pause=800&color=36BCF7&center=true&vCenter=true&width=720&lines=Full-Stack+Product+Engineer;42+Seoul+%C2%B7+8%EC%9D%B8+%ED%8C%80+%E2%86%92+1%2C000%2B+%EC%82%AC%EC%9A%A9%EC%9E%90;AI+Workflow+with+Claude+Code;Build+%C2%B7+Ship+%C2%B7+Operate)](https://git.io/typing-svg)

<a href="https://github.com/YeonSeong-Lee"><img src="https://komarev.com/ghpvc/?username=YeonSeong-Lee&label=Profile%20views&color=0e75b6&style=flat" alt="profile views" /></a>
<a href="https://github.com/YeonSeong-Lee?tab=followers"><img src="https://img.shields.io/github/followers/YeonSeong-Lee?label=Followers&style=social" alt="followers" /></a>

[English](./README.md) · **한국어**

</div>

---

## About Me

운영 도구와 AI 제품을 만드는 풀스택 엔지니어입니다. 사용자가 매일 반복하던 작업을 시스템으로 옮기고, 직접 만든 제품을 배포·운영하면서 피드백으로 다시 다듬는 흐름을 좋아합니다.

- **AI 제품**: 사람의 검토 단계를 갖춘 계약서 추출 워크플로우 에디터([Solar Canvas](#solar-canvas))와 해커톤 대상을 받은 단독 개발 서비스([쓰레기 킹](#쓰레기-킹))를 만들었습니다.
- **운영 자동화**: 도서관([집현전](#집현전))과 공유우산([OpenUmbrella](#openumbrella)) 무인 대출 시스템을 각각 2년간 실서비스로 운영했습니다.
- **팀의 AI 도구 활용**: Claude Code + SuperClaude + Serena를 팀에 도입해 PR 전 코드 영향도 분석·리뷰를 표준화하고, 코드베이스 고유 안티패턴을 규칙 문서로 공유해 동일 유형 오류의 재발을 막았습니다.

---

## Featured Projects

### Solar Canvas

`Solo` · `비공개 저장소, 상세는 요청 시 공유`

계약서에서 당사자·기간·금액·조항을 추출하는 AI 워크플로우 에디터. 스펙 우선으로 설계했습니다.

- **점수는 높지만 틀린 답을 잡는 구조**: 조정 가능한 신뢰도 슬라이더와 함께, 산술 규칙(단가×수량=총액, 부가세 10%, 사업자번호 체크섬)이 모델 점수와 무관하게 의심 필드를 사람의 검토로 넘깁니다.
- **예비 평가**(합성 계약서 20건, 실 API): 주입한 문서 오류 7건을 모두 검출했습니다. 이 오류들에는 자동 검사만으로는 통과됐던 필드 11개가 걸려 있었습니다.
- **에디터 기능**: 노드 기반 파이프라인 캔버스, 실행 모니터링 대시보드, Yjs 실시간 협업을 갖췄습니다.

![Next.js 16](https://img.shields.io/badge/-Next.js%2016-000?logo=nextdotjs&logoColor=white&style=flat-square)
![TypeScript](https://img.shields.io/badge/-TypeScript-3178C6?logo=typescript&logoColor=white&style=flat-square)
![React Flow](https://img.shields.io/badge/-React%20Flow-FF0072?logo=react&logoColor=white&style=flat-square)
![Yjs](https://img.shields.io/badge/-Yjs-000?style=flat-square)
![Postgres](https://img.shields.io/badge/-Postgres-4169E1?logo=postgresql&logoColor=white&style=flat-square)
![Vitest](https://img.shields.io/badge/-Vitest-6E9F18?logo=vitest&logoColor=white&style=flat-square)

### [집현전](https://github.com/jiphyeonjeon-42/frontend)

`Full-stack` · `2023–2025` · `8인 팀 (FE 3 / BE 5)`

1,000명 이상이 사용한 42서울 공식 도서관 대출·반납·예약 시스템. 백엔드(2023–2024)와 프론트엔드(2024–2025)를 순차적으로 맡았습니다.

- **운영 시간 하루 6시간 → 24시간**: 사서 근무 시간(10–16시)에 묶여 있던 운영을 QR + 42 OAuth 기반 무인 시스템으로 바꿨습니다. 주당 대출은 30권에서 50권으로 늘었습니다(+67%).
- **안정성 개선**: Raw Query를 TypeORM으로 전환하고 에러 핸들링 미들웨어를 도입한 뒤, [두 경험을 발표로 공유](#talks--knowledge-sharing)했습니다.
- **실서비스 2년**: 사서와 이용자 피드백을 반영해 꾸준히 개선했습니다.

![TypeScript](https://img.shields.io/badge/-TypeScript-3178C6?logo=typescript&logoColor=white&style=flat-square)
![React](https://img.shields.io/badge/-React-61DAFB?logo=react&logoColor=black&style=flat-square)
![Express](https://img.shields.io/badge/-Express-000?logo=express&logoColor=white&style=flat-square)
![MySQL](https://img.shields.io/badge/-MySQL-4479A1?logo=mysql&logoColor=white&style=flat-square)
![Jest](https://img.shields.io/badge/-Jest-C21325?logo=jest&logoColor=white&style=flat-square)
![Docker](https://img.shields.io/badge/-Docker-2496ED?logo=docker&logoColor=white&style=flat-square)
![Swagger](https://img.shields.io/badge/-Swagger-85EA2D?logo=swagger&logoColor=black&style=flat-square)

### [RallyLens](https://github.com/YeonSeong-Lee/rallylens)

`Solo` [![stars](https://img.shields.io/github/stars/YeonSeong-Lee/rallylens?style=flat-square&label=stars)](https://github.com/YeonSeong-Lee/rallylens/stargazers)

배드민턴 경기 영상을 자동으로 분석해 랠리 단위 리포트를 만드는 CLI 파이프라인.

- YOLO11-pose로 선수 자세를 추정하고, ByteTrack으로 다중 객체를 추적하며, TrackNetV3로 셔틀콕 궤적을 검출합니다.
- Kalman 필터로 노이즈를 보정하고, LLM으로 분석 결과를 요약합니다.

![Python](https://img.shields.io/badge/-Python-3776AB?logo=python&logoColor=white&style=flat-square)
![YOLO11-pose](https://img.shields.io/badge/-YOLO11--pose-00FFFF?logo=yolo&logoColor=black&style=flat-square)
![PyTorch](https://img.shields.io/badge/-PyTorch-EE4C2C?logo=pytorch&logoColor=white&style=flat-square)
![OpenCV](https://img.shields.io/badge/-OpenCV-5C3EE8?logo=opencv&logoColor=white&style=flat-square)

### [쓰레기 킹](https://github.com/YeonSeong-Lee/sseuregi-king)

[`Live Demo`](https://sseuregi-king.vercel.app) · `Solo` · `해커톤 대상`

외국인을 위한 쓰레기 분리배출 안내 서비스. **Vibe Coding HACKATHON 본선 12팀 중 전체 1위(대상)**, 4시간 단독 개발.

- **2단계 Claude API 파이프라인**: 객체 인식과 안내문 생성을 분리해 단계별로 검증할 수 있습니다.
- **데이터 추가만으로 지역 확장**: 지역별 배출 규칙을 geocode와 매핑했고, next-intl로 4개 국어(EN·中·日·RU)를 지원합니다.

![Next.js 16](https://img.shields.io/badge/-Next.js%2016-000?logo=nextdotjs&logoColor=white&style=flat-square)
![React 19](https://img.shields.io/badge/-React%2019-61DAFB?logo=react&logoColor=black&style=flat-square)
![TypeScript](https://img.shields.io/badge/-TypeScript-3178C6?logo=typescript&logoColor=white&style=flat-square)
![Tailwind 4](https://img.shields.io/badge/-Tailwind%204-06B6D4?logo=tailwindcss&logoColor=white&style=flat-square)
![Claude API](https://img.shields.io/badge/-Claude%20API-D97757?logo=anthropic&logoColor=white&style=flat-square)

### [OpenUmbrella](https://github.com/YeonSeong-Lee/OpenUmbrella)

`자기주도 발굴` · `2년 운영` [![stars](https://img.shields.io/github/stars/YeonSeong-Lee/OpenUmbrella?style=flat-square&label=stars)](https://github.com/YeonSeong-Lee/OpenUmbrella/stargazers)

42서울 캠퍼스 공유우산 서비스. **2년 동안 누적 대출 1,656건**을 기록했습니다.

- 우산 분실 문제를 직접 발견해 이노베이션 아카데미 재단에 제안하고, 100만원 상당의 우산 후원을 유치했습니다.
- QR 기반 무인 대출/반납 시스템을 구축하고 운영했습니다.

![Angular](https://img.shields.io/badge/-Angular-DD0031?logo=angular&logoColor=white&style=flat-square)
![TypeScript](https://img.shields.io/badge/-TypeScript-3178C6?logo=typescript&logoColor=white&style=flat-square)
![FastAPI](https://img.shields.io/badge/-FastAPI-009688?logo=fastapi&logoColor=white&style=flat-square)

### Side Projects

- **[파랑새둥지 근무표 뷰어](https://github.com/YeonSeong-Lee/bluebird_workshift_viewer)** — 사회복지시설 근무자들이 매번 출력해 확인하던 근무표를 데스크톱 뷰어로 자동화. chokidar로 엑셀 파일 변경을 감지해 Google Drive와 자동 동기화. 2024.10–12 개발, 시설 직원 32명에게 배포(릴리스 12개). `Electron` `JavaScript`
- **코디세이 평가 신청 확장** — 평가 신청을 자동화하는 Chrome 확장. Chrome Web Store에 배포.
- **[seonbi-talk](https://github.com/YeonSeong-Lee/seonbi-talk)** — 격식 있는 상대와의 카카오톡 답변을 존댓말+설득 원칙으로 추천하는 MCP 서버. `Python`
- **[42 Benefit](https://github.com/42Benefit/benefit)** — 42서울 교육생들의 혜택을 모아놓은 사이트.
- **[tiny_render](https://github.com/YeonSeong-Lee/tiny_render)** — GPU 없이 만든 소프트웨어 3D 렌더러. `C++17` `CMake`
- **[HufsLifeAcademy_app](https://github.com/YeonSeong-Lee/HufsLifeAcademy_app)** — 교육 커뮤니티 접속 안드로이드 앱. `Java` `Android`
- **[RedKiKi](https://github.com/helloAlgorithms/RedKiKi)** — 매일 알고리즘 문제를 보내주는 스터디 관리 슬랙봇. `Python` `GitHub Actions`

---

## Open Source & npm

#### npm Packages

- **[korean-random-names-generator](https://www.npmjs.com/package/korean-random-names-generator)** — "똑똑한 호랑이"처럼 한국어 랜덤 닉네임을 만들어 주는 패키지. **누적 다운로드 4만 회 이상.**
  <a href="https://www.npmjs.com/package/korean-random-names-generator"><img src="https://img.shields.io/npm/v/korean-random-names-generator?style=flat-square&logo=npm&color=CB3837" alt="korean-random-names-generator version" /></a>
  <a href="https://www.npmjs.com/package/korean-random-names-generator"><img src="https://img.shields.io/npm/dt/korean-random-names-generator?style=flat-square&label=downloads" alt="korean-random-names-generator downloads" /></a>
- **[az-generator](https://www.npmjs.com/package/az-generator)** — 아재개그를 생성해 주는 패키지.
  <a href="https://www.npmjs.com/package/az-generator"><img src="https://img.shields.io/npm/v/az-generator?style=flat-square&logo=npm&color=CB3837" alt="az-generator version" /></a>
  <a href="https://www.npmjs.com/package/az-generator"><img src="https://img.shields.io/npm/dt/az-generator?style=flat-square&label=downloads" alt="az-generator downloads" /></a>
- **[@yeonseong/magic-loading](https://www.npmjs.com/package/@yeonseong/magic-loading)** — 입력한 텍스트로 판타지 마법진 모양의 로딩 애니메이션을 만들어 주는 컴포넌트.
  <a href="https://www.npmjs.com/package/@yeonseong/magic-loading"><img src="https://img.shields.io/npm/v/@yeonseong/magic-loading?style=flat-square&logo=npm&color=CB3837" alt="@yeonseong/magic-loading version" /></a>

#### 머지된 기여

- **[webgpufundamentals](https://github.com/webgpu/webgpufundamentals)** — [WebGPU 공식 학습 자료](https://webgpufundamentals.org)
  - [#285](https://github.com/webgpu/webgpufundamentals/pull/285) 프로젝트 README를 한국어로 번역하고 언어 목록에 연결
  - [#208](https://github.com/webgpu/webgpufundamentals/pull/208) 멀티샘플링 문서의 어색한 한국어 표현·오타 수정 및 기술 용어 통일
  - [#207](https://github.com/webgpu/webgpufundamentals/pull/207) 멀티샘플링 아티클 한국어 번역 추가
- **[playcanvas/editor](https://github.com/playcanvas/editor)** — PlayCanvas 3D 에디터
  - [#1694](https://github.com/playcanvas/editor/pull/1694) 텍스처 인스펙터의 Mipmaps 필드에 attribute reference를 추가해 툴팁 문서가 노출되도록 수정

---

## Talks & Knowledge Sharing

지식공유한 내용들입니다.

| 발표 | 주제 |
| --- | --- |
| [Raw Query에서 TypeORM으로 마이그레이션](https://github.com/YeonSeong-Lee/presentation_material/tree/main/migrate_raw_to_typeorm) | 실서비스의 Raw SQL을 TypeORM으로 점진적으로 옮긴 경험 |
| [에러 핸들링](https://github.com/YeonSeong-Lee/presentation_material/tree/main/error_handling) | 백엔드에서 일관된 에러 처리 전략 |
| [DB 백업](https://github.com/YeonSeong-Lee/presentation_material/tree/main/db_backup) | 데이터베이스 백업 설계와 운영 |
| [역변환 샘플링 (Inverse CDF Method)](https://github.com/YeonSeong-Lee/presentation_material/tree/main/inverse_cdf_method) | 확률분포에서 표본을 뽑는 방법 |
| [CSG와 HDR](https://github.com/YeonSeong-Lee/presentation_material/tree/main/csg_hdr) | 컴퓨터 그래픽스의 CSG와 HDR 렌더링 |

#### Media
- [2024 이노베이션아카데미 성과 공유 컨퍼런스 (INNO-CON)](https://www.youtube.com/live/qcIf8i1QRio?t=2984s)
- [2022 이노콘 (platum 기사)](https://platum.kr/archives/198709)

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

<img height="170" src="https://streak-stats.demolab.com/?user=YeonSeong-Lee&theme=tokyonight&hide_border=true" alt="GitHub 연속 기여 기록" />

[![Solved.ac 프로필](http://mazassumnida.wtf/api/v2/generate_badge?boj=dltjddus2)](https://solved.ac/dltjddus2)

[![wakatime](https://wakatime.com/badge/user/2f42ecac-18b3-4aea-9e84-70d3d28d0008.svg)](https://wakatime.com/@2f42ecac-18b3-4aea-9e84-70d3d28d0008)

</div>

---

## Contact

<a href="mailto:yeonseong.dev@gmail.com"><img src="https://img.shields.io/badge/Email-EA4335?style=for-the-badge&logo=gmail&logoColor=white" alt="Email" /></a>
<a href="https://www.youtube.com/@yeonseong42"><img src="https://img.shields.io/badge/YouTube-FF0000?style=for-the-badge&logo=youtube&logoColor=white" alt="YouTube" /></a>

<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:2C5364,50:203A43,100:0F2027&height=120&section=footer" width="100%" alt="" />

</div>
