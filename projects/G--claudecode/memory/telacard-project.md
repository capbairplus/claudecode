---
name: telacard-project
description: TelaCard(Tela/MiniMax-H3 生圖生影片網頁卡)的位置、埠、驗證、Apache 反代、待使用者提權的步驟與還沒實測的部分
metadata:
  type: project
---

2026-12-06 建立。網址 `https://capbairplus.duckdns.org/telacard/`,原始碼 `D:\MyProject\tela\telacard\`(FastAPI,`server.py` + `static/`)。

- 跑在本機 31(capbair31)`127.0.0.1:8910`,Tela 實際在 161 用 SSH 執行(`D:\mydoc\tela\tela.cmd`),成品 scp 回本機 `D:\MyProject\tela\output`。
- 驗證沿用 ComfyUICard:cookie `wfui_session` 轉問 `127.0.0.1:8900/api/auth/me`,**只准 Admin**。未登入 API 回 401、頁面導到 `/comfyuicard/login.html`。
- Apache:`c:\apache\conf\extra\httpd-ssl.conf` 已加 `/telacard/` 反代(備份 `httpd-ssl.conf.bak_20261206_telacard`),`httpd -t` Syntax OK。**Apache 要提權重載才生效**:`C:\apache\bin\httpd.exe -k graceful -n Apache2.4`(在系統管理員 PowerShell)。非提權跑 `httpd -k graceful` 只會另起實例、撞 port 80 後自己退出,不會傷到原服務,但也沒重載。
- 啟動:`run_hidden.vbs`(隱藏視窗)→ `run_telacard.cmd`。開機自動啟動需提權跑 `install_autostart.ps1`(尚未跑;沒跑的話重開機後 8910 不會自己起來)。
- 測試模式 `TELACARD_DEV_NOAUTH=1` 只能用在本機測試埠,正式實例絕不設。

**Why:** 使用者要一個像 comfyuicard 的 Tela 操作頁,參考素材與選單全部做進去。
**How to apply:** 8 種模式(文生圖/參考圖生圖/局部重繪/文生影片/圖生影片/首尾幀/參考生影片換人/Viggle)。**尚未實測任何一次真正生成**(161 GPU 被 kohya Flux LoRA 訓練占著,見 [[tela-161-output-dir]]);指令組裝與驗證已用 preview 測過。Viggle 權重 161 沒裝,該模式會灰掉。取消只殺 `tela.exe`。改 server.py 後要重啟 8910 那個 python 行程。

**2026-12-07 實測結論(已生成過圖/影片):** 161 GPU 閒置、ComfyUI `/free` 後,1MP 文生圖 33 秒(Tela 19.6s)、768x448 73 幀 t2v 54 秒、124 幀 i2v 約 78~150 秒。**i2v(ref2va INT4)不加 LoRA 又用預設步數 → 整片格狀裂紋雜訊**;解法二選一:① 套 `pika_h3_flex_ref2va_v1_bf16` LoRA(畫質最好、約 114s/5s)② 不套 LoRA 但 `--steps 25 --sampler euler --shift 6/3 --spark on --step-cache tea`(乾淨、約 132s)。INT4 預量化 ckpt 套 LoRA 必須 `:branch`(`:fold` 會報錯),server.py 已自動補。長度不是雜訊主因(5s/10s 都有)。

**2026-12-07 Heretic 文字編碼器實測:** ComfyUI 的 `qwen3vl_32b_h3_ultra_uncensored_heretic_int8_convrot` **Tela 載不進去**(`model.embed_tokens.weight must be BF16 [*,5120], got I8`——embed 層是 INT8,Tela 要 BF16)。Tela 無「指定文字編碼器檔名」參數,只認 `text_encoders\qwen3vl_32b_minimax_h3_int8_convrot.safetensors` 這個檔名,放兩個檔也仍用原版(同 seed 圖逐像素相同)。161 上留有 inert 硬連結:`D:\mydoc\tela\models\text_encoders\...heretic...` 與測試用根目錄 `D:\mydoc\tela\models_heretic\`(全是硬連結,不佔空間,可刪)。ComfyUI 沒有 minimax_h3_int8_convrot 原版,Tela 的那份是另外下載的。

**2026-12-07 優化:** 生成頁加「影片長度(秒)」輸入+3/5/8/10/15 秒快捷鍵,自動對齊 17k+5 幀並顯示預估耗時(幀數×像素量×2.0 秒,依實測擬合);幀數選單延到 33 檔(約 23.6 秒);影片預設 16:9、圖片 1:1;圖生影片/參考生影片預設「★ 高畫質」(INT8+Pika+0.52MP/124 幀);範本改成多運鏡寫法;參考手冊補實測表與運鏡寫法。備份 `static/app.js.bak_20261207`、`index.html.bak_20261207`。8910 已重啟(server.py 的 INT4 LoRA 自動 `:branch` 也已生效)。

**2026-12-07 Windows 服務化(21:00 已完成,服務 Running/Auto/.\capbair;改 server.py 後用 /svc/ 重啟 telacard,不要再手動起 8910):** 腳本 `D:\myproject\svc\install_telacard_service.bat` → `scripts\install_telacard_service.ps1`(UTF-8 BOM)。服務名 `telacard`,NodeSvcHost 宿主跑 `C:\Python314\python.exe -u -m uvicorn server:app --port 8910`,cwd `D:\MyProject\tela\telacard`,**以 .\capbair 執行**(要用 capbair 的 `~\.ssh` 連 161;LocalSystem 不行),日誌 `C:\Services\NodeSvcHost\logs\telacard.log`。SvcControl 正式白名單只「插入」telacard 一筆(不整份覆蓋,因為原始檔 `D:\myproject\svc\SvcControl\appsettings.json` 另有別人未上線的 `sdcppcard`(8911));原始檔也已加 telacard(備份在 `_backup\svccontrol`)。**8911 已被 sdcppcard 佔用,telacard 的測試模式埠之後改用別的埠(如 8912)。**
