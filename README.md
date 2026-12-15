# CKC102 資安工程班學習筆記（Obsidian × LLM Wiki × Quartz × GitHub Pages）

本機用 **Obsidian** 寫筆記 → `git push` 到 **GitHub** → **GitHub Actions** 用 **Quartz v5** 把 Markdown 轉成 HTML → 發佈到 **GitHub Pages**。
筆記結構採用 **LLM Wiki**（`raw/` 原始資料 → `content/` 知識庫 → `CLAUDE.md` 規則），用標籤與 `[[雙向連結]]` 互相引用。

## 資料夾

```
DevOps/            ← 這整個資料夾 = Obsidian Vault = GitHub Repo
├── .github/workflows/deploy.yml   # 自動 build + 部署
├── quartz.config.yaml             # 網站設定（標題、語系、網址）
├── CLAUDE.md                      # LLM Wiki 規則（給 AI 看）
├── content/                       # ★ 只有這裡會變成網頁
│   ├── index.md  log.md
│   └── wiki/ concepts/ labs/ sources/ overviews/
├── raw/                           # 原始講義、課堂草稿（不公開）
└── templates/                     # Obsidian 範本（不公開）
```

## 第一次設定（約 15 分鐘）

1. **安裝**：[Git](https://git-scm.com/)、[Obsidian](https://obsidian.md/)，並註冊 GitHub 帳號
2. **建 Repo**：在 GitHub 建一個 Public repo，名稱 `DevOps-notes`（不要勾 README）
3. **改設定**：把 `quartz.config.yaml` 裡兩處 `Melvin-Liii` 換成你的帳號
4. **推上去**（在這個資料夾開終端機）：
   ```bash
   git init                                   # 初始化本機 repo
   git add .                                  # 加入所有檔案
   git commit -m "init wiki"                  # 第一次 commit
   git branch -M main                         # 分支命名為 main（deploy.yml 監聽 main）
   git remote add origin https://github.com/Melvin-Liii/DevOps-notes.git
   git push -u origin main                    # 推上 GitHub
   ```
5. **開啟 Pages**：Repo → Settings → Pages → Source 選 **GitHub Actions**
6. 到 **Actions** 分頁看到綠勾後，網站就在：`https://melvin-liii.github.io/DevOps-notes/`
   （如果第一次跑在第 5 步之前失敗，到 Actions 按 **Re-run jobs**）

## Obsidian 設定

1. Obsidian → **Open folder as vault** → 選這個資料夾（已附 `.obsidian/` 設定：新筆記放 `content/wiki/concepts`、使用 wikilink、改檔名自動更新連結）
2. 設定 → 核心外掛 → 開啟 **Templates**（範本資料夾已設為 `templates`）
3. 建議裝社群外掛 **Git**（Vinzent03）：可設定每 N 分鐘自動 commit + push，寫完就自動上線

## 日常流程

1. 上課草稿 / 講義放進 `raw/`
2. 叫 AI（Claude Code 等，會自動讀 `CLAUDE.md`）：「ingest raw/檔名」→ 它會整理成 wiki 頁、加標籤與連結、更新 `index.md` 與 `log.md`
3. 在 Obsidian 檢查、修改（Graph view 看連結關係）
4. `git add . && git commit -m "第03週" && git push` → 約 1–2 分鐘後網站更新

## 本機預覽（選用，需 Node.js 22.22+）

```bash
git clone https://github.com/jackyzha0/quartz.git ../quartz && cd ../quartz
npm ci                                                        # 安裝 Quartz
npx quartz build -d ../DevOps/content -C ../DevOps/quartz.config.yaml --serve
# 開 http://localhost:8080
```

## 標籤與引用

- 標籤用巢狀格式：`類型/概念`、`主題/交換`、`考試/CCNA`（完整清單見 `CLAUDE.md`），網站會自動產生每個標籤的頁面
- 文章之間用 `[[頁面名稱]]` 連結；網站自動顯示 **反向連結（Backlinks）** 與 **關係圖譜（Graph）**
- 檔名不要有空格或「.」
