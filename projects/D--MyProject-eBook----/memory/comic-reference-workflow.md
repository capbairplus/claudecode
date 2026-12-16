---
name: comic-reference-workflow
description: 王玄策漫畫 134 張參考幀的完成狀態、目錄結構與搬檔辨識流程
metadata:
  node_type: memory
  type: project
  originSessionId: 1045a85c-14a7-4221-b056-86d0c6f30c6e
  modified: 2026-12-16T01:00:00.000Z
---

2026-12-16:15 批 134 張參考幀全部完成(角色 42、場景 50、物件 24、兵種 18),位於 `D:\MyProject\eBook\王玄策\assets\comic\{角色,場景,兵種,物件}\`。角色/物件/兵種檔名結尾 `_透明.png`(真透明,已用 alpha 驗證);場景是 `.jpg`。總表:comic/gemini批次/00_總表.md。

- 舊版/備選/被取代的檔已搬到 `assets/comic/_舊版與備選/<類別>/`(只搬不刪)。角色 13~17、21、22 號舊 jpg 沒有新版,留在原處。
- 搬檔流程:使用者下載到 `G:\source`,說「NN 好了」→ 我用 Python 看 alpha 比例、做縮圖總表辨識內容、依批次檔名對應 → 複製→核對大小→刪來源。Gemini 下載檔名是亂碼,同批順序通常與批次檔名單一致,但可能缺張或夾帶重複(重生舊批)。
- Gemini 額度用完會顯示「已達限制」(帳號 capbairplus 12/16 重置),要換帳號或等。
**How to apply:** 之後補圖/重生照此;改內容要同步分鏡與資產表(見 [[wangxuance-sync-all-docs]])。相關:[[comic-reference-prompts]]
