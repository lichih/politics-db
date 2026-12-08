# 既有事證檢索入口（Context Vault 投影）

本 repo 仍是 authoritative evidence；本檔只是「查既有證據」的入口，並重申 evidence-first 慣例。查詢功能由 Context Vault 對本 repo 的同步投影提供——索引可由 Git 重建，永遠不是資料正本。

## 先查後補

任何新研究、Fact 寫作、對外論述前：先查本庫既有 evidence（facts / claims / sources / searches，含 not_found 紀錄）。沿用 evidence-policy 的原則：`found ≠ proven`、`not_found ≠ never_existed`。

## 查詢路徑

1. **Supabase（正式路徑，CV3-I2 上線後生效）**：SQL 查 `cv_v1.search_evidence(q, ...)`；先查 `cv_v1.sync_status` 確認 fresh/stale。結果含 repo、commit SHA、source_path、record_id，可回讀本 repo 原始檔。`relevance_score` 只是相關度，不是證據權威。
2. **localhost（備援，需本機 CV 服務 + Opera）**：GET `http://127.0.0.1:18761/v1/buckets/politics/search?q=…`。
3. **兩者皆不可用**：直接讀本 repo（公開）或用 GitHub 搜尋，並向讀者明示該搜尋的局限；不要宣稱「沒有相關事證」。

## 邊界

- 索引命中是候選，不是證據權威；查詢不得取代本檔下方的工作流驗證。
- 新事實回寫仍走 [`docs/project-workflow.md`](project-workflow.md)（branch → validation → PR → merge）；CV 投影為唯讀，不具寫入權。
- 政治論述（Fact 文章）引用本庫時，論述不取代本庫的事實判定；詳見 epistemic-backplane 的政治專案 registry。
