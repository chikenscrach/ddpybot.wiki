# DDPYBOT 文件

本目錄整理 DDPYBOT 的操作、設定、部署與開發文件。README 只保留專案入口資訊，細節依用途分頁維護。

## 文件分類

| 分類 | 說明 |
| --- | --- |
| [指令參考](/chikenscrach/ddpybot/wiki/Commands) | 使用者、管理員與 Bot owner 可用指令 |
| [設定指南](/chikenscrach/ddpybot/wiki/Configuration) | 環境變數、一般設定與音樂參數 |
| [音樂與 YouTube](/chikenscrach/ddpybot/wiki/Music-and-YouTube) | 播放流程、播放紀錄與快速重播、快取、403、cookies 與 PO Token |
| [Owner Dashboard](/chikenscrach/ddpybot/wiki/Dashboard) | OAuth2、Ping 分析、音樂控制與播放紀錄、設定寫入與 Docker 啟用 |
| [部署指南](/chikenscrach/ddpybot/wiki/Deployment) | Docker、本機部署、Discord 權限與 Intent |
| [架構與開發](/chikenscrach/ddpybot/wiki/Architecture-and-Development) | 分層架構、技術棧、測試、CI 與日誌 |

## 功能概覽

DDPYBOT 目前包含：

- AI 對話：OpenRouter / Groq。
- YouTube 音樂播放、單曲／清單循環、播放紀錄與快速重播、本機快取。
- 中央氣象署地震資訊。
- PTT 文章抓取與備份來源切換。
- Danbooru 圖片搜尋。
- 每日隨機標記、排行榜與統計。
- 各伺服器可設定通知頻道或停用的機器人啟動通知。
- Discord 互動式 Views 與資訊面板。
- Bot owner 專用 Web Dashboard，提供 Ping 分析、音樂控制與播放紀錄查詢。

## 文件維護原則

- README：只放專案定位、核心功能、快速開始與文件入口。
- Wiki：放完整指令、設定、部署、疑難排解與開發細節。
- 範例值以 `.env.example`、`setting.json.example` 與實際程式碼為準。
- 敏感資訊不得提交至 Git。
