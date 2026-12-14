---
name: comic-reference-prompts
description: 漫畫參考圖提示詞的規則:參考圖來源、透明 PNG、去背交給 Gemini
metadata:
  node_type: memory
  type: feedback
  originSessionId: 1045a85c-14a7-4221-b056-86d0c6f30c6e
  modified: 2026-12-14T09:04:16.423Z
---

漫畫參考圖的提示詞(comic/gemini批次/):
- 參考圖只從 `assets/real/` 找;子目錄是 角色、場景、兵種、物件(2026-12-14 由英文名改過)。
- 生成圖要無背景透明 PNG。
- 去背讓 Gemini 自己做,寫進提示詞;不要另寫 Python 腳本處理。

**Why:** 使用者 2026-12-14 明確指示。
**How to apply:** 重寫或新增提示詞時照此;檔案路徑先實際列目錄確認,使用者會改名。相關:[[comic-drive-folders]]
