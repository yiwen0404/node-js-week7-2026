# PostgreSQL 查詢效能驗證紀錄

本次以 LiveFit 課程資料驗證六個 SQL 工單。工單 01–05 比較新增索引前後的執行計畫，工單 06 比較日期查詢改寫前後的結果與耗時。

## 驗證摘要

- 六個工單的查詢結果在調整前後一致，課程驗收 `npm test` 共 8 項全數通過。
- 最新購點紀錄查詢改用索引反向掃描，省去排序，耗時中位數從 **26.802 ms 降至 0.042 ms**。
- 週年慶報名數查詢改用時間區間後，使用既有的 `created_at` 索引。前後均回傳 **41,191 筆**報名，耗時中位數從 **57.020 ms 降至 10.900 ms**。

## 驗證環境與方法

| 項目 | 紀錄 |
|---|---|
| 驗證日期 | 2026-11-30 |
| 驗證版本 | [`7732804`](https://github.com/yiwen0404/node-js-week7-2026/commit/7732804a6610587fa42a24af13bc7ad45b203108) |
| 資料庫 | 獨立 Linux 測試環境，PostgreSQL 16.4 |
| 測試資料 | 課程 seed 資料，包含 30 萬名會員、15 萬堂課程、103 萬筆報名與 40 萬筆購點紀錄 |
| 資料庫設定 | `Asia/Taipei` 時區 |
| 量測方式 | 用 Node.js 執行原查詢核對結果，再執行三次 `EXPLAIN ANALYZE`，取 `Execution Time` 中位數。 |

## 工單 01–05｜索引驗證

先量測課程原查詢，再套用 [`optimize.sql`](../optimize.sql)，以相同查詢參數重跑。

| 工單 | 驗證情境 | 調整前（計畫／耗時） | 調整後（計畫／耗時） | 結果核對與觀察 |
|---|---|---|---|---|
| 01 | 以 email 查詢會員 | `Parallel Seq Scan`，16.327 ms | `Index Scan`，使用 `idx_users_email`，0.011 ms | 前後回傳同一筆會員資料。調整後由索引直接查找指定 email。 |
| 02 | 查詢指定會員未取消的報名 | `Parallel Seq Scan`，31.772 ms | `Bitmap Heap Scan` 搭配 `Bitmap Index Scan`，使用 `idx_course_bookings_practice`，18.250 ms | 前後均回傳相同的 52,484 筆報名。複合索引同時套用 `user_id` 與 `cancelled_at IS NULL`。 |
| 03 | 查詢最新 100 筆購買紀錄 | `Parallel Seq Scan` 後排序，26.802 ms | `Index Scan Backward`，使用 `idx_credit_purchases_purchase_at`，0.042 ms | 前後 100 筆紀錄與排序一致。調整後依購點時間反向掃描索引，直接取得最新 100 筆。 |
| 04 | 查詢指定時間正在進行的課程 | `Seq Scan`，10.949 ms | `Bitmap Heap Scan` 搭配 `Bitmap Index Scan`，使用 `idx_courses_end_at`，0.106 ms | 前後均回傳相同的 200 堂課。調整後先依 `end_at` 找到 950 堂候選課程，再用 `start_at` 排除尚未開始的 750 堂。 |
| 05 | 統計過去七天開課課程的報名數，依教練姓名分組 | 課程與報名表皆採 `Parallel Seq Scan`，96.480 ms | 先用 `idx_courses_start_at` 篩選課程，再以 `idx_course_bookings_course_id` 查找報名，52.829 ms | 前後均回傳相同的 157 組姓名與報名數。執行計畫顯示兩個新增索引均有使用。 |

### DBeaver 本機實測截圖｜工單 03 最新購點紀錄

**調整前｜建立購點時間索引前**

![DBeaver 顯示工單 03 調整前的執行計畫](./images/ticket-03-before.png)

**調整後｜建立購點時間索引後**

![DBeaver 顯示工單 03 調整後的執行計畫](./images/ticket-03-after.png)

## 工單 06｜日期查詢改寫

在相同資料、索引與時區下，比較 `DATE(created_at) = DATE '2026-06-24'` 與時間區間寫法。改寫版以台北時間 6 月 24 日零點為包含的下限，6 月 25 日零點為排除的上限。

| 比較項目 | 改寫前 | 改寫後 |
|---|---|---|
| 查詢回傳的 `total` | 41,191 筆 | 41,191 筆 |
| 掃描方式與使用的索引 | `Parallel Seq Scan` | `Bitmap Heap Scan` 搭配 `Bitmap Index Scan`，使用既有的 `idx_bookings_created` |
| `Execution Time` 中位數 | 57.020 ms | 10.900 ms |

改寫後直接比較 `created_at`，PostgreSQL 將時間上下限帶入索引條件。兩個版本的報名總數一致，本次量測的耗時中位數約下降 **81%**。

## 驗證範圍

耗時反映本次課程資料集與測試環境。重跑時可同時比對掃描方式、索引條件與回傳結果。