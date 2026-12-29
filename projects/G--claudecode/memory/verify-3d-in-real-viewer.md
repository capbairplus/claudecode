---
name: verify-3d-in-real-viewer
description: 交付 3D 模型前要用實際檢視器逐面放大檢查並對照實拍,不能靠自寫的簡易渲染器或遠景圖
metadata:
  type: feedback
---

3D 模型交付前,用真正的檢視器(three.js + headless Chrome 出大圖)逐面放大看,並和實拍照片並排比對;光滑漆、灰模兩種都看。

**Why:** 八卦山大佛(2026-12)用自寫的點潑渲染器檢查,漏掉撕裂的左腿、殘留舊底座、亮黑漆等大缺陷;使用者指出「其實是你沒有認真」「有若干的缺陷, 修不好嗎?」。改用檢視器截圖後才看得到。

**How to apply:** 每改一次幾何就重渲染受影響的角度再看,修一處常在別處生出新接縫。參考照片不足時先上網找,見 [[reference-photos-search-broadly]]。截圖腳本範例:`D:\MyProject\Map\mapproducts\landmarks3d\dafo\scripts\shoot.py`。
