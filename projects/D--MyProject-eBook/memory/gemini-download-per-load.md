---
name: gemini-download-per-load
description: Gemini 網頁批次下載圖片時，分頁一次載入只會成功存一張，每張要重新導向該對話網址
metadata:
  node_type: memory
  type: feedback
  originSessionId: 0b7eb4bf-2331-4eeb-b5a1-29182fefdaa2
  modified: 2026-12-30T21:29:34.808Z
---

用 Claude in Chrome 從 Gemini 下載生圖：2026-12-31 起，同一分頁在第一張之後的「下載」點了沒有檔案落地（程式仍回報成功）。每張圖改成：navigate 到該對話網址 → 點圖 → 右上「⋯」→「下載」→ 等約 15 秒，即可成功。

**Why:** 頁內腳本的回傳不能證明檔案真的存下來。
**How to apply:** 下載後一律用下載資料夾的新檔（依內容比對）確認，不要只看腳本回傳。原因推測是 Chrome 擋同一頁多次下載，未驗證。
