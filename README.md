# THREADS 文案達人

[開啟手機與電腦網頁版](https://chienren.github.io/threads-copywriter/)

貼上房產廣告 → 確認物件資料 → 生成範本文案 → 編輯與複製。可選五種銷售風格、屋主開發、切入點及篇幅。文案在目前頁面生成，開新頁不會帶入個人紀錄。

這個網頁由 GitHub Pages 提供 HTTPS。範本生成在訪客瀏覽器執行，無需 Windows 工作台或 API 金鑰。中央 AI 模型、Threads 海巡資料和登入功能需由授權的伺服器提供。

公開部署由 GitHub Actions 讀取此儲存庫的 index.html。更新前在原開發專案執行 node github-pages/mobile/build.mjs 與 node test/pages.mjs，正式部署後以正式 URL 重跑 Playwright。

