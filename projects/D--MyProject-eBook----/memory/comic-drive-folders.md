---
name: comic-drive-folders
description: "漫畫參考圖不再走 Google Drive;Gemini 存不了 Drive,成品由使用者手動下載,Claude 搬到 assets/comic/"
metadata:
  node_type: memory
  type: reference
  originSessionId: 1045a85c-14a7-4221-b056-86d0c6f30c6e
  modified: 2026-12-16T01:00:00.000Z
---

**2026-12-15 起作廢 Drive 做法**:Gemini 沒有上傳 Google Drive 的能力(且登入帳號與 Drive 帳號不同),它回報「已存好」不可信。提示詞裡的 Drive 網址與存檔指令已全部移除(備份:comic/gemini批次_備份_含Drive指令_20261215)。

成品流程:Gemini 在對話顯示圖 → **使用者手動下載到 `G:\source`(或 Downloads)** → Claude 辨識內容、對檔名、搬到 `assets/comic/{角色,場景,兵種,物件}/`。

(舊 Drive 標準目錄 1jeALEqTxv6xeyKS8xPCry2VV6x7Syts8 及其子目錄僅供歷史參考。)
**How to apply:** 不要再叫 Gemini 存 Drive;Gemini 一次只生 10 張,所以提示詞按批寫在 comic/gemini批次/。相關:[[comic-output-and-style]] [[comic-reference-workflow]]
