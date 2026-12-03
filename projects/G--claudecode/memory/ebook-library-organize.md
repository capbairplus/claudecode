---
name: ebook-library-organize
description: F:\book 電子書整理專案(程式在 D:\MyProject\eBook),2026-12-01 盤點完、方案討論中,尚未動任何檔案
metadata:
  type: project
---

使用者要整理 `F:\book`:去重複、目錄整併(先列清單討論)、非 PDF 轉 PDF 並把原檔移到分類下的 `epub\`、整理程式、`00index` 索引(PDF+CSV)與 update 程式。使用者明講「先討論再動手」。

2026-12-01 唯讀盤點:30.5 萬檔 / 2.4TB;F: 是網路分享 `\\192.168.3.28\f`(exFAT,無資源回收筒,剩 490GB)。`collection\5500 NEED DRM` 抽樣約 97% 有 DRM(無法轉檔)。本機有 Calibre 7.19,中文轉 PDF 抽樣正常。

同日全檔雜湊比對完成(117 分,`booktool\dedup_compare.py`,結果在 `D:\MyProject\eBook\reports\duplicates.csv`):3,402 群、多餘 3,692 檔 172.1 GB(magazine 占 88.5 GB)、跨分類 819 群。使用者同意後已永久刪除這 3,692 檔(0 失敗,保留檔全在,F: 剩 664GB),紀錄 `reports\deleted_log_20261201_182001.csv`;13 組成人內容改保留 erotic。目錄整併已於同日執行完成(12,119 檔,紀錄 `reports\merge_log_20261201_201811.csv`,可用 `merge_execute.py --undo` 復原搬移);待分類放 `00inbox`。下一步:非 PDF 轉 PDF 並搬到分類 `epub\`,之後索引、整理程式。

同日晚:00inbox 的書已全部依書名分類到 `00inbox\temp\<分類>`(中英日同一套目錄),雜誌獨立在 `00inbox\magazine\<刊名>`;清單 `reports\中文書分類清單.xlsx`、`英日文與雜誌分類清單.xlsx`,紀錄 `reports\inbox_log_*.csv`。待使用者抽查後併回正式分類。

2026-12-02:temp 與 00inbox\magazine 的 PDF 已併入正式分類;magazine 依刊名重整(門檻 20 本,不足的進 `magazine\00others`,成人全在 `magazine\erotic`,非雜誌 `00misc`)。索引 `F:\book\00index`(update.bat),整理入口 `D:\MyProject\eBook\booktool\book.py`,說明在 README.md。夜間轉檔收尾紀錄 `reports\after_convert.log`。未決:全庫其餘非 PDF 轉檔(collection 外約 1,900 本)、00inbox\temp 的非 PDF 檔歸位。
2026-12-02 夜:另比對網路書庫 `\\192.168.3.26\book`;經使用者確認後刪除與 F: 內容相同的 8,184 檔(64.1 GB),再刪其內部重複 7,984 檔(75.4 GB),Calibre 資料夾不動;清單與紀錄在 `D:\MyProject\eBook\reports\share26\`(程式 `booktool\share_*.py`)。`magazine\00others` 已依刊名(3 本以上)建子夾。全庫轉檔分 A/B/C 三組跑(`booktool\run_group.ps1`,紀錄 `reports\convert_group_*.log`),三組都結束後要跑 `build_index.py` 更新索引。
教訓:Ghostscript 合併大量中文索引 PDF 會卡住,改用 calibre-debug 的 podofo。
