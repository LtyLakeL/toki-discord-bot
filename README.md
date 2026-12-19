# Toki - Discord Bot

<img src="assets/toki.png" width="128" alt="Toki App 頭像">

Toki 是一款由 LLM 驅動、在本機運行的實驗性 Discord 機器人。它把模型、工具和管理介面整合在同一個 Windows 應用程式，透過 Harness 組織處理流程，按任務調用對應的 Skill。

## 功能

- **圖片與影片製作**，可從文字構思或參考圖片開始。
- **對話記憶圖書館**，預設搜尋所選伺服器全部已索引的訊息，可切換至近期、依相關度或日期排序，並逐頁查閱。另有筆記、每日摘要與頻道摘要。可篩選清單、反白關鍵字、調整字級並閱讀全文。
- **PDF 閱讀**，由 Toki 依文字座標重建行序、雙欄和有框線的表格。掃描頁交給本機視覺模型辨識。複雜的合併儲存格或直排文字仍建議核對原頁。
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

如安裝程式提示缺少執行階段，請先安裝 [Microsoft Visual C++ x64 Redistributable](https://learn.microsoft.com/en-us/cpp/windows/latest-supported-vc-redist/)。

「安裝」會自動驗證本機 Rscript，並在元件清單顯示試算結果。Windows 首次安裝若缺少 R，確認後才會下載並核對 [CRAN 的 Windows 安裝檔](https://cran.r-project.org/bin/windows/base/)。R 是選用元件，只執行固定的統計程式。可以問 Toki「你可以使用 R 統計工具嗎？」或「用 R 統計這個頻道最近七天的訊息量」。

點選主視窗或設定中的文字欄位，按「螢幕鍵盤」或 **Ctrl + Alt + K** 輸入英文、數字、符號和常用中文字。鍵盤只在開啟它的 Toki 視窗中輸入，完整中文輸入請搭配系統輸入法。

### 內建 Skill · 動漫截圖搜尋

在 Discord 直接附上一張動畫截圖，輸入 `@Toki 看動漫截圖`。Toki 會使用 [trace.moe](https://github.com/soruly/trace.moe-api/blob/master/swagger.yaml) 查找作品、集數、時間和相似度。結果可用來核對動畫出處，無法確認人物身分。

在「設定 → Skills → 圖片搜尋」可調整「**上傳你的圖片前先詢問**」。按「儲存並重新啟動」後生效。

- **勾選（預設）**　每次要將圖片送到 trace.moe 前，Toki 都會先詢問。只有原提問者可在兩分鐘內確認。按「不用」、逾時、修改指令或撤下圖片都不會上傳。
- **取消勾選**　符合搜圖要求時，Toki 會直接上傳圖片。附圖說「@Toki 幫我找找看」或「@Toki 你知道他是誰」也會觸發查詢。

一般找圖、回答配圖和搜尋繪圖參考圖只傳送關鍵字，不會詢問上傳許可。繪圖採用參考圖的設定保持不變。

只接受單張直接附件，上限 20 MB、4,000 萬像素。PNG、JPEG、WebP、GIF 及 BMP 會取第一幀，轉成最長邊 1,024 像素以內的 JPEG。服務方會看見圖片內容，不會收到檔名、Discord 連結或對話。查詢失敗不會自動重送或改用其他服務。

這個 Skill 預設啟用。舊版已關閉動漫搜圖的使用者會維持停用，可在同一頁按「恢復動漫搜圖並開啟上傳前詢問」。使用時需開啟網頁搜尋及 Discord 工具，並符合身分組與頻道權限。「僅限指定網站」模式不使用此服務。無需設定 Google API 金鑰。

### 圖書館的附件收錄

在「總覽 → Discord 頻道」可分別設定每個頻道的「圖片收錄」與「文件收錄」。關閉其中一項時，Toki 會暫停該類附件的待下載工作，重新啟動後也會沿用這項設定。重新開啟後，尚未收錄的附件可恢復排程。

例如，關閉圖片收錄並保留文件收錄時，同一則訊息裡的照片會略過，PDF 仍可依設定收錄。關閉收錄不會刪除已封存的訊息或既有附件。動漫截圖搜尋的上傳確認由「設定 → Skills → 圖片搜尋」另行控制。

### 0.58.1 · 統一安裝與檢查

- R 統計工具併入「安裝」頁的環境檢查，直接在元件清單顯示六項試算的結果。首次設定若缺少 R，會先詢問是否安裝。略過後可用「重新執行環境安裝與檢查」再試。
- 移除 Qwen4 MTP 1207 滑桿、提示和草稿模型的下載與啟動流程。升級會清除相關舊設定，保留既有模型檔、Muse 常駐容量與智慧常駐選項。

### 0.58 · 長文件、圖像與短片

- 主模型採用 Muse Glimmer 1.5 30B IQ3_S。「安裝」頁統一準備模型、視覺投影器和影片解碼工具，並檢查文字、圖片及短片輸入。舊版升級後請先執行一次檢查。
- 一般情況下常駐 128K，長任務依資源擴充到 256K、384K 或 512K。閒置後會嘗試回到常駐容量。可用容量受記憶體和顯存影響。
- PDF 文字閱讀上限調整為 512 頁。掃描頁另受 100 頁及處理時間限制，合併附件最多約 50 萬字元。節錄會優先保留相關頁、關聯編號和表格，重要數字仍建議核對原頁。
- 直接提及 Toki 可附圖和一段 MP4、MOV 或 WebM。每段上限 60 秒、20 MB，最多依時間順序抽取 12 幀。理解限畫面，沒有語音辨識。
- 製作新影片時，LTX-2.3 可同時生成聲音。啟用影片音訊後，可在要求中寫明音效或指定無聲。進度、畫面檢查和上傳狀態會顯示在同一則訊息。
- 直接提及且仍在排隊的普通要求，可在 Discord 原地編輯文字。有需要時可另發「@Toki 更正」並寫下改動。編輯舊訊息不會自動重做已完成的工作。
- 調整用語判斷，避免把描述影片或要求動畫風插畫當作製片指令。指定網址時優先讀取該頁，減少多餘搜尋。

[下載 0.58.1 Windows 安裝程式](https://github.com/LtyLakeL/toki-discord-bot/releases/tag/v0.58.1-release)

### 版本說明

[0.56.1-release](https://github.com/LtyLakeL/toki-discord-bot/releases/tag/v0.56.1-release) 修正重啟後可能重新排入已停用的附件下載工作。背景程序也會在下載前再次確認頻道設定。

[0.56.0-release](https://github.com/LtyLakeL/toki-discord-bot/releases/tag/v0.56.0-release) 將動漫截圖搜尋整合為內建 Skill。圖片搜尋只在需要上傳你的圖片時才會詢問，預設開啟確認。

[0.55.0-release](https://github.com/LtyLakeL/toki-discord-bot/releases/tag/v0.55.0-release) 加入 trace.moe 動畫截圖查詢。比對結果依相似度排序，每部作品只顯示最接近的一筆，支援特別篇與多集資料。

[0.53.5-release](https://github.com/LtyLakeL/toki-discord-bot/releases/tag/v0.53.5-release) 修正左側導覽列的 `End` 鍵。現在只會跳到最後一個可見頁面。「Skill 活動」隱藏時會停在「儲存」。設定頁搜尋後也會略過被篩掉的項目，沒有結果時保留原頁。

[0.53.4-release](https://github.com/LtyLakeL/toki-discord-bot/releases/tag/v0.53.4-release) 修正「總覽」的可搜尋訊息數。現在兩頁共用同一份統計，「可搜尋訊息」與「儲存」的「全文索引訊息」數字一致。空白、只有附件或已遺忘的訊息不會增加待索引數。按「儲存」的「重新整理用量」可一起更新兩頁，無須重建索引。

[0.53.3-release](https://github.com/LtyLakeL/toki-discord-bot/releases/tag/v0.53.3-release) 更新了「儲存」頁面。可直接查看所有伺服器的封存日期、訊息數、全文索引、有效筆記和頻道事件。只有附件、沒有文字的訊息也可能被封存，因此封存訊息數與全文索引訊息數可能不同。

磁碟用量按主資料庫、圖片與文件、模型與執行環境、快取及其他檔案分列，範圍限於目前的資料目錄。按「資料位置與搬移」可查看各類別的路徑。單獨搬移訊息封存時，筆記、全文索引和附件檔仍留在原目錄。完整備份在「設定 › 儲存」。

[0.53.2-release](https://github.com/LtyLakeL/toki-discord-bot/releases/tag/v0.53.2-release) 修正了「最早」和「最新」訊息的查找順序。Toki 會按時間排列全部符合條件的已收錄訊息，再挑出有權讀取的結果。已遺忘的訊息會排除。直接詢問日期時，Toki 使用執行電腦的本機時區。

可以試試「請查本伺服器圖書館，找出含有『讀書會』的最早和最新訊息，只回傳這兩個日期」。加上「本頻道」可限制範圍。[更早版本](https://github.com/LtyLakeL/toki-discord-bot/releases)

## 授權

Toki 自有內容採用 [PolyForm Noncommercial 1.0.0](LICENSE.md)，供非商業用途使用。第三方元件適用各自的授權。

Windows 發行版隨附的元件、版本及授權原文，請見[第三方授權清單](THIRD_PARTY_NOTICES.md)。
