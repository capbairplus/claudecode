---
name: chatbot-project-requirements
description: ChatBot 專案(D:\MyProject\util\ChatBot)需求與進度;第一、二階段 2026-12-01 完成
metadata:
  type: project
---

D:\MyProject\util\ChatBot,2026-12-01 向使用者確認:

- 獨立 ChatBot App(網頁、Win/Mac 桌面、Android/iOS),後端 .NET 8
- 跨平台路線:先 PWA,之後加殼
- 另接通訊軟體:自家 MyMessenger(D:\MyProject\util\MyMessenger)、LINE、Telegram
- 模型:內網 Ollama(.161,預設)+ OpenAI(使用者手動切換才送外部)

第一階段 main@0c7ce99;第二階段(附件看圖、管理後台、用量限制)main@7953bb4(2026-12-01 已併回)。第三階段 Telegram(長輪詢+綁定碼)已於 2026-12-05 併回 main@d11ef6c;companion 分支尚未併回、落後 main 兩個提交(24e5c08、d11ef6c);2026-12-05 已用真 token 實測:連線與綁定成功(修過 token 冒號造成的網址 bug,24e5c08);同日依使用者要求內網模型預設不思考(Ollama:Think=false,d11ef6c;gemma4-12b 思考時 30-36s、不思考約 5s,當時 .161 正在跑 LoRA 訓練)。傳檔、看圖、/new、/unbind 尚未實測。服務目前只靠 session 的 preview server 跑。尚未部署,OpenAI 未用真金鑰測過。後續:LINE → MyMessenger → 加殼。

坑:.161 的 Ollama 載不起 llama3.2-vision(unknown model architecture 'mllama'),看圖用 deepseek-v4 實測可行;預設模型 gemma4-12b 沒有 vision。

## 2026-12-01 虛擬伴侶方向(由分支 session「虛擬伴侶」轉達使用者已確認;只更新計畫,**未同意動工**)

角色卡(相容 SillyTavern V2)+長期記憶+情緒+文字版每日行程;付費 API 接 OpenAI、DeepSeek;第一角色周以諾。成人向:只走本機 Ollama、只在自家 PWA,預設關閉、管理員逐帳號開,成人資料分開標記,角色限虛構成年人。照片庫、生圖、主動訊息延後。

順序(我建議):Telegram 實測併回 → 角色卡+DeepSeek → 記憶 → 情緒與行程 → 成人模式 → LINE → MyMessenger → 加殼。成人/本機標記欄位在角色卡階段就要進資料庫。

**成人模式開工前必須向使用者本人確認:**
1. 周以諾的年齡(舊紀錄寫 18 歲、年輕台灣女性,見 [[drifter-lora-project]])與性別、職業、個性、關係
2. 外貌來源:G:\Codex\漂流者\LORA訓練_交接概要.md 第 15 行記載素材混了「AI 生成圖與實拍型錄照」。若涉及真人,不能把這個外貌/LoRA 用在成人內容

另一分支「主題達人」(知識庫諮詢角色)未併入計畫。

**分工(2026-12-01,使用者指示,由虛擬伴侶 session 轉達):** 虛擬伴侶(角色卡、DeepSeek、成人/只給本機標記、記憶、情緒、生活素材)由「虛擬伴侶」session 在 worktree 分支 companion(自 phase3 分出)專責;通用功能(Telegram 併回、LINE、MyMessenger、加殼)由原 Chatbot session 負責。companion 的遷移從 v4 起;通用端要加遷移前先通知對方(Db.cs 依陣列順序定版本)。
