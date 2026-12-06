---
name: material-dedup-sync
description: \\192.168.3.26\8t01\Material 與 G:\material 去重/同步專案(2026-12-06),程式在 D:\MyProject\eBook\materialsync
metadata:
  type: project
---

使用者要:兩邊各自去重,再互補同步(不刪任一邊獨有檔),子目錄結構要一致。A=`\\192.168.3.26\8t01\Material`(NAS,刪除會進共享根目錄的 `#recycle`,不清空不釋放空間),B=`G:\material`(其實是 `\\192.168.3.28\g`)。

2026-12-06:去重比對完成;已刪第一批(兩邊 temp 多餘檔 + A 的 Photo\Shutterstock-2 重複,27,316 檔)。其餘同套件/跨套件重複未決。兩邊剩餘空間放不下完整互補,同步範圍待決定;兩邊分類目錄名不同,需對照表。

**How to apply:** 清單與紀錄在 `D:\MyProject\eBook\materialsync\reports\`;清空 #recycle 屬永久刪除,要先問使用者。
