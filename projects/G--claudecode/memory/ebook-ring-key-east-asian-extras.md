---
name: ebook-ring-key-east-asian-extras
description: 《戒指裡的鑰匙》漫畫生圖:所有人物含警察、獄警、路人都要是東亞臉,提示詞要明寫
metadata:
  type: feedback
---

《戒指裡的鑰匙》(D:\MyProject\eBook\戒指裡的鑰匙)用 Gemini 生圖時,未鎖臉的配角(獄警、警察、醫生、路人、記者)常被畫成西方臉,使用者要求更正。

**Why:** 故事背景是東亞城市,西方面孔的警察會直接破壞世界觀;第 9 話第 12 格就因此重生過。

**How to apply:** `tools/build_units.py` 的風格詞已加「所有人含配角都是東亞臉」,新批次自動帶入。驗圖時把配角的臉型、制服、衣著也當檢查項,有西方臉或穿錯(如獄警穿西裝)就重做。
