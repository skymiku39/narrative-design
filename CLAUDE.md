# narrative-design

劇情設計的方法筆記，給寫劇情、做遊戲設計的人參考。只有文件，沒有程式。

## 結構
- `docs/`：每份文件記一個方法或一組相關的模式。跨方法的整理與延伸草案另成一份，目前是 `other-methods-and-extensions.md`。
- `README.md` 的文件表列出每份文件的狀態（結論或草案），新增或改動文件時一併更新。

## 慣例
- 記錄討論內容時，寫明日期，不寫參與者的名稱，區分「討論的結論」與「Claude 提出的草案」，草案要明確標示。
- 方法本身不綁定特定作品。引用作品設定當例子時，連到該作品 repo 的檔案（例如 vessel），不要把設定複製進來。

## 注意事項
- 主目錄在 NAS 共用資料夾的 `narrative-design`。每個人掛載 NAS 的磁碟代號不同（例如 `Y:`、`Z:`），文件裡不要寫死磁碟代號。
- git 對 NAS 上的 repo 可能回報 dubious ownership。可以把自己的路徑加進全域 `safe.directory`，或在單次指令加 `-c safe.directory=*`。
- repo 是公開的（`skymiku39/narrative-design`），不要放未公開的設定或私人資料。
