# narrative-design

劇情設計的方法筆記，給寫劇情、做遊戲設計的人參考。只有文件，沒有程式。

## 結構
- `docs/` 的文件分三類，`README.md` 的文件表照這三類列出：
  - 方法：每份記一個方法或一組相關的模式。`story-design-method.md` 記討論的結論（模式一、二）；`stage-first-method.md` 記提出者在問答裡的回答（模式三），文內用〔述〕標出，其餘是草案；`stage-first-flows.md` 是模式三各理念的操作流程，全部是草案；`world-building.md` 記提出者對世界觀怎麼建的回答，同樣用〔述〕標出，其餘是草案；`from-zero.md`（從零找起手點）、`outline-to-scenes.md`（結局、分場、節奏）、`other-methods-and-extensions.md`、`player-choice.md`、`iteration.md` 是草案。
  - 範例：把方法實際跑一遍或拿現成的設定對照，檔名以 `example-` 開頭。`example-little-red-riding-hood.md` 用自編的童話跑模式二。`example-divine-war.md` 和 `example-stage-first-run.md` 引用 vessel 公開的設定，只摘最少的內容並連結；裡面標明是示範的內容不是該作品的設定。`example-lighthouse.md`、`example-ghostwriter.md`、`example-memory-lamps.md` 是照方法的步驟逐步做的範例：提出者給框架（標〔述〕），Claude 補細節，題材為示範而編。2026-12-16 之後的範例（`example-river-fleet.md`、`example-bookshop.md`、`example-night-pharmacy.md`、`example-snowflake.md`、`example-structure-templates.md`、`example-routes.md` 等）做法相同，但沒有提出者的框架，全部是 Claude 的草案；船隊的多人協作部分是模擬的。
  - 工具：`choosing.md`（入口，依狀況選做法）、`templates.md`（範本）、`symptoms.md`（症狀對照表）、`glossary.md`（詞彙表）。這幾份主要整理其他文件已有的內容（新增的欄位在文內標明），其他文件改了流程或用詞時要一併更新。
- 專案的定位是「依需求和狀況選用的做法集合」，不是一套固定流程。新增做法時，在 `choosing.md` 補上什麼狀況下用它。
- `README.md` 的文件表列出每份文件的狀態（結論、提出者的回答或草案），新增或改動文件時一併更新。

## 慣例
- 記錄討論內容時，寫明日期，不寫參與者的名稱，區分「討論的結論」「提出者的回答」與「Claude 提出的草案」，草案要明確標示。
- 範例以方法文件為主：照方法現有的步驟寫範例，不拿範例回頭改方法文件。照做時遇到的狀況只記在該範例最後一節。
- 方法本身不綁定特定作品。引用作品設定當例子時，連到該作品 repo 的檔案（例如 vessel），不要把設定複製進來。

## 注意事項
- 主目錄在 NAS 共用資料夾的 `narrative-design`。每個人掛載 NAS 的磁碟代號不同（例如 `Y:`、`Z:`），文件裡不要寫死磁碟代號。
- git 對 NAS 上的 repo 可能回報 dubious ownership。可以把自己的路徑加進全域 `safe.directory`，或在單次指令加 `-c safe.directory=*`。
- repo 是公開的（`skymiku39/narrative-design`），不要放未公開的設定或私人資料。
