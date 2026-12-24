---
name: antigravity-data-on-d
description: Antigravity / agy 的設定與對話資料實體在 D:\.antigravity,C 槽三個舊路徑是 Junction;切換或搬動前要先結束遺留 sidecar
metadata:
  type: project
---

2026-12-24 起,Antigravity 資料實體在 `D:\.antigravity\`,C 槽保留三個 Junction:
- `C:\Users\capbair\.gemini` → `D:\.antigravity\.gemini`(約 9 GB)
- `C:\Users\capbair\.agents` → `D:\.antigravity\.agents`
- `C:\Users\capbair\AppData\Roaming\Antigravity` → `D:\.antigravity\AppDataRoaming`

程式本體(`AppData\Local\Programs\antigravity`、`AppData\Local\agy`)仍在 C 槽。切換時的新預設檔備份在 `C:\Users\capbair\.gemini_new_empty_backup`。

**Why:** 使用者要把設定移到 D 槽。切換曾失敗於「拒絕存取」,根因是主視窗關閉後仍遺留無視窗的 swarm sidecar(`Antigravity.exe ... sidecar_sdk/register_loader.js main.mjs`)佔住 `.gemini`。

**How to apply:** 不要刪 C 槽這三個 Junction,也不要對它們做遞迴刪除;舊路徑照用即可。要再搬動時,先關主程式,再查有無殘留的 Antigravity.exe / language_server。相關:[[grok-agy-cli-image-gen]]、[[delegate-skills]]
