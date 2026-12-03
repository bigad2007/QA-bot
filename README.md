<div align="center">

<p><b>English</b> · <a href="README.ko.md">한국어</a> · <a href="README.ja.md">日本語</a> · <a href="README.zh.md">中文</a></p>

<img src="https://capsule-render.vercel.app/api?type=rect&height=150&color=0:000000,50:0d0221,100:000000&text=BI%20BOT&fontSize=58&fontColor=00F5D4&desc=AI%20website%20QA%20bot%20%C2%B7%20Playwright%20%2B%20WebSocket%20%2B%20Groq&descAlignY=73&descSize=15&stroke=9B5DE5&strokeWidth=1" alt="BI BOT" width="100%" />

# 🤖 QA Bot — bi bot

**One URL in, and a real browser walks the site checking screens, links, forms, the console and speed — then AI summarises it.**

<img src="https://img.shields.io/badge/Node.js-00F5D4?style=for-the-badge&logo=nodedotjs&logoColor=000000" alt="Node.js" />
<img src="https://img.shields.io/badge/Playwright-9B5DE5?style=for-the-badge&logo=playwright&logoColor=000000" alt="Playwright" />
<img src="https://img.shields.io/badge/WebSocket-00F5D4?style=for-the-badge&labelColor=000000" alt="WebSocket" />
<img src="https://img.shields.io/badge/Groq_LLM-9B5DE5?style=for-the-badge&logo=meta&logoColor=000000" alt="Groq" />

</div>

---

## ✨ What it does

| Feature | Detail |
|---|---|
| 🖥️ Live screen relay | Captures the headless Chrome screen as **JPEG every 200 ms** and streams it to the browser over WebSocket |
| 🧪 Nine test stages | Page load → elements → login → signup → buttons → forms → links → console → performance |
| 🔗 404 detection | Opens up to six internal links and reports any response that is not 200/3xx |
| 🚨 Console errors | Collects `console.error` and `pageerror`, reports up to five |
| ⏱️ Performance | Measures load time and grades it fast / normal / slow against 2 s and 5 s |
| 💬 AI chat | Ask "bi bot" about the results straight away (Groq) |
| 🐳 Docker | Runs on Playwright's official image as is |

---

## 🧠 How it works

```mermaid
flowchart TD
    U["Enter the target URL in the browser"] --> A["POST /api/test/start<br/>validate the URL"]
    A --> B["Issue a session ID (uuid)<br/>store it in the sessions map"]
    B --> C["Connect WebSocket, send type: join"]
    C --> D["Create BotRunner<br/>register in activeBots"]
    D --> E["chromium.launch<br/>headless · 1280x720"]
    E --> F["Start the screenshot loop<br/>200 ms interval, JPEG q40"]
    F --> G["Run the steps in order"]
    G --> H["Send each event over WS<br/>ok · err · warn · fb"]
    H --> I["Front end: log stream + screen + counts"]
    G --> J{"Test finished?"}
    J -->|"done"| K["Send the AI summary<br/>ok · error · suspect · feedback"]
    J -->|"stop requested"| L["type: stop → bot.stop()"]
    I --> M["Ask about the results via /api/chat"]
    M --> N["Groq API<br/>llama-3.3-70b-versatile"]
```

### The stages

| # | Stage | What it does |
|---|---|---|
| 1 | Page load | `page.goto()`, check the HTTP status; 4xx and 5xx are logged as errors |
| 2 | Basic elements | Check for default selectors such as title, input and button |
| 3 | Login attempt | Find a login link or page, fill id and password, judge the result (`useLogin`) |
| 4 | Sign-up test | Find the sign-up form and fill its fields. **Submission is skipped in safe mode** (`useSignup`) |
| 5 | Button clicks | Click up to eight buttons and check for a reaction (`testButtons`) |
| 6 | Form validation | Inspect form structure and field counts (`testForms`) |
| 7 | Navigation | Open up to six same-domain links and detect 404s and odd responses (`testNav`) |
| 8 | Console analysis | Report the collected console errors (`testConsole`) |
| 9 | Performance | Measure the time to the `load` event |

> Each stage records `ok` (fine), `warn` (suspect), `err` (error) or `fb` (feedback), and at the end the AI summarises the four counts.

### Why WebSocket

Browser automation takes **tens of seconds**. A single HTTP request would leave the user staring at nothing, so the design opens a session (WS `join`) and **streams** test events and screen frames. Sending `type: stop` halts it midway.

---

## 🗂️ Structure

```text
QA-bot/
├── README.md
├── .gitignore
├── backend/
│   ├── server.js               # Express + WebSocket server · session management · /api/chat
│   ├── bot.js                  # BotRunner: nine-stage test engine · screenshot loop
│   ├── package.json
│   ├── Dockerfile              # based on mcr.microsoft.com/playwright
│   ├── .env.example            # GROQ_API_KEY
│   └── frontend/
│       └── index.html          # dashboard UI (screen relay · logs · chat)
└── QA bot simple/              # simpler version of the same setup (same layout under backend/)
    └── backend/...
```

---

## 🚀 Running it

### Locally

```bash
cd backend
npm install
npx playwright install chromium     # once

cp .env.example .env
# set GROQ_API_KEY=... in .env (only needed for AI chat)

npm start                           # node server.js
# http://localhost:3000
```

- Node.js 18 or newer is required (`engines`).
- The default port is 3000; `PORT` overrides it.

### Docker

```bash
cd backend
docker build -t bi-bot .
docker run -p 3000:3000 -e GROQ_API_KEY=... bi-bot
```

### The API on its own

```bash
# health
curl http://localhost:3000/api/health

# create a session
curl -X POST http://localhost:3000/api/test/start \
  -H "Content-Type: application/json" \
  -d '{"targetUrl":"https://example.com"}'

# ask AI about the results (a key can be sent per request)
curl -X POST http://localhost:3000/api/chat \
  -H "Content-Type: application/json" \
  -d '{"messages":[{"role":"user","content":"Summarise the test just run"}],"userGroqKey":"gsk_..."}'
```

---

## ⚠️ Cautions

- **Use it only on sites you are allowed to test.** Clicking buttons, filling forms and walking links sends real requests to a live service.
- Sign-up is **not submitted** by default. Creating real accounts means changing the safe mode in the code, and the results then have to be cleaned up according to the site's policy.
- Without a server-side Groq key, `/api/chat` requires `userGroqKey`. The key travels in the request body only and is not stored.
- The headless browser does not keep a login session. Screens that appear only after login are outside the test scope.
- Screenshots are sent every 200 ms, so a long test uses a fair amount of bandwidth.

---

## 📄 Licence & disclaimer

- Copyright belongs to **비가드 (Bigad)**.
- Automated testing must stay within the target site's terms of service. The author is not responsible for the consequences of use.

---

<div align="center">

### 🔗 Built by

<a href="https://www.youtube.com/@Bigad2007"><img src="https://img.shields.io/badge/YouTube-FF0033?style=for-the-badge&logo=youtube&logoColor=FFFFFF" alt="YouTube" /></a>
<a href="https://discord.gg/bE5fAxyNWj"><img src="https://img.shields.io/badge/Discord-5865F2?style=for-the-badge&logo=discord&logoColor=FFFFFF" alt="Discord" /></a>

<sub>© 2026 <b>Bigad</b> (비가드)</sub>

</div>
