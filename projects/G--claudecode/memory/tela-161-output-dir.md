---
name: tela-161-output-dir
description: Tela runs on 161 at D:\mydoc\tela; generated images/videos must end up on THIS machine (capbair31, 192.168.3.31) in D:\MyProject\tela\output
metadata:
  type: project
---

Tela v0.4.27 安裝在 161 (chavi) 的 `D:\mydoc\tela`,用 `D:\mydoc\tela\tela.cmd`(已設好 TELA_MODELS 與 ffmpeg PATH)。模型在 `D:\mydoc\tela\models`,與 `D:\ComfyUI_windows_portable` 用硬連結共用 INT8 DiT / turbo LoRA / video_vae_fp16。

**規則(2026-12-06 更正):以後用 tela 生成的圖或影片,最終一律存到「31 這台電腦(capbair31,本機)」的 `D:\MyProject\tela\output`。** 生成在 161 執行(輸出先寫 161 的 `D:\mydoc\tela\output`),完成後用 scp 抓回本機該資料夾。

**Why:** 使用者 2026-12-06 明確指定輸出位置;「31」= 本機 capbair31,不是 161。
**How to apply:** render 完成後 `scp 161:D:/mydoc/tela/output/<檔> /d/MyProject/tela/output/`;161 的 `out\` 只是最初測試資料夾。遠端執行腳本請 scp 成 .ps1/.cmd 再用 `-File` 執行,別用 stdin(`-Command -` 會悄悄失敗)。
