---
name: doc-types
description: "Plans, writes, and checks documents and pages meant to be read. Use before writing or restructuring a document, decision record (ADR), proposal, comparison, status report, or architecture explainer, and before making any HTML page or artifact for people to read: sets the reader and task, format, one doc type, skeleton, visual form per section, acceptance questions, and reviewer check, and plans the layout of diagrams, including a single diagram and interactive system maps. Not for data charts, product or app screens, marketing sites, dashboards, or wording-only edits. 寫文件、ADR、方案頁、比較、狀況報告、架構說明，畫一張圖，或做給人看的頁面之前使用；資料圖表、產品畫面、官網、只改用詞時不用。"
argument-hint: "[類型] <主題>"
---

# Doc Types

這份管內容與圖的版面。頁面的長相與發布規格照官方的 `guide`，見〈步驟 5〉。

## 不用在

| 情況 | 改用 |
|---|---|
| 產品畫面、app、後台、dashboard、官網、行銷頁 | 前端設計的 skill，例如 `impeccable` |
| 只要一張資料圖表 | `dataviz` |
| 只改用詞、句子，結構不動 | `iso-24495` |

## 流程

複製這份清單，逐步打勾。只要一張圖時，做 1、3、5、6，和步驟 4 的定版面。

```
文件進度：
- [ ] 1. 讀者與任務：一句話；不到 5 件事就用對話回覆；定用途與格式
- [ ] 2. 類型：選一種，照骨架
- [ ] 3. 驗收題：3–5 題
- [ ] 4. 寫：照結構規則；給人看的先寫大綱、定圖的版面
- [ ] 5. 頁面：讀 `guide` 再做，做完量過、點過（成品是頁面才做）
- [ ] 6. 審查：派只看得到成品的審查者
- [ ] 7. 修一輪，發布
```

### 步驟 1：讀者與任務

動筆前寫下這一句：

> 讀者是＿＿，打開這份東西要完成＿＿。

- 任務只寫一件。寫不出來，先問使用者，不要動筆。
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

一份只做一種；同時回答兩個問題就拆成兩份，互相連結。骨架與不放什麼，讀 [types.md](references/types.md)。

| 讀者打開時在問 | 類型 | 預設用途 |
|---|---|---|
| 我想學會這個，從哪開始？ | 教學 | 存檔 |
| 我要完成 X，步驟是什麼？ | 操作指南 | 存檔 |
| 這個參數、欄位、上限是什麼？ | 參考 | 存檔 |
| 為什麼是這樣？怎麼運作？ | 解釋（含架構說明） | 給人看 |
| 當時選了什麼、為什麼？ | 決策紀錄 | 存檔 |
| 我該選哪個？ | 方案頁 | 給人看 |
| 現在怎樣？我要處理什麼？ | 狀況報告 | 給人看 |

- 決策紀錄：另讀 [decision-record.md](references/decision-record.md)。
- 解釋一個系統，讀者要點開細節、看資料怎麼走：另讀 [interactive-map.md](references/interactive-map.md)。

### 步驟 3：驗收題

- 寫 3–5 題，從步驟 1 的任務推出來，例如「要選哪個方案、代價是什麼？」。
- 每題的答案要說得出在哪一節。不用「全部涵蓋」當驗收。

### 步驟 4：寫

- 照 [structure-rules.md](references/structure-rules.md) 寫，寫完逐條對一次。
- 給人看的成品：先寫大綱，每節一行「內容形狀、形式、結論標題」，照 [visual-forms.md](references/visual-forms.md)。
- 要畫圖：動手前照 visual-forms.md〈圖的版面〉定位置的意思、畫草圖。

### 步驟 5：頁面

用 `claude-artifacts:guide`（Claude Code 裡叫 `mcp__claude-artifacts__guide`）讀官方規則：

| 什麼時候 | 讀什麼 |
|---|---|
| 做一份新頁面之前 | `intent: other` |
| 這個 session 第一次發布之前 | `topic: pages` |
| 寫新頁面或改版面之前 | `topic: design` |
| 頁面裡要畫圖之前 | `topic: diagrams` |

- 沒有 `guide` 時：照專案的設計系統或手邊的前端設計 skill 做成單一 HTML 檔，深淺兩色都要讀得清楚。
- 格式照步驟 1。`intent` 建議現成的類型時，使用者指定可編輯的文件、試算表、簡報才用。
- 顏色、字型、頁面排版、圖例照使用者說的，其次專案的設計系統，再其次 `guide`。不沿用上一頁的。
- 內容、字數、圖的版面、檢查次數跟 `guide` 不同時，照這份。

發布前檢查，有問題就修好再查一次：

- [ ] 寬度 1280、700、390，各看深色與淺色：沒有橫向捲動、沒有字被切掉。
- [ ] 逐屏看截圖：每一屏只有一個主角，第一屏放得下該放的。
- [ ] 圖：任兩個方塊對調，意思沒變就重排。
- [ ] 每個能點的都點過，鍵盤也走過一次；沒有 console 錯誤。

### 步驟 6–7：審查與修改

- 派一個審查者（另一個 agent 或人），只給成品、步驟 1 的那句話、驗收題。做法與指示範本讀 [review.md](references/review.md)。
- 使用者退回但說不出哪裡不好：先問是哪裡，再動手。

## 護欄

- 不寫秘密、帳密、個資、內部網址、本機路徑。發布前整份讀過一次。
- 更新已發布的頁面：先讀線上現版，再發布到同一個網址。
