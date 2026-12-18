# OpenRMA — 系統架構與資料庫設計總覽

本文件提供給技術評估人員與企業 IT 團隊參考，說明 OpenRMA 的前後端分層架構、資安設計、25 張 PostgreSQL 關聯式資料表規劃與雲端部署拓撲。

---

## 1. 系統整體架構（System Architecture）

```mermaid
flowchart LR
    U["Web / Mobile Browser"] --> CF["Cloudflare Workers Edge\n(Next.js 15 + React 19)"]
    CF -->|"REST / JSON + Cookie/JWT"| API["Go 1.24 Clean Architecture API\n(Gin + OpenAPI 3.1)"]
    API --> PG["PostgreSQL 16+\n(25 Tables, tenant_id Isolation)"]
    API --> S3["Object Storage / Local FS\n(Stage Photos & Evidence)"]
    API --> AI["Pluggable AI Providers\n(OpenAI / Gemini / Claude)"]
    API --> WH["Outbound Webhooks\n(HMAC-SHA256 Signed)"]
```

### 前端設計（Next.js 15 + TypeScript 5）
- **框架與狀態**：Next.js 15 App Router、React 19、TypeScript 5 Strict Mode、TanStack Query v5、Tailwind CSS v4。
- **設計系統**：採用 Linear Dark + Vercel Light 雙主題 Design Tokens，高密度資訊卡片與 Split-Pane 雙欄工作台。
- **雙部署模式**：
  - **正式模式（Full-Stack）**：搭配 Go API 與 PostgreSQL，支援 Cloudflare Workers（OpenNext）或 Docker Standalone。
  - **展示模式（Standalone Cloudflare SPA）**：透過 `NEXT_PUBLIC_DEMO_STANDALONE=true` 建置，直接在邊緣節點提供零後端依賴的即時互動體驗。

### 後端設計（Go 1.24 Clean Architecture）
- **零 CGO 單一執行檔**：`CGO_ENABLED=0`，容器映像檔精簡安全。
- **可插拔介面（Ports & Adapters）**：
  - `Repository`：`MemoryRepo`（展示/測試用）與 `PostgresRepo`（正式環境）。
  - `AIProvider`：可於系統設定熱切換 OpenAI、Google Gemini、Anthropic Claude 或內建 Grounding 引擎。
  - `Storage`：支援本機檔案系統與 S3-Compatible 物件儲存。
- **4 層安全護欄**：
  1. **認證層**：Argon2id 密碼雜湊 + HttpOnly/SameSite Cookie & Bearer JWT + Token 撤銷。
  2. **授權層**：Default-Deny RBAC（`ADMIN` / `OPS_MANAGER` / `ENGINEER` / `SUPPORT` / `CUSTOMER`）。
  3. **多租戶隔離層**：所有業務查詢強制以 `tenant_id` 隔離，杜絕跨租戶存取。
  4. **公開展示護欄**：Per-IP Sliding-Window Rate Limiter 與定時 Demo 自動重置機制。

---

## 2. 資料庫結構總覽（25 Tables, PostgreSQL 16+）

所有業務表均採 UUID 主鍵與 `tenant_id` 外鍵隔離，並內建標準化索引以支援高併發查詢。

| 領域模組 | 資料表清單（共 25 張） | 說明 |
| :--- | :--- | :--- |
| **多租戶與權限（4）** | `tenants`, `users`, `sessions`, `audit_logs` | 白標品牌設定、Argon2id 帳號、登入工作階段與稽核軌跡 |
| **工作流與代碼字典（2）** | `workflow_stages`, `system_codes` | 可配置狀態機流轉規則與雙語代碼字典（外觀、故障、原因、處置） |
| **RMA 核心與結構化關卡（5）** | `rma_cases`, `rma_items`, `rma_events`, `rma_stage_records`, `rma_attachments` | 案件主檔、單品維修追蹤、事件歷程、4 關卡結構化表單與照片證據 |
| **零件、報價與電子簽名（5）** | `products`, `catalog_parts`, `service_lines`, `quote_revisions`, `public_portal_tokens` | 產品/零件主檔、維修計費明細、版本化報價單與無登入簽名 Token |
| **物流與多箱裝箱（3）** | `shipments`, `shipment_boxes`, `shipment_items` | 出貨主檔（支援回滾）、多箱材積重量/HS Code 與裝箱明細 |
| **保固與序號履歷（1）** | `warranties` | 產品序號保固期、出貨日與歷史返修追蹤 |
| **品質與供應商閉環（4）** | `capa_records`, `vendor_rmas`, `refurb_stock`, `csat_feedbacks` | 8D CAPA 矯正預防、RTV 供應商退貨、整新品庫存與客戶滿意度 |
| **系統整合與 AI（1）** | `webhooks`（含 AI 租戶設定欄位） | HMAC-SHA256 事件推播與租戶級 AI 模型設定 |

---

## 3. 部署建議

| 場景 | 前端建議 | 後端建議 | 資料庫建議 |
| :--- | :--- | :--- | :--- |
| **客戶即時互動 Demo** | Cloudflare Workers Static Assets（零成本、全球 CDN） | 內建瀏覽器沙盒引擎（免後端） | 瀏覽器記憶體（重整即重置） |
| **公開雲端全功能測試** | Cloudflare Workers（OpenNext） | Render / Fly.io（Docker） | Neon / Supabase PostgreSQL |
| **企業正式生產環境** | Cloudflare Workers / 內部 K8s | Docker / Kubernetes（Go 單檔） | AWS RDS / Cloud SQL / 自建 PostgreSQL |
