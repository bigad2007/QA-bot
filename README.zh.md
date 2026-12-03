<div align="center">

<p><a href="README.md">English</a> · <a href="README.ko.md">한국어</a> · <a href="README.ja.md">日本語</a> · <b>中文</b></p>

<img src="https://capsule-render.vercel.app/api?type=rect&height=150&color=0:000000,50:0d0221,100:000000&text=BI%20BOT&fontSize=58&fontColor=00F5D4&desc=AI%20%E7%BD%91%E9%A1%B5%20QA%20%E6%9C%BA%E5%99%A8%E4%BA%BA%20%C2%B7%20Playwright%20%2B%20WebSocket%20%2B%20Groq&descAlignY=73&descSize=15&stroke=9B5DE5&strokeWidth=1" alt="BI BOT" width="100%" />

# 🤖 QA Bot — bi bot

**输入一个 URL，浏览器会真的跑一遍，检查画面、链接、表单、控制台和速度，再由 AI 汇总。**

<img src="https://img.shields.io/badge/Node.js-00F5D4?style=for-the-badge&logo=nodedotjs&logoColor=000000" alt="Node.js" />
<img src="https://img.shields.io/badge/Playwright-9B5DE5?style=for-the-badge&logo=playwright&logoColor=000000" alt="Playwright" />
<img src="https://img.shields.io/badge/WebSocket-00F5D4?style=for-the-badge&labelColor=000000" alt="WebSocket" />
<img src="https://img.shields.io/badge/Groq_LLM-9B5DE5?style=for-the-badge&logo=meta&logoColor=000000" alt="Groq" />

</div>

---

## ✨ 功能

| 功能 | 说明 |
|---|---|
| 🖥️ 实时画面中继 | 每 **200ms 截取一张 JPEG** 的无头 Chrome 画面，通过 WebSocket 推送到浏览器 |
| 🧪 九步自动检查 | 页面加载 → 元素 → 登录 → 注册 → 按钮 → 表单 → 链接 → 控制台 → 性能 |
| 🔗 404 检测 | 打开最多 6 个站内链接，把非 200/3xx 的响应报为错误 |
| 🚨 控制台错误 | 收集 `console.error` 与 `pageerror`，最多报告 5 条 |
| ⏱️ 性能测量 | 测量加载时间，按 2 秒/5 秒判定为快·一般·慢 |
| 💬 AI 对话 | 直接向 “bi bot” 提问测试结果（Groq） |
| 🐳 Docker | 在 Playwright 官方镜像上直接运行 |

---

## 🧠 工作原理

```mermaid
flowchart TD
    U["在浏览器输入目标 URL"] --> A["POST /api/test/start<br/>校验 URL 格式"]
    A --> B["发放会话 ID（uuid）<br/>存入 sessions Map"]
    B --> C["WebSocket 连接后发送 type: join"]
    C --> D["创建 BotRunner<br/>注册到 activeBots"]
    D --> E["chromium.launch<br/>headless · 1280x720"]
    E --> F["启动截图循环<br/>200ms 间隔 JPEG q40"]
    F --> G["按顺序执行 steps"]
    G --> H["每个事件通过 WS 发送<br/>ok · err · warn · fb"]
    H --> I["前端: 日志流 + 画面 + 计数"]
    G --> J{"测试完成?"}
    J -->|"完成"| K["发送 AI 摘要<br/>正常 · 错误 · 可疑 · 反馈"]
    J -->|"请求中止"| L["type: stop → bot.stop()"]
    I --> M["通过 /api/chat 询问结果"]
    M --> N["Groq API<br/>llama-3.3-70b-versatile"]
```

### 各步骤做什么

| # | 步骤 | 内容 |
|---|---|---|
| 1 | 页面加载 | `page.goto()` 后检查 HTTP 状态，4xx·5xx 记为错误 |
| 2 | 基本元素 | 检查标题、输入框、按钮等基础选择器是否存在 |
| 3 | 登录尝试 | 找到登录链接或页面，填入账号密码并判定结果（`useLogin`） |
| 4 | 注册测试 | 找到注册表单并填写字段。**安全模式下不提交**（`useSignup`） |
| 5 | 按钮点击 | 最多点击 8 个按钮确认是否有反应（`testButtons`） |
| 6 | 表单校验 | 检查表单结构与字段数量（`testForms`） |
| 7 | 导航测试 | 打开最多 6 个同域链接，发现 404 与异常响应（`testNav`） |
| 8 | 控制台分析 | 报告收集到的控制台错误（`testConsole`） |
| 9 | 性能测量 | 测量到 `load` 事件的时间 |

> 每一步会留下 `ok`（正常）· `warn`（可疑）· `err`（错误）· `fb`（反馈），最后由 AI 把四类计数汇总成摘要。

### 为什么用 WebSocket

浏览器自动化要花**几十秒**。如果用一次 HTTP 请求等待，用户看不到任何进展，所以设计成打开会话（WS `join`），把测试事件和画面帧**持续推流**。想中途停止就发送 `type: stop`。

---

## 🗂️ 结构

```text
QA-bot/
├── README.md
├── .gitignore
├── backend/
│   ├── server.js               # Express + WebSocket 服务器 · 会话管理 · /api/chat
│   ├── bot.js                  # BotRunner: 九步测试引擎 · 截图循环
│   ├── package.json
│   ├── Dockerfile              # 基于 mcr.microsoft.com/playwright
│   ├── .env.example            # GROQ_API_KEY
│   └── frontend/
│       └── index.html          # 仪表盘 UI（画面中继 · 日志 · 对话）
└── QA bot simple/              # 同样结构的简化版（backend/ 下结构相同）
    └── backend/...
```

---

## 🚀 运行

### 本地

```bash
cd backend
npm install
npx playwright install chromium     # 只需一次

cp .env.example .env
# 在 .env 中填入 GROQ_API_KEY=...（只有用 AI 对话时才需要）

npm start                           # node server.js
# http://localhost:3000
```

- 需要 Node.js 18 以上（`engines`）。
- 默认端口是 3000，可用 `PORT` 环境变量修改。

### Docker

```bash
cd backend
docker build -t bi-bot .
docker run -p 3000:3000 -e GROQ_API_KEY=... bi-bot
```

### 只用 API

```bash
# 状态检查
curl http://localhost:3000/api/health

# 创建会话
curl -X POST http://localhost:3000/api/test/start \
  -H "Content-Type: application/json" \
  -d '{"targetUrl":"https://example.com"}'

# 向 AI 询问结果（也可以直接带上密钥）
curl -X POST http://localhost:3000/api/chat \
  -H "Content-Type: application/json" \
  -d '{"messages":[{"role":"user","content":"Summarise the test just run"}],"userGroqKey":"gsk_..."}'
```

---

## ⚠️ 注意

- **只用于获得许可的网站。** 点击按钮、填写表单、遍历链接都会向真实服务发送请求。
- 注册默认**不提交**。若要真的创建账号，需要自行修改代码里的安全模式，并按运营政策清理产生的结果。
- 没有服务端 Groq 密钥时，`/api/chat` 会要求 `userGroqKey`。密钥只通过请求体传递，不会被保存。
- 无头浏览器不保留登录会话，登录后才可见的界面不在测试范围内。
- 截图每 200ms 持续发送，长时间测试会消耗不少带宽。

---

## 📄 许可与免责

- 版权归 **비가드 (Bigad)** 所有。
- 自动化测试必须在目标网站服务条款允许的范围内使用。因使用产生的后果，作者不承担责任。

---

<div align="center">

### 🔗 作者

<a href="https://www.youtube.com/@Bigad2007"><img src="https://img.shields.io/badge/YouTube-FF0033?style=for-the-badge&logo=youtube&logoColor=FFFFFF" alt="YouTube" /></a>
<a href="https://discord.gg/bE5fAxyNWj"><img src="https://img.shields.io/badge/Discord-5865F2?style=for-the-badge&logo=discord&logoColor=FFFFFF" alt="Discord" /></a>

<sub>© 2026 <b>Bigad</b> (비가드)</sub>

</div>
