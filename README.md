# CKC102 資安工程班 學習部落格

網站：https://melvin-liii.github.io/DevOps-notes/

在 Obsidian 寫文章 → AI agent 歸檔、檢查 → 我看報告回 OK → push 到 GitHub → GitHub Actions 用 Quartz 排成網頁 → 發佈到 GitHub Pages。

## 這個 repo 裡有什麼

```
content/                         # 公開的學習文章（只有這裡會變成網頁）
└── images/                      # 文章用的截圖
AGENTS.md                        # 給 AI agent 的規則
quartz.config.yaml               # 網站設定（標題、語系、網址）
.github/workflows/deploy.yml     # push 後自動建置與部署
```

原始素材（raw）和 AI 整理的 wiki 只留在自己電腦，不在這個 repo 裡。

## 發一篇文章

```bash
git add .                         # 加入新文章
git status                        # 確認清單裡只有要公開的檔案
git commit -m "新增文章：XXX"      # 存檔，說明寫清楚
git push                          # 上傳；約 1 分鐘後網站更新
```
