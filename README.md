# GHS 養號 SOP — IG + Threads 完整指南

這是一個部署在 Cloudflare Workers 的靜態教學網站，內容涵蓋 Instagram 與 Threads 養號 SOP 與操作策略。

> 原專案名稱為 `ig-threads-sop`，已於 P3 階段更名為 `ghs-threads-sop`。

## 技術棧

- HTML
- CSS
- JavaScript
- Cloudflare Workers
- Wrangler

## 專案結構

```text
ghs-threads-sop/
├── README.md
├── .gitignore
├── .env.example
├── wrangler.jsonc
├── index.html
└── assets/
    ├── css/
    │   ├── variables.css
    │   ├── base.css
    │   ├── components.css
    │   └── animations.css
    ├── js/
    │   ├── theme.js
    │   └── main.js
    └── images/
        └── .gitkeep
```

## 本地開發

```bash
npx wrangler dev
```

## 部署

```bash
npx wrangler deploy
```
