> ⚠️ **存取限制** — 本規範對應的報表已設有 IP 白名單，僅限授權網路存取。

# 2026 旅遊票券統計與管理系統 (Travel Tickets Overview 2026)
## 視覺規範 (Visual Specifications)

### 1. 核心配色與風格 (Theme & Style)
*   **視覺風格**：簡約現代感，採用 **Apple-style** 的圓角與陰影效果。
*   **字體規範**：標題使用 `Outfit` 字體（現代感），內文搭配 `Noto Sans TC` 以確保繁體中文的可讀性。
*   **配色方案 (CSS Variables)**：
    *   `--accent`: `#0284c7` (Sky Blue) - 用於主標題與主要統計數字。
    *   `--accent2`: `#4f46e5` (Indigo) - 用於標籤與導航狀態。
    *   `--go`: `#059669` (Emerald Green) - 去程或成功狀態。
    *   `--back`: `#dc2626` (Red) - 回程或刪除狀態。
    *   `--gold`: `#b45309` (Amber) - PNR 訂位代號或特殊強調。

### 2. 佈局組件 (Layout Components)
*   **狀態面板 (Status Panel)**：右上角懸浮窗，顯示「網頁部署時間」與「資料存檔時間」。
*   **摘要卡片 (Summary Cards)**：四欄式網格佈局，包含總行程數、目的地加總（BKK/日本）及航空公司清單。
*   **行程區塊 (Trip Card)**：每個行程以獨立卡片封裝，頭部包含 Trip 編號、目的地圖示與日期區間。
*   **表格設計 (Flight Table)**：採用 `word-break: break-word` 與固定寬度配置，確保在不同螢幕尺寸下內容不溢出。

---

## 功能組件 (Functional Components)

### 1. 數據連動與統計 (Dynamic Stats)
*   **自動統計功能**：JavaScript 會即時掃描 DOM 中的 `.trip` 與 `.flight-no`。
*   **目的地關鍵字過濾**：自動偵測行程標題中的關鍵字（如：🇹🇭, BKK, 🇯🇵, KIX 等）並更新摘要卡片。
*   **航空公司動態彙整**：自動提取所有航班代碼，並彙整不重複的航空公司清單顯示於卡片。

### 2. 資料持久化與 CRUD (Persistence & Editing)
*   **管理員編輯模式**：點擊右下角按鈕並輸入密碼（`0918216001`）後開啟 CRUD 工具列。
*   **編輯功能**：支援標題、航班資訊、飯店明細的即時編輯（In-place Editing）。
*   **數據儲存**：
    *   **優先級 1**：遠端 MongoDB (REST API)。
    *   **優先級 2**：本地 LocalStorage (離線存取)。
*   **自動對齊**：編輯完成後自動呼叫統計函數與同步機制。

### 5. 飯店區塊管理 (Hotel Section)

#### 5.1 結構規範
每個 `.trip` 卡片必須包含 `.hotel-section`，位於 `.passenger-section` 之後、`.trip` 關閉前：

```html
<div class="hotel-section">
    <div class="hotel-section-title">🏨 飯店 Hotels</div>
    <div class="hotel-table"><table>
        <thead><tr>
            <th>酒店</th><th>體系</th><th>入住</th><th>退房</th>
            <th>晚數</th><th>支付</th><th>價錢</th><th>備註</th>
            <th>現查價</th><th>查價日</th>
        </tr></thead>
        <tbody>
        <!-- 資料列；無資料時保持空白 -->
        </tbody>
    </table></div>
</div>
```

**⚠️ 欄位只能加在尾端。** `rowEdits` 以欄位索引存成陣列（見「完整 Data Schema」），既有飯店列存的是 8 格，對應 index 0–7；在中間插入欄位會讓所有已存編輯資料錯位。尾端追加則讓舊陣列繼續正確對應，且 `editRow()` 的表單欄位是從 `<thead>` 動態生成，不需改動。

**⚠️ 索引運算一律使用 `HOTEL_CELL_SEL`。** DOM 中混有非資料欄的合成儲存格：`.nightly-rate`（每晚房價，注入於邏輯索引 7 之前）、`.td-copy`、`.row-actions`、`.flight-placeholder`。任何以索引存取儲存格的程式都**必須**用

```js
td:not(.flight-placeholder):not(.td-copy):not(.row-actions):not(.nightly-rate)
```

取得「邏輯儲存格」清單（`editRow()` / `saveRowEdit()` / `openAddModal()` 皆然），用 `td:not(.row-actions)` 之類的簡化選擇器會讓索引錯位。對應的表頭選擇器需另外排除 `.nightly-heading`。

**⚠️ 尚未確認飯店時：保持 `<tbody></tbody>` 空白即可，切勿插入 `colspan` 佔位列。**

> **原因**：`<tr><td colspan="8">...</td></tr>` 只有 1 個 `<td>`，當使用者在編輯模式下點擊該列的 ✏️ 按鈕時，`editRow()` 只能看到 1 個欄位，導致表單破損、資料無法正常輸入。新增飯店資料請一律使用「＋ 新增一行」按鈕。

#### 5.2 資料列格式
```html
<tr>
  <td class="hotel-name">酒店名稱</td>
  <td><span class="hotel-system">IHG</span></td>  <!-- 或 class="dash">— -->
  <td class="hotel-dates">4/12</td>
  <td class="hotel-dates">4/17</td>
  <td class="note" style="text-align:center">5</td>
  <td class="note">大戶(4708)</td>
  <td class="price">THB 30,000</td>  <!-- 含 Points/哩/里 → 自動套用 class="hotel-pts" -->
  <td class="note">含早餐</td>       <!-- 或 class="dash">— -->
  <td class="hotel-quote">THB 27,000</td>   <!-- 現查價；無值則 class="dash">— -->
  <td class="hotel-dates">2026/12/09</td>   <!-- 查價日；無值則 class="dash">— -->
</tr>
```

**資料列不需在 HTML 補齊 10 格。** 既有列維持 8 格即可，`padHotelRows()` 會在載入時補上缺少的 `<td class="dash">—</td>`（冪等，且一併處理 `added` store 還原的新增列）。帶 `colspan` 的列會被跳過不補。

**體系標籤 (`.hotel-system`)：** 紫色小標籤，常見值：`IHG`、`IHG 私享`、`Marriott`、`Marriott 私享`、`Hilton`、`Agoda`、`私享`。

**價錢欄自動判斷：** 若值包含 `Point`、`積分`、`哩`、`里` 等關鍵字，JS 自動套用 `.hotel-pts`（紫色加粗）；否則套用 `.price`。

#### 5.3 新增飯店資料（操作流程）

**方式一：管理員模式（推薦）**
1. 右下角點 ✏️ 編輯 → 輸入密碼
2. 找到該 trip 的 🏨 飯店 Hotels 表格
3. 點表格下方「＋ 新增一行」按鈕，填入欄位後儲存
4. 資料同步至 LocalStorage / MongoDB

**方式二：直接編輯 HTML**
在對應 trip 的 `.hotel-section tbody` 新增 `<tr>` 資料列（格式見 5.2）。

#### 5.4 覆蓋率現況（2026/12/09 更新）
| Tab | 狀態 |
|-----|------|
| 2027 Trip 1–2 | 有結構，tbody 空白，可在編輯模式下新增 |
| 2026 Trip 1, 2, 4, 5 | 已填入完整資料 |
| 2026 Trip 3（聖誕跨年） | 有結構，待補資料（空白 tbody） |
| 2025 Trip 1–5 | 已填入完整資料 |
| 2024 T1–T7 | 有結構，待補資料（空白 tbody） |
| 2023 T1–T4 | 有結構，待補資料（空白 tbody） |
| 2022 T1 | 已填入完整資料 |

**⚠️ 已知結構債（過去行程，尚未修）：** 2023 Tab 有一個 `.hotel-section` 掉在 `.trip` 之外（tbody 為空），2024 T7（Taiwan TPE）則完全沒有 `.hotel-section`。兩者皆屬過去行程且無資料，不影響跌價提醒（過去行程本就被排除），但日後若要補這兩趟的飯店資料，須先修正 `</div>` 巢狀。

### 3. 多分頁管理 (Tab Navigation)
*   支援 2027 (計劃)、2026 (當前)、2025 (歷史) 及 2022-2024 (歷史) 的切換。
*   歷史頁面採用淡化處理（Desaturated color scheme），區分當前與過去數據。

### 4. 航班方向標籤 (Directional Badges)
*   **Outbound (去程)**：綠色主題標籤。
*   **Inbound (回程)**：紅色主題標籤。
*   **自定義區段**：支援非標準區段（如 URT↔DMK）的標籤生成。

---

## 技術架構與部署 (Technical Stack & Deployment)

### 1. 部署環境 (Deployment)
*   **前端網頁 (Frontend)**：託管於 **GitHub Pages**，提供靜態 HTML/JS 存取。
*   **後端 API (Backend)**：運行於 **Vercel Serverless Functions**，處理與 MongoDB 的資料交換。
*   **自動化 (CI/CD)**：透過 Git Push 觸發 GitHub Actions 或 Vercel 自動部署。

### 2. 資料庫與持久化 (Databases)
*   **主要資料庫 (Primary DB)**：**MongoDB Atlas** (Cloud Database)，儲存行程增刪、修改及標題編輯等持久化數據。
*   **備援與快取 (Local Cache)**：**瀏覽器 LocalStorage**，確保在網路斷線或 API 故障時，使用者仍能存取並暫存編輯內容。
*   **資料結構 (Data Schema)**：
    *   `deleted`: 紀錄已刪除組件的 Unique ID。
    *   `added`: 儲存新插入行的 HTML 片段。
    *   `tripEdits`: 儲存行程標題、日期與標籤的覆蓋屬性。
    *   `lastUpdated`: 紀錄最後一次同步的時間戳記。

---

## 近期功能異動紀錄 (Recent Feature Additions)

### 1. 備註欄 (Notes Column) — 2026-05-08
*   **背景**：2027 Tab 的 Trip 2 日本行程需要紀錄 ALEX 與 MARK 的個別備註。
*   **實作**：在對應 `<thead>` 加入 `<th>備註</th>`，每列補上 `<td class="dash">—</td>` 或實際備註文字。
*   **範圍**：僅影響 2027 Trip 2 的航班表格。

### 2. 複製列功能 (Copy Row Feature) — 2026-05-08
*   **背景**：編輯模式需要快速複製某旅客的航班列到另一個 Trip。
*   **實作**：
    1. 每列右側新增「複製」按鈕（`.copy-row-btn`），點擊後開啟目標選單（`#copy-target-menu`，`position:fixed`）。
    2. 選單選項：
        *   **同 Trip 插入**：直接在當前 `tbody` 最後插入，欄位間以 ` | ` 分隔顯示。
        *   **至其他 [Trip]**：將複製 HTML 存入 localStorage / MongoDB 的目標 Trip `<tbody>`。
*   **旅客判斷**：從 `.table-wrap` 往上查找 `.passenger-label > .p-badge`，取得 ALEX / MARK 等標籤，對應至正確的 `.passenger-section`。
*   **儲存格式**：`{ id, html }` 存入 store 的 `added[tbodyEid]` 陣列。
*   **CSS 注意**：選單使用 `position:fixed`，座標以 `getBoundingClientRect()` 取得 viewport 位置，**不加** `window.scrollY` / `window.scrollX`，否則會有偏移 bug。

### 3. 完整 Data Schema — 2026-05-08

localStorage / MongoDB store 欄位說明：

| 欄位 | 說明 |
|------|------|
| `deleted` | 已刪除元件的 `data-eid` 集合 |
| `added` | 新增航班列 `{ [tbodyEid]: [{id, html}] }` |
| `addedSections` | 新增旅客區塊 `{ [tripEid]: [{id, html}] }` |
| `addedTrips` | 新增行程 `{ [tabId]: [{id, html}] }` |
| `rowEdits` | 編輯列 `{ [trEid]: [cellHtml, ...] }` |
| `tripEdits` | 編輯行程標題 `{ [tripEid]: {dest, dates, tag} }` |
| `lastUpdated` | 最後同步時間（zh-TW locale string） |

### 4. 飯店區塊補齊 — 2026-06-02
*   **背景**：2024 T1–T7、2023 T1–T4、2026 Trip 3 原本缺少 `.hotel-section`，導致管理員模式無法新增飯店資料。
*   **修正**：補齊上述共 12 個 trip 的 `hotel-section`（含佔位符），確保所有 Tab 所有 trip 結構一致。
*   **規範**：詳見上方「5. 飯店區塊管理」章節。

### 5. 修正 2027 飯店無法新增 bug — 2026-06-09
*   **根因**：2027 Trip 1–2 的 hotel `<tbody>` 各有一個 `<tr><td colspan="8">— 飯店資料待補 —</td></tr>` 佔位列。在編輯模式下點擊該列 ✏️ 按鈕時，`editRow()` 只找到 1 個 `<td>`（colspan 列），導致表單僅顯示 1 個欄位，完全無法輸入完整飯店資料。
*   **修正**：移除 2027 Trip 1、Trip 2 hotel `<tbody>` 內的 colspan 佔位 `<tr>`，改為空白 tbody。
*   **規範更新**：**禁止使用 colspan 佔位列**；尚未有飯店資料時 tbody 應保持空白（詳見 §5.1）。
*   **影響範圍**：現有 localStorage / MongoDB 中已存的飯店資料不受影響（data-eid 未變動）。

---

### 6. 已過去行程淺灰底色 (Past Trip Gray Background) — 2026-06-22

*   **背景**：旅程結束日早於當天的行程，需在視覺上與未來行程做區別，方便快速識別。
*   **實作**：
    *   新增 CSS class `.trip-past`，設定整個 trip 卡片 (`background: #f3f4f6`)、trip header (`#e8eaed`)、hotel section (`#edeef0`) 為淺灰色。
    *   **2026 Tab** 中，結束日已過的行程手動加上 `trip-past` class：
        *   Trip 1（2026/06/11–06/21）
        *   Trip 4（2026/02/11–02/22）
        *   Trip 5（2026/04/09–04/19）
    *   **2025 / 2024 / 2023 / 2022 Tab**：所有 trip 均為過去，透過 CSS 選擇器（`#tab-2025 .trip` 等）統一套用淺灰底色，不需個別加 class。
    *   歷史 Tab 的 `.trip-header` 同步從 `#f8fafc` 調整為 `#e8eaed`，與 2026 past trip 保持一致。
*   **維護注意**：~~結束後需手動加上 `trip-past` class~~ → **已不需要**。`markPastTrips()` 會在載入時掃描每個 `.trip` 的 `.trip-dates`，取最後一個 `YYYY/MM/DD` 當結束日，早於今天即自動套用 `trip-past`。HTML 中不必、也不應手動標記。（本條於 2026/12/09 更正：原敘述自 `markPastTrips()` 實作後即已過時。）

---

### 7. 修正日期星期註記重複插入 bug (Weekday Annotation Corruption) — 2026/07/07

*   **症狀**：trip 日期顯示為 `2027/02/0(日)2(二) – 2027/02/1(一)5(日)` 之類的錯亂字串。
*   **根因**：`addDayOfWeek()` 原以 `/(\d{4})\/(\d{1,2})\/(\d{1,2})(?!\()/g` 附加星期，靠負向預查跳過已註記日期。但對已含註記的文字（HTML 寫死或 tripEdits 存回的值），`\d{1,2}` 比對日「02」後遇 `(` 失敗會**回溯成單一數字「0」**，下一字元非 `(` 使比對成立，於是在日期中間再插入一次星期。
*   **修正**（`addDayOfWeek()`，約 2222 行起）：
    1.  先移除「星期註記後面直接接數字」的無效註記（修復已腐蝕字串，包含存於 localStorage / MongoDB tripEdits 的值）。
    2.  再剝除完整日期後的既有星期註記並**全部重新計算**（canonical；一併自動修正人工填錯的星期，如 2027/02/15 實為週一、原寫死為（日））。
    3.  附加註記的預查改為 `(?![\d(])`，杜絕回溯部分比對。
    4.  `.hotel-dates`（M/D 格式）分支同步改為剝除既有註記後重算。
*   **冪等性**：函式重複執行結果不變，tripEdits 存回已註記字串亦不會再腐蝕。

---

### 8. 飯店跌價提醒 (Price Watch) — 2026/12/09

**需求**：未來入住的飯店，若價格下跌要能提醒去重訂。

**可行性前提**：IHG / Marriott 無公開查價 API，表中大量「私享」價更只有登入會員後台才看得到，Agoda Partner API 需申請且僅涵蓋 Agoda 訂房，爬蟲則會被 bot 偵測攔阻並違反各站 ToS。因此**不做自動查價**，採半自動：人工填入現查價，系統負責結構化比較、跌幅計算與「該去查價了」的提醒。

#### 8.1 欄位

飯店表尾端追加兩欄（索引 8、9）：

| 索引 | 欄位 | 格式 | 說明 |
|-----|------|------|------|
| 8 | 現查價 | 同「價錢」欄，如 `THB 27,000` | 最近一次查到的價格 |
| 9 | 查價日 | `YYYY/MM/DD`（亦接受 `M/D`） | 最近一次查價的日期 |

**自動補日期**：在新增 / 編輯飯店列時，若填了「現查價」但「查價日」留空，存檔時自動填入今天。否則該列會因查價日永遠為空而一直留在待查價清單上。

#### 8.2 價格解析 `parseMoney()`

*   支援前綴：`NT$`、`US$`、`TWD`、`THB`、`JPY`、`HKD`、`USD`、`EUR`、`SGD`、`MYR`、`KRW`、`CNY`；`NT$`→`TWD`、`US$`→`USD`。
*   無前綴的純數字視為幣別未知（`?`），比較時當作與對方同幣別（純數字緊鄰 THB 價時幾乎都是同幣別）。
*   **含 `Point` / `積分` / `哩` / `里` 一律回傳 `null`** —— 積分訂房沒有「跌價」可言（只有獎勵表變動），既不比價也不列入提醒。沿用 `saveRowEdit()` 既有的同一組關鍵字。

#### 8.3 跌幅顯示 `applyQuoteStyles()`

| 情境 | class | 呈現 |
|------|-------|------|
| 現查價 < 價錢（同幣別） | `.hotel-quote.q-down` | 紅字 + `↓N% (省 X)` |
| 現查價 ≥ 價錢 | `.hotel-quote.q-flat` | 灰字，無標記 |
| 幣別不同 | `.hotel-quote.q-warn` | 琥珀字 + `⚠ 幣別不同`，不比較 |

**⚠️ 跌幅以 `data-delta` 屬性 + `::after` 呈現，不可改成插入子節點。** `editRow()` 是用 `td.textContent` 回填編輯表單，加子節點會讓輸入框變成「27,000 ↓10%」而污染資料。

#### 8.4 待查價提醒卡 `renderPriceWatch()`

*   位置：`#price-watch`，置於 `.tab-bar` **之上**的全域橫幅。未來行程橫跨 2026 與 2027 兩個 tab，放進各 tab 的 `.summary` 會看不到另一邊。
*   `updateSummaryStats()` 只讀 `summaryCards[0..3]`，故本卡片不影響既有摘要統計。
*   納入條件（三者皆須成立）：
    1.  入住日 > 今天（`M/D` 推年沿用 `addDayOfWeek()` 的同一套邏輯：月份小於行程起始月即為隔年，故 12/28–1/3 跨年住宿可正確解析）
    2.  「價錢」可解析為金額（積分訂房排除）
    3.  「查價日」為空，或距今 > `STALE_DAYS`（預設 14 天）
*   每列顯示：酒店（可點擊）· 行程目的地 · 入住日 · `已 N 天未查` 或 `從未查價` · 若已跌則加 `目前已跌 N%`。
*   **0 筆時整張卡 `display:none`**，不佔版面。
*   `pwJump()` 切換到該列所屬 tab、捲動至該列並閃黃底（`.row-flash`）。

**⚠️ `pwJump` 必須掛在 `window` 上。** 整個 CRUD 模組包在 IIFE 內，而提醒卡的項目是用 inline `onclick` 呼叫；與 `toggleEditMode` / `resetAllEdits` / `hideModal` 同理。

#### 8.5 儲存與刷新

*   不新增任何 store key。現查價與查價日就是第 9、10 格 `<td>`，走既有 `rowEdits` 持久化至 MongoDB / localStorage。
*   所有編輯都會經過 `saveStore()` → `updateLastUpdatedDisplay()`，故在該處呼叫 `refreshPriceWatch()`（= `padHotelRows()` + `applyQuoteStyles()` + `renderPriceWatch()`），無須在各編輯函式分別掛鉤。

#### 8.6 一併處理：移除殘留的 colspan 佔位列

異動 #5（2026/06/09）只清掉 2027 Trip 1–2 的 colspan 佔位列，**另外 11 筆仍殘留**於 2026 Trip 3、2024、2023、2022 各 tab。本次全數移除改為空白 tbody，原因有二：

1.  §5.1 已明令禁止，且它們正是 `editRow()` 表單破損的成因。
2.  `padHotelRows()` 會把 1 格的 colspan 列補成 10 格，造成版面破圖。

`padHotelRows()` 另加防線：遇到含 `colspan` 的列直接跳過。

---

*最後更新日期：2026/12/09*