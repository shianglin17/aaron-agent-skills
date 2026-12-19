---
name: doc-types
description: "Sets the content structure of a document, decision record (ADR), proposal, comparison, status report, or single page meant to be read, before writing or when restructuring one: reader and task, purpose and default format (HTML page or markdown), one doc type, skeleton with the visual form of each section, acceptance questions, reviewer check. Not for wording, drawing diagrams or charts, visual design, dashboards, or multi-page architecture sites. 寫文件、ADR、方案頁、比較、狀況報告前先定用途、格式、類型、骨架與每節的視覺形式。"
argument-hint: "[類型] <主題>"
---

# Doc Types

寫文件、決策紀錄或做頁面之前，先定五件事：讀者要完成什麼、用途與格式、哪一種類型、骨架與每節的視覺形式、驗收題。寫完派審查者用驗收題檢查，再發布。

這個 skill 管內容結構：放什麼、照什麼順序、每節用哪種形式、怎麼驗收。怎麼畫交給 `artifact-diagramming`、`dataviz`、`diagram-design`；頁面的視覺與規格交給 `artifact-design`。成品是頁面時，步驟 6 的必做項目一律要做。

## 何時用

| 情況 | 用什麼 |
|---|---|
| 單頁的文件、決策紀錄、方案頁、狀況報告、說明，不依賴既有程式碼 | `doc-types` |
| 多頁、解釋既有 repo 的架構說明站；每頁照 `doc-types` 的「解釋」骨架 | `architecture-site` |
| 只改寫用詞、句子，結構不動 | `iso-24495` |
| 獨立的架構、流程、時序、ER 等圖 | `diagram-design` |
| 資料圖表 | `dataviz` |
| 頁面的視覺、版面、規格：title、色彩 token、深色模式、CDN | `artifact-design` |
| 頁面裡的圖 | `artifact-diagramming` |
| 頁面修飾、無障礙審查 | `impeccable` |

## 流程

複製這份清單，逐步打勾：

```
文件進度：
- [ ] 1. 讀者與任務：一句話；不到 5 件事就用對話回覆；定用途與格式
- [ ] 2. 類型：選一種，照骨架
- [ ] 3. 驗收題：3–5 題
- [ ] 4. 寫：給人看的先寫大綱（每節的形式＋結論標題），再照結構規則寫
- [ ] 5. 自查：結構檢查表；給人看的成品加視覺檢查表
- [ ] 6. 頁面：視覺與規格交給 `artifact-design`（成品是頁面才做）
- [ ] 7. 審查：派只看得到成品的審查者
- [ ] 8. 修一輪，發布
```

### 步驟 1：讀者與任務

動筆前寫下這一句：

> 讀者是＿＿，打開這份東西要完成＿＿。

- 任務只寫一件。寫不出來，先問使用者，不要動筆。
- 數一數讀者要看的事：每個結論、每件要他做的事、每個風險、每個選項，各算一件。
- 不到 5 件事：用對話或 issue 留言回覆，不做頁面、不開文件。使用者指定要文件或頁面時照做。
- 改版時先扣掉已完成與已作廢的項目，再數一次。
- 列出要用到的事實與數字。手上沒有的：先問使用者或去查；還是沒有，就寫「沒有紀錄」，並在結論旁標信心程度（高／中／低）。
- 重做或更新既有文件：數字從明細重算，不照抄舊版。跟既有版本不同時，在明細旁寫一句差在哪。
- 改版或濃縮時不刪內容，只換形式。拿掉的只能是過時或重複的，逐項列在改版說明（成品末尾或交付訊息）。

接著定用途。用途決定格式與要不要套視覺規則：

| 用途 | 例子 | 預設格式 | 視覺 |
|---|---|---|---|
| 給人看：要讀者理解或做決定 | 方案頁、解釋、架構說明、狀況報告 | HTML 頁面。沒指定位置就發布成 artifact；要放進 repo 就存成 repo 裡的 `.html`（例如 `docs/` 底下），不另做 markdown 版 | 以圖為主，照 [visual-forms.md](references/visual-forms.md) |
| 存檔：給 agent 或日後查 | 決策紀錄、參考、操作指南、教學、README、規則檔 | markdown | 不要求圖；要圖頂多 Mermaid，照 visual-forms.md〈存檔用的成品〉 |

- 使用者指定格式或位置時，照使用者的。
- 同一件事兩種用途都要：各做一份，互相連結。例如決策紀錄存成 markdown，給人看的版本另做頁面，照「給人看」。

### 步驟 2：選一種類型

一份只做一種。別的類型的內容放連結，或收進可收合的區塊。

| 類型 | 讀者要完成的事 |
|---|---|
| 教學 | 照著做一遍，學會一件新事 |
| 操作指南 | 已經會基本操作，要完成一件具體的事 |
| 參考 | 查一個事實：參數、欄位、設定、限制 |
| 解釋 | 理解為什麼這樣設計、背景是什麼 |
| 決策紀錄 | 知道選了什麼、為什麼、付出什麼 |
| 方案頁 | 在幾個選項裡做決定 |
| 狀況報告 | 知道現在怎樣、哪裡要他處理 |

- 前四型來自 Diátaxis，出處與界線見 types.md。
- 每型的使用時機、骨架、不放什麼：讀 [types.md](references/types.md)。
- 決策紀錄的模板與標準：讀 [decision-record.md](references/decision-record.md)。

### 步驟 3：驗收題

寫 3–5 題讀者讀完應該答得出來的問題。

- 題目從步驟 1 的任務推出來，例如「要選哪個方案、代價是什麼？」「這週哪兩件事要我處理？」。
- 每題的答案要在成品裡找得到，而且說得出在哪一節。
- 不用「全部涵蓋」當驗收。

### 步驟 4–5：寫與自查

寫之前讀 [structure-rules.md](references/structure-rules.md)，寫完照它的檢查表逐條打勾。規則涵蓋：第一屏、章節順序、同一層的項目、不放過程、一個事實只出現一次、狀態用語。

- 給人看的成品：動筆前先寫大綱，每節一行「內容形狀、形式、結論標題」。形式照 [visual-forms.md](references/visual-forms.md)〈內容形狀 → 呈現方式〉與 types.md 骨架標的預設；寫完照 visual-forms.md 的檢查表打勾。
- 狀況報告與方案頁：第一屏只放結論、支撐結論的圖或數字卡、要讀者做的事、還沒解決的風險。
- 章節照讀者的問題排，不照做事的順序排。
- 格式照步驟 1 的用途；使用者指定時照使用者的。成品是頁面時，照步驟 6 的必做項目。

### 步驟 6：頁面

只在成品是頁面（HTML、artifact）時做。下列每項都要做，不是只引用 `artifact-design`。

- 動手前載入 `artifact-design`，照它的流程做。
- 先在 `:root` 寫設計計畫：4–6 個色彩 token、至少兩種字型角色（標題與內文；數字或標籤可另用一種）、一行版面概念。
- 配色依這頁的主題選，不沿用上一頁或舊樣板的配色。
- 每節用大綱定的形式；狀態用形狀、顏色、文字三者一起表示。
- 版面照 [visual-forms.md](references/visual-forms.md)〈頁面版面〉：第一屏一個主角、每一屏一個主角、卡片不裝段落、容器最多兩層、主線正文 800 字以內、脈絡緊貼結論。
- 解釋頁裡有要讀者決定的事：決定另做方案頁，解釋頁只放一行連結。
- 不用標題上方的小標籤（eyebrow）。
- 圖照 `artifact-diagramming`；獨立的架構圖用 `diagram-design`，資料圖表用 `dataviz`。
- 完成後用 1280×800 的視窗逐屏截圖，照 visual-forms.md 的〈頁面版面檢查〉打勾；再照 `artifact-design` 的「check once」看一次，然後發布。
- 修飾、無障礙審查：可用 `impeccable`。

### 步驟 7–8：審查與修改

派一個審查者（另一個 agent 或人），只給它成品，不給對話、草稿或你的說明。

- 給它：成品、步驟 1 的那句話、驗收題。成品是頁面時，也給渲染後的畫面。
- 照它的回報修一輪，再發布。
- 使用者退回但說不出哪裡不好：先問是哪裡，再動手。
- 給什麼、不給什麼、指示範本、沒辦法另派審查者時怎麼做：讀 [review.md](references/review.md)。

## 護欄

- 數字附出處與日期；沒量過寫「沒有紀錄」，不要估。
- 不寫秘密、帳密、個資、本機路徑。
- 用詞與句子交給 `iso-24495`。

## 參考檔

| 檔案 | 何時讀 |
|---|---|
| [types.md](references/types.md) | 步驟 2：選類型、照骨架 |
| [decision-record.md](references/decision-record.md) | 類型是決策紀錄時 |
| [structure-rules.md](references/structure-rules.md) | 步驟 4–5：寫與自查 |
| [visual-forms.md](references/visual-forms.md) | 步驟 1 定用途後；給人看的成品在步驟 4–5 選形式與自查 |
| [review.md](references/review.md) | 步驟 7：派審查者 |
