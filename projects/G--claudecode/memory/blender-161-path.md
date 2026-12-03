---
name: blender-161-path
description: .161 有 Blender 5.1(RTX 4060 Ti 16GB),路徑與用法;做 3D 模型/預覽圖可 SSH 無頭執行
metadata:
  type: reference
---

2026-12-02 實測:`C:\Program Files\Blender Foundation\Blender 5.1\blender.exe`(不在 PATH,`where blender` 找不到;別因此判定沒裝)。
GPU RTX 4060 Ti 16GB,查詢時只用 624MiB(ComfyUI 閒置)。

**How to apply:** 用 `blender -b -P script.py`(無頭,不會在 chavi 螢幕開視窗)產 GLB 或預覽圖,再 scp 回來。腳本與輸出放在 .161 既有目錄之下(例如 `D:\ComfyUI_windows_portable\` 底下的子資料夾),不要直接放 D:\ 根目錄。引號問題見 [[powershell-ssh-quote-trap]];機器共用、白天 8:30 自動關機見 [[comfy-161-shared-machine-gpu]]、[[comfy-161-wakeup-procedure]]。用前先 `nvidia-smi` 與 `ollama ps` 確認沒被占用。
