# ⛳ 高爾夫球社・球敘報名系統

基於 GitHub Pages 與 Firebase Firestore 的單頁式球敘報名系統，免架設伺服器，支援手機操作與深色模式。

## 主要功能

### 球友前台
- 查看年度賽程、報名狀態及加入行事曆（Google Calendar / .ics）。
- 一次報名多人，可指定同組暗號。
- 自動辨識社員／來賓並帶入社員差點；公開名單不顯示差點。
- 檢查重複報名，截止後停止自行修改與取消。
- 以「姓名＋個人金鑰」跨裝置修改／取消報名，並帶入上次設定；金鑰可自訂或自動產生 4 碼。

### 幹部後台
- 建立及編輯場次、報到／開球時間、截止時間與人數上限。
- 依同組暗號、歷史同組紀錄及差點智慧排組，可手動調整並鎖定。
- 登錄總桿，自動計算淨桿與建議差點，保留歷史及走勢圖。
- 從 Excel 貼上或 CSV 匯入社員名冊與初始差點。
- 查詢年度／歷年參加次數、成績、差點及同組統計。

## 首次部署

1. 在 [Firebase Console](https://console.firebase.google.com/) 建立專案，啟用 Firestore（建議 `asia-east1`）。
2. 在 Authentication 啟用 Anonymous 與 Email/Password，建立幹部帳號。
3. 將 `mtkgolf.github.io` 加入 Authentication 授權網域。
4. 將專案的 `firestore.rules` 貼至 Firestore Rules 並發布。
5. 將 `index.html`、`firestore.rules`、`README.md` 上傳 GitHub 儲存庫。
6. 在 Settings > Pages 選擇 `main` 分支、`/(root)`，啟用 GitHub Pages。

## 系統入口

- 球友報名：https://mtkgolf.github.io/golf-signup/
- 幹部後台：https://mtkgolf.github.io/golf-signup/#mtk-staff

幹部於後台入口使用 Firebase 管理帳號登入；密碼可透過 Firebase Authentication 管理。

## 安全提醒

- 不要將社員名冊、個人金鑰或幹部密碼上傳公開儲存庫；名冊請由後台匯入。
- `#mtk-staff` 只是入口，不是安全機制；管理權限須由 Firebase Authentication 與 Firestore Rules 保護。
- 正式使用前，請確認個人資料與金鑰不會被一般使用者任意讀取。
