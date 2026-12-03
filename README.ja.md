<div align="center">

<p><a href="README.md">English</a> · <a href="README.ko.md">한국어</a> · <b>日本語</b> · <a href="README.zh.md">中文</a></p>

<img src="https://capsule-render.vercel.app/api?type=rect&height=150&color=0:000000,50:0d0221,100:000000&text=BI%20BOT&fontSize=58&fontColor=00F5D4&desc=AI%20%E3%82%A6%E3%82%A7%E3%83%96%20QA%20%E3%83%9C%E3%83%83%E3%83%88%20%C2%B7%20Playwright%20%2B%20WebSocket%20%2B%20Groq&descAlignY=73&descSize=15&stroke=9B5DE5&strokeWidth=1" alt="BI BOT" width="100%" />

# 🤖 QA Bot — bi bot

**URL を1つ入れると、ブラウザが実際に巡回して画面・リンク・フォーム・コンソール・速度を点検し、AI が要約します。**

<img src="https://img.shields.io/badge/Node.js-00F5D4?style=for-the-badge&logo=nodedotjs&logoColor=000000" alt="Node.js" />
<img src="https://img.shields.io/badge/Playwright-9B5DE5?style=for-the-badge&logo=playwright&logoColor=000000" alt="Playwright" />
<img src="https://img.shields.io/badge/WebSocket-00F5D4?style=for-the-badge&labelColor=000000" alt="WebSocket" />
<img src="https://img.shields.io/badge/Groq_LLM-9B5DE5?style=for-the-badge&logo=meta&logoColor=000000" alt="Groq" />

</div>

---

## ✨ できること

| 機能 | 内容 |
|---|---|
| 🖥️ リアルタイム画面中継 | ヘッドレス Chrome の画面を**200ms ごとに JPEG** で取得し、WebSocket でブラウザへ送信 |
| 🧪 9段階の自動点検 | ページ読み込み → 要素確認 → ログイン → 会員登録 → ボタン → フォーム → リンク → コンソール → パフォーマンス |
| 🔗 404 検出 | サイト内リンクを最大6件開き、200/3xx 以外の応答をエラーとして報告 |
| 🚨 コンソールエラー収集 | `console.error` と `pageerror` を集め、最大5件を報告 |
| ⏱️ パフォーマンス測定 | 読み込み時間を測り、2秒/5秒を基準に速い・普通・遅いを判定 |
| 💬 AI チャット | テスト結果について「bi bot」にすぐ質問 (Groq) |
| 🐳 Docker 対応 | Playwright 公式イメージの上でそのまま実行 |

---

## 🧠 しくみ

```mermaid
flowchart TD
    U["ブラウザで対象 URL を入力"] --> A["POST /api/test/start<br/>URL 形式を検証"]
    A --> B["セッション ID を発行 (uuid)<br/>sessions Map に保存"]
    B --> C["WebSocket 接続後に type: join"]
    C --> D["BotRunner を生成<br/>activeBots に登録"]
    D --> E["chromium.launch<br/>headless · 1280x720"]
    E --> F["スクリーンショットループ開始<br/>200ms 間隔 JPEG q40"]
    F --> G["steps を順に実行"]
    G --> H["イベントごとに WS 送信<br/>ok · err · warn · fb"]
    H --> I["フロント: ログストリーム + 画面 + カウント"]
    G --> J{"テスト完了?"}
    J -->|"完了"| K["AI 要約を送信<br/>正常 · エラー · 疑い · フィードバック"]
    J -->|"中断要求"| L["type: stop → bot.stop()"]
    I --> M["/api/chat で結果について質問"]
    M --> N["Groq API<br/>llama-3.3-70b-versatile"]
```

### 段階ごとの内容

| # | 段階 | すること |
|---|---|---|
| 1 | ページ読み込み | `page.goto()` の後 HTTP ステータスを確認し、4xx・5xx はエラーとして記録 |
| 2 | 基本要素の確認 | タイトル・入力欄・ボタンなどの基本セレクターがあるか確認 |
| 3 | ログイン試行 | ログインリンク/ページを探して ID・パスワードを入力し結果を判定 (`useLogin`) |
| 4 | 会員登録テスト | 会員登録フォームを探して項目を入力。**送信は安全モードで省略** (`useSignup`) |
| 5 | ボタンクリックテスト | ボタンを最大8個押して反応を確認 (`testButtons`) |
| 6 | フォーム検証テスト | フォーム構造と入力項目数を点検 (`testForms`) |
| 7 | ナビゲーションテスト | 同一ドメインのリンクを最大6件開き、404・異常応答を検出 (`testNav`) |
| 8 | コンソールエラー分析 | 集めておいたコンソールエラーを報告 (`testConsole`) |
| 9 | パフォーマンス測定 | `load` イベントまでの時間を測定 |

> 各段階は `ok`(正常) · `warn`(疑い) · `err`(エラー) · `fb`(フィードバック) として結果を残し、最後に AI が4つのカウントをまとめて要約します。

### なぜ WebSocket か

ブラウザ自動化は**数十秒**かかります。HTTP リクエスト1本で待たせると進行が見えないため、セッションを開いたまま (WS `join`) テストイベントと画面フレームを**流し続ける**構成にしました。途中で止めたいときは `type: stop` を送ります。

---

## 🗂️ 構成

```text
QA-bot/
├── README.md
├── .gitignore
├── backend/
│   ├── server.js               # Express + WebSocket サーバー · セッション管理 · /api/chat
│   ├── bot.js                  # BotRunner: 9段階テストエンジン · スクリーンショットループ
│   ├── package.json
│   ├── Dockerfile              # mcr.microsoft.com/playwright ベース
│   ├── .env.example            # GROQ_API_KEY
│   └── frontend/
│       └── index.html          # ダッシュボード UI (画面中継 · ログ · チャット)
└── QA bot simple/              # 同じ構成の簡易版 (backend/ 以下は同じ構造)
    └── backend/...
```

---

## 🚀 実行

### ローカル

```bash
cd backend
npm install
npx playwright install chromium     # 初回のみ

cp .env.example .env
# .env に GROQ_API_KEY=... を記入 (AI チャットを使うときだけ必要)

npm start                           # node server.js
# http://localhost:3000
```

- Node.js 18 以上が必要です (`engines`)。
- 既定ポートは 3000 で、`PORT` 環境変数で変更できます。

### Docker

```bash
cd backend
docker build -t bi-bot .
docker run -p 3000:3000 -e GROQ_API_KEY=... bi-bot
```

### API だけ使う場合

```bash
# 状態確認
curl http://localhost:3000/api/health

# セッション作成
curl -X POST http://localhost:3000/api/test/start \
  -H "Content-Type: application/json" \
  -d '{"targetUrl":"https://example.com"}'

# AI に結果を質問 (キーを直接送ることも可能)
curl -X POST http://localhost:3000/api/chat \
  -H "Content-Type: application/json" \
  -d '{"messages":[{"role":"user","content":"Summarise the test just run"}],"userGroqKey":"gsk_..."}'
```

---

## ⚠️ 注意

- **許可を得たサイトにだけ使ってください。** ボタン操作・フォーム入力・リンク巡回は実際のサービスにリクエストを送ります。
- 会員登録は既定で**送信しません**。実際にアカウントを作る場合はコードの安全モードを自分で変更する必要があり、その結果は運用ポリシーに従って片付けてください。
- サーバー側の Groq キーがない場合、`/api/chat` は `userGroqKey` を要求します。キーはリクエスト本文でのみ渡され、保存されません。
- ヘッドレスブラウザはログインセッションを保持しません。ログイン後にだけ見える画面はテスト範囲外です。
- スクリーンショットは200ms間隔で送り続けるため、長いテストは帯域をかなり使います。

---

## 📄 ライセンス & 免責

- 著作権は **비가드 (Bigad)** にあります。
- 自動テストは対象サイトの利用規約の範囲内で使う必要があります。使用による結果について、制作者は責任を負いません。

---

<div align="center">

### 🔗 作った人

<a href="https://www.youtube.com/@Bigad2007"><img src="https://img.shields.io/badge/YouTube-FF0033?style=for-the-badge&logo=youtube&logoColor=FFFFFF" alt="YouTube" /></a>
<a href="https://discord.gg/bE5fAxyNWj"><img src="https://img.shields.io/badge/Discord-5865F2?style=for-the-badge&logo=discord&logoColor=FFFFFF" alt="Discord" /></a>

<sub>© 2026 <b>Bigad</b> (비가드)</sub>

</div>
