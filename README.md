# Toki - Discord Bot

<img src="assets/toki.png" width="128" alt="Toki App 頭像">

Toki 是一款由 LLM 驅動、在本機運行的實驗性 Discord 機器人。它把模型、工具和管理介面整合在同一個 Windows 應用程式，透過 Harness 組織處理流程，按任務調用對應的 Skill。

## 功能

- **圖片與影片製作**，可從文字構思或參考圖片開始。
- **對話記憶圖書館**，收錄指定頻道的對話，供後續搜尋及回覆時引用。
- **R 統計模組**，透過本機 R 執行統計分析，例如整理頻道訊息量。
- **Discord 行動**，可依權限在確認後建立頻道、操作討論串、管理投票等。
- **回覆風格**，可載入自備的 LoRA。作者以個人資料訓練的 LoRA 僅供私人使用。

## 最低需求

- Windows 64 位元
- NVIDIA GeForce RTX 5080 Laptop GPU
- 32 GB 系統記憶體

這是目前的開發及最低支援配置。首次設定會依啟用的功能下載所需模型和執行環境，並需要自備 Discord Bot Token。

## 安裝

從 [Releases](https://github.com/LtyLakeL/toki-discord-bot/releases/latest) 下載並執行 Windows 安裝 EXE。開啟 Toki 後，在「設定 → Discord」填入 Bot Token，再依「安裝」頁提示準備所需模型。

如安裝程式提示缺少執行階段，請先安裝 [Microsoft Visual C++ x64 Redistributable](https://learn.microsoft.com/en-us/cpp/windows/latest-supported-vc-redist/)。R 統計使用本機已安裝的 R。需要螢幕輸入時，可按 **Win + Ctrl + O** 開啟 [Windows 內建的螢幕小鍵盤](https://support.microsoft.com/en-gb/accessibility/windows/windows-keyboard-shortcuts-for-accessibility)。

## 授權

Toki 自有內容採用 [PolyForm Noncommercial 1.0.0](LICENSE.md)，供非商業用途使用。第三方元件適用各自的授權。

Windows 發行版隨附的元件、版本及授權原文，請見[第三方授權清單](THIRD_PARTY_NOTICES.md)。
