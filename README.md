# Automated Trading Platform

個人使用的全自動化量化交易平台，初期涵蓋台灣股票與加密貨幣市場。

本專案目前處於 **整體產品需求分析與 OOA（物件導向分析）階段**。先完成整個產品的範圍、角色、核心領域、Use Cases、跨領域流程與概念物件，再深入各領域細節；不提前進入單一功能的來源、欄位或技術設計。

## 核心定位

建立一套整合以下四個核心領域的量化交易平台：

1. **市場觀察（Market Observation）**：蒐集、管理及提供金融市場與現實世界資訊。
2. **策略（Strategy）**：研究與分析市場資訊、驗證策略假設、形成交易判斷。
3. **交易（Trading）**：管理帳戶、資金、投資組合、風險、委託與成交，並執行交易。
4. **系統監控（System Monitoring）**：跨領域監控系統運作、資料品質、策略與交易執行狀態。

四大領域是目前的高階業務劃分，仍會透過整體使用情境檢查其完整性與邊界。

## 專案文件

- [專案章程](docs/project/project-charter.md)
- [專案計畫](docs/project/project-plan.md)
- [領域總覽](docs/analysis/domain-overview.md)
- [全系統 Use Case 總覽](docs/analysis/system-use-case-overview.md)
- [市場觀察高階 Use Case 分類](docs/analysis/market-observation/use-cases.md)
- [已確認的領域邊界決策](decisions/0001-domain-boundaries.md)

## 已確認的初始條件

- 使用目的：個人使用。
- 市場範圍：台灣股票、加密貨幣。
- 交易週期：不預先限制，由後續研究決定。
- 初始資金：尚未決定。
- 開發方式：先完成整體產品需求分析與 OOA，再進入各領域詳細 OOA、OOD、技術選型與實作。
- 初期不直接啟用真實資金自動交易。

## 文件管理原則

GitHub Repository 是本專案正式文件與版本紀錄中心。新增或修改專案文件前，應先讀取目前版本；修改時保留既有內容脈絡，並以 Git commit 記錄變更。

## 專案狀態

目前進度：**整體產品 OOA**

下一個工作：建立涵蓋四大領域的全系統高階 Use Case Map，並分析跨領域端到端情境。
