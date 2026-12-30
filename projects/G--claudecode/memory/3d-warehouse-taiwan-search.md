---
name: 3d-warehouse-taiwan-search
description: SketchUp 3D Warehouse 找台灣地標模型的查法與下載限制(座標過濾 API、要登入、免費一天 3 件)
metadata:
  type: reference
---

2026-12-29 查台灣地標時實測:

- 網頁搜尋在 Claude-in-Chrome 裡顯示空白;改用網站自己的清單 API,一般 Python 就能查:`https://3dwarehouse.sketchup.com/warehouse/v1.0/entities?contentType=3dw&count=100&offset=…&q=…&fq=…`,`fq` 是 RSQL,可用 `location.latitude=gt=21.8;location.latitude=lt=25.4;location.longitude=gt=119.3;location.longitude=lt=122.1` 框出台灣。
- 台灣座標內有 6,167 件,6,132 件附 GLB。上傳者多半沒寫 "Taiwan",用座標比用關鍵字準;地標比對只比標題(比內文會混進飛機、捷運出口)。
- 下載要用 Trimble ID 登入;免費帳號每天 3 件(看廣告影片最多再加 100),授權不是 CC。
- 候選清單與下載順序在 `D:\MyProject\Map\mapproducts\landmarks3d\free_glb\candidates\`。下載做法見 [[sketchfab-chrome-download]](Sketchfab 部分)。
