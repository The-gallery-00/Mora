# MORA

> 사진 한 장으로 명함·포스터·티켓을 저장하고, 검색과 일정으로 이어 주는 서비스

6인 팀 프로젝트 · 2026.02 – · **2026 MIDAS CDP 경진대회 우수상**

> **MORA의 대표 저장소는 [MORA-M](https://github.com/The-gallery-00/Mora-M)입니다.** 웹으로 시작한 MORA를 Android 앱으로 확장하며, 앱과 앱 전용 서버를 그곳에서 개발·배포하고 있습니다. 프로젝트 전체 소개, 주요 결정, 화면은 MORA-M에서 볼 수 있습니다.

이 저장소는 2026년 3~6월에 개발한 **웹 버전**입니다. 개발과 배포는 `dev` 브랜치 기준이며, 최신 코드는 [`dev` 브랜치](https://github.com/The-gallery-00/Mora/tree/dev)에 있습니다.

---

## 왜 만들었나

명함, 공모전 포스터, 기차·공연 티켓을 사진으로 남겨 두어도 다시 찾거나 연락처·일정으로 옮기려면 사진을 다시 읽고 직접 입력해야 합니다.
MORA는 찍는 순간 필요한 정보를 뽑아 저장하고, 나중에 기억나는 말로 찾고, 날짜가 있는 문서는 일정으로 이어 줍니다.

---

## 주요 기능

| 기능 | 설명 |
|---|---|
| 촬영·업로드 → OCR | 문서 종류(명함·포스터·티켓)를 구분해 필요한 항목을 뽑고, 사용자가 확인·수정한 뒤 저장 |
| 명함 보관함 | 그룹을 직접 만들어 분류. 그룹을 지워도 명함은 미분류로 남김 |
| 일정 | 포스터·티켓의 날짜를 서비스 안 캘린더에 반영 |
| 검색 | 키워드와 벡터 검색을 함께 쓰는 하이브리드 검색, 최근 검색어 |
| 챗봇 | LLM 기반 챗봇 |
| 알림 | 알림 목록과 알림 설정 |
| 계정 | 이메일·Google·Kakao·Naver 로그인, 데이터 전체 삭제, 회원 탈퇴 |
| Google Calendar 연동 | 일정을 Google Calendar로 보내고 실패하면 사유를 표시 (외부 동기화는 검증 중) |

---

## 시스템 구조

```
브라우저
   │
   ▼
Next.js 프론트엔드 ─────────── Vercel
   │  REST API
   ▼
Spring Boot API 서버 ───────── Render
   ├──▶ OCR 서버 (FastAPI + PaddleOCR) ── Google Cloud Run
   ├──▶ LLM 서버 (Python, OpenAI API)
   └──▶ PostgreSQL + pgvector ──────────── Supabase
```

- **OCR 서버만 Cloud Run에 둔 이유**: 모델을 올린 OCR이 Render 유료 4GB 환경에서도 502와 지연을 반복해, 나머지 서비스는 그대로 두고 OCR만 분리했습니다. 모델 가중치는 Cloud Storage에 두고 Cloud Build로 이미지를 만들 때 함께 넣습니다.
- **DB 스키마**는 Flyway 마이그레이션(`backend/src/main/resources/db/migration`, V1–V14)으로 관리합니다.

---

## 기술 스택

| 영역 | 기술 |
|---|---|
| 프론트엔드 | Next.js 16, React 19, TypeScript, Tailwind CSS 4 |
| API 서버 | Java 21, Spring Boot 3.5, Spring Data JPA, Spring Security, JWT, Flyway |
| OCR | Python, FastAPI, PaddleOCR 3.4, gunicorn |
| LLM | Python, OpenAI API |
| 데이터 | PostgreSQL 16 + pgvector |
| 배포 | Vercel, Render, Google Cloud Run, Cloud Build, Cloud Storage, Docker |

---

## 폴더 구조

| 경로 | 내용 |
|---|---|
| `frontend/` | Next.js 웹. `app/dashboard`에 업로드·보관함·검색·설정 화면 |
| `backend/` | Spring Boot API. controller · service · repository · entity, Flyway 마이그레이션 |
| `ocr/` | OCR 서버. 문서 분류·항목 추출, Dockerfile, Cloud Build 설정 |
| `llm/` | LLM·임베딩 서버 |
| `docs/` | 코딩 규칙, 디렉터리 구조 |

---

## 로컬 실행

필요한 것: Docker, Java 21, Node.js와 pnpm, Python 3

```bash
./start.sh      # Windows는 start.bat
```

| 서비스 | 주소 |
|---|---|
| 프론트엔드 | http://localhost:3000 |
| API 서버 | http://localhost:8080 |
| OCR 서버 | http://localhost:8000 |
| LLM 서버 | http://localhost:8001 |
| 데이터베이스 | localhost:5433 |

API 서버는 `backend/src/main/resources/application.yml`의 환경 변수를 읽습니다.
DB 접속(`SPRING_DATASOURCE_*`), `JWT_SECRET`, 소셜 로그인(`GOOGLE_*`, `KAKAO_*`, `NAVER_*`), `GOOGLE_CALENDAR_*`, `OPENAI_API_KEY`, `OCR_SERVICE_URL`, `LLM_SERVICE_URL`을 설정해 주세요.

---

## 브랜치

- `dev`: 개발·배포 기준 브랜치. 기능 브랜치에서 작업한 뒤 PR로 `dev`에 병합합니다.
- `main`: 초기 구조

---

## 팀

| GitHub | 역할 | 주요 담당 |
|---|---|---|
| [@The-gallery-00](https://github.com/The-gallery-00) (최범수) | 팀장 · PM · 기획 · 백엔드 · 배포 | 프로젝트 운영, 기능 결정과 구체화, 인증·명함 그룹·데이터 삭제·캘린더 연동 API, dev 배포와 OCR Cloud Run 이전 |
| [@lavermeanyou](https://github.com/lavermeanyou) (김민우) | 기획 · OCR | OCR 파이프라인, 문서 분류·항목 파서, 모델 가중치 |
| [@Seeun126](https://github.com/Seeun126) (김세은) | 백엔드 | 하이브리드·벡터 검색, LLM, 문서 CRUD |
| [@ose0919](https://github.com/ose0919) (오세은) | 백엔드 | 알림, 대시보드 API, 보안 |
| [@cjftns](https://github.com/cjftns) (박철순) | 프론트엔드 | 대시보드·캘린더·보관함 UI |
| [@powdang](https://github.com/powdang) (이초은) | 디자인 | 로그인·랜딩·검색·챗봇 UI |
