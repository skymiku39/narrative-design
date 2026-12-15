# narrative-design

劇情設計的方法筆記：怎麼開發劇情故事。裡面有好幾種做法，依自己的需求和目前的狀況選用，不是一套要從頭照做到尾的流程。

只有 Markdown 文件，不需要安裝。流程圖用 Mermaid，在 GitHub 上直接顯示。

## 從這裡開始

先讀 [docs/choosing.md](docs/choosing.md)。它依「手上已經有什麼、劇情多長、走向要定到多死、是不是遊戲、要檢查到什麼程度、劇情成形之後」列出要做的選擇，每個選擇指到對應的文件，開頭有一張整體的流程圖，最後列了各階段涵蓋到什麼程度。

從頭到尾的大致順序：

| 階段 | 看哪一份 |
| --- | --- |
| 什麼都還沒有 | [docs/from-zero.md](docs/from-zero.md) |
| 要建世界觀 | [docs/world-building.md](docs/world-building.md) |
| 有了起手點，做出人物、衝突與劇情 | 模式一、二：[docs/story-design-method.md](docs/story-design-method.md)；模式三：[docs/stage-first-method.md](docs/stage-first-method.md) |
| 決定結局、分場、調節奏 | [docs/outline-to-scenes.md](docs/outline-to-scenes.md) |
| 遊戲裡玩家可以做決定 | [docs/player-choice.md](docs/player-choice.md) |
| 改了之後要重查什麼 | [docs/iteration.md](docs/iteration.md) |
| 哪裡不對勁 | [docs/symptoms.md](docs/symptoms.md) |

台詞、演出與分鏡不在目前的範圍。

## 文件

內容的來源分三種，各文件的「狀態」欄照這個標：

- **討論的結論**：2026-11-24 的討論。
- **提出者的回答**：2026-12-12 的問答，2026-12-14 補問了幾題，文內標〔述〕。
- **草案**：Claude 提出或整理的內容，還沒有經過討論，也沒有拿實際的劇情試過。

### 方法

| 文件 | 內容 | 狀態 |
| --- | --- | --- |
| [docs/story-design-method.md](docs/story-design-method.md) | 模式一、模式二：從世界觀推出故事、先寫故事再檢查人物。給別人用的入門法 | 討論的結論。其中「怎麼加入遊戲需求」一節是草案；模式二的流程圖有一處 Claude 的修改，見文內補記；標「2026-12-12 補記」的幾處記的是提出者的回答 |
| [docs/stage-first-method.md](docs/stage-first-method.md) | 模式三：先架場子，從重要節點延伸。提出者自己實際在用的做法 | 提出者的回答，加上 Claude 整理的草案，文內逐段標明 |
| [docs/stage-first-flows.md](docs/stage-first-flows.md) | 模式三的操作流程：把推演、填充、選節點、定走向、主角位置、三種要素、多層說法、伏筆、狀態標記、多人衝突各畫成一張可以照做的流程 | 草案。從提出者的理念推出來的，提出者沒有看過 |
| [docs/world-building.md](docs/world-building.md) | 世界觀怎麼建：要做到多完整、一定要有的三樣東西、四種起點、加新設定前的檢查、怎麼分類、怎麼給作品取用 | 提出者的回答，加上 Claude 的草案，文內逐段標明 |
| [docs/from-zero.md](docs/from-zero.md) | 從零開始：什麼都還沒有時，怎麼找出一個起手點 | 草案 |
| [docs/outline-to-scenes.md](docs/outline-to-scenes.md) | 從大綱到分場：決定結局、把節點排成場次、調整節奏 | 草案。引用提出者回答的地方標〔述〕 |
| [docs/other-methods-and-extensions.md](docs/other-methods-and-extensions.md) | 其他常見的劇情設計方法、模式一、二的五個延伸，以及延伸和模式三的對照 | 草案。出處 2026-12-14 用網路資料核對過一輪，沒有讀原書 |
| [docs/player-choice.md](docs/player-choice.md) | 玩家的選擇：玩家操作的角色怎麼檢查，三種處理方式各自怎麼做 | 草案 |
| [docs/iteration.md](docs/iteration.md) | 迭代與協作：改了什麼要重跑哪些檢查、人物很多時怎麼做、多人一起寫時誰維護哪張表 | 草案 |

### 範例

| 文件 | 內容 | 狀態 |
| --- | --- | --- |
| [docs/example-little-red-riding-hood.md](docs/example-little-red-riding-hood.md) | 用「小紅帽與不吃人的大灰狼」把模式二跑一遍，再從人物起手試一次，並記下對方法的觀察 | 草案。設定只為示範而編 |
| [docs/example-lighthouse.md](docs/example-lighthouse.md) | 用「燈塔管理員」照從零開始、模式一、大綱到分場的步驟，從一顆種子做到分場表。短篇的純故事 | 框架是提出者的回答，細節是 Claude 補的草案，文內逐段標明。設定只為示範而編 |
| [docs/example-ghostwriter.md](docs/example-ghostwriter.md) | 用「代筆人」照模式二與延伸、玩家的選擇、大綱到分場的步驟，從主線做到分場表。視覺小說的短篇 | 框架是提出者的回答，細節是 Claude 補的草案，文內逐段標明。設定只為示範而編 |
| [docs/example-memory-lamps.md](docs/example-memory-lamps.md) | 用「記憶燈與修理匠」照世界觀怎麼建、模式三的流程、加入遊戲需求、大綱到分場、迭代的步驟，從一條規則和一個玩法做到分場表，再改一次劇情。有玩法的遊戲，中篇 | 提出者給的是原則，設定是 Claude 補的草案，文內逐段標明。設定只為示範而編 |
| [docs/example-river-fleet.md](docs/example-river-fleet.md) | 用「河上的船隊」照情境包、方式二、人物分級、多人設定衝突、迭代的步驟，做一個走向不預先定的遊戲局面，補前三份沒做到的部分 | 草案。沒有提出者給的框架，設定都是 Claude 編的；多人協作的部分是模擬的 |
| [docs/example-bookshop.md](docs/example-bookshop.md) | 用「舊書店的訂書單」照從零開始的第三步（種子相撞、加限制）、延伸一從主題起手的路線、結構模板、調動呈現順序的步驟做一遍，補前面範例沒走到的路。純故事短篇 | 草案。沒有提出者給的框架，設定都是 Claude 編的 |
| [docs/example-night-pharmacy.md](docs/example-night-pharmacy.md) | 用「夜班藥局」從症狀對照表的「分支越寫越多」出發，照玩家的選擇裡的分支後收束與片段式敘事各做一次。以文字為主的遊戲短篇 | 草案。沒有提出者給的框架，設定都是 Claude 編的 |
| [docs/example-snowflake.md](docs/example-snowflake.md) | 用兩個小故事各走一次雪花法（一句話、一段、一頁，每層跑一輪模式二的檢查）和邊寫邊發現（先定價值觀與行為模式，寫完再回頭修）。純故事 | 草案。沒有提出者給的框架，設定都是 Claude 編的 |
| [docs/example-structure-templates.md](docs/example-structure-templates.md) | 用「最後一艘渡船」把同一條主線分別套三幕、英雄旅程、Save the Cat、故事圈，逐段檢查轉折是不是人物造成的，選一種排成分場表，再用承諾、推進、兌現檢查。純故事短篇 | 草案。沒有提出者給的框架，設定都是 Claude 編的；各模板的段落是 Claude 的理解 |
| [docs/example-routes.md](docs/example-routes.md) | 補延伸一還沒走過的兩條路線：從結局倒推（蜂箱），以及從遊戲機制起手、還沒有主線的那一支（山口的電），包含方法 4、方法 8 的風險檢查 | 草案。沒有提出者給的框架，設定都是 Claude 編的 |
| [docs/example-stage-first-run.md](docs/example-stage-first-run.md) | 借 vessel 公開的神權之戰當場子，照模式三從頭做一小段劇情：架場子、選節點、推演、處理一次節點衝突、定結局、分場 | 草案。人物與情節是示範用的，不是 vessel 的設定；推演是 Claude 做的 |
| [docs/example-divine-war.md](docs/example-divine-war.md) | 拿 vessel 公開的神權之戰設定，對照模式三的每一步，並記下對模式三的觀察 | 草案。設定以 vessel 的文件為準，這裡只摘出對照所需的最少內容並連結 |

### 工具

這幾份主要是整理上面幾份文件已有的內容，不提出新的方法。少數新增的欄位在文內標明。

| 文件 | 內容 | 狀態 |
| --- | --- | --- |
| [docs/choosing.md](docs/choosing.md) | 入口：依自己的狀況選要用哪些做法 | 草案 |
| [docs/templates.md](docs/templates.md) | 可填寫的範本十二個。配合模式一、二及其延伸的七個（人物總表、人物檢查卡、碰撞表、留白清單、情境包、遊戲需求表、選擇點檢查表）各附一個填好的例子；配合模式三的四個（場子表、重要節點表、多層說法表、伏筆與待定清單）和分場表，例子在模式三的試跑範例 | 草案。前七個原本只用童話範例填過，後五個只在試跑範例填過一次；2026-12-14 之後的範例（燈塔、代筆人、記憶燈、船隊、書店、藥局、雪花法、結構模板、起手路線）各填了其中幾個 |
| [docs/symptoms.md](docs/symptoms.md) | 症狀對照表：劇情哪裡不對勁時，回頭該做哪個檢查 | 草案 |
| [docs/glossary.md](docs/glossary.md) | 詞彙表：各文件用過的詞，以及每個詞的來源 | 草案。Claude 的整理 |

## 記錄慣例

- 記錄討論內容時寫明日期，不寫參與者的名稱。
- 「討論的結論」「提出者的回答」與「Claude 提出的草案」分開，草案要明確標示。
- 方法不綁定特定作品。引用作品設定當例子時，連到該作品 repo 的檔案，不要把設定複製進來。
- 這個 repo 是公開的，不要放未公開的設定或私人資料。
