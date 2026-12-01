---
name: ebook-library-organize
description: F:\book 電子書整理專案(程式在 D:\MyProject\eBook),2026-12-01 盤點完、方案討論中,尚未動任何檔案
metadata:
  type: project
---

使用者要整理 `F:\book`:去重複、目錄整併(先列清單討論)、非 PDF 轉 PDF 並把原檔移到分類下的 `epub\`、整理程式、`00index` 索引(PDF+CSV)與 update 程式。使用者明講「先討論再動手」。

2026-12-01 唯讀盤點:30.5 萬檔 / 2.4TB;F: 是網路分享 `\\192.168.3.28\f`(exFAT,無資源回收筒,剩 490GB)。`collection\5500 NEED DRM` 抽樣約 97% 有 DRM(無法轉檔)。本機有 Calibre 7.19,中文轉 PDF 抽樣正常。

同日全檔雜湊比對完成(117 分,`booktool\dedup_compare.py`,結果在 `D:\MyProject\eBook\reports\duplicates.csv`):3,402 群、多餘 3,692 檔 172.1 GB(magazine 占 88.5 GB)、跨分類 819 群。使用者同意後已永久刪除這 3,692 檔(0 失敗,保留檔全在,F: 剩 664GB),紀錄 `reports\deleted_log_20261201_182001.csv`;13 組成人內容改保留 erotic。目錄整併已於同日執行完成(12,119 檔,紀錄 `reports\merge_log_20261201_201811.csv`,可用 `merge_execute.py --undo` 復原搬移);待分類放 `00inbox`。下一步:非 PDF 轉 PDF 並搬到分類 `epub\`,之後索引、整理程式。
