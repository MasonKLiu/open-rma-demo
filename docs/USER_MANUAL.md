# OpenRMA 系統操作使用手冊

本手冊適用於**客戶端自助使用者**、**客服與倉儲人員**、**維修與品保工程師**及**系統管理員**。

---

## 一、登入與角色權限

開啟系統登入頁 `/login`，選擇工作區（預設 `Acme Hardware RMA (acme-us)`），輸入帳密登入。Demo 環境所有示範帳號密碼皆為 **`Demo1234!`**（登入頁亦提供一鍵快速登入按鈕）：

| 角色 | 示範帳號 | 進入頁面與核心權限 |
| :--- | :--- | :--- |
| **系統管理員 (`ADMIN`)** | `admin@acme.example` | 完整權限：白標品牌、工作流、AI Provider、System Codes、使用者、Webhook 與稽核日誌 |
| **營運經理 (`OPS_MANAGER`)** | `ops@acme.example` | 全營運作業、報價、出貨、品質 8D CAPA、數據分析與目錄管理 |
| **工程師 (`ENGINEER`)** | `engineer@acme.example` | 工程檢測、維修執行、Service & Parts Ledger、8D CAPA |
| **客服／倉管 (`SUPPORT`)** | `support@acme.example` | 審核收貨、報價開立、多箱出貨、客戶協調 |
| **外部客戶 (`CUSTOMER`)** | `customer@vertex.example` | 專屬自助入口 `/portal`：僅能檢視自身案件、提交 RMA、保固查詢與匯出自身清單 |

---

## 二、客戶端操作流程 (`/portal` 與 `/public/[token]`)

1. **申請 RMA**：登入 `/portal` → 輸入設備序號（系統自動查詢保固狀態與是否為重複返修）→ 填寫故障描述 → 點擊 **Submit RMA Request**。
2. **即時保固查詢**：在右側 **Instant Warranty Lookup** 輸入至少 3 碼序號或 SKU，立即確認保固到期日與涵蓋狀態。
3. **免登入報價電子簽核**：收到報價通知連結（示範網址 `/public/demo-quote-token-acme-001`）後**無須登入**即可檢視報價明細、輸入授權簽署人姓名與 PO 單號、於畫布手寫簽名並點選 **Sign & Approve Quotation**（或 **Decline & Return As-Is**）。
4. **結案滿意度調查 (CSAT)**：透過結案連結（示範網址 `/public/demo-csat-token-acme-002`）給予 1–5 星評價與回饋。

---

## 三、內部營運端完整 RMA 關卡作業 (`/cases`)

前往左側選單 **RMA Cases**（或按 `⌘K` 快速跳轉），左側為案件佇列，右側為即時工作區：

### 關卡 1：Approval（審核與品項修正）
- 點選右側 **Stage Workbench → `1. Approval`**。
- 若客戶填錯序號、SKU、機型或保固日期，可直接於表單內線上修正，系統會自動將修正前後紀錄寫入審計軌跡。
- 點選 **Approve & Advance**（核准）或 **Reject & Cancel**（駁回）。

### 關卡 2：Receive / CID（倉儲收貨與異常點檢）
- 切換至 **`2. Receive / CID`**，記錄包裝狀況（`INTACT` / `DAMAGED` / `MISSING_BOX`）、外觀代碼與隨附配件清單。
- 若開箱發現客戶人為損壞，勾選 **CID Detected** 並填寫摘要；可切換至 **Attachments** 分頁上傳 `CID_EVIDENCE` 照片，並隨時點擊 **CID Report** 列印正式異常單。
- 若需退回審核，填寫退回原因後點選 **Return to Approval**。

### 關卡 3：Check / Diag（工程檢測與代碼診斷）
- 切換至 **`3. Check / Diag`**，點擊 **Start Check Timer** 記錄開始檢測時間。
- 從可配置的雙語 **System Codes** 下拉選取外觀、功能、責任歸屬、測試方法、檢測結果與 SCA 碼（選取外觀／功能異常時系統會自動帶出建議根因與處置碼）。
- 保外需報價按 **Complete → Quote**；保內免報價按 **Complete → Repair (Warranty)**。

### 關卡 4：Service & Parts Ledger & Quotation（零件帳本與版本化報價）
- 切換至 **Service & Parts** 分頁：從零件目錄快選備品或新增 `LABOR` / `SHIPPING` / `FEE` 明細，即時計算總成本與可計費金額。
- 切換至 **Quotes** 分頁：設定稅率並點擊 **Issue & Send Quote**，自動產生不可變報價版本 (`v1`, `v2...`) 與無登入電子簽名連結。若租戶採 `HOLD` 模式，客戶簽名後點擊 **Confirm & Start Repair** 即可放行維修。

### 關卡 5：Repair / Pay（維修執行、燒機與付款卡控）
- 切換至 **`4. Repair / Pay`**，啟動維修計時器，記錄驗證方法、維修結果、燒機時數、韌體版本與工時，並更新處置（如 `ADVANCE_EXCHANGE` 先行換貨序號）與 OOW 付款狀態（`PO_RECEIVED` / `PAID`），完工按 **Finish Repair**。

### 關卡 6：多箱出貨、條碼標籤與批次作業
- **批次作業**：在 `/cases` 左側勾選多筆案件，上方自動出現批次列，可一鍵 **Batch Approve**、**Batch Receive**、**Batch Finish Repair** 或 **Print Labels**（產生 A4 3×4 12-up 條碼貼紙）。
- **CSV / Excel 批次匯入與匯出**：點擊頂部 **Export XLSX / CSV** 匯出目前篩選結果；點擊 **Batch Import** 下載標準範本，上傳後先檢視 **Dry-Run 預覽**確認無誤再一鍵匯入。
- **多箱出貨與回滾 (`/logistics`)**：選擇 `Courier Shipment` 或 `Local Pickup`，透過 **+ Add Carton / Box** 填寫每箱尺寸、毛／淨重、HS Code 與申報價值；若出貨有誤可點擊 **Rollback** 取消出貨並自動將品項退回 `REPAIRING`。

---

## 四、品質管理、AI Copilot 與系統設定

- **品質管理 (`/quality`)**：管理 D1–D8 結構化 **8D CAPA**（支援列印 8D PDF）、上游 **Vendor RMA (RTV)** 與分級 **Refurb Stock**。
- **AI Copilot (`⌘J` / `Ctrl+J`)**：隨時呼出右側助理查詢即時 SLA 風險、草擬客戶報價信或建議 8D 根因；管理員可於 `/settings#ai-provider` 切換 `Built-in` / `OpenAI` / `Google Gemini` / `Anthropic Claude`。
- **白標與字典管理 (`/settings`)**：自訂公司名稱、品牌強調色、單號前綴、報價模式、OOW 付款卡控、雙語 **System Codes** 與出站 **Webhooks**。
