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
- 下載位置見 [[chrome-download-folder]]。成品與清單在 `D:\MyProject\Map\mapproducts\landmarks3d\free_glb\`（README.md）。
