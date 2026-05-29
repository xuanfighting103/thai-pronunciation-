# 泰語清濁音與聲調聽辨學習平台｜AI TTS + 簡易登入版本

這是一個針對台灣學習者設計的泰語發音學習平台。

## 本版新增

- 簡易登入：學生輸入姓名或代號
- 練習紀錄：記錄練習幾次、練習哪些字、選了什麼、是否答對
- CSV 匯出：學生可匯出自己的練習紀錄
- 題目播放不顯示答案
- 作答後可播放正確單字
- 支援慢速播放
- 聲音風格：標準、偏低男聲風格、偏高女聲風格

## 重要限制

這是 GitHub Pages 可用的靜態網站版本。登入資料會存在該裝置瀏覽器的 localStorage，不會上傳到雲端。

若要老師集中查看所有學生資料，需要另外串接 Firebase、Supabase 或 Google Sheets API。

## 部署方式

1. 解壓縮 ZIP
2. 將 `index.html`、`README.md`、`css`、`js`、`data`、`assets` 上傳到 GitHub repository 最外層
3. 到 Settings → Pages
4. Source 選 Deploy from a branch
5. Branch 選 main
6. Folder 選 /root
7. 按 Save
