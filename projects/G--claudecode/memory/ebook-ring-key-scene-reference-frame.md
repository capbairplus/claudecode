---
name: ebook-ring-key-scene-reference-frame
description: 《戒指裡的鑰匙》漫畫生圖:同一場景跨多格時,先定一張「場景參考幀」,每格都附上並在提示詞寫死同一間廳
metadata:
  type: feedback
---

同一場景會連續出現在多格(宴會廳、病房、法庭…)時,規劃階段就要指定一張場景參考幀,每格提示詞都附上它,並寫明「SAME room as the reference, same table/walls/lighting」。

**Why:** 第 11 話第 18~24 格沒掛場景參考,Gemini 每格自己畫一間廳(長白桌/圓桌/黑桌布/柱廊…共 6 種),7 格要全部重畫(2026-12-18,使用者指出「三張桌都不同」)。我當時還誤報「23 格跟 19 格接得上」,驗圖時要真的比對背景。

**How to apply:** 規劃 epNN.json 時,連續同場景的格子都掛 `bg`/場景參考;第一張過關的廣角圖存成場景參考幀(如 gemini/第NN話/重做/場景參考_xxx.webp),後續格都附上。驗圖除了人物,也比對桌型、牆色、燈具是否跟前一格同一間。相關:[[gemini-staging-folder-per-image]]、[[ebook-ring-key-east-asian-extras]]。

**座位表(2026-12-18 追加):** 多人同桌的場景,生圖前先定座位表與固定機位(不跨 180 度線:誰在左、誰在右、門在哪邊),寫進每格提示詞;驗圖要逐項看位置、人是否嵌進桌椅、路人是否東亞臉、角色是否像設定圖(附對的參考圖:角色代號如 ZB58,不是場景代號如 ZHAO)。
