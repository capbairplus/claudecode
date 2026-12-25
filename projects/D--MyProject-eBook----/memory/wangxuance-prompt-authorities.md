---
name: wangxuance-prompt-authorities
description: 寫王玄策生圖提示詞前要查的依據:服裝看分鏡各話、斷節帶毛的是失落那半、參考圖用 assets/comic
metadata:
  node_type: memory
  type: project
  originSessionId: cb0bbcfd-5bb5-4091-acf0-9c4e02ad4fd8
  modified: 2026-12-25T08:05:25.339Z
---

寫任何王玄策插圖提示詞(漫畫、gallery、封面)前,依據如下:

- **服裝兵器隨章節換**,以 `comic/第NN話_*_分鏡腳本.md` 的「服裝兵器」行為準(備份_* 目錄不算)。王玄策只有第 1–3 章穿深紅官袍;第 4 章起粗麻、羊皮袍、單衣;第 34 章綠袍、35 章緋袍。蔣師仁第 12 話起才穿吐蕃舊鐵札甲。
- **斷掉的符節**:王玄策留的是**不帶節旄的上半截**(裸竹+破銅箍);帶三層犛牛尾的下半截被奪走、後釘在城門,第 27 章合回。`comic/gallery_50/refs/35_大唐符節.jpg` 畫的是另一種設計(縱向剖開),不可當依據。
- **參考圖**用正式資產 `assets/comic/`(轉小圖放在 `comic/gallery_50/refs_定裝/`),不用 `gallery_50/refs/`。

**Why:** 2026-12-25 我寫的 111–160 讓王玄策全程紅袍、節旄長錯半截,十餘則情節不符,整份重寫。
**How to apply:** 先抓該話分鏡的服裝與分鏡表再下筆。相關:[[comic-reference-prompts]] [[wangxuance-sync-all-docs]]
