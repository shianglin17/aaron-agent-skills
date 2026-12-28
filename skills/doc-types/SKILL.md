---
name: doc-types
description: "Plans, writes, and checks documents and pages meant to be read. Use before writing or restructuring a document, decision record (ADR), proposal, comparison, status report, or architecture explainer, and before making any HTML page or artifact for people to read: sets the reader and task, format, one doc type, skeleton, visual form per section, acceptance questions, and reviewer check, and plans the layout of diagrams, including a single diagram and interactive system maps. Not for data charts, product or app screens, marketing sites, dashboards, or wording-only edits. 寫文件、ADR、方案頁、比較、狀況報告、架構說明，畫一張圖，或做給人看的頁面之前使用；資料圖表、產品畫面、官網、只改用詞時不用。"
argument-hint: "[類型] <主題>"
---

# Doc Types

這份管寫什麼、照什麼順序。給人看的，樣子照 `design-layers` skill 選一整組；發布規格照官方的 `guide`。

## 不用在

| 情況 | 改用 |
|---|---|
| 產品畫面、app、後台、dashboard、官網、行銷頁 | 前端設計的 skill，例如 `impeccable` |
| 只要一張資料圖表 | `dataviz` |
| 只改用詞、句子，結構不動 | `iso-24495` |

## 流程

複製這份清單，逐步打勾。只要一張圖時，跳過 2。存檔用的，跳過 4。

```
文件進度：
- [ ] 1. 先定：給誰、什麼感覺、放什麼；不到 5 件事就用對話回覆
- [ ] 2. 類型：選一種，照它的章節
- [ ] 3. 驗收題：3–5 題
- [ ] 4. 選一組：排法和樣子一起選，先畫第一屏（給人看的才做）
- [ ] 5. 寫和畫：先定順序，再定版面，最後定樣子；做完量過、點過
- [ ] 6. 審查：派只看得到成品的審查者
- [ ] 7. 修一輪，發布
```

### 步驟 1：先定

動筆前寫下這兩行：

> 我要做＿＿，給＿＿看（什麼時候、在哪裡），想讓他覺得＿＿，看完會＿＿。
> 放＿＿，真的內容在＿＿；不放＿＿。

- 看完會做的事只寫一件；讀者會問好幾題時，寫最常問的那一題。有空格寫不出來，先問使用者，不要動筆。存檔用的不用寫感覺。
- 數讀者要看的事：每個結論、每件要他做的事、每個風險、每個選項，各算一件。改版時先扣掉已完成與已作廢的。
- 不到 5 件事：用對話或 issue 留言回覆。使用者指定要文件或頁面時照做。
- 列出要用到的事實與數字。手上沒有的先問或去查；還是沒有，就寫「沒有紀錄」，並在結論旁標信心程度（高／中／低）。
- 重做或更新：數字從明細重算，不照抄舊版；跟舊版不同時，在明細旁寫一句差在哪。
- 改版或濃縮時不刪內容，只換形式。拿掉的只能是過時或重複的，逐項列在改版說明（成品末尾或交付訊息）。

用途決定格式：

| 用途 | 預設格式 | 形式 |
|---|---|---|
| 給人看：要讀者理解或做決定 | HTML 頁面。沒指定位置就發布成 artifact；要放進 repo 就存成 `.html`，不另做 markdown 版 | 以圖為主 |
| 存檔：給 agent 或日後查 | markdown | 不要求圖 |

- 使用者指定格式或位置時，照使用者的。
- 兩種用途都要：各做一份，互相連結。

### 步驟 2：選一種類型

一份只做一種；同時回答兩個問題就拆成兩份，互相連結。章節與不放什麼，讀 [types.md](references/types.md)。

| 讀者打開時在問 | 類型 | 預設用途 |
|---|---|---|
| 我想學會這個，從哪開始？ | 教學 | 存檔 |
| 我要完成 X，步驟是什麼？ | 操作指南 | 存檔 |
| 這個參數、欄位、上限是什麼？ | 參考 | 存檔 |
| 為什麼是這樣？怎麼運作？ | 解釋（含架構說明） | 給人看 |
| 當時選了什麼、為什麼？ | 決策紀錄 | 存檔 |
| 我該選哪個？ | 方案頁 | 給人看 |
| 現在怎樣？我要處理什麼？ | 狀況報告 | 給人看 |

- 看懂之後點頭或挑錯，是解釋；在幾個選項裡選，是方案頁。
- 決策紀錄：另讀 [decision-record.md](references/decision-record.md)。
- 解釋一個系統，讀者要點開細節、看資料怎麼走：選好第一屏之後，另讀 [interactive-map.md](references/interactive-map.md)。

### 步驟 3：驗收題

- 寫 3–5 題，從步驟 1 的任務推出來，例如「要選哪個方案、代價是什麼？」。
- 每題的答案要說得出在哪一節。不用「全部涵蓋」當驗收。

### 步驟 4：選一組

成品是頁面時，先用 `claude-artifacts:guide`（Claude Code 裡叫 `mcp__claude-artifacts__guide`）讀官方規則：做新頁面前讀 `intent: other`，再讀 `topic: design`；要畫圖讀 `topic: diagrams`；這個 session 第一次發布前讀 `topic: pages`。

接著照 `design-layers`〈選一組〉：一個方向照一個參考，排法和樣子一起選，只畫第一屏。第一屏用到的標題、內容、形式，先照步驟 5 的前兩項定好；其他節留到步驟 5。

- 會一直用的、或有一張大圖的：三個方向，給使用者選。使用者沒空或交給你時自己選，寫一句理由。
- 只用一次的：一個方向，寫一句為什麼照這個參考。
- 使用者說過要什麼樣子、或專案有設計系統：第 5 層就用那一組，只選排法。
- 有圖：先照 [visual-forms.md](references/visual-forms.md)〈圖的版面〉寫出「由左到右是＿＿、由上到下是＿＿」，三個方向的主角或主要關係不同。
- 跟 `guide` 不同時，樣子照選好的那一組，內容、字數、檢查次數照這份；兩邊都沒寫到的才照 `guide`。
- `intent` 建議現成的類型時，使用者指定可編輯的文件、試算表、簡報才用。
- 沒有 `design-layers` 時：照 `guide` 的 `design` 主題；也沒有 `guide`，照手邊的前端設計 skill，做成單一 HTML 檔，深淺兩色都要讀得清楚。

### 步驟 5：寫和畫

由下往上定案。上面逼得下面要改，就改下面，再往上重新看一次。

| 順序 | 照 |
|---|---|
| 1. 章節和用詞 | [structure-rules.md](references/structure-rules.md)，寫完逐條對一次 |
| 2. 每節的形式、大小、位置 | [visual-forms.md](references/visual-forms.md)：先寫大綱，每節一行「內容形狀、形式、結論標題」 |
| 3. 樣子 | 選好的那一組 |

發布前檢查，有問題就修好再查一次：

- [ ] 寬度 1280、700、390，各看深色與淺色：沒有橫向捲動、沒有字被切掉。
- [ ] 逐屏看截圖：每一屏只有一個主角，第一屏放得下該放的。
- [ ] 圖：任兩個方塊對調，意思沒變就重排。本來就是二選一、或真的平行的不算。
- [ ] 每個能點的都點過，鍵盤也走過一次；沒有 console 錯誤。

### 步驟 6–7：審查與修改

- 派一個審查者（另一個 agent 或人），只給成品、步驟 1 那兩行、驗收題。做法與指示範本讀 [review.md](references/review.md)。
- 使用者退回但說不出哪裡不好：照 `design-layers`〈找錯〉找出是哪一層，說給他聽，他同意再動手。

## 護欄

- 不寫秘密、帳密、個資、內部網址、本機路徑。發布前整份讀過一次。
- 更新已發布的頁面：先讀線上現版，再發布到同一個網址。
