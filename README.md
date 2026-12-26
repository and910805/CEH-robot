# CEH-robot｜在 LINE 練習選擇題

用 Google Sheets 管理題庫，透過 LINE 作答，想一次練多題時再產生 Google 表單。核心邏輯使用 Google Apps Script。除了證照複習，也可以換成自己設計的英文單字或課堂測驗。

## 先試一題

建立名為 `Sheet1` 的工作表。第一列是欄位名稱，第二列開始每列放一道題目。下列為自製示例，專案不含正式考題。

| 題號 | 題目 | 選項 A | 選項 B | 選項 C | 選項 D | 正解 |
| --- | --- | --- | --- | --- | --- | --- |
| 1 | 哪個副檔名常用於逗號分隔的表格資料？ | .png | .csv | .mp3 | .gif | B |

在完成設定的 LINE 聊天室輸入 `開始`，看到上面這題時回覆 `B`，就能對照第七欄的正解。若想把題目做成一份表單，輸入 `build` 再回覆 `1`。

[查看題庫欄位截圖](https://github.com/user-attachments/assets/9f5f88fd-a9e8-4fea-a109-be46c3404519)

## 檔案與設定

| 檔案 | 用途 |
| --- | --- |
| [src/main.gs](src/main.gs) | 處理 LINE 事件、出題、判題、翻譯、錯題回顧與表單建立。 |
| [src/appsscript.json](src/appsscript.json) | Apps Script 執行環境、時區與權限設定。 |
| [config.example.js](config.example.js) | 設定格式示例，實際設定只存放在自己的環境。 |

1. 在自己的 [LINE Developers Console](https://developers.line.biz/console/) 準備 Messaging API 頻道。可參考 [LINE Messaging API 文件](https://developers.line.biz/en/docs/messaging-api/)。
2. 將自製或已獲授權的題目放入 `Sheet1`，確認四個選項與 A 至 D 的正解欄位對齊。若從其他格式轉入，可先清理重複標題和空白列。
3. 在 Apps Script 專案中加入主程式，依範例提供 `CONFIG` 內的 `CHANNEL_ACCESS_TOKEN` 與 `SS_ID`。使用自己的試算表 ID，請勿將設定值提交到 Git。
4. 核對專案資訊清單與必要的 Google Sheets、Forms、Drive 權限，完成授權。也可使用 [clasp](https://github.com/google/clasp) 同步。
5. 部署為網頁應用程式，將部署網址設為 LINE 的 Webhook URL。先用獨立測試頻道與虛構題目驗收。

## 指令速查

| 在 LINE 輸入 | 功能 |
| --- | --- |
| `功能` | 顯示指令提示 |
| `開始`、`下一題` | 開始練習或跳題 |
| `A`、`B`、`C`、`D` | 送出答案 |
| `翻譯` | 將題目翻成中文 |
| `回顧錯題`、`結束` | 查看錯題與正解，或結束並統計結果 |
| `form` | 建立表單，預設目標為 50 題，實際數量受有效題目數限制 |
| `build` | 輸入要建立的題數 |

每次建立表單都會新增檔案，請定期整理 Google Drive。題目翻譯也會使用 Apps Script 的服務配額。

## 延伸閱讀與貢獻

[我的 CEH v13 準備心得](https://github.com/and910805/CEH-V13-) 記錄了當初為什麼做這個工具。歡迎用 Issue 或 Pull Request 回報問題，範例請使用虛構題目與假資料。

## 授權

MIT License
