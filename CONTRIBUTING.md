# 作品集維護指南

目前使用無需建置工具的靜態網站，而非 Jekyll。所有案例資料集中於 assets/cases.js，新增一個物件後，首頁會自動出現卡片與案例頁。請使用唯一英文 id，type 為 lending、platform、saas 之一。日後新增分類需同步更新首頁篩選按鈕。

## 每次更新
1. 在私人 Notion 資料庫整理案例。
2. 完成公開審查：不得上傳原始內部文件、個資、授信門檻、敏感架構或未授權圖片。
3. 確認個人貢獻、階段成果與狀態。
4. 更新 assets/cases.js 並提交 main。
5. 檢查 GitHub Pages 重新部署後的網站。

## 部署
在 Repository Settings > Pages 選擇 Deploy from a branch，Branch 為 main，資料夾為 / (root)，按 Save。

首頁及案例採相對路徑，支援 GitHub project site。尚未放入履歷 PDF；待公開版確認後再增加下載入口。