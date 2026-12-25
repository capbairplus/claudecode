---
name: chrome-gemini-download-folder
description: Claude-in-Chrome 下載 Gemini 圖片時實際落在哪個資料夾(不是「下載」資料夾)
metadata:
  type: reference
---

本機 Chrome 有多個設定檔;Claude-in-Chrome 操作 capbairplus 的 Gemini(`gemini.google.com/u/2/app`)時,按「下載」的檔案落在 `G:\claudecode\紅土之上`(2026-12-25 實測,檔名 `Gemini_Generated_Image_*.jpeg`),不在 `C:\Users\capbair\Downloads`。

**Why:** 那次在一般下載資料夾找不到檔案,花了好幾步才定位;同時間還有別的工作階段也往同一資料夾下載。

**How to apply:** 下載後直接到該資料夾找,用畫面比例和內容確認是自己的那張,只搬自己的。下載位置是使用者的瀏覽器設定,可能之後改過,找不到再重新確認。
