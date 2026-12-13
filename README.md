<div align="center">

<img src="docs/images/logo.png" width="140" alt="옷장요정 로고" />

# 옷장요정

**내 옷장 속 옷으로, 오늘 날씨와 가는 자리에 맞는 코디를 추천합니다**

프롬프트 정형화와 2단계 검증 및 상황 맞춤 LLM 기반 개인화 코디 추천 시스템

<br />

![Python](https://img.shields.io/badge/Python_3.12-3776AB?style=flat-square&logo=python&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white)
![MySQL](https://img.shields.io/badge/MySQL_8.0-4479A1?style=flat-square&logo=mysql&logoColor=white)
![React](https://img.shields.io/badge/React_19-61DAFB?style=flat-square&logo=react&logoColor=black)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white)
![PWA](https://img.shields.io/badge/PWA-5A0FC8?style=flat-square&logo=pwa&logoColor=white)
![Claude](https://img.shields.io/badge/Claude_API-D97757?style=flat-square&logo=anthropic&logoColor=white)

신한대학교 소프트웨어융합학과 2026 졸업작품 · B-3조

</div>

<br />

## 💬 소개

옷장에 옷은 많은데, 막상 오늘 입을 옷은 없습니다. 날씨와 가는 자리에 맞는 옷을 매번 고르기도 쉽지 않습니다.

기존 코디 추천은 쇼핑몰 상품이나 인기 코디 위주라 **내 옷장을 모르고**, 범용 AI 챗봇에 물어보면 **옷장에 없는 옷을 지어내거나 날씨를 놓친 코디**를 그대로 내놓기도 합니다.

옷장요정은 사진 몇 장으로 옷장을 만들면, 외출 시간대의 날씨와 상황(TPO)에 맞는 코디 4벌을 **내 옷장 안에서** 골라 줍니다. AI가 만든 코디는 두 번 검증해 잘못된 조합을 걸러내고, 별점이 쌓일수록 내 취향에 맞춰집니다.

<br />

## 📱 주요 화면

| 옷장 · 옷 등록 | 이미지 편집 | 코디 추천 요청 | 추천 결과 |
| :---: | :---: | :---: | :---: |
| <img src="docs/images/screen_closet.png" width="190" /> | <img src="docs/images/screen_edit.png" width="190" /> | <img src="docs/images/screen_request.png" width="190" /> | <img src="docs/images/screen_result.png" width="190" /> |
| 사진만 올리면 배경 제거와<br />속성 태깅이 자동으로 | 브러시 · 원근 · 회전 보정<br />원본은 그대로 보존 | 위치 · 상황 · 외출 시간 선택<br />그 시간대 날씨를 미리 표시 | 실제 옷 사진을 펼친 모습으로<br />코디 4벌을 카드로 |

| 추천 이유 | 말로 재추천 | 별점 | 추천 내역 |
| :---: | :---: | :---: | :---: |
| <img src="docs/images/screen_reason.png" width="190" /> | <img src="docs/images/screen_regenerate.png" width="190" /> | <img src="docs/images/screen_rating.png" width="190" /> | <img src="docs/images/screen_history.png" width="190" /> |
| 코디 구성과 날씨,<br />이 코디를 고른 이유 | "좀 더 화사하게"처럼<br />한 세트 또는 4세트 전체 | 별점이 다음 추천의<br />취향 점수에 반영 | 입었던 코디를 그날의<br />상황 · 날씨와 함께 |

<br />

## ⭐ 핵심 기술

### 1. 추천 파이프라인: 규칙 → 정형화된 프롬프트 → 2단계 검증

```mermaid
flowchart LR
    A["옷장 · 날씨 · 상황<br/>· 취향 점수"] --> B["규칙 전처리<br/>날씨 · 격식에 안 맞는 옷 제외"]
    B --> C["프롬프트 정형화<br/>정해진 템플릿에 조건 주입"]
    C --> D["코디 생성<br/>Claude Sonnet"]
    D --> E{"1차 검증<br/>규칙 검사"}
    E -- 통과 --> F{"2차 검증<br/>AI 리뷰어"}
    E -- 탈락 --> R["탈락 사유를 붙여<br/>그 세트만 재생성"]
    F -- 탈락 --> R
    R --> D
    F -- 통과 --> G["코디 4벌"]
    R -. 재시도 소진 .-> H["규칙 기반<br/>기본 코디로 채움"]
    H --> G
```

- **규칙 전처리**: 외출 시간대의 체감온도로 아우터 필요 여부(16℃ 이하 필수, 20℃ 이상 제외)를 정하고, 체감 5℃ 미만이면 얇은 아우터·신발을 뺍니다. 계절은 최근 9일 평균기온으로 판단하고, 격식·한겨울 상황은 아우터를 항상 넣습니다. LLM에는 이렇게 걸러진 후보만 보여 줍니다.
- **프롬프트 정형화**: 날씨, 상황, 회원 정보, 선호·기피 스타일과 색, 후보 옷 목록을 정해진 템플릿의 각 칸에 자동으로 채웁니다. 템플릿은 버전으로 관리합니다(코디 생성 v3.0).
- **1차 검증 (코드)**: 옷장에 없는 옷, 같은 옷 중복, 빠진 필수 아이템(상의 · 하의 · 신발 · 필수 아우터), 이전과 같은 조합 등을 코드로 검사합니다.
- **2차 검증 (AI 리뷰어)**: 별도 모델(Claude Haiku)이 날씨와 상황에 어울리는지 판단합니다. 규칙으로 표현하기 어려운 "어울림"을 봅니다.
- **부분 재생성**: 탈락한 세트만 탈락 이유와 함께 다시 만들고(단계별 최대 2회), 그래도 안 되면 규칙으로 만든 기본 코디로 채워 항상 결과를 돌려줍니다.

### 2. 자연어 재추천

"좀 더 밝은 색으로", "신발만 바꿔 줘" 같은 요청을 그대로 LLM에 넘기지 않습니다. 먼저 의도 파싱 모델(Claude Haiku)이 **선호·기피 색과 스타일, 바꿀 자리, 체감 방향** 같은 정해진 항목으로 해석한 뒤, 그 값으로 프롬프트를 다시 구성합니다. 그래서 같은 의도라면 표현이 달라도 결과가 일정합니다. 해석할 수 없거나 유해한 요청은 추천을 돌리지 않고 다시 입력을 안내합니다.

### 3. 개인화: EMA + 베이지안 보정 + UCB 탐색

별점을 주면 그 코디의 스타일과 색에 점수가 쌓입니다.

| 기법 | 계산 | 역할 |
| --- | --- | --- |
| 지수이동평균 (EMA) | 새 점수 = 이전 점수 × 0.95 + 가산점 | 최근 취향을 더 크게 반영. 오래된 평가는 서서히 옅어짐 |
| 베이지안 보정 | 선호도 = 점수 ÷ (평가 횟수 + 5) | 평가가 적을 때 한두 번의 별점으로 취향을 단정하지 않음 |
| UCB 탐색 | 선호도 + 0.5 × √(ln 추천 횟수 ÷ 평가 횟수) | 4벌 중 1벌은 덜 시도해 본 스타일로 제안해 추천이 좁아지는 것을 방지 |

가산점은 별점 5점 +3, 4점 +2, 3점 +1, 2점 0, 1점 −1이고, 고르지 않은 코디 −0.1, 재추천 요청 −0.5입니다. 선호도 상위 절반은 '선호', 충분히 평가된 하위 20%는 '기피'로 나눠 프롬프트에 넣습니다.

### 4. 옷 등록 자동화

사진을 올리면 배경 제거(rembg, IS-Net)와 속성 태깅(Claude Haiku 비전)이 비동기 작업으로 처리됩니다. 분류, 색상, 스타일, 계절, 두께, 방수 여부를 자동으로 채우고, 회원은 틀린 값만 고치면 됩니다. 이미지 편집은 원본을 바꾸지 않고 편집 값으로 저장해 언제든 되돌릴 수 있습니다.

<br />

## 📊 실측 결과

옷 30벌을 등록한 테스트 계정으로 추천 6회(일상 · 출근 · 격식 · 우천 · 직접 입력 2종)를 실행해 서버 로그로 집계한 값입니다.

| 지표 | 값 |
| --- | --- |
| 추천 평균 응답 시간 | 24.7초 (최대 29.5초) |
| 규칙 전처리 후보 축소율 | 36.7% (옷 30벌 → 후보 19벌) |
| 1차 규칙 검증 탈락률 | 20.0% |
| 2차 AI 리뷰 탈락률 | 34.0% |
| 재생성 횟수 | 추천 1회당 평균 2.67회 |
| 재추천 평균 응답 시간 | 8.2초 |

LLM이 처음 만든 코디의 절반 가까이가 검증에서 걸러졌습니다. 검증 없이 내보냈다면 그만큼이 날씨나 상황에 맞지 않는 코디로 사용자에게 전달되었을 것입니다.

자동화 테스트는 백엔드 pytest 1,900여 건, 프론트엔드 Vitest 1,080건입니다.

<br />

## 🏗️ 시스템 구성

<img src="docs/images/architecture.png" width="100%" alt="시스템 구성도" />

<br />

## 🛠️ 기술 스택

| 구분 | 기술 |
| --- | --- |
| Backend | Python 3.12, FastAPI, SQLAlchemy (async), aiomysql, Pydantic |
| Database | MySQL 8.0 (Docker) |
| AI | Anthropic Claude API (Sonnet: 코디 생성 / Haiku: 검증 · 의도 파싱 · 태깅), rembg |
| 외부 API | 기상청 단기예보 · ASOS, 카카오 · Google OAuth 2.0 |
| Frontend | React 19, TypeScript, Vite, TanStack Router · Query, Emotion, Base UI, Axios, Orval, Zod, WebGL |
| PWA | vite-plugin-pwa |
| Test · Tool | pytest, Vitest, Testing Library, MSW, Storybook, ruff, ESLint, Prettier |

<br />

## 👥 팀원

| <img src="https://github.com/Eunsuk2.png" width="100" /> | <img src="https://github.com/fladomingo0.png" width="100" /> | <img src="https://github.com/wzrabbit.png" width="100" /> |
| :---: | :---: | :---: |
| **오은석** · [@Eunsuk2](https://github.com/Eunsuk2) | **나호정** · [@fladomingo0](https://github.com/fladomingo0) | **김의천** · [@wzrabbit](https://github.com/wzrabbit) |
| 팀장 · 백엔드 | 백엔드 | 프론트엔드 |
| 기상청 연동 · 추천 요청 API<br />로그인 · 회원<br />개인화 알고리즘 설계<br />문서 | 선호도 분류 · UCB<br />LLM 호출 모듈<br />재추천 · 추천 내역 | PWA 화면 전체 · 이미지 편집기<br />카드 덱 UI<br />옷장 관리(등록 · 배경 제거 · 태깅 · 편집) |

<br />

## 🤝 협업 방식

- **흐름**: 이슈 작성 → 브랜치 생성 → PR → AI 코드 리뷰 · 팀원 리뷰 → Squash merge
- **커밋**: `<type>: <subject>` (Angular 컨벤션 + `design` 타입)
- **브랜치**: `<type>/<kebab-case-name>` (예: `fix/259-regeneration-change-clothes-first`)
- **코드 품질**: 커밋 시 ruff 자동 실행(pre-commit), ESLint · Prettier, API 명세(OpenAPI)로 프론트 호출 코드 자동 생성(Orval)

<br />

## 🚀 로컬 실행

### Backend

```bash
cd backend
py -3.12 -m venv .venv
source .venv/Scripts/activate      # Mac/Linux: source .venv/bin/activate
pip install -r requirements.txt
cp .env.example .env               # 아래 키를 채운다
docker compose up -d               # STATUS가 (healthy)가 될 때까지 대기
bash scripts/migrate.sh
bash scripts/seed.sh
uvicorn app.main:app --reload      # http://localhost:8000/docs
```

자세한 순서와 문제 해결은 [backend/README.md](backend/README.md)를 참고하세요.

| `.env` 키 | 용도 |
| --- | --- |
| `ANTHROPIC_API_KEY` | 코디 생성 · 검증, 재추천 해석, 옷 자동 태깅 |
| `KMA_SERVICE_KEY` | 기상청 날씨 |
| `KAKAO_*`, `GOOGLE_*` | 소셜 로그인 |
| `MEMBER_ID_ENCRYPTION_KEY` | 소셜 계정 ID 암호화 (생성 방법은 `.env.example` 주석 참고) |

소셜 로그인 키 없이 확인하려면 `.env`에 `DEV_AUTH=true`, `DEV_MEMBER_ID=1`을 넣고 `http://localhost:5173/api/auth/dev-login`으로 접속합니다. 배포 환경에서는 반드시 끕니다.

### Frontend

```bash
cd frontend                        # Node.js 24 이상
npm install
cp .env.example .env
npm run dev                        # http://localhost:5173
```

백엔드 없이 화면만 보려면 `npm run dev:mock`으로 실행합니다(MSW 목 서버).

<br />

<div align="center">

개발 기간 2026.03 ~ 2026.11 · 신한대학교 소프트웨어융합학과

</div>
