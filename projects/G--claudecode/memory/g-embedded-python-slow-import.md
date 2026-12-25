---
name: g-embedded-python-slow-import
description: 本機用 G: ComfyUI 內建 Python 時,光 import numpy+cv2 就約 3 分鐘,多步驟要併在同一個程序跑
metadata:
  type: reference
---

本機要用 cv2 時只有 `G:\ComfyUI_windows_portable\python_embeded\python.exe` 可用,但每開一個程序,
`import numpy` 約 110 秒、`import cv2` 約 57 秒(2026-12-25 實測,原因未查)。

**How to apply:** 多個步驟併在同一個程序跑(例如用 `runpy.run_path` 串接),指令逾時給 600000 ms;
卡很久不代表腳本壞掉,不要先去改演算法。
