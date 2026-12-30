# XLauncher 預訂訂單專頁（Razer 風格 · By l.ctak）

- **線上預訂專頁**：https://geoffrey008.github.io/xlauncher-order/
- **賣家管理後台**：https://geoffrey008.github.io/xlauncher-order/admin.html

## 類型與收費規則（HKD）
- **本體**：HK$250（預訂先付訂金 HK$100，尾數 HK$150）
- **支架**：HK$50（單買直接全數付 HK$50）
- **本體+支架**：HK$300（預訂先付訂金 HK$100，尾數 HK$200）

## 訂單系統架構（方案 A：GitHub Pages + Google Sheets 私人後端）
- 客人填寫電郵、WhatsApp 電話、類型、收件人姓名、收件人電話及收件地址（順豐網點可只填括號內代碼）後，資料加密寫入賣家私人 Google Sheet，不會公開在 GitHub。
- 提交後自動生成訂單編號（如 `XL-2026-0001`）並跳轉 WhatsApp (`http://wa.me/85252480658`) 核對落訂。
- 賣家登入 `admin.html` 手動按 **Confirm 訂單** 後，系統自動更新 Google Sheet 狀態並透過 Gmail 發送「訂單已確認」電郵給客人。
