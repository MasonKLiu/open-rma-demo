# OpenRMA — Enterprise RMA & Reverse Logistics Platform (Live Demo)

[![Live Demo](https://img.shields.io/badge/Live%20Demo-Cloudflare%20Workers-F38020?style=for-the-badge&logo=cloudflare&logoColor=white)](https://open-rma-demo.boatneck-archeology-13d.workers.dev)
[![Architecture](https://img.shields.io/badge/Stack-Next.js%2015%20%2B%20Go%201.24%20%2B%20PostgreSQL-5e6ad2?style=for-the-badge)](./docs/ARCHITECTURE_AND_DATABASE.md)
[![White-Label](https://img.shields.io/badge/Multi--Tenant-100%25%20White--Label-10b981?style=for-the-badge)](./docs/USER_MANUAL.md)

**OpenRMA** 是一套專為現代硬體製造商、IPC 工業電腦、網通設備與售後維修中心打造的 **企業級白標 RMA（退換貨與售後維修）與逆向物流平台**。

本專案庫為 **公開客戶展示專區（Client Demo Showcase）**，提供免安裝、即時互動的 Cloudflare Workers 線上展示環境、體驗帳號與完整系統手冊。

---

## 立即體驗線上互動 Demo（Cloudflare Workers）

- **主系統入口（登入頁與後台）**：https://open-rma-demo.boatneck-archeology-13d.workers.dev/login
- **無登入電子簽名報價單入口（Passwordless Quote E-Sign）**：https://open-rma-demo.boatneck-archeology-13d.workers.dev/public/demo-quote-token-acme-001
- **無登入滿意度問卷入口（Passwordless CSAT）**：https://open-rma-demo.boatneck-archeology-13d.workers.dev/public/demo-csat-token-acme-002

> **提示**：線上 Demo 內建獨立沙盒資料引擎，可自由操作所有審核、收貨點檢、檢修計時、照片上傳、批次處理、多箱裝箱出貨、條碼標籤列印與 AI Copilot，重新整理頁面即可還原乾淨測試狀態，無需擔心資料受影響。

---

## 展示帳號一覽（Demo Accounts）

所有展示帳號密碼統一為：`Demo1234!`（登入頁亦提供一鍵快速填入卡片）

| 角色（Role） | 租戶（Tenant） | Email | 建議體驗重點 |
| :--- | :--- | :--- | :--- |
| **系統管理員（Admin）** | `acme-us` | `admin@acme.example` | 全模組權限、System Codes 雙語代碼字典、白標品牌設定、Webhook 與稽核日誌 |
| **維運主管（Ops Manager）** | `acme-us` | `ops@acme.example` | Dashboard SLA 儀表板、批次核准/收貨/完修、多箱裝箱與出貨回滾、8D CAPA |
| **維修工程師（Engineer）** | `acme-us` | `engineer@acme.example` | 4 關卡結構化檢修工作台、獨立起訖工時、照片附件 Lightbox、Service & Parts Ledger |
| **客戶自助門戶（Customer）** | `acme-us` | `customer@vertex.example` | 客戶專用自助提報 RMA、CSV/Excel 批次匯入、追蹤維修進度與電子報價簽核 |

---

## 核心企業級功能亮點

### 1. 現代化高密度操作體驗（Linear Dark + Vercel Light）
- **雙欄 Split-Pane 案件工作台**：左側可篩選/批次勾選案件清單，右側即時檢視與操作，免跳頁切換。
- **快捷指令**：支援 `⌘K` / `Ctrl+K` 全域指令面板，以及 `⌘J` / `Ctrl+J` 喚出 AI Copilot 側邊抽屜。
- **深淺主題無縫切換**：一鍵切換 Linear Dark 深色工程模式與 Vercel Light 亮色商務模式。

### 2. 完整 4 關卡企業級結構化紀錄（Structured 4-Stage Workbench）
- **Approval（審核）**：線上修正回報品項/料號/保固判定、保固覆寫與單筆/批次核准或駁回。
- **Receive（收貨點檢）**：外觀與包裝狀態檢核、**CID（人為損壞）** 異常標記與證據拍照。
- **Check（檢測診斷）**：獨立檢測起訖時間、故障代碼與原因代碼（System Codes 雙語下拉）與工程診斷備註。
- **Repair（維修完修）**：獨立維修起訖時間、處置代碼（Action Code）、更換料件與工時登錄。
- **跨關卡照片附件與 Lightbox**：各關卡皆可拖放上傳照片與檢驗檔案，支援縮圖預覽與全螢幕 Lightbox 檢視。

### 3. 報價、電子簽名與物流閉環
- **Service & Parts Ledger**：取代傳統紙本領料單，整合零件成本、報價金額與工時計算，支援版本化報價單（Quote Revisions）。
- **無登入電子簽名（Passwordless E-Sign）**：寄出專屬加密連結，客戶免記密碼即可在手機或電腦上手寫簽名核准報價或填寫 CSAT 滿意度。
- **多箱裝箱出貨（Multi-Box Logistics）**：支援箱號、材積（L×W×H）、重量、海關 **HS Code**、OOW 付款閘道檢查，以及出貨異常 **一鍵回滾（Rollback）**。
- **A4 12-up 條碼標籤與報表**：內建 A4 12 格 Code39 條碼標籤列印、維修報告、正式報價單、CID 通知書、裝箱單與 8D CAPA 列印。

### 4. 品質閉環、批次匯入與可插拔 AI Copilot
- **品質與供應商追蹤**：內建 **8D CAPA** 矯正預防報告、**RTV（Vendor RMA）** 供應商退貨與 **Refurbished Stock** 整新品庫存管理。
- **CSV / Excel (.xlsx) 雙向匯入匯出**：支援先預演（Dry-Run）驗證欄位與保固狀態再正式匯入，以及全量報表匯出。
- **可插拔 AI 助理（Pluggable AI Copilot）**：後端支援自由切換 **OpenAI / Google Gemini / Anthropic Claude** 或內建規則引擎，依當前登入角色權限提供案件摘要與診斷建議。

### 5. 100% 白標與單庫多租戶（Multi-Tenant White-Label）
- 支援單一系統同時服務多個品牌、區域中心（如北美 `acme-us`、歐洲 `nordic-eu`）或經銷商。
- 各租戶獨立設定 **Logo、主色系、工單前綴、預設幣別、退貨地址、工作流關卡、雙語代碼字典（System Codes）與 Webhook**。

---

## 完整文件導覽

- [**RMA 系統使用手冊（User Manual）**](./docs/USER_MANUAL.md)：各角色操作指南、6 大階段作業流程、批次匯入匯出、8D CAPA 與白標管理設定。
- [**系統架構與資料庫設計總覽（Architecture & Database）**](./docs/ARCHITECTURE_AND_DATABASE.md)：前後端技術架構、4 層安全防護模型、25 張 PostgreSQL 資料表設計與雲端部署模式。

---

## 授權與商務洽詢

本展示庫僅包含公開展示資訊與操作手冊；完整前後端原始碼（`open-rma-api` Go 1.24 後端與 `open-rma-web` Next.js 15 前端）為私有商業模板，支援私有雲 / 地端 Docker / Cloudflare + PostgreSQL 快速部署與客製化導入。
