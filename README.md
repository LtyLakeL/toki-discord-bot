# Toki - Discord Bot

<img src="assets/toki.png" width="108" alt="Toki App 頭像" align="right">

Toki 是一站式部署、在 Windows 本機執行的實驗性 Discord 機器人。你可以在頻道裡請它回查對話、讀文件、上網找資料、分析數據，或用文字和參考圖製作圖片與短片，不需要手動配置麻煩的環境。

**[下載 Windows x64 安裝程式](https://github.com/LtyLakeL/toki-discord-bot/releases/download/v0.63.0-release/Toki-0.63.0-release-Setup.exe)**

## 安裝與升級

**最低支援配置**　Windows 64 位元、NVIDIA GeForce RTX 5080 Laptop GPU、32 GB 系統記憶體。請自備 Discord Bot Token。模型需另行下載，所需空間依啟用的功能而定。

1. 執行 `Toki-0.63.0-release-Setup.exe`。若提示缺少執行階段，請安裝 [Microsoft Visual C++ x64 Redistributable](https://learn.microsoft.com/en-us/cpp/windows/latest-supported-vc-redist/)。
2. 將機器人加入伺服器，啟用 **Server Members Intent** 和 **Message Content Intent**。在 Toki 的「設定 → Discord」填入 Bot Token，勾選「連線到 Discord」，按「儲存並重新啟動」。
3. 開啟「安裝」，依提示下載並檢查主模型、視覺模組和執行環境。動態網頁爬蟲預設開啟，會隨環境安裝準備 Chromium。R 統計工具可略過，日後再安裝。
4. 在「總覽 → Discord 頻道」選擇要監控的頻道。在該頻道輸入 `/help` 查看用法，或直接提及 `@Toki` 提問。

**從舊版升級**　建議先到「設定 → 儲存」做完整備份。安裝新版後，在「安裝」按「重新執行環境安裝與檢查」。已啟用影片功能的使用者會另下載約 617 MB 的 CLAP 音軌比對模型。升級會保留原有的生圖步數、模型檔和語氣 LoRA。

[使用指南與 Discord 範例](USAGE.md) · [授權條款](LICENSE.md) · [第三方聲明](THIRD_PARTY_NOTICES.md)

## 更新紀錄

| 版本 | 更新重點 |
| --- | --- |
| [0.63.0](https://github.com/LtyLakeL/toki-discord-bot/releases/tag/v0.63.0-release) | 動態網頁爬蟲移至「安裝」，預設自動準備。Muse 可連續調用工具，常駐 256K，按需擴至 512K。網路搜尋預設僅查外部事實。 |
| [0.60.3](https://github.com/LtyLakeL/toki-discord-bot/releases/tag/v0.60.3-release) | 加快跨語言回查與參考圖來源讀取，讓覆核直接比對原文。 |
| [0.60.2](https://github.com/LtyLakeL/toki-discord-bot/releases/tag/v0.60.2-release) | 保留指定的圖片背景，檢查成片音軌，改善跨語言回查。 |
| [0.60.1](https://github.com/LtyLakeL/toki-discord-bot/releases/tag/v0.60.1-release) | 生圖和編輯共用 Noct Q V4，支援手部姿勢參考與 R 樣本分析。 |
| [0.58.1](https://github.com/LtyLakeL/toki-discord-bot/releases/tag/v0.58.1-release) | R 安裝與檢查併入安裝頁，移除舊版 MTP 設定。 |
| [0.58](https://github.com/LtyLakeL/toki-discord-bot/releases/tag/v0.58-release) | 改用 Muse，常駐 128K、按需擴至 512K，支援長 PDF 和短片輸入。 |
| [0.56.1](https://github.com/LtyLakeL/toki-discord-bot/releases/tag/v0.56.1-release) | 修正重啟後已停用的附件收錄仍會排程下載的問題。 |
| [0.56.0](https://github.com/LtyLakeL/toki-discord-bot/releases/tag/v0.56.0-release) | 內建動漫截圖搜尋，預設上傳前先詢問提問者。 |
| [0.55.0](https://github.com/LtyLakeL/toki-discord-bot/releases/tag/v0.55.0-release) | 可用動畫截圖查找作品、集數和出現時間。 |
| [0.53.5](https://github.com/LtyLakeL/toki-discord-bot/releases/tag/v0.53.5-release) | 修正導覽列按 End 會跳到隱藏頁面的問題。 |
| [0.53.4](https://github.com/LtyLakeL/toki-discord-bot/releases/tag/v0.53.4-release) | 統一總覽與儲存頁的可搜尋訊息統計。 |
| [0.53.3](https://github.com/LtyLakeL/toki-discord-bot/releases/tag/v0.53.3-release) | 儲存頁新增圖書館收錄範圍、索引進度和分類用量。 |
| [0.53.2](https://github.com/LtyLakeL/toki-discord-bot/releases/tag/v0.53.2-release) | 從全部符合條件的訊息找出最早或最新紀錄。 |
| [0.53.1](https://github.com/LtyLakeL/toki-discord-bot/releases/tag/v0.53.1-release) | 預設搜尋所有已收錄日期，可按時間或相關度排序。 |
| [0.53.0](https://github.com/LtyLakeL/toki-discord-bot/releases/tag/v0.53.0-release) | 重整記憶圖書館，改善雙欄 PDF 和表格閱讀。 |
| [0.52.3](https://github.com/LtyLakeL/toki-discord-bot/releases/tag/v0.52.3) | 首個 Windows 公開版，整合對話、圖像、影片、記憶和 R 統計。 |
