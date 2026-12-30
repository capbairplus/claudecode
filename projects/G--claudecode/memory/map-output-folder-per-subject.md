---
name: map-output-folder-per-subject
description: 地圖出圖時,每個地點/主題各開一個目錄放,不要塞在通用資料夾裡
metadata:
  type: feedback
---

地圖/風格出圖(`D:\MyProject\Map\mapproducts`)時,**每個地點或主題自己一個目錄**,目錄名用地點名(例:`gemini\output\台北機廠\`,風格圖在第一層,底圖和試作放子資料夾)。

**Why:** 使用者 2026-12-30 要求「做個台北機廠目錄放」,並明說「以後也是這原則」;先前放在 `real_scene\styles\` 這種依做法命名的位置,不好找。

**How to apply:** 開新地點的批次前,先建該地點的目錄再生成、下載,不要事後才搬。信義區那批也已於同日依使用者同意從 `styles20\` 搬到 `gemini\output\信義區\`。關聯:[[taipei-poster-landmark-art-todo]]
