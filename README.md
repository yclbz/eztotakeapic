# 跟著框拍

給不會拍照的人用的 iPhone 網頁相機 App：選一個構圖範例，相機畫面上就會出現虛線人形框，讓被拍的人站進框裡就能拍出好看的照片。

## 功能
- 30 個依場景分類的構圖範例（街頭、海邊、咖啡廳、景點、樓梯走廊、夜景、特寫）
- 虛線人形框、地平線／消失點等參考線、手機高度提示、拍照口訣
- 框的三種模式：固定、左右翻轉、自由拖曳縮放
- 人體偵測：人站進框裡時框會變綠色，並提示往哪邊調整
- 水平儀、0.5x 超廣角切換（裝置支援時）
- 收藏範例；拍完先審核，再一次存到相簿
- 空白拍攝，以及把自己的照片做成模板（自動扣出人形，可手動修）

## 上線（GitHub Pages）
Settings → Pages → Source 選「Deploy from a branch」，Branch 選 `main`、資料夾 `/ (root)`，按 Save。
約一分鐘後網址會是 `https://<帳號>.github.io/<儲存庫名稱>/`。

用 iPhone 的 Safari 打開網址，按「分享 → 加入主畫面」，之後就跟 App 一樣使用。

## 檔案
- `index.html`：整個 App
- `mp/`：人體偵測（MediaPipe Tasks Vision 0.10.14 與 pose_landmarker_lite 模型），全部在手機上運算，照片不會上傳
- `icon-180.png`、`icon-512.png`、`manifest.webmanifest`：主畫面圖示與設定
