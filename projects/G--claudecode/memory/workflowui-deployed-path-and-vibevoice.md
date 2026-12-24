---
name: workflowui-deployed-path-and-vibevoice
description: 2026-12-24 實查:ComfyUICard 服務實際跑在 C:\Services\WorkflowUI(原始碼 D:\MyProject\ComfyuiCard);tts_vibevoice 卡實測通過與觀察
metadata:
  type: project
---

2026-12-24 用 `sc qc WorkflowUiCsharpPoc` 查到服務執行檔在 `C:\Services\WorkflowUI\`(8900),原始碼在 `D:\MyProject\ComfyuiCard`。舊記憶寫的 `C:\wordpresscb\workflowui-csharp-poc` 不是現在在跑的那份(沒有 tts_vibevoice 模板)。

**不登入正式站的端對端測法:** 把 `C:\Services\WorkflowUI` 的 dll/exe/json/runtimes/workflow_templates/wwwroot(不含 data)複製到 scratch,換埠啟動;它會自建隨機密碼的 admin(`data\INITIAL_ADMIN_PASSWORD.txt`),用 Bearer token 打 API。不用重新 build。

**tts_vibevoice 實測(161 上另有別人的 flux klein 工作排隊中):** 1.5B 雙人 10.3 秒音檔,ComfyUI 執行 46.6 秒;7B 單人 7.8 秒音檔,執行 154 秒。7B 轉文字與劇本一致;1.5B 第二位說話者(參考音是英文 SAPI David)那句漏字重複,原因未驗證。同日補測 1.5B 雙人(seed 42,第一位固定 SAPI Hanhan,只換第二位參考音):英文男聲→第 2 句錯;中文《詩經》慢讀男聲(長停頓)→40.9 秒亂碼;中文連續白話男聲→第 2 句大致對、第 1、3 句錯。換參考音沒解決;7B 雙人尚未測。兩檔峰值約 +0.3~0.5 dBFS(NormalizeAudioLoudness -16 LUFS 後略削波)。

**2026-12-24 查 GitHub:** 微軟 `docs/vibevoice-tts.md` 承認中文不穩,建議只用英文逗號/句點、用 7B(Large);開頭「歡迎/Hello」可能觸發配樂;跨語言參考音不穩。161 節點是 wildminder/ComfyUI-VibeVoice 2.12.3,不做標點轉換;說話者編號 1→0 對應正確(已讀程式,不是編號錯位)。建議的修法尚未實測。

相關:[[workflowui-1001-platform-and-cards]] [[workflowui-csharp-is-the-real-one]]
