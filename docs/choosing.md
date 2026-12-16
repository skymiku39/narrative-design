# 從哪裡開始：依你的狀況選

2026-12-12 整理，2026-12-16 最後更新（加上各範例的對照表）。**整份文件都是 Claude 提出的草案，不是討論的結論。**

這個專案不是一套要從頭照做到尾的流程。裡面有好幾種做法，適合不同的狀況。這份文件把要做的選擇列出來，每個選擇指到對應的文件。

原則和方法文件的前提一樣：不必百分之百遵守，依自己想要的劇情做取捨。

各文件用到的詞（例如場子、節點、碰撞、留白），定義集中在[詞彙表](glossary.md)。

## 整體的流程

先看全貌。多數格子對到一份文件，下面各節再說每一格怎麼選。箭頭是常見的走法，不是唯一的；虛線是特定情況才走的路。「一個局面」走的是延伸一的路線，產出是情境包，圖上直接連過去。

```mermaid
flowchart TD
    Z[什麼都還沒有<br/>from-zero] --> S{手上有了什麼？}
    W[要建世界觀<br/>world-building] --> S
    S -- 世界觀、勢力、大事件 --> M3[模式三<br/>場子、節點、推演<br/>stage-first-method、stage-first-flows]
    S -- 世界觀，想順著推 --> M1[模式一<br/>順著鏈條推出故事]
    S -- 一條主線 --> M2[模式二<br/>檢查每個人物]
    S -- 結局、主題、一個人物<br/>遊戲機制 --> R[延伸一<br/>各起手點的路線]
    S -- 一個局面 --> P
    R --> M2
    M1 --> M2
    M3 -.需要驗證時.-> M2
    M3 --> G{是遊戲嗎？}
    M2 --> G
    G -- 是 --> GM[遊戲需求、玩家的選擇]
    G -- 不是 --> O
    GM --> O[決定結局、分場、調節奏<br/>outline-to-scenes]
    O --> E([分場表<br/>之後是劇本，不在範圍內])
    O -.改了東西.-> IT[看要重查什麼<br/>iteration]
    IT -.-> BK[回到對應的那一步<br/>模式二或模式三]
    O -.哪裡不對勁.-> SY[查症狀對照表<br/>symptoms]
    SY -.-> BK
    M3 -.走向不預先定.-> P([情境包])
```

## 一、你手上已經有什麼

這決定用哪一個模式起手。

```mermaid
flowchart TD
    Q{手上已經有什麼？}
    Q -- 一條想寫的主線 --> M2[模式二<br/>先寫故事，再讓人物站得住]
    Q -- 世界、勢力、大事件<br/>但還沒有劇情 --> M3[模式三<br/>先架場子，從重要節點延伸]
    Q -- 世界觀<br/>想順著推出故事 --> M1[模式一<br/>從世界觀推出故事]
    Q -- 別的東西<br/>結局、主題、一個人物<br/>遊戲機制、一個局面 --> R[延伸一<br/>各起手點的路線]
    Q -- 什麼都還沒有 --> N[從零開始<br/>先找出一個起手點]
    Q -- 要先建世界觀 --> W[世界觀怎麼建]
```

| 狀況 | 用什麼 | 文件 |
| --- | --- | --- |
| 有一條想寫的主線 | 模式二 | [story-design-method.md](story-design-method.md) |
| 有世界、勢力、大事件，還沒有劇情 | 模式三 | [stage-first-method.md](stage-first-method.md)，其中十項怎麼做見 [stage-first-flows.md](stage-first-flows.md) |
| 有世界觀，想順著因果推出故事 | 模式一 | [story-design-method.md](story-design-method.md) |
| 有結局、主題、一個人物、遊戲機制或一個局面 | 延伸一的各起手點路線 | [other-methods-and-extensions.md](other-methods-and-extensions.md#各起手點的路線) |
| 什麼都還沒有 | 先找出一個起手點，再回到這張表 | [from-zero.md](from-zero.md) |
| 要先建世界觀，或世界觀越建越散 | 世界觀怎麼建 | [world-building.md](world-building.md) |

世界觀那一列的重點：提出者推演前會先確保有規則、大問題、時間軸三樣，立場先有大方向，留白的地方靠劇情補。

用模式三時某個環節不知道怎麼做（推演、填充、選節點、定走向、主角位置、三種要素、多層說法、伏筆、狀態標記、多人衝突），查 [stage-first-flows.md](stage-first-flows.md) 開頭那張「什麼時候用」的表。

模式一和模式三都可以從世界起手（模式三的順序其實不固定，手上有世界時最容易用）。差別是模式一順著一條因果鏈往下推；模式三先把各方擺好，再挑重要節點延伸。兩者不衝突：模式三補節點之間的因果時，用的就是模式一的鏈條。提出者自己用的是模式三，模式一、二是給別人的入門法。

## 二、劇情有多長、世界觀用幾次

這決定設定要做到多細。

| 狀況 | 做法 |
| --- | --- |
| 劇情很短 | 大設定只要有就行，不必精細。之後有衝突，可以用「傳說的紀錄失真」這類說法解釋 |
| 世界觀只服務這一個作品 | 世界觀可以從簡，作品裡要改就直接改，不必回寫 |
| 劇情很長，或同一個世界要寫很多個故事 | 大設定會被反覆用到，值得做細，並用狀態標記分清楚哪些是定案 |

設定的狀態怎麼變見 [stage-first-flows.md](stage-first-flows.md#九設定的狀態怎麼變)。另見 [world-building.md](world-building.md#要做到多完整)、模式三的[設定要做到多細](stage-first-method.md#設定要做到多細)和[配套的三個做法](stage-first-method.md#配套的三個做法)。沒補的東西記在範本的[伏筆與待定清單](templates.md#十一伏筆與待定清單)，之後才分得出是忘了還是刻意不補。

## 三、走向要定到多死

四種定法都可行：不預先定、先定結局中間放開、定幾個關鍵節點、邊跑邊定。依三件事來選：

| 看什麼 | 怎麼影響 |
| --- | --- |
| 作品類型 | 玩家能不能改變劇情、是線性還是開放。通常越開放定得越鬆（這個方向是 Claude 補的） |
| 手上已經有什麼 | 已經有結局就先定結局；只有世界就先不定 |
| 產能與時間 | 資源少就定得死一點，資源多才放開 |

見模式三的[走向要定到多死](stage-first-method.md#五走向要定到多死)。

選了「不預先定」，產出就不是大綱，而是一個局面，用範本的[情境包](templates.md#五情境包)來記。

## 四、是不是遊戲

| 狀況 | 看哪裡 |
| --- | --- |
| 有玩法、長度、產能這類條件要劇情配合 | 方法文件的[「怎麼加入遊戲需求」](story-design-method.md#怎麼加入遊戲需求尚未討論)（草案，只處理玩法與流派）、延伸文件的[延伸五](other-methods-and-extensions.md#延伸五遊戲需求不只一種)（長度、產能等其他需求），以及範本的[遊戲需求表](templates.md#六遊戲需求表) |
| 設定已經有了，要對應到玩法 | 延伸五最後的[反方向：先有設定，再對應到玩法](other-methods-and-extensions.md#反方向先有設定再對應到玩法) |
| 玩家可以做決定 | [player-choice.md](player-choice.md)。用模式三的話，另見那份文件的「用模式三的時候」一節 |
| 玩家的選擇越來越多，分支寫不完 | [player-choice.md](player-choice.md#選擇太多的時候) 的「選擇太多的時候」；範例見[藥局](example-night-pharmacy.md) |
| 不是遊戲 | 這一節跳過 |

## 五、要檢查到什麼程度

檢查的力氣可以分四級，往下越重。

| 級別 | 做法 | 適合 |
| --- | --- | --- |
| 不另外檢查 | 架場子時每個人物就有立場與目標，行為是推演出來的。只填[場子表](templates.md#八場子表)和[重要節點表](templates.md#九重要節點表) | 用模式三、自己一個人寫 |
| 只查有疑慮的地方 | 覺得不對勁時查[症狀對照表](symptoms.md)，只做對應的那一項檢查 | 寫到一半卡住 |
| 用模式二驗證一次 | 劇情成形後，對主要人物跑一次模式二的流程 | 要交給別人之前 |
| 填完整的表 | 用[範本](templates.md)逐一填人物檢查卡、碰撞表、留白清單 | 多人協作、劇情很長、之後還要改很多次 |

人物很多、多人一起寫、或改了劇情要知道哪些要重查，見 [iteration.md](iteration.md)。兩個人寫的設定對不上時，見 [stage-first-flows.md](stage-first-flows.md#十多人的設定衝突時)。

## 六、劇情成形之後

人物、衝突和節點都有了，接下來是決定結局、排成一場一場的戲、調整節奏。

| 狀況 | 做法 |
| --- | --- |
| 結局還沒定，或有好幾個候選 | [outline-to-scenes.md](outline-to-scenes.md) 的第一節 |
| 要把節點排成場次 | 同一份文件的第二到五節，用範本的[分場表](templates.md#十二分場表)記 |
| 節奏太趕或太拖 | 同一份文件的第六節；想套現成的結構，見延伸文件的[方法 2](other-methods-and-extensions.md#2-從結構模板起手) |
| 走向不預先定 | 這一節跳過，產出是情境包 |

## 七、想看實際怎麼跑

| 範例 | 內容 |
| --- | --- |
| [example-little-red-riding-hood.md](example-little-red-riding-hood.md) | 用童話把模式二從頭跑了一遍 |
| [example-lighthouse.md](example-lighthouse.md) | 短篇的純故事：照從零開始、模式一、大綱到分場的步驟，從一顆種子做到分場表。框架是提出者給的，細節是 Claude 補的 |
| [example-ghostwriter.md](example-ghostwriter.md) | 視覺小說的短篇：照模式二與延伸、玩家的選擇、大綱到分場的步驟，從主線做到分場表，包含三個選擇點和一次節奏的調整。框架是提出者給的，細節是 Claude 補的 |
| [example-memory-lamps.md](example-memory-lamps.md) | 有玩法的遊戲，中篇：照世界觀怎麼建、模式三的十張流程、加入遊戲需求、大綱到分場、迭代的步驟做一遍，包含一次推演和節點對不上的處理。原則是提出者給的，設定是 Claude 補的 |
| [example-river-fleet.md](example-river-fleet.md) | 走向不預先定的遊戲局面：照情境包、方式二、人物分級、多人設定衝突、迭代的步驟做一遍。設定都是 Claude 編的，多人協作是模擬的 |
| [example-bookshop.md](example-bookshop.md) | 純故事短篇：兩顆通不過的種子相撞、加限制，從主題起手走延伸一的路線，套起承轉合，再比較兩種呈現順序。設定都是 Claude 編的 |
| [example-night-pharmacy.md](example-night-pharmacy.md) | 分支寫不完的時候：第一晚用分支後收束，之後改成片段式敘事，每一段寫明出現的條件。設定都是 Claude 編的 |
| [example-snowflake.md](example-snowflake.md) | 雪花法：一句話、一段、一頁，每一層都跑一輪檢查；邊寫邊發現：先定人物的價值觀與行為模式，寫完再回頭修，並看大改的成本。設定都是 Claude 編的 |
| [example-structure-templates.md](example-structure-templates.md) | 同一條主線套四種結構模板，比較哪一段是模板要求、哪一段是人物造成的，再選一種排成分場表。設定都是 Claude 編的 |
| [example-routes.md](example-routes.md) | 延伸一的兩條路線：從結局倒推，以及從遊戲機制起手、還沒有主線的那一支，各附方法 4、方法 8 的風險檢查。設定都是 Claude 編的 |
| [example-stage-first-run.md](example-stage-first-run.md) | 照模式三從頭做一小段劇情，包含推演的過程和一次節點衝突的處理 |
| [example-divine-war.md](example-divine-war.md) | 拿一份已經寫好的公開設定，對照模式三的每一步。不是從頭做一次 |

### 哪個做法在哪份範例走過

想看某個做法照著做是什麼樣子，用這張表找。範例都是為示範而編的題材，做的人是 Claude。

| 做法 | 走過的範例 |
| --- | --- |
| 從零開始：列種子、四個問題、寫成一句話 | [燈塔](example-lighthouse.md)、[書店](example-bookshop.md) |
| 從零開始：種子相撞、加上限制 | [書店](example-bookshop.md) |
| 模式一：從世界觀順著推 | [燈塔](example-lighthouse.md) |
| 模式二與延伸三：先有主線，再檢查人物 | [小紅帽](example-little-red-riding-hood.md)、[代筆人](example-ghostwriter.md)、[書店](example-bookshop.md) |
| 延伸一：從人物起手 | [小紅帽](example-little-red-riding-hood.md) |
| 延伸一：從主題起手 | [書店](example-bookshop.md) |
| 延伸一：從結局倒推、從遊戲機制起手 | [起手路線](example-routes.md) |
| 延伸四：留白清單 | [小紅帽](example-little-red-riding-hood.md)、[燈塔](example-lighthouse.md)、[代筆人](example-ghostwriter.md)、[船隊](example-river-fleet.md)、[書店](example-bookshop.md)、[雪花法](example-snowflake.md)、[起手路線](example-routes.md) |
| 世界觀怎麼建：推演前先有的三樣東西 | [記憶燈](example-memory-lamps.md)、[船隊](example-river-fleet.md) |
| 世界觀怎麼建：從規則起手、加新設定前的檢查 | [記憶燈](example-memory-lamps.md) |
| 模式三：架場子、選節點、推演 | [試跑](example-stage-first-run.md)、[記憶燈](example-memory-lamps.md)；對照用的是[神權之戰](example-divine-war.md) |
| 模式三：推演和節點對不上 | [試跑](example-stage-first-run.md)、[記憶燈](example-memory-lamps.md) |
| 模式三：三種要素 | [代筆人](example-ghostwriter.md)、[記憶燈](example-memory-lamps.md) |
| 模式三：多層說法、伏筆、狀態標記 | [試跑](example-stage-first-run.md)、[記憶燈](example-memory-lamps.md)、[船隊](example-river-fleet.md) |
| 模式三：多人的設定衝突 | [船隊](example-river-fleet.md)（模擬） |
| 走向不預先定：情境包 | [船隊](example-river-fleet.md) |
| 加入遊戲需求，延伸五的反方向 | [記憶燈](example-memory-lamps.md) |
| 玩家的選擇：方式一、方式三 | [代筆人](example-ghostwriter.md) |
| 玩家的選擇：方式二 | [代筆人](example-ghostwriter.md)、[船隊](example-river-fleet.md)、[藥局](example-night-pharmacy.md) |
| 選擇太多的時候：分支後收束、片段式敘事 | [藥局](example-night-pharmacy.md) |
| 大綱到分場：結局、分場表、接得起來、解釋在前 | [試跑](example-stage-first-run.md)、[燈塔](example-lighthouse.md)、[代筆人](example-ghostwriter.md)、[記憶燈](example-memory-lamps.md)、[書店](example-bookshop.md) |
| 大綱到分場：調動呈現的順序 | [燈塔](example-lighthouse.md)、[代筆人](example-ghostwriter.md)、[書店](example-bookshop.md) |
| 節奏：依鬆緊調整 | [試跑](example-stage-first-run.md)、[燈塔](example-lighthouse.md)、[代筆人](example-ghostwriter.md)、[記憶燈](example-memory-lamps.md) |
| 結構模板 | [書店](example-bookshop.md)（起承轉合）、[結構模板](example-structure-templates.md)（三幕、英雄旅程、Save the Cat、故事圈） |
| 方法 9：承諾、推進、兌現 | [結構模板](example-structure-templates.md) |
| 雪花法、邊寫邊發現 | [雪花法](example-snowflake.md) |
| 迭代：改了什麼就重跑什麼 | [記憶燈](example-memory-lamps.md)、[船隊](example-river-fleet.md) |
| 迭代：人物分級、誰負責哪張表 | [船隊](example-river-fleet.md) |

延伸一「各起手點的路線」上的七種起手點，現在每一種都有範例走過：世界觀（燈塔，用模式一）、主題（書店）、人物（小紅帽）、遊戲機制與結局（起手路線）、主線（代筆人）、局面（船隊）。

## 各階段涵蓋到什麼程度

開發劇情從頭到尾大致有幾段，這個專案涵蓋的程度不一樣：

| 階段 | 涵蓋程度 |
| --- | --- |
| 什麼都沒有，要想出題材或世界 | [from-zero.md](from-zero.md) 有一份草案，只處理到「找出起手點」。世界觀怎麼建見 [world-building.md](world-building.md)：提出者的回答加上 Claude 的草案。兩者都有範例照著做過，沒有在實際的作品上用過 |
| 有世界，要找出劇情的入口 | 模式三的「從節點延伸」有四種做法，有一份對照用的範例和兩份從頭試跑的範例（[試跑](example-stage-first-run.md)、[記憶燈](example-memory-lamps.md)） |
| 有主線，要讓人物與衝突站得住 | 最完整。模式二、延伸、範本、症狀對照表都在處理這一段 |
| 決定結局 | 模式三列了四種來源；[outline-to-scenes.md](outline-to-scenes.md) 補了確認結局的三個問題。草案；燈塔、代筆人、記憶燈、書店幾份範例照著做過，沒有在實際的作品上試過 |
| 安排節奏、分場 | [outline-to-scenes.md](outline-to-scenes.md) 有一份草案。提出者列了節奏不對的跡象、鬆的段落的用途、三種調法，以及過場要素、戰鬥過場這兩種掌控鬆緊的方法；到什麼程度算不對仍是憑經驗。範例照著做過，沒有在實際的作品上試過 |
| 寫成劇本、台詞、演出 | 沒有，不在這個專案目前的範圍 |
| 多個玩家互相影響的遊戲 | 沒有，決定不納入 |

除了模式一、模式二，以及模式三和世界觀文件裡標明是提出者回答的部分，其餘都是草案。草案用一個童話範例跑過模式二、借一份公開設定試跑過一小段模式三，這兩次是 Claude 做的。2026-12-14 另外照著方法的步驟做了三份範例（燈塔、代筆人、記憶燈），框架或原則是提出者給的，細節是 Claude 補的，題材都是為示範而編；2026-12-16 再補了幾份（船隊、書店、藥局等），這幾份沒有提出者的框架。還沒有人照著做出一個實際的作品。
