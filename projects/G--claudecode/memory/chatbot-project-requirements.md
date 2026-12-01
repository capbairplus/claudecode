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

第一階段 main@0c7ce99;第二階段(附件看圖、管理後台、用量限制)main@7953bb4(2026-12-01 已併回)。第三階段 Telegram(長輪詢+綁定碼)在分支 phase3,待併回;尚未用真 token 實測。尚未部署,OpenAI 未用真金鑰測過。後續:LINE → MyMessenger → 加殼。

坑:.161 的 Ollama 載不起 llama3.2-vision(unknown model architecture 'mllama'),看圖用 deepseek-v4 實測可行;預設模型 gemma4-12b 沒有 vision。

分支 session「虛擬伴侶」「主題達人」另在討論角色方向(含 Claude 等付費 API),尚未定案、未併入計畫。
