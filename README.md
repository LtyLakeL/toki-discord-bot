# Toki - Discord Bot

<img src="assets/toki.png" width="108" alt="Toki App 頭像" align="right">

Toki 是在 Windows 本機執行的實驗性 Discord 機器人。你可以在頻道裡請它回查對話、讀文件、上網找資料、分析數據，或用文字和參考圖製作圖片與短片。

**[下載 Windows x64 安裝程式](https://github.com/LtyLakeL/toki-discord-bot/releases/download/v0.60.2-release/Toki-0.60.2-release-Setup.exe)** · [0.60.2 發行說明](https://github.com/LtyLakeL/toki-discord-bot/releases/tag/v0.60.2-release) · [所有版本](https://github.com/LtyLakeL/toki-discord-bot/releases)

## 安裝與升級

**最低支援配置**　Windows 64 位元、NVIDIA GeForce RTX 5080 Laptop GPU、32 GB 系統記憶體。請自備 Discord Bot Token。模型需另行下載，所需空間依啟用的功能而定。

1. 執行 `Toki-0.60.2-release-Setup.exe`。若提示缺少執行階段，請安裝 [Microsoft Visual C++ x64 Redistributable](https://learn.microsoft.com/en-us/cpp/windows/latest-supported-vc-redist/)。
2. 將機器人加入伺服器，啟用 **Server Members Intent** 和 **Message Content Intent**。在 Toki 的「設定 → Discord」填入 Bot Token，勾選「連線到 Discord」，按「儲存並重新啟動」。
3. 開啟「安裝」，依提示下載並檢查主模型、視覺模組和執行環境。R 統計工具可略過，日後再安裝。
4. 在「總覽 → Discord 頻道」選擇要監控的頻道。在該頻道輸入 `/help` 查看用法，或直接提及 `@Toki` 提問。

**從舊版升級**　建議先到「設定 → 儲存」做完整備份。安裝新版後，在「安裝」按「重新執行環境安裝與檢查」。已啟用影片功能的使用者會另下載約 617 MB 的 CLAP 音軌比對模型。升級會保留原有的生圖步數、模型檔和語氣 LoRA。

## 在 Discord 試試看

| 想做的事 | 訊息範例 |
| --- | --- |
| 回查對話 | `@Toki 剛才英文討論裡，大家約好幾點集合？請附上原句。` |
| 閱讀 PDF | 附上文件，輸入 `@Toki 比較這兩張表的樣本數，列出頁碼。` |
| 上網搜尋 | `@Toki 查一下香港天文台的週末天氣預報，附上來源。` |
| 用 R 分析 | 附上兩欄數值的 CSV，輸入 `@Toki 用 R 計算兩欄的 Spearman 相關係數。` |
| 繪圖或修圖 | 附上照片，輸入 `@Toki 只參考人物的姿勢，畫一幅以雨夜車站為背景的水彩畫。` |
| 製作有聲短片 | `@Toki 做一段雨滴落在水窪的短片。只留雨聲和濺水聲，不要配樂。` |
| 管理頻道 | `@Toki 建立一個叫「讀書會」的文字頻道。` 需要相應權限並確認後才會執行。 |

**要改剛才的要求？** 還在排隊時，可直接編輯原訊息並保留開頭的 `@Toki`。工作開始後，編輯原訊息不會重跑。可在同一頻道另發 `@Toki 更正，背景換成清晨的碼頭`，沿用上一項要求與附件。要改更早的任務，請回覆該則訊息並寫明更正內容。一般新訊息會另開一輪。

## 功能與限制

<details>
<summary><strong>對話、圖書館與附件收錄</strong></summary>

- Muse Glimmer 1.5 30B IQ3_S 預設常駐 128K。長任務可依可用記憶體和顯存擴充至 256K、384K 或 512K，閒置後嘗試回到常駐容量。回覆語氣由獨立模型處理，可載入自備 LoRA。發行版不含作者的私人 LoRA。
- 回顧較早的對話時，Toki 會在提問者可讀的範圍內，以本機模型找出不同語言的相關原文。提供原詞或代號有助定位。
- 圖書館可依關鍵字、日期或相關度查閱已索引的訊息，也能閱讀筆記與摘要。「總覽 → Discord 頻道」可分別開關「圖片收錄」和「文件收錄」。關閉後會暫停該類下載，已收錄的資料會保留。

</details>

<details>
<summary><strong>文件、短片閱讀與 R 統計</strong></summary>

- PDF 最多讀取 512 頁，掃描頁另限 100 頁。附件合計上限約 50 萬字元。掃描頁、複雜表格和直排文字可能辨識有誤，重要數字請核對原頁。
- 提問時可附一段 MP4、MOV 或 WebM，最長 60 秒、最大 20 MB。Toki 依時間順序抽看最多 12 幀，只分析畫面。
- 「安裝」會檢查本機 Rscript 並試算。缺少 R 時，經你同意後才會從 [CRAN](https://cran.r-project.org/bin/windows/base/) 下載及核對安裝檔。
- 可貼上數列或附一份 CSV／TXT，最多兩欄，每欄 5,000 筆。支援描述統計、Welch／配對／單樣本對零 t 檢定、Pearson／Spearman 相關與簡單線性迴歸。只執行內建方法。頻道每日發言量依 UTC 統計，範圍限於已收錄的訊息。

</details>

<details>
<summary><strong>圖片生成、原圖編輯與影片聲音</strong></summary>

- 照片、動漫插畫和單張原圖編輯共用 Noct Q V4。新安裝預設生圖 25 步，原圖編輯固定 35 步。編輯時最長邊為 1,024 像素，輸出恢復原尺寸，細節或其他區域仍可能改變。
- 可分開指定參考圖的用途和新背景。只借用姿勢時，Toki 會另行檢查成圖中的場景。啟用姿勢控制後，DWPose 可估算最多兩人的姿勢與每手 21 個關節點，重疊或遮擋的手指仍可能畫錯。
- 啟用影片音訊後，LTX-2.3 可生成有聲短片，也可指定無聲。啟用品質檢查時，CLAP 會比對成片音軌與你指定保留或排除的聲源。對白細節與音畫同步仍需試聽確認。

</details>

<details>
<summary><strong>動漫截圖搜尋與上傳權限</strong></summary>

直接附一張動畫截圖並輸入 `@Toki 看動漫截圖`，即可透過 [trace.moe](https://github.com/soruly/trace.moe-api/blob/master/swagger.yaml) 查找候選片名、集數、時間和相似度。結果無法確認人物身分。

「設定 → 技能（Skills）→ 圖片搜尋」預設勾選「上傳你的圖片前先詢問」。只有提問者能在兩分鐘內確認。拒絕、逾時、修改指令或撤下圖片都不會上傳。**取消勾選後，符合搜圖要求的圖片會直接送往 trace.moe。** 變更後請按「儲存並重新啟動」。

- 只接受單張直接附件，上限 20 MB、4,000 萬像素。PNG、JPEG、WebP、GIF 或 BMP 會取第一幀，轉成最長邊 1,024 像素以內的 JPEG。Toki 會送出圖片內容，並移除原始檔名與中繼資料。Discord 連結和對話不會一併上傳。查詢失敗不會自動重送。
- 使用前須啟用網頁搜尋與 Discord 工具，並符合身分組與頻道權限。「僅限指定網站」模式下無法使用。舊版若已停用，可在同頁按「恢復動漫搜圖並開啟上傳前詢問」。
- 一般找圖、回答配圖與搜尋繪圖參考只傳送關鍵字。圖書館的「圖片收錄」開關與上傳確認分開管理。

</details>

## 支援與授權

點選 Toki 的文字欄位後，按 **Ctrl + Alt + K** 可開啟螢幕鍵盤。完整中文輸入請搭配系統輸入法。

回報問題時，請附上版本、發生時間、重現步驟及已遮蔽私人資料的截圖。請勿公開 Bot Token。

Toki 自有內容採用 [PolyForm Noncommercial 1.0.0](LICENSE.md)，限非商業用途。請參閱[版權聲明](NOTICE)及[第三方授權清單](THIRD_PARTY_NOTICES.md)。第三方元件與模型依各自的條款提供。
