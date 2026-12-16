---
name: comic-reference-prompts
description: 漫畫參考圖提示詞的規則:參考圖來源、透明 PNG、去背交給 Gemini、文字物件要明寫禁止
metadata:
  node_type: memory
  type: feedback
  originSessionId: 1045a85c-14a7-4221-b056-86d0c6f30c6e
  modified: 2026-12-16T01:00:00.000Z
---

漫畫參考圖的提示詞(comic/gemini批次/):
- 參考圖只從 `assets/real/` 找(子目錄 角色、場景、兵種、物件);`角色/v01` 不要再用。
- 生成圖要無背景透明 PNG(場景是滿版不透明 JPG);去背讓 Gemini 自己做,不要另寫 Python 腳本。
- Gemini 讀不了資料夾:每批參考圖要複製到 `assets/comic/batch/<批次號>`,由使用者手動拖進 Gemini。
- **有文字的物件(契紙、帳冊、地圖)**:寫「illegible marks」會被編成假英文/假漢字,必須明寫「NO writing at all, no characters, no pseudo-characters, no letters, no numerals」。
- **考據用語要具體**:只寫 boots/key/thimble 會畫成現代款;要寫唐代形制(無鞋帶皮靴、銙帶、扁平青銅鑰匙、素圈頂針),帳冊要寫貝葉串+象牙板,不是西式書。

**Why:** 使用者 2026-12-14~15 明確指示,並在實跑中踩到上述雷。
**How to apply:** 重寫或新增提示詞時照此;檔案路徑先實際列目錄確認,使用者會改名。相關:[[comic-drive-folders]] [[comic-reference-workflow]]
