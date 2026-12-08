---
name: film-casting-east-asian-attractive
description: 真人版電影/故事影片選角:全部東亞(台灣)面孔、角色都要好看上鏡,不放西方人
metadata:
  type: feedback
---
做真人版故事影片(如《荒島七年》)的角色定妝時,**所有角色一律東亞面孔、都要好看上鏡**,不放西方人或偏歐洲長相。原著寫「醜」或「不帥」的角色(例如高翰),改用「憨厚、親切、看起來無害」來表現,長相仍要端正。

**Why:** 2026-12-08 我照 canon 把語笙做成偏歐洲的混血臉,高翰做成缺牙黃牙的大扁臉。使用者說:「這是電影,角色不能醜,背景是東亞國家,你不要放西方人進來」。

**How to apply:** 提示詞寫成「Taiwanese actor/actress」加上「attractive photogenic」。原著要求的負面外貌特徵,改用氣質和表情來呈現。混血或異國設定的角色,先問使用者再決定,預設做成東亞面孔。相關:[[story-video-production-process]]

**2026-12-08 再犯**: 場景/道具 job(依 v1 寫、提示詞沒寫人種)出現白人——L10 夜甲板冒出白人臉、L14 船艙坐滿白人老人。Tela/H3 只要畫面有人又沒指定人種就預設西方臉;連寫了 "no people" 也會冒出人臉。
**How to apply:** 所有生圖(含場景、道具、群眾)的負面提示詞一律帶 "Caucasian, European, Western face, white person, blue eyes, blonde hair"(已寫進 tools/tela_img.py 預設 NEG);有路人/群眾的場景要明寫 Taiwanese/East Asian;交圖前逐張看有沒有西方臉。
