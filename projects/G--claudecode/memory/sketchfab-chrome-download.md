---
name: sketchfab-chrome-download
description: 用 Claude in Chrome 批次下載 Sketchfab 模型的做法與雷（一個分頁只下得了一次）
metadata:
  type: reference
---

2026-12-25 下載 34 件 GLB（2.26 GB）時實測：

- 開 `https://sketchfab.com/3d-models/<uid>#download`，用 javascript_tool 點格式列上的 DOWNLOAD。**同一個分頁換頁後第二次點擊回報成功但沒有檔案**；每件開新分頁就正常，關掉分頁下載仍會繼續。
- 上傳者原檔是 GLB 時，清單第一列是「glb Original format」，下到的是 `<uid>.zip`，不是 `.glb`。
- 中文標題的模型檔名是 `<uid>.glb`，英文標題是 slug。

2026-12-29 再抓 111 件（6.14 GB）時補充：

- **一批最多 6 個分頁，抓完再送下一批。** 同一主機 Chrome 只同時下載 6 個，排隊中的 S3 簽名網址約 5 分鐘就過期，檔案永遠不會出現（也沒有錯誤訊息）。
- 可把點擊腳本存進 sketchfab.com 的 `localStorage`，每個分頁只要 `await eval(localStorage.getItem('dlq'))`；點之前先移掉 `iframe.c-viewer__iframe` 省記憶體。
- 同作者系列的 zip 可能同名（`taiwan-building (1).zip`…）。**用 GLB 的三角面數比對清單「面數」**就能認出是哪一件，也適合整批驗收。

2026-12-29 其他網站大量下載（751 個檔）時補充：

- Chrome 預設擋同一分頁的第二個以後的下載（沒有錯誤訊息）。要請使用者對該網站按「允許下載多個檔案」，**允許後要開新分頁才生效**；之後用網頁腳本觸發即可，不必逐一點擊。
- 大量下載要驗檔：實際遇過 zip 大小正確但中段內容損壞，重抓才好。壓縮檔跑 CRC 測試，binary FBX 可解開內部 zlib 陣列驗證。
- 下載位置見 [[chrome-download-folder]]。成品與清單在 `D:\MyProject\Map\mapproducts\landmarks3d\free_glb\`（README.md）。
