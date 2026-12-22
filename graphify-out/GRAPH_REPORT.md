# Graph Report - Test  (2026-10-29)

## Corpus Check
- Corpus is ~49,565 words - fits in a single context window. You may not need a graph.

## Summary
- 414 nodes · 716 edges · 40 communities (18 shown, 22 thin omitted)
- Extraction: 88% EXTRACTED · 12% INFERRED · 0% AMBIGUOUS · INFERRED: 83 edges (avg confidence: 0.92)
- Token cost: 428,499 input · 0 output

## Community Hubs (Navigation)
- Flask Routes & Validators
- Master Store Ingest & ATR Claims
- ATR Submission Engine
- Master Export Shape
- Frontend UI Components
- ATR Audit & Reporting
- FRI API Client
- INDP Env Config
- Function Job Store & Cleanup
- ATR Fortnightly Scheduler
- Function HTTP & Job Runner
- BigQuery Query Builders
- Mobile Number Cleaning
- ATR Run Tables
- BigQuery Count & Client
- Function DB Pool
- Backend Job Runner
- Daily INDP Timer & Retry
- Blob Storage Deps
- ATR Defaults Tables
- Flask App Entry
- ATR HTTP Dependency
- Crypto Dependency
- Jobs Dependency
- Static Index Route
- Requirements File
- ATR Schedule Table
- Query String Helper

## God Nodes (most connected - your core abstractions)
1. `routes Blueprint` - 45 edges
2. `_fail()` - 43 edges
3. `api client object` - 33 edges
4. `_cursor` - 28 edges
5. `_validate_module()` - 22 edges
6. `ingest_fri_reconciled()` - 21 edges
7. `ingest_mnrl_reconciled()` - 21 edges
8. `indp_bq_to_az()` - 21 edges
9. `run_atr() (main ATR entry point)` - 16 edges
10. `ATRModule` - 16 edges

## Surprising Connections (you probably didn't know these)
- `SEGMENT_LABEL` --semantically_similar_to--> `_validate_segment()`  [INFERRED] [semantically similar]
  frontend/HomeScreen.txt → backend/routes.txt
- `useJobPoller()` --shares_data_with--> `route_export_status() GET /export/status/<job_id>`  [INFERRED]
  frontend/HomeScreen.txt → backend/routes.txt
- `iter_report_rows()` --semantically_similar_to--> `iter_active()`  [INFERRED] [semantically similar]
  backend/atr.txt → backend/master_store.txt
- `dot_feed_ledger table (v2)` --semantically_similar_to--> `dot_feed_ledger table`  [INFERRED] [semantically similar]
  backend/schemav2.txt → backend/schemav3.txt
- `dot_master_events table (v2)` --semantically_similar_to--> `dot_master_events table`  [INFERRED] [semantically similar]
  backend/schemav2.txt → backend/schemav3.txt

## Import Cycles
- None detected.

## Hyperedges (group relationships)
- **Reconcile ingest flow (ledger -> veto -> gated upsert -> history -> purge)** — backend_master_store_ingest_fri_reconciled, backend_master_store_ingest_mnrl_reconciled, backend_master_store_record_ledger, backend_master_store_ledger_conflicts, backend_master_store_upsert, backend_master_store_upsert_cleared, backend_master_store_clear, backend_master_store_retract, backend_master_store_record_history, backend_master_store_purge_expired [EXTRACTED 1.00]
- **ATR send cycle (release -> claim -> complete, fingerprint-guarded)** — backend_master_store_release_stuck_claims, backend_master_store_claim_atr_batch, backend_master_store_complete_atr_batch, backend_master_store_classify_trigger, backend_master_store_hash_expr, backend_master_store_count_atr_eligible [INFERRED 0.85]
- **ATR audit and configuration tables** — backend_schemav3_atr_runs, backend_schemav3_atr_events, backend_schemav3_atr_defaults, backend_schemav3_atr_schedule, backend_schemav3_atr_code_reference [INFERRED 0.85]
- **ATR submission pipeline (claim, build, encrypt, POST, audit)** — backend_atr_run_atr, backend_master_store_claim_atr_batch, backend_atr_build_record, backend_atr_submit_batch, backend_crypto_utils_encrypt_data, backend_atr_log_events, backend_master_store_complete_atr_batch [EXTRACTED 1.00]
- **Fortnightly ATR scheduler flow** — backend_app_create_app, backend_atr_start_scheduler, backend_atr_run_due_cycles, backend_atr_due_modules, backend_atr_advance_schedule, backend_atr_atr_schedule_table [EXTRACTED 1.00]
- **Streamed Excel export to Azure Blob with SAS link** — backend_azure_utils_export_master, backend_azure_utils_export_atr_report, backend_azure_utils_build_excel_parts_stream, backend_azure_utils_upload_blob, backend_azure_utils_get_sas_download_url [EXTRACTED 1.00]
- **Async background-job export flow (start_job + status polling)** — backend_routes_route_fri_export, backend_routes__do_fri_export, backend_routes_route_export_status, frontend_homescreen_usejobpoller, frontend_homescreen_frimodule [INFERRED 0.95]
- **Cached-token, semaphore-capped parallel decrypt fetch pattern** — backend_fri_fri_auth, backend_fri_fetch_and_decrypt_all, backend_fri__fetch_batch, backend_mnrl_mnrl_auth, backend_mnrl__parallel_fetch, backend_mnrl__fetch_batch [INFERRED 0.85]
- **ATR preview, submit, and report flow** — frontend_homescreen_atrmodule, backend_routes_route_atr_preview, backend_routes_route_atr_submit, backend_routes__do_atr_run, backend_routes_route_atr_report, backend_routes__do_atr_report [INFERRED 0.85]
- **Scheduled INDP job orchestration (start, run, heartbeat-wait, reap)** — gcp_gcp_function_app_indp_function, gcp_gcp_jobs_start_job, gcp_gcp_jobs__run, gcp_gcp_jobs_wait_for_job, gcp_gcp_jobs_mark_stale_jobs_failed, gcp_gcp_indp_indp_bq_to_az [EXTRACTED 1.00]
- **BigQuery to Azure Postgres ETL pipeline** — gcp_gcp_indp_get_total_count, gcp_gcp_indp_fetch_and_clean_batch, gcp_gcp_indp__dedupe_on_final_mob_num, gcp_gcp_indp_truncate_table, gcp_gcp_indp_bulk_insert_rows, gcp_gcp_indp_indp_bq_to_az [EXTRACTED 1.00]
- **BigQuery CTE query builders** — gcp_gcp_indp__addr_cte, gcp_gcp_indp__cust_cte, gcp_gcp_indp__build_count_query, gcp_gcp_indp__build_batch_query, gcp_gcp_indp__build_preview_query [EXTRACTED 1.00]

## Communities (40 total, 22 thin omitted)

### Community 0 - "Flask Routes & Validators"
Cohesion: 0.09
Nodes (57): _fail(), _optional_date(), _validate_container(), _validate_date(), _validate_module(), _validate_segment(), auth() POST /fri/auth, auth_mnrl() POST /mnrl/auth (+49 more)

### Community 1 - "Master Store Ingest & ATR Claims"
Cohesion: 0.08
Nodes (47): number_history(), atr_preview_counts(), _canon(), claim_atr_batch(), _clear(), conflicts(), count_active(), count_atr_eligible() (+39 more)

### Community 2 - "ATR Submission Engine"
Cohesion: 0.06
Nodes (36): atr_defaults table (action codes per module/segment/case_type), _atr_mobile(), build_record(), _create_run(), atr._cursor (pooled cursor context manager), effective_batch_size(), _finish_run(), get_defaults() (+28 more)

### Community 3 - "Master Export Shape"
Cohesion: 0.09
Nodes (28): _cleared_upsert_sql(), EXPORT_LABELS, _export_select(), list_gho_codes(), number_timeline(), refresh_customer_snapshot(), _reported_status_sql(), _upsert_sql() (+20 more)

### Community 4 - "Frontend UI Components"
Cohesion: 0.13
Nodes (28): Alert component, ATRModule, CountBadge component, DatePicker component, DateRangePicker component, FilesTable component, fmt(), fmtDateTime() (+20 more)

### Community 5 - "ATR Audit & Reporting"
Cohesion: 0.08
Nodes (22): atr_events table (single ATR audit log), count_report_rows(), iter_report_rows(), list_events(), _log_events() (atr_events audit), REPORT_COLUMNS / REPORT_LABELS, _report_filter(), _report_row() (+14 more)

### Community 6 - "FRI API Client"
Cohesion: 0.13
Nodes (25): _fetch_batch() (FRI), _get_session(), _invalidate_token(), FRI token cache, fetch_and_decrypt_all(), fri_auth(), fri_count(), fri_data() (+17 more)

### Community 7 - "INDP Env Config"
Cohesion: 0.12
Nodes (5): bulk_insert_rows(), fetch_and_clean_batch(), GHO_CODE_MAP, indp_bq_to_az(), NEW_COLS

### Community 8 - "Function Job Store & Cleanup"
Cohesion: 0.23
Nodes (12): clean_old_jobs_timer() [indp_clean_old_jobs timer], job_status(), _db(), _insert_job(), _select_job(), _update_job(), clean_old_jobs(), get_job() (+4 more)

### Community 9 - "ATR Fortnightly Scheduler"
Cohesion: 0.20
Nodes (6): create_app(), _advance_schedule(), atr_schedule table (fortnightly cycle), get_schedule(), run_due_cycles() (advisory-locked), start_scheduler()

### Community 10 - "Function HTTP & Job Runner"
Cohesion: 0.24
Nodes (10): AsgiFunctionApp app, fetch_batch_with_retry(), data(), router, run(), _on_worker_done(), _run(), _update_job_safe() (+2 more)

### Community 11 - "BigQuery Query Builders"
Cohesion: 0.31
Nodes (8): _addr_cte(), _build_batch_query(), _build_preview_query(), _cust_cte(), _dedupe_on_final_mob_num(), _latest_batch_dt(), print_first_rows(), gcp_conn()

### Community 12 - "Mobile Number Cleaning"
Cohesion: 0.31
Nodes (8): _normalise_intl_number(), clean_indian_domestic(), clean_international(), clean_mobile_number(), COUNTRY_CODE_MAP, INTL_COUNTRY_CONFIG, INTL_VALID_SERIES, Mobile number normalisation (Indian domestic + international series validation)

### Community 13 - "ATR Run Tables"
Cohesion: 0.43
Nodes (7): atr_rejects table (v2), atr_runs table (v2), atr_events table, atr_rejects table (retired), atr_runs table, v_atr_history view, v_atr_resends view

### Community 14 - "BigQuery Count & Client"
Cohesion: 0.29
Nodes (6): _build_count_query(), gcp_kms(), get_column_names(), get_total_count(), KMS_KEY, count()

### Community 15 - "Function DB Pool"
Cohesion: 0.33
Nodes (4): _get_sql_engine(), _acquire(), _get_pool(), _release()

### Community 18 - "Blob Storage Deps"
Cohesion: 0.67
Nodes (3): azure_utils.py (blob storage, reconcile, exports), azure-storage-blob, openpyxl==3.1.5

### Community 19 - "ATR Defaults Tables"
Cohesion: 0.67
Nodes (3): atr_defaults table (v2), atr_code_reference table, atr_defaults table

## Ambiguous Edges - Review These
- `indp_bq_to_az()` → `wait_for_job()`  [AMBIGUOUS]
  gcp/gcp_jobs.txt · relation: references

## Knowledge Gaps
- **43 isolated node(s):** `EXPORT_LABELS`, `jobs table`, `atr_schedule table`, `atr_code_reference table`, `v_atr_resends view` (+38 more)
  These have ≤1 connection - possible missing edges or undocumented components. (Counts symbols only; 117 node(s) total have ≤1 connection when file, concept and rationale nodes are included.)
- **22 thin communities (<3 nodes) omitted from report** — run `graphify query` to explore isolated nodes.

## Suggested Questions
_Questions this graph is uniquely positioned to answer:_

- **Why does `run_atr() (main ATR entry point)` connect `ATR Submission Engine` to `Master Store Ingest & ATR Claims`, `ATR Audit & Reporting`, `ATR Fortnightly Scheduler`?**
  _High betweenness centrality (0.076) - this node is a cross-community bridge._
- **What connects `EXPORT_LABELS`, `jobs table`, `atr_schedule table` to the rest of the system?**
  _43 weakly-connected nodes found - possible documentation gaps or missing edges._
- **Should `Flask Routes & Validators` be split into smaller, more focused modules?**
  _Cohesion score 0.088841882601798 - nodes in this community are weakly interconnected._
- **Why does `_cursor` connect `Master Store Ingest & ATR Claims` to `ATR Submission Engine`, `Master Export Shape`?**
  _High betweenness centrality (0.065) - this node is a cross-community bridge._
- **Should `Master Store Ingest & ATR Claims` be split into smaller, more focused modules?**
  _Cohesion score 0.08127721335268505 - nodes in this community are weakly interconnected._
- **Why does `api client object` connect `Flask Routes & Validators` to `Frontend UI Components`?**
  _High betweenness centrality (0.036) - this node is a cross-community bridge._

### Low-confidence Hints
_AMBIGUOUS edges — the extractor was unsure. Verify before acting on these._

- **What is the exact relationship between `indp_bq_to_az()` and `wait_for_job()`?**
  _Edge tagged AMBIGUOUS (relation: references) - confidence is low._