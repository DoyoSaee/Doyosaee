<div align= "center">
    <img src="https://capsule-render.vercel.app/api?type=waving&color=gradient&height=180&text=안녕하세요%20오동효%20입니다.&animation=scaleIn&fontColor=000000&fontSize=40" />
    </div>
    <div align="center">
      <h3>제조·물류 웹서비스를 3년간 프론트엔드부터 백엔드까지 만들어온 풀스택 개발자입니다.</h3>
      <p>
        회사 밖에서도 아이디어를 끝까지 배포합니다.<br/>
        직접 구축한 <b>K3s 홈랩</b> 위에 사이드 프로젝트를 올려 운영하고,<br/>
        최근에는 <b>ESP32-CAM + 집 GPU의 로컬 비전 모델</b>로 집중 트래커를 만들어 운영하며, 모델 선택부터 보정까지 <b>직접 라벨한 데이터로 측정</b>해 결정합니다.
      </p>
      <p>
        🌐 <a href="https://www.doyosae.com"><b>포트폴리오</b></a> &nbsp;·&nbsp;
        🪑 <a href="https://dungji.doyosae.com"><b>둥지</b> — 웹 3D 룸플래너</a> &nbsp;·&nbsp;
        📰 <a href="https://devpulse.doyosae.com"><b>DevPulse</b> — AI 뉴스</a> &nbsp;·&nbsp;
        💻 <a href="https://github.com/DoyoSaee/dungji-3d-planner"><b>둥지 소스</b></a>
      </p>
    </div>
    <div style="text-align: left;">
    <h2 style="border-bottom: 1px solid #d8dee4; color: #282d33;"> 📂 Private Repo README </h2>
    </div>

<!-- PROJECTS:START -->
<details>
<summary><h3>📁 DoyoWorld Monorepo</h3></summary>

# DoyoWorld Monorepo

풀사이클 엔지니어링을 지향하는 모노레포입니다. 홈랩 인프라(K3s) 구축부터 웹/모바일 앱 배포까지, 서비스의 전체 라이프사이클을 다루고 있습니다.

**빌드**: Turborepo | **패키지 매니저**: pnpm 9 | **Node**: >= 18

**네이밍**: `세대번호-역할` — **Wing** = 프론트엔드, **Wind** = 백엔드 API, **Wave** = 모바일. 06세대는 역할명(GpuStation / FocusVision)을 그대로 씀. 06-03은 pnpm 워크스페이스 밖의 Python(uv) 앱.

---

## Projects Overview

| # | 프로젝트 | 설명 | 상태 |
|---|----------|------|------|
| 01 | [**FirstWing**](#01-firstwing--프로토타입) | 모노레포 구축 및 초기 PoC | 완료 |
| 02 | [**DevPulse**](#02-devpulse--ai-기술-뉴스-플랫폼) | AI 기반 기술 뉴스 요약 플랫폼 (Web + API + Mobile) | 운영 중 |
| 03 | [**ThirdWing**](#03-thirdwing--판금-업체-mvp) | 레이저 판금 업체 생산관리 MVP (Web + API) | 실험 |
| 04 | [**ForthWing**](#04-forthwing--멀티-벤더-이커머스) | 멀티 벤더 이커머스 마켓플레이스 (Web + API) | 운영 중(주문·결제 테스트모드) |
| 05 | [**FifthWing**](#05-fifthwing--웹-3d-인테리어-룸플래너-둥지) | 웹 3D 인테리어 룸플래너 "둥지" (Web + API) | 운영 중 |
| 06 | [**GpuStation · 집중 트래커**](#06-gpustation--집중-트래커) | 원격 GPU PC 제어·모니터링 대시보드 + ESP32-CAM·로컬 VLM 집중 모니터 (Web + API + Python) | 운영 중 |
| 07 | [**SeventhWing**](#07-seventhwing--판금-공장-한-줄-mes) | 주문부터 완료까지 따라가는 판금 MES와 3D 공장 (Web) | 로컬 실행 |

---

## 01. FirstWing — 프로토타입

> 모노레포 환경 구축 및 Next.js 초기 개념 검증(PoC)

| App | 설명 | 기술 스택 |
|-----|------|-----------|
| [**FirstWing**](./apps/01-FirstWing) | 프로토타입 웹앱 | Next.js 14, React 18, TailwindCSS, ApexCharts |

<p align="center">
  <img src="projects/images/DoyoWorld/firstwing.png" alt="FirstWing" width="200">
</p>

Turborepo + pnpm 워크스페이스 기반 모노레포의 첫 번째 앱으로, TailAdmin 템플릿을 활용한 대시보드 프로토타입입니다.

---

## 02. DevPulse — AI 기술 뉴스 플랫폼

> n8n + Gemini AI로 RSS 뉴스를 자동 수집/요약하여 모바일에서 제공하는 플랫폼

<p align="center">
  <img src="projects/images/DoyoWorld/devpulse.png" alt="DevPulse App" width="50%">
  <br>
  <em>DevPulse 모바일 화면</em>
</p>

| App | 설명 | 기술 스택 |
|-----|------|-----------|
| [**SecondWing**](./apps/02-01-SecondWing) | 프론트엔드 (PWA) | Next.js 16, Tailwind, Shadcn UI, Apollo Client, GraphQL |
| [**SecondWind**](./apps/02-02-SecondWind) | 백엔드 API | NestJS 11, GraphQL (Apollo), Prisma, PostgreSQL |
| [**SecondWave**](./apps/02-03-SecondWave) | 모바일 하이브리드 앱 | Expo 54, React Native, WebView Bridge |

**핵심 기능**:
- n8n 워크플로우: RSS 수집 → 중복 필터 → 본문 추출 → Gemini AI 3줄 요약 → DB 저장
- Mobile-First PWA + 무한 스크롤 뉴스 피드
- Expo + WebView 하이브리드 앱 (Play Store 배포 완료)
- Web↔Native Bridge 양방향 통신 (햅틱, 푸시 알림)

<p align="center">
  <img src="projects/images/DoyoWorld/devpulsen8n.png" alt="n8n Workflow" width="100%">
  <br>
  <em>n8n 자동화 파이프라인</em>
</p>

---

## 03. ThirdWing — 판금 업체 MVP

> 레이저 판금 업체 PM으로서 레거시 대신 빠르게 구현한 생산관리 MVP

| App | 설명 | 기술 스택 |
|-----|------|-----------|
| [**ThirdWing**](./apps/03-01-ThirdWing) | 프론트엔드 | Next.js 14, Radix UI, React Query, Axios, Lucide |
| [**ThirdWind**](./apps/03-02-ThirdWind) | 백엔드 API | NestJS 11, GraphQL (Apollo), Prisma, PostgreSQL |

레이저 판금 업체에서 PM 역할을 수행하며, 레거시 소스 대신 Radix UI + React Query 조합으로 빠르게 MVP를 구현한 프로젝트입니다.

---

## 04. ForthWing — 멀티 벤더 이커머스

> 멀티 벤더 마켓플레이스 — 주문·카카오페이(테스트) 결제까지 한 바퀴 · 🔗 [mall.doyosae.com](https://mall.doyosae.com)

| App | 설명 | 기술 스택 |
|-----|------|-----------|
| [**ForthWing**](./apps/04-01-ForthWing) | 프론트엔드 (이커머스 웹) | Next.js 16, TailwindCSS, NextAuth, React Query, Zustand |
| [**ForthWind**](./apps/04-02-ForthWind) | 백엔드 API | NestJS 11, Prisma, PostgreSQL, JWT, MinIO, AWS SES |

### 공개 페이지 (비회원)

<p align="center">
  <img src="projects/images/DoyoWorld/forthwing/00.비회원 메인화면.png" alt="도요몰 랜딩" width="80%">
  <br>
  <em>도요몰 랜딩 — 인기 상품 캐러셀 + 카테고리 바로가기 + 신상품 인피니티 스크롤</em>
</p>

<p align="center">
  <img src="projects/images/DoyoWorld/forthwing/01.비회원 메인에서 권한메뉴접근시.png" alt="로그인 프롬프트" width="80%">
  <br>
  <em>비회원이 보호 메뉴 접근 시 로그인 오버레이 (이메일 + Google OAuth)</em>
</p>

### 인증 시스템

<p align="center">
  <img src="projects/images/DoyoWorld/forthwing/02.일반로그인화면.png" alt="로그인" width="45%">
  <img src="projects/images/DoyoWorld/forthwing/03.일반회원가입.png" alt="회원가입" width="45%">
  <br>
  <em>로그인 / 일반 회원가입</em>
</p>

### 벤더(사업자) 승인 가입 플로우

<p align="center">
  <img src="projects/images/DoyoWorld/forthwing/04-1.사업자회원가입요청.png" alt="사업자 가입 신청" width="45%">
  <img src="projects/images/DoyoWorld/forthwing/04-2.사업자회원가입요청 확인.png" alt="사업자 가입 접수" width="45%">
  <br>
  <em>사업자 가입 신청 → 접수 확인</em>
</p>

<p align="center">
  <img src="projects/images/DoyoWorld/forthwing/05-0.AWS ses 이메일.png" alt="AWS SES 이메일" width="60%">
  <br>
  <em>관리자 승인 후 AWS SES로 가입 링크 이메일 발송</em>
</p>

### 관리자 패널

<p align="center">
  <img src="projects/images/DoyoWorld/forthwing/05-1.관리자 신청관리메뉴.png" alt="관리자 벤더 신청 관리" width="80%">
  <br>
  <em>사업자 가입 신청 관리 — 승인/거절/기한연장/재송신</em>
</p>

<p align="center">
  <img src="projects/images/DoyoWorld/forthwing/06.관리자 카테고리.png" alt="카테고리 관리" width="80%">
  <br>
  <em>카테고리 관리 — 대분류/소분류 트리 구조 CRUD</em>
</p>

<p align="center">
  <img src="projects/images/DoyoWorld/forthwing/08.관리자 메뉴권한관리.png" alt="메뉴 권한 관리" width="80%">
  <br>
  <em>역할별 메뉴 권한 관리 (관리자/판매자/고객)</em>
</p>

### 벤더(판매자) 상품 관리

<p align="center">
  <img src="projects/images/DoyoWorld/forthwing/09.기업 상품등록.png" alt="상품 등록" width="45%">
  <img src="projects/images/DoyoWorld/forthwing/11.기업 상품수정.png" alt="상품 수정" width="45%">
  <br>
  <em>상품 등록 / 수정 — 카테고리 선택, 할인 설정, MinIO 이미지 업로드</em>
</p>

<p align="center">
  <img src="projects/images/DoyoWorld/forthwing/10.기업 내상품.png" alt="내 상품 목록" width="80%">
  <br>
  <em>내 상품 목록 — 상태 필터 (판매중/비활성/품절/단종) + 검색</em>
</p>

**구현 현황**:

| Phase | 기능 | 상태 |
|-------|------|------|
| Phase 1 | 인증 (NextAuth JWT), 벤더 승인 가입 (AWS SES), 동적 메뉴 시스템 | 완료 |
| Phase 2 | 카테고리 관리, 상품 CRUD, MinIO 이미지 업로드, 공개 페이지 (랜딩/목록/상세) | 완료 |
| Phase 3 | 장바구니(벤더별 묶음), 배송지(우편번호 검색), 주문, 카카오페이 테스트 결제, 주문 내역/취소, 벤더 주문 관리 | 완료 |
| Phase 4+ | 쿠폰, 포인트, 리뷰/문의, FCM 알림, 정산, 생산 관리 | 스코프 아웃 |

---

## 05. FifthWing — 웹 3D 인테리어 룸플래너 (둥지)

> 브라우저에서 방을 직접 그려 3D 집으로 세우고 가구를 배치하는 룸플래너 · 🔗 [dungji.doyosae.com](https://dungji.doyosae.com)

| App | 설명 | 기술 스택 |
|-----|------|-----------|
| [**FifthWing**](./apps/05-01-FifthWing) | 프론트엔드 (3D 룸플래너) | Next.js, React 19, React Three Fiber, drei, three.js, Zustand |
| [**FifthWind**](./apps/05-02-FifthWind) | 백엔드 API (방 저장/공유·모델 재호스팅) | NestJS, code-first GraphQL, Prisma, PostgreSQL, MinIO |

<p align="center">
  <img src="projects/images/DoyoWorld/fifthwing/dungji1.png" alt="둥지 랜딩" width="80%">
  <br>
  <em>둥지 — 방을 3D로 꾸미는 룸플래너 랜딩</em>
</p>

<p align="center">
  <img src="projects/images/DoyoWorld/fifthwing/dungji2.png" alt="방 조립 에디터" width="80%">
  <br>
  <em>방 조립 에디터 — 사각형 방 + 자유 선을 혼용해 하나의 집으로 결합(면적·높이 실시간)</em>
</p>

<p align="center">
  <img src="projects/images/DoyoWorld/fifthwing/dungji3.png" alt="가구 찾기(Poly Pizza 공유 카탈로그)" width="45%">
  <img src="projects/images/DoyoWorld/fifthwing/dungji4.png" alt="탑다운 배치 뷰" width="45%">
  <br>
  <em>가구 찾기(Poly Pizza 공유 카탈로그) / 탑다운 배치 뷰</em>
</p>

<p align="center">
  <img src="projects/images/DoyoWorld/fifthwing/dungji5.png" alt="방 내부 3D 편집" width="45%">
  <img src="projects/images/DoyoWorld/fifthwing/dungji6.png" alt="저장된 방 갤러리" width="45%">
  <br>
  <em>방 내부 3D 편집 / 저장된 방 갤러리</em>
</p>

**핵심 기능 / 기술 하이라이트** — 상세: [케이스 스터디](./docs/dungji-case-study.md)
- **방 조립 에디터** — 사각형 방과 자유 선을 **혼용**해 하나의 집으로 결합(polygon-clipping 정확 합집합, 대각선 보존). 평면도에서 선 그어 **벽/칸막이** 세우기 + 벽·바닥 **재질(색)**.
- **폴리곤 방 클램프 알고리즘**(`clampFootprint`, 직접 구현) — 선분 거리 + 폴리곤 와인딩 기반 안쪽 법선 OBB 클램프로 **오목 방에서도** 가구가 벽을 안 뚫고 딱 붙음.
- **공유 glTF 카탈로그** — Poly Pizza 검색을 백엔드로 프록시(키 은닉)하고, 담은 모델의 glb·썸네일을 자체 **MinIO에 재호스팅 + DB 등록** → 모든 사용자가 공유, 외부 API 사용 최소화.
- **3D 상호작용** — 이벤트 레이 배치·드래그, 비례 리사이즈·자유 배치·고도(공중/매립), drei `<Html>` 플로팅 인스펙터, **모바일 터치(포인터 이벤트)** 지원.
- **로그인리스 소유권** — editToken(sha256 해시·timing-safe)으로 회원가입 없이 저장 + 공유 링크(`/s/slug`, 편집/읽기전용 분기). 핵심 로직 TDD.
- **풀스택·셀프호스팅** — NestJS code-first GraphQL + Prisma + PostgreSQL + MinIO, 홈랩 k3s + Cloudflare 터널 + GitHub Actions CI/CD.

---

## 06. GpuStation · 집중 트래커

> 원격지 GPU PC(RTX 3060)를 전원(ESP32 릴레이·MQTT)부터 서비스·지표까지 한 화면에서 다루는 대시보드, 그 위에 올린 **ESP32-CAM + 로컬 비전 모델(Ollama Qwen2.5-VL 3B)** 집중 모니터. 대시보드 `gpu.doyosae.com`(Cloudflare Access 뒤) · 상세: [케이스 스터디](./docs/focus-tracker-case-study.md) · [측정 기록](./docs/focus-tracker-eval.md)

| App | 설명 | 기술 스택 |
|-----|------|-----------|
| [**GpuStationFrontend**](./apps/06-01-GpuStationFrontend) | 대시보드 (상태·전원·종료 예약·24h 지표·집중 시계판·카메라 관리) | Next.js, React, SVG/Canvas |
| [**GpuStationBackend**](./apps/06-02-GpuStationBackend) | 중계 API (MQTT ↔ 익산 에이전트·Tasmota 릴레이, 06-03 프록시) | NestJS, MQTT(Mosquitto), WebSocket |
| [**FocusVisionBackend**](./apps/06-03-FocusVisionBackend) | 카메라 수신·추론 워커·저장 + ESP32-CAM 펌웨어 | Python(uv), LangGraph, Ollama, SQLite, Arduino C++ |

<p align="center">
  <img src="projects/images/DoyoWorld/focus/01-gpustation-main-metrics.png" alt="GpuStation 메인" width="45%">
  <img src="projects/images/DoyoWorld/focus/02-dial-log-open.png" alt="집중 시계판" width="45%">
  <br>
  <em>GpuStation 메인(상태·전원·종료 예약·최근 24시간 GPU 지표) / 집중 시계판(오전·오후, 지금 상태, 합계, 확인 기록)</em>
</p>

<p align="center">
  <img src="projects/images/DoyoWorld/focus/03-camera-page-live.png" alt="카메라 관리" width="45%">
  <img src="projects/images/DoyoWorld/focus/04-esp32-cam-hardware.jpg" alt="ESP32-CAM" width="45%">
  <br>
  <em>카메라 관리(1초 실화면·wifi 원격 등록·명령) / ESP32-CAM 실물</em>
</p>

**핵심 기능 / 기술 하이라이트**
- **측정으로 모델 결정** — 직접 라벨한 99장으로 클라우드(Claude Haiku)와 로컬(Qwen2.5-VL 3B/7B)·프롬프트 3종을 정밀도·재현율·지연·비용 한 표로 비교. 3B + 짧은 프롬프트가 로컬 중 최고(정밀도 1.0·재현율 0.86·2.2초/장·VRAM 4GB), 사진 반출 없음·비용 0을 이유로 로컬 선택.
- **운영 데이터로 찾은 결함과 보정** — 설명문엔 "폰 사용"이라 쓰면서 불리언은 false인 프레임 20% → 설명문 규칙으로 되살려 재현율 0.86 → 1.00(정밀도 0.97). 한 장에 끊기던 판정은 30초 공백 허용 세션 + 1프레임 스무딩으로.
- **1초 실화면 / 10초 추론 분리** — 카메라는 1초마다 keep-alive로 푸시(최신 프레임만 메모리), 서버는 10초에 한 장만 저장·추론. 하루 8,640장을 비용 0으로 판정.
- **전원만 꽂으면 되는 카메라** — 아는 wifi 없으면 캡티브 포털, 서버 응답에 명령을 실어 돌려주는 피기백으로 wifi 등록·재시작 원격 제어, 하드웨어/소프트웨어 워치독.
- **네트워크 경계** — 카메라 수신만 토큰 헤더로 공개, 로컬 LLM은 Cloudflare Tunnel + Access 서비스 토큰, 대시보드는 Access 로그인. 익산 PC는 SSH 대신 MQTT 에이전트로 제어(전원 OFF/ON·서비스 토글·N분 뒤 종료 예약/취소·GPU 지표 1분 단위 시계열).

---

## 07. SeventhWing — 판금 공장 한 줄 MES

> 주문이 들어오면 철판에 부품을 배치하고, 작업지시를 만들어, 절단·절곡·용접을 거쳐 완료까지 따라가는 판금 MES. 가상 데이터로 만들었고 로컬에서만 실행합니다. 상세: [기획서](./docs/seventh-sheet-matching-plan.md)

| App | 설명 | 기술 스택 |
|-----|------|-----------|
| [**SeventhWing**](./apps/07-01-SeventhWing) | 주문·배치, 현장 작업, 3D 공장 (화면과 서버를 한 앱에) | Next.js 15, Prisma, PostgreSQL, React Three Fiber |

<p align="center">
  <img src="projects/images/DoyoWorld/seventh/01-nesting.png" alt="철판 배치" width="45%">
  <img src="projects/images/DoyoWorld/seventh/02-factory-3d.png" alt="3D 공장" width="45%">
  <br>
  <em>여러 주문이 섞인 철판 배치 / 작업 기록을 재생하는 3D 공장</em>
</p>

**핵심 기능 / 기술 하이라이트**
- **주문을 잃지 않는 철판 배치** — 재질·두께가 같은 부품을 여러 주문에서 모아 배치하고, 부품마다 주문번호가 끝까지 따라갑니다. 부품은 감싸는 네모로 계산하는 간이 배치입니다.
- **기록에서 계산하는 상태** — 시작·완료·불량을 기록으로만 쌓고 진행률, 대기 수량, 다시 만들 수량을 거기서 계산합니다. 앞 공정의 양품 수량만큼만 다음 공정을 시작할 수 있습니다.
- **같은 기록을 재생하는 3D** — 3D의 공정별 부품 수가 작업 화면의 수량과 모든 시점에서 같은지 테스트합니다. 놓인 자리와 이동은 연출입니다.
- **동시 작업 방지** — 두 화면에서 같은 철판을 동시에 시작해도 하나만 기록됩니다.

---

## Shared Packages

| 패키지 | 설명 |
|--------|------|
| [**@repo/eslint-config**](./packages/eslint-config) | 공유 ESLint 설정 (base, next-js, react-internal) |
| [**@repo/typescript-config**](./packages/typescript-config) | 공유 TypeScript 기본 설정 |
| [**@repo/ui**](./packages/ui) | 공유 React UI 컴포넌트 라이브러리 |

---

## Infrastructure

### Home Lab Server (MiniPC)

| 항목 | 사양 |
|------|------|
| CPU | AMD Ryzen 5 6600H (6C/12T, 3.3~4.5GHz) |
| RAM | 24GB DDR5 4800 |
| SSD | 512GB NVMe PCIe 4.0 |
| OS | Ubuntu 24.04 + K3s |
| 원격 접속 | RustDesk |

### K3s 서비스 현황 (2026-11 기준)

| 서비스 | 서브도메인 | 설명 |
|--------|-----------|------|
| FirstWing | `firstwing.doyosae.com` | 프로토타입 (Next.js) |
| DevPulse Web / API | `devpulse.doyosae.com` / `api-devpulse.doyosae.com` | 뉴스 웹앱 (Next.js PWA) / GraphQL API |
| 둥지 Web / API | `dungji.doyosae.com` / `api-dungji.doyosae.com` | 웹 3D 룸플래너 / GraphQL API |
| 도요몰 Web / API | `mall.doyosae.com` / `api-mall.doyosae.com` | 멀티 벤더 이커머스 / REST API |
| GpuStation Web / API | `gpu.doyosae.com` / `api-gpu.doyosae.com` | 원격 GPU 대시보드 (Cloudflare Access) |
| 집중 트래커 수신 | `focus-ingest.doyosae.com` | ESP32-CAM 프레임 수신 (토큰 인증, 추론 워커 동거) |
| Mosquitto | `mqtt.doyosae.com` | MQTT 브로커 (TLS, 익산 ESP32·에이전트) |
| MinIO S3 / Console | `s3.doyosae.com` / `s3-admin.doyosae.com` | 오브젝트 스토리지 (둥지 모델·썸네일, 도요몰 이미지) |
| n8n | `n8n.doyosae.com` | 자동화 워크플로우 (DevPulse 수집) |
| PostgreSQL | — (내부) | 앱 공용 데이터베이스 |
| Portainer | — (내부) | 컨테이너 관리 |

**네트워크**: Cloudflare Tunnel (포트포워딩 없이 HTTPS 외부 접속)
**도메인**: `doyosae.com` (가비아 구매 → Cloudflare 이관)
**CI/CD**: GitHub Actions + Self-hosted Runner + GHCR

---

## Monorepo Structure

```
DoyoWorld/
├── apps/
│   ├── 01-FirstWing/          # 프로토타입 (Next.js 14)
│   ├── 02-01-SecondWing/      # DevPulse Web (Next.js 16 + GraphQL)
│   ├── 02-02-SecondWind/      # DevPulse API (NestJS + GraphQL)
│   ├── 02-03-SecondWave/      # DevPulse Mobile (Expo + WebView)
│   ├── 03-01-ThirdWing/       # 판금 생산관리 MVP Web (Next.js 14 + Radix UI)
│   ├── 03-02-ThirdWind/       # 판금 생산관리 MVP API (NestJS + GraphQL)
│   ├── 04-01-ForthWing/       # 이커머스 Web (Next.js 16 + TailAdmin)
│   ├── 04-02-ForthWind/       # 이커머스 API (NestJS + REST + Prisma)
│   ├── 05-01-FifthWing/       # 3D 룸플래너 "둥지" Web (Next.js + React Three Fiber)
│   ├── 05-02-FifthWind/       # 3D 룸플래너 API (NestJS + Prisma)
│   ├── 06-01-GpuStationFrontend/  # 원격 GPU 대시보드 + 집중 시계판 (Next.js)
│   ├── 06-02-GpuStationBackend/   # MQTT 중계 API + 익산 에이전트 (NestJS, Python)
│   ├── 06-03-FocusVisionBackend/  # 카메라 수신·로컬 VLM 추론·저장 + ESP32-CAM 펌웨어 (Python uv)
│   └── 07-01-SeventhWing/     # 판금 공장 한 줄 MES + 3D 공장 (Next.js + Prisma + React Three Fiber)
├── packages/
│   ├── eslint-config/         # 공유 ESLint 설정
│   ├── typescript-config/     # 공유 TypeScript 설정
│   └── ui/                    # 공유 UI 컴포넌트 라이브러리
├── turbo.json                 # Turborepo 빌드 파이프라인
└── pnpm-workspace.yaml        # pnpm 워크스페이스 정의
```

---

## Getting Started

```bash
# 의존성 설치
pnpm install

# 개별 앱 개발 서버
pnpm --filter first-wing dev     # 01 FirstWing
pnpm --filter second-wing dev    # 02 DevPulse Web
pnpm --filter second-wind dev    # 02 DevPulse API
pnpm --filter third-wing dev     # 03 ThirdWing
pnpm --filter forth-wing dev     # 04 ForthWing (이커머스)
pnpm --filter forth-wind dev     # 04 ForthWind (이커머스 API)
pnpm --filter fifth-wing dev     # 05 FifthWing (둥지 3D 룸플래너)
pnpm --filter fifth-wind dev     # 05 FifthWind (둥지 API)
pnpm --filter gpustation-frontend dev  # 06 GpuStation 대시보드
pnpm --filter gpustation-backend dev   # 06 GpuStation API
pnpm seventh                     # 07 SeventhWing (Docker 필요, http://localhost:3007)

# 06-03 FocusVisionBackend (Python, pnpm 밖)
cd apps/06-03-FocusVisionBackend && uv sync && uv run pytest

# 전체 빌드
pnpm build
```

---

## Tech Stack

| 영역 | 기술 |
|------|------|
| Frontend | Next.js 14~16, React 18~19, TailwindCSS, Shadcn UI, Radix UI |
| 3D | React Three Fiber, drei, three.js |
| State | Zustand, React Query (TanStack), Apollo Client |
| Backend | NestJS 11, GraphQL (Apollo Server), REST, Prisma 5 |
| Auth | NextAuth v5, JWT, Passport.js, AWS SES |
| Database | PostgreSQL 16, SQLite (집중 트래커 판정·GPU 지표) |
| Storage | MinIO (S3 호환, Self-hosted) |
| Mobile | Expo 54, React Native, WebView Bridge |
| Infra | K3s, Docker, Cloudflare Tunnel, GitHub Actions |
| AI/자동화 | Gemini AI, n8n 워크플로우, Ollama Qwen2.5-VL(로컬 VLM), LangGraph, Claude Haiku(eval 베이스라인) |
| IoT | ESP32-CAM(Arduino C++), ESP32 릴레이(Tasmota), MQTT(Mosquitto) |
| CI/CD | GitHub Actions, Self-hosted Runner, GHCR |
| Dev Tools | Turborepo, pnpm 9, RustDesk, Claude Code |

</details>

<details>
<summary><h3>📁 ProjectNarae (나래)</h3></summary>

# ProjectNarae (나래)

새가 되어 하늘을 활강하며 실제 지역을 탐험하는 크로스플랫폼 앱.

![gameplay](projects/images/ProjectNarae/스크린샷%202026-02-19%20오전%2012.11.01.png)

실제 위성 사진과 고도 데이터를 불러와 3D 지형을 렌더링하고, 플레이어는 새의 시점으로 자유롭게 날아다닌다.
PC와 모바일 모두 지원한다.

---

## 핵심 기능

- 실제 위성 사진 기반 3D 지형 (ESRI / V-World / OpenStreetMap / Cesium Google Maps 3D Tiles)
- AWS Terrarium 고도 데이터로 실제 지형 높낮이 반영
- 새 주변만 자동 로딩/언로딩하는 청크 스트리밍
- 캐주얼한 비행 조작 (자동 전진 + 방향 + 고도 조작)
- Living Birds 에셋으로 리얼한 새 애니메이션

---

## 기술 스택

| 항목        | 사용 기술                                                                             |
| ----------- | ------------------------------------------------------------------------------------- |
| 엔진        | Unity 6                                                                               |
| 렌더링      | URP (Universal Render Pipeline)                                                       |
| 입력        | Unity Input System (크로스플랫폼)                                                     |
| 카메라      | Cinemachine 3.x (Third Person Follow)                                                 |
| 지도 시스템 | 기존 타일 (ESRI/OSM/V-World) + Cesium for Unity (Google Maps Photorealistic 3D Tiles) |
| 고도 데이터 | AWS Terrarium / Cesium World Terrain                                                  |
| 플랫폼      | PC (Windows/Mac) + 모바일 (Android/iOS)                                               |

---

## 조작법

### PC

| 키         | 동작                  |
| ---------- | --------------------- |
| W / S      | 피치 (위/아래 기울기) |
| A / D      | 좌우 회전             |
| Q (꾹)     | 고도 상승             |
| E (꾹)     | 고도 하강             |
| Shift (꾹) | 가속                  |
| C (꾹)     | 감속                  |
| 마우스     | 카메라 시점 조작      |

### 모바일

| 입력                 | 동작      |
| -------------------- | --------- |
| 가상 조이스틱 (왼쪽) | 방향 조작 |
| 부스트 버튼 (오른쪽) | 가속      |

---

## 비행 파라미터

| 파라미터       | 기본값 | 설명                         |
| -------------- | ------ | ---------------------------- |
| 기본 속도      | 15     | 활강 시 전진 속도            |
| 최저 속도      | 2.5    | 감속 한계                    |
| 최고 속도      | 80     | 가속 한계                    |
| 고도 조작 속도 | 20     | Q/E 고도 변경 속도           |
| 회전 속도      | 90°/s  | 좌우 회전 속도               |
| 뱅킹 각도      | 35°    | 회전 시 기울어지는 최대 각도 |
| 최소 고도      | 5      | 지면 근접 제한               |
| 최대 고도      | 200    | 상승 제한                    |

비행 파라미터는 `BirdModel` (ScriptableObject)로 관리하여 런타임 없이 튜닝 가능.

---

## 지도 시스템

### 타일 소스 (Inspector에서 전환 가능)

| 소스                      | 특징                     | API 키               |
| ------------------------- | ------------------------ | -------------------- |
| **ESRI Satellite** (기본) | 위성 사진                | 불필요               |
| OpenStreetMap             | 도로/건물 지도           | 불필요               |
| V-World                   | 한국 정부 위성 사진      | 필요                 |
| **Cesium for Unity**      | Google Maps 3D 타일 지원 | Cesium ion 토큰 필요 |

### 고도 데이터

AWS S3에서 무료 제공하는 Terrarium 고도 타일을 사용하여 실제 지형의 높낮이를 3D로 반영한다. API 키 불필요.
고도 스케일은 수평 압축 비율(TileWorldSize / 실제 타일 크기)에 맞춰 자동 보정된다.

### 지도 품질 파라미터

| 파라미터    | 기본값 | 설명                                         |
| ----------- | ------ | -------------------------------------------- |
| 줌 레벨     | 17     | 타일 해상도 (높을수록 선명, 타일 수 증가)    |
| 로딩 반경   | 7      | 플레이어 중심 로딩 타일 수 (15x15 = 225타일) |
| 언로딩 반경 | 10     | 이 밖의 타일은 메모리에서 제거               |
| 메시 해상도 | 32     | 타일당 지형 메시 버텍스 (32x32)              |
| 고도 과장   | 1.0    | 1 = 실제 비율, 높이면 지형 과장              |

---

## 개발 로드맵

### Phase 1 - 기본 비행 시스템 ✅

- [x] BirdInputHandler / BirdModel / BirdController 구현
- [x] Cinemachine 3인칭 카메라
- [x] 가속/감속, 고도 조작

### Phase 2 - 프로토타입 환경 ✅

- [x] Living Birds 에셋 연동
- [x] Simple Nature Pack 자연 환경 생성
- [x] 비행 파라미터 튜닝

### Phase 3 - 지도 연동 ✅

- [x] 위경도 ↔ 타일좌표 ↔ Unity좌표 변환
- [x] 위성 타일 로딩 (ESRI / OSM / V-World)
- [x] AWS Terrarium 고도 데이터 연동
- [x] 청크 기반 스트리밍 (새 주변만 로딩)
- [x] 실제 비율 고도 스케일 자동 보정 (수평 압축 비율 연동)
- [x] 지형 위 자동 스폰 (첫 타일 고도 기준)

### Phase 3.5 - 지도 해상도 개선 ✅

- [x] 줌 레벨 15→17 (타일 해상도 4배 향상, ~1m/px)
- [x] 타일 텍스처 품질: 밉맵 생성, Trilinear 필터, 이방성 필터링(x8)
- [x] 스트리밍 반경 확대 (loadRadius 7, unloadRadius 10)

### Phase 4 - 모바일/UI 최적화

- [x] 화면 조작 UI (OnScreenControls) — 터치/클릭 버튼 + 키보드 연동
- [ ] 모바일 품질 설정 적용
- [ ] 성능 프로파일링 및 최적화

### Phase 5 - 컨텐츠 확장 및 추가 연동

- [x] Cesium for Unity 연동 (Google Photorealistic 3D Tiles)
- [ ] 미니맵 HUD 시스템
- [ ] 건물 데이터 로딩 및 렌더링
- [ ] 게임 컨텐츠 방향 결정

</details>

<details>
<summary><h3>📁 Portfolio</h3></summary>

# Portfolio

Next.js 기반 이력서 & 포트폴리오 웹사이트입니다.

포트폴리오 - (https://www.doyosae.com/)</br>
깃허브 - (https://github.com/DoyoSaee)</br>
링크드인- (https://www.linkedin.com/in/doyosae)</br>

</details>

<p align="right"><sub>🔄 프라이빗 레포에서 GitHub Actions로 자동 동기화됨</sub></p>
<!-- PROJECTS:END -->

<div style="text-align: left;">
    <h2 style="border-bottom: 1px solid #d8dee4; color: #282d33;"> 🛠️ Tech Stacks </h2> <br>
    <div style="margin: ; text-align: left;" "text-align: left;">
          <img src="https://img.shields.io/badge/TypeScript-3178C6?style=for-the-badge&logo=TypeScript&logoColor=white">
          <img src="https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=JavaScript&logoColor=black">
          <img src="https://img.shields.io/badge/Java-007396?style=for-the-badge&logo=OpenJDK&logoColor=white">
          <img src="https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=Python&logoColor=white">
          <br/><img src="https://img.shields.io/badge/React-61DAFB?style=for-the-badge&logo=React&logoColor=black">
          <img src="https://img.shields.io/badge/Next.js-000000?style=for-the-badge&logo=nextdotjs&logoColor=white">
          <img src="https://img.shields.io/badge/TailwindCSS-06B6D4?style=for-the-badge&logo=TailwindCSS&logoColor=white">
          <img src="https://img.shields.io/badge/Zustand-443E38?style=for-the-badge&logo=redux&logoColor=white">
          <br/><img src="https://img.shields.io/badge/Node.js-339933?style=for-the-badge&logo=nodedotjs&logoColor=white">
          <img src="https://img.shields.io/badge/NestJS-E0234E?style=for-the-badge&logo=NestJS&logoColor=white">
          <img src="https://img.shields.io/badge/GraphQL-E10098?style=for-the-badge&logo=GraphQL&logoColor=white">
          <img src="https://img.shields.io/badge/Prisma-2D3748?style=for-the-badge&logo=Prisma&logoColor=white">
          <br/><img src="https://img.shields.io/badge/PostgreSQL-4169E1?style=for-the-badge&logo=PostgreSQL&logoColor=white">
          <img src="https://img.shields.io/badge/Redis-DC382D?style=for-the-badge&logo=Redis&logoColor=white">
          <img src="https://img.shields.io/badge/MongoDB-47A248?style=for-the-badge&logo=MongoDB&logoColor=white">
          <img src="https://img.shields.io/badge/MariaDB-003545?style=for-the-badge&logo=MariaDB&logoColor=white">
          <br/><img src="https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=Docker&logoColor=white">
          <img src="https://img.shields.io/badge/K3s-FFC61C?style=for-the-badge&logo=k3s&logoColor=black">
          <img src="https://img.shields.io/badge/Cloudflare-F38020?style=for-the-badge&logo=Cloudflare&logoColor=white">
          <img src="https://img.shields.io/badge/GitHub_Actions-2088FF?style=for-the-badge&logo=githubactions&logoColor=white">
          <br/><img src="https://img.shields.io/badge/Three.js-000000?style=for-the-badge&logo=threedotjs&logoColor=white">
          <img src="https://img.shields.io/badge/Expo-000020?style=for-the-badge&logo=Expo&logoColor=white">
          <img src="https://img.shields.io/badge/Figma-F24E1E?style=for-the-badge&logo=Figma&logoColor=white">
          <img src="https://img.shields.io/badge/Git-F05032?style=for-the-badge&logo=Git&logoColor=white">
          <img src="https://img.shields.io/badge/Claude_Code-D97757?style=for-the-badge&logo=anthropic&logoColor=white">
          </div>
    </div>
    <div style="text-align: left;">
    <h2 style="border-bottom: 1px solid #d8dee4; color: #282d33;"> 🧑‍💻 Contact me </h2> <br>
    <div style="text-align: left;"> <a href=mailto:ehdgydi@gmail.com> <img src="https://img.shields.io/badge/Gmail-EA4335?style=for-the-badge&logo=Gmail&logoColor=white&link=mailto:ehdgydi@gmail.com"> </a>
          </div>  <br>
    <div style="text-align: left;">  </div>
    </div>
    <div style="text-align: left;">
    <h2 style="border-bottom: 1px solid #d8dee4; color: #282d33;">

🏅 Stats </h2>
<div style="text-align: left;">

![Profile Details](https://github-profile-summary-cards.vercel.app/api/cards/profile-details?username=DoyoSaee&theme=default)

 </div>
