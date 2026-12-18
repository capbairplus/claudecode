---
name: episode-subsession-setup
description: 做某一話時的子 session 開工方式（1/2/3 批次、目錄連結、內建瀏覽器開 Gemini）
metadata:
  node_type: memory
  type: project
  originSessionId: b557cdb5-2b5c-4d0e-80d7-0c4b757c13a6
  modified: 2026-12-18T11:48:53.214Z
---

第 16 話（2026-12-18）採用的開工方式：主 session「pNN」底下開子 session 1、2、3，各做一個批次的驗圖與上字。

- 各子 session 只需貼自己批次的目錄連結，不要把提示詞全文貼進對話（提示詞是給 Gemini 用的）。
- 目錄連結用 `file:///` 指向批次資料夾裡的 `提示詞.md`，使用者在連結上按右鍵「在檔案總管中顯示」進到目錄。
- 各子 session 在右側內建瀏覽器開好 Gemini。對話沒顯示在任何視窗時，面板不會彈出；點進該對話打開瀏覽器面板，必要時打「顯示瀏覽器」。

**Why:** 使用者要在 Gemini 生圖，需要快速拿到參考圖、提示詞和 Gemini 頁面。

**How to apply:** 使用者要求比照第 16 話開子 session 時，照上面做。
