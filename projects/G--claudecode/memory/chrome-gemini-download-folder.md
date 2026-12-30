---
name: chrome-gemini-download-folder
description: Claude-in-Chrome 操作 Gemini 生圖:三個帳號在哪個瀏覽器/位置、下載檔案實際落在哪(不是「下載」資料夾)
metadata:
  type: reference
---

Claude-in-Chrome 有兩個已連線的瀏覽器(`list_connected_browsers` / `select_browser`),2026-12-29 實測:

| 瀏覽器 | 帳號與網址 | 按「下載」落在 |
|---|---|---|
| Browser 1 | capbairplus = `gemini.google.com/u/2/`、pywplus = `/u/5/`(這個設定檔另外登入多個帳號) | `G:\claudecode\紅土之上` |
| Browser 2(使用者叫它 edge,但瀏覽器自稱 Google Chrome) | anyihgemini = `gemini.google.com/app` | `G:\source` |

檔名都是 `Gemini_Generated_Image_*.jpeg`,不在 `C:\Users\capbair\Downloads`。

同日另一個工作階段也遇到:選用中的瀏覽器會在兩次工具呼叫之間自己跳到 Browser 2,出現「分頁不在群組」的錯誤,開出的分頁也落在另一個瀏覽器。每批操作前先 `select_browser` 指定要用的那個;跳過去開的分頁要切過去關掉。

**Why:** 在一般下載資料夾找不到檔案,花了好幾步甚至全碟搜尋才定位;同時間還有別的工作階段往同一資料夾下載。

**How to apply:** 使用者要大量生圖時,三個帳號可以分頁同時跑(27 張約 50 分鐘)。下載一次一張,等檔案出現再按下一張;只搬自己的,搬前看過內容。`/u/N/` 的編號和下載位置是使用者的瀏覽器設定,可能改過,先用帳號按鈕的 email 核對。
