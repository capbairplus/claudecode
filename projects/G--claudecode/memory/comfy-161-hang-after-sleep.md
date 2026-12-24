---
name: comfy-161-hang-after-sleep
description: ".161 ComfyUI 跨過睡眠/喚醒後,送第一張就 CUDA unknown error,佇列卡死(pending>0、running=0)"
metadata:
  type: reference
---

2026-12-23 實例:.161 在 19:10 從睡眠喚醒,當天 09:01 啟動的 ComfyUI 仍活著且 API 正常回應,但 20:55 送出第一張就在 `torch.cuda.synchronize()` 丟 `CUDA error: unknown error`,`prompt_worker` 執行緒死掉。之後 `/queue` 顯示 pending 一直在、running 永遠是 0,GPU 閒置。睡眠是推斷的原因(時間吻合),未做重現。

**Why:** API 看起來正常,只輪詢 `/history` 的腳本會無限等下去,那次因此空等一個多小時。

**How to apply:** 批次送件後確認有工作在 running;卡死時先確認排隊的只有自己的工作,停掉那個 session 0 的 ComfyUI python 行程,再 `schtasks /Run /TN comfyui`(約 100 秒起來)。紀錄在 `ComfyUI\user\comfyui.log`。另見 [[comfy-161-wakeup-procedure]]。
