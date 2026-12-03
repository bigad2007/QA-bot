<div align="center">

<p><a href="README.md">English</a> · <b>한국어</b> · <a href="README.ja.md">日本語</a> · <a href="README.zh.md">中文</a></p>

<img src="https://capsule-render.vercel.app/api?type=rect&height=150&color=0:000000,50:0d0221,100:000000&text=BI%20BOT&fontSize=58&fontColor=00F5D4&desc=AI%20Website%20QA%20Bot%20%C2%B7%20Playwright%20%2B%20WebSocket%20%2B%20Groq&descAlignY=73&descSize=15&stroke=9B5DE5&strokeWidth=1" alt="BI BOT" width="100%" />

# 🤖 QA Bot — bi bot

**URL 하나 넣으면, 브라우저가 직접 돌아다니며 화면·링크·폼·콘솔·속도를 점검하고 AI가 요약합니다.**

<img src="https://img.shields.io/badge/Node.js-00F5D4?style=for-the-badge&logo=nodedotjs&logoColor=000000" alt="Node.js" />
<img src="https://img.shields.io/badge/Playwright-9B5DE5?style=for-the-badge&logo=playwright&logoColor=000000" alt="Playwright" />
<img src="https://img.shields.io/badge/WebSocket-00F5D4?style=for-the-badge&labelColor=000000" alt="WebSocket" />
<img src="https://img.shields.io/badge/Groq_LLM-9B5DE5?style=for-the-badge&logo=meta&logoColor=000000" alt="Groq" />

</div>

---

## ✨ 핵심 기능

| 기능 | 설명 |
|---|---|
| 🖥️ 실시간 화면 중계 | 헤드리스 크롬 화면을 **200ms마다 JPEG로 캡처**해 WebSocket으로 브라우저에 전송 |
| 🧪 9단계 자동 점검 | 페이지 로드 → 요소 확인 → 로그인 → 회원가입 → 버튼 → 폼 → 링크 → 콘솔 → 성능 |
| 🔗 404 탐지 | 사이트 내부 링크를 최대 6개 열어보고 200/3xx가 아닌 응답을 오류로 보고 |
| 🚨 콘솔 오류 수집 | `console.error`와 `pageerror`를 모아 5건까지 보고 |
| ⏱️ 성능 측정 | 로드 시간을 재서 2초/5초 기준으로 빠름·보통·느림 판정 |
| 💬 AI 채팅 | 테스트 결과에 대해 "bi bot"에게 바로 질문 (Groq) |
| 🐳 도커 지원 | Playwright 공식 이미지 위에서 바로 실행 |

---

## 🧠 작동 원리

```mermaid
flowchart TD
    U["브라우저에서 대상 URL 입력"] --> A["POST /api/test/start<br/>URL 형식 검증"]
    A --> B["세션 ID 발급 (uuid)<br/>sessions Map 에 저장"]
    B --> C["WebSocket 접속 후 type: join"]
    C --> D["BotRunner 생성<br/>activeBots 에 등록"]
    D --> E["chromium.launch<br/>headless · 1280x720"]
    E --> F["스크린샷 루프 시작<br/>200ms 간격 JPEG q40"]
    F --> G["steps 순차 실행"]
    G --> H["이벤트마다 WS 전송<br/>ok · err · warn · fb"]
    H --> I["프론트: 로그 스트림 + 화면 + 카운트"]
    G --> J{"테스트 완료?"}
    J -->|"완료"| K["AI 요약 전송<br/>정상 · 오류 · 의심 · 피드백"]
    J -->|"중단 요청"| L["type: stop → bot.stop()"]
    I --> M["/api/chat 으로 결과 질문"]
    M --> N["Groq API<br/>llama-3.3-70b-versatile"]
```

### 단계별로 보면

| # | 단계 | 하는 일 |
|---|---|---|
| 1 | 페이지 로드 | `page.goto()` 후 HTTP 상태 확인, 4xx·5xx는 오류로 기록 |
| 2 | 기본 요소 확인 | 제목·입력창·버튼 같은 기본 셀렉터가 있는지 확인 |
| 3 | 로그인 시도 | 로그인 링크/페이지를 찾아 아이디·비밀번호를 채우고 결과 판정 (`useLogin` 옵션) |
| 4 | 회원가입 테스트 | 회원가입 폼을 찾아 필드를 채움. **제출은 안전 모드로 생략** (`useSignup` 옵션) |
| 5 | 버튼 클릭 테스트 | 버튼을 최대 8개까지 눌러 반응 확인 (`testButtons` 옵션) |
| 6 | 폼 유효성 테스트 | 폼 구조와 입력 필드 수를 점검 (`testForms` 옵션) |
| 7 | 네비게이션 테스트 | 같은 도메인 링크 최대 6개를 열어 404·비정상 응답 탐지 (`testNav` 옵션) |
| 8 | 콘솔 오류 분석 | 수집해둔 콘솔 오류를 보고 (`testConsole` 옵션) |
| 9 | 성능 측정 | `load` 이벤트까지 걸린 시간 측정 |

> 각 단계는 `ok`(정상) · `warn`(의심) · `err`(오류) · `fb`(피드백) 로 결과를 남기고, 마지막에 AI가 네 가지 카운트를 묶어 요약합니다.

### 왜 WebSocket인가

브라우저 자동화는 **수십 초** 걸립니다. HTTP 요청 하나로 기다리게 하면 진행 상황을 볼 수 없으므로, 세션을 열어두고(WS `join`) 테스트 이벤트와 화면 프레임을 **흘려보내는** 구조를 택했습니다. 중간에 멈추고 싶으면 `type: stop`을 보내면 됩니다.

---

## 🗂️ 구조

```text
QA-bot/
├── README.md
├── .gitignore
├── backend/
│   ├── server.js               # Express + WebSocket 서버 · 세션 관리 · /api/chat
│   ├── bot.js                  # BotRunner: 9단계 테스트 엔진 · 스크린샷 루프
│   ├── package.json
│   ├── Dockerfile              # mcr.microsoft.com/playwright 기반
│   ├── .env.example            # GROQ_API_KEY
│   └── frontend/
│       └── index.html          # 대시보드 UI (화면 중계 · 로그 · 채팅)
└── QA bot simple/              # 같은 구성의 단순 버전 (backend/ 이하 동일 구조)
    └── backend/...
```

---

## 🚀 실행

### 로컬

```bash
cd backend
npm install
npx playwright install chromium     # 처음 한 번만

cp .env.example .env
# .env 에 GROQ_API_KEY=... 입력 (AI 채팅을 쓸 때만 필요)

npm start                           # node server.js
# http://localhost:3000
```

- Node.js 18 이상이 필요합니다 (`engines`).
- 기본 포트는 3000이고 `PORT` 환경변수로 바꿀 수 있습니다.

### 도커

```bash
cd backend
docker build -t bi-bot .
docker run -p 3000:3000 -e GROQ_API_KEY=... bi-bot
```

### API만 쓸 때

```bash
# 상태 확인
curl http://localhost:3000/api/health

# 세션 생성
curl -X POST http://localhost:3000/api/test/start \
  -H "Content-Type: application/json" \
  -d '{"targetUrl":"https://example.com"}'

# AI에게 결과 질문 (키를 직접 보낼 수도 있음)
curl -X POST http://localhost:3000/api/chat \
  -H "Content-Type: application/json" \
  -d '{"messages":[{"role":"user","content":"방금 테스트 요약해줘"}],"userGroqKey":"gsk_..."}'
```

---

## ⚠️ 주의

- **허가받은 사이트에만 사용하세요.** 버튼 클릭·폼 입력·링크 순회는 실제 서비스에 요청을 보냅니다.
- 회원가입은 기본적으로 **제출하지 않습니다**. 실제 계정 생성을 원하면 코드의 안전 모드를 직접 수정해야 하며, 그 결과는 운영 정책에 따라 정리해야 합니다.
- 서버 Groq 키가 없으면 `/api/chat`은 `userGroqKey`를 요구합니다. 키는 요청 본문으로만 전달되고 저장되지 않습니다.
- 헤드리스 브라우저는 로그인 세션을 유지하지 않습니다. 로그인 뒤에만 보이는 화면은 테스트 범위 밖입니다.
- 스크린샷은 200ms 간격으로 계속 전송되므로, 긴 테스트는 대역폭을 꽤 씁니다.

---

## 📄 라이선스 & 면책

- 저작권은 **비가드(Bigad)** 에게 있습니다.
- 자동화 테스트는 대상 사이트의 이용약관 범위 안에서 사용해야 합니다. 사용으로 인한 결과에 대해 제작자는 책임지지 않습니다.

---

<div align="center">

### 🔗 만든 사람

<a href="https://www.youtube.com/@Bigad2007"><img src="https://img.shields.io/badge/YouTube-FF0033?style=for-the-badge&logo=youtube&logoColor=FFFFFF" alt="YouTube" /></a>
<a href="https://discord.gg/bE5fAxyNWj"><img src="https://img.shields.io/badge/Discord-5865F2?style=for-the-badge&logo=discord&logoColor=FFFFFF" alt="Discord" /></a>

<sub>© 2026 <b>Bigad</b> (비가드)</sub>

</div>
