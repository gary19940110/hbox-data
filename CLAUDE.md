# hbox-system 工作規則

## 使用者
- 行業：房仲（台灣）
- 溝通：用繁體中文，回覆只講重點，盡量減少字數。

## 預設環境
- 所有對話預設在 `hbox-system` 環境開啟。
- 所有房地產相關工作（物件、客戶、帶看、斡旋、實登、社區分析等）一律在此環境執行。
- Remote Control 預設開啟（手機、電腦皆然）。

## 授權
- 已授權自動執行所有任務，不需逐項確認。
- 例外：**方案要修改時，一定要先問我**，我同意才改。

## 資料夾結構（本機 `C:\Users\user\hbox-system`，大環境，本身不是 repo）
- `hbox-data/`：公開，可公開內容、追蹤台連結 → GitHub 公開 repo `hbox-data`；`tracker/` 是客戶追蹤台頁面（GitHub Pages，只放程式碼，絕不放客戶資料）
- `hbox-system-private/`：私人，客戶資料、機密設定 → GitHub 私人 repo `hbox-system-private`
- `hbox-system-private/customer-tracker/`：客戶追蹤台（含客戶資料，僅限私人）；資料檔 `data/tracker.json` 由追蹤台頁面直接讀寫，改之前先 `git pull`
- `threads-bot/`：Threads 自動發文系統 → GitHub 公開 repo `threads-bot`（GitHub Actions 運作中，中控台 https://gary19940110.github.io/threads-bot/；專案自己的 `CLAUDE.md` 有詳細說明；機器人每小時自動 commit，改之前先 `git pull`）
- `找物件/`：找社區在售物件、社區資料庫（聖斌分享的模組，有自己的 `CLAUDE.md`）→ GitHub 私人 repo `hbox-find-listings`，**不可公開**
- `房地小賴/`：依追蹤台買方條件用房地小賴篩物件（有自己的 `CLAUDE.md`）→ GitHub 私人 repo `hbox-fangdi`；篩選結果（含客戶名）存 `hbox-system-private/房地小賴篩選/`
- `astrology-master/`：占星、八字、紫微、奇門、梅花、塔羅易經定局的命理與占卜工具（Claude Code 技能與占卜網頁，有自己的 `README.md`；阿斌是協作者）→ GitHub 私人 repo `astrology-master`；**只放程式，不放客戶出生資料**；本機 `~/.claude/skills/astrology-master/` 是連到這個資料夾的目錄連結（只有一份，改這裡就是改技能）
- `market-videos/`：追蹤市場分析師（Allen Reminick、Ed Yardeni），排程任務「【每日】市場影片中文摘要」每天 08:00 抓新影片／文章、寫繁中摘要到 `summaries/`、對帳預測（`scorecard.md`） → GitHub 私人 repo `market-videos`；加頻道改 `channels.json`
- `AI-影片製作/`：AI 影音製作系統（剪輯引擎、動態設計、特效庫、品牌美學、失敗案例、影片 Skills） → GitHub 私人 repo `ai-video-studio`；方案在 `docs/`；**影片、模型、渲染檔不進 git**（放 `D:\video-lab\`），原始素材只讀不動
- `landing-pages/`：建案／物件登記頁（GitHub Pages https://gary19940110.github.io/landing-pages/ ）→ GitHub 公開 repo `landing-pages`；只放頁面與公開素材，**不放客戶資料**；名單由 Apps Script 收進私人試算表「建案登記頁名單（阿正）」，收件程式在 `hbox-system-private/landing-leads/`
- 其他部分放在 `hbox-system/` 下，另建資料夾。

## 工作流程
1. 所有任務、修改、工作相關資料，都存在 `hbox-system` 資料夾內。
2. 完成後 commit 並推上 GitHub（帳號 `gary19940110`）。
3. 私人資料只能進 `hbox-system-private`，**絕不可推到公開 repo**。推送前檢查路徑。
4. commit 訊息簡短，說明改了什麼。
5. 在 `hbox-system` 下新建資料夾時，自動建對應 GitHub repo 並推上去（預設私人，確定可公開才建公開），並更新上方資料夾結構。
6. `CLAUDE.md` 的備份副本放在 `hbox-data/CLAUDE.md`，修改時兩處同步。
