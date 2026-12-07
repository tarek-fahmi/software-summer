# 04 — Technical architecture and bounded automation design
**v0.2 · 7 December 2026 · CONDITIONAL; scope governed by 02**

## 1. Design decisions
| ADR | Decision / reason / reconsideration trigger |
|---|---|
| A01 | Modular monolith, one deployable web application plus worker from same codebase. No microservices, Kubernetes or workflow platform. Split only after measured scaling pressure. |
| A02 | Proposed stack: Next.js + TypeScript, PostgreSQL, Zod, decimal.js, provider-neutral multimodal LLM adapter, text-native PDF parser, CSV parser, mature authentication library, Docker Compose, Vitest, Playwright, GitHub Actions. Use SQL migrations (Drizzle or equivalent, select one). Pin mutually compatible versions and commit lockfile. Choose stable supported Node LTS at setup. Familiar Angular/Spring Boot alternative if 2h scaffold spike demonstrates lower effort; do not maintain both. |
| A03 | PDF text extraction per page, schema-constrained model only when needed; deterministic parser baseline for stable layouts. No OCR, embeddings, vector DB or RAG initially. Exact identifiers and direct source evidence suffice; add retrieval only if a labelled benchmark demonstrates incremental value. |
| A04 | CSV snapshots only; no inbox access, ERP credentials, autonomous communication or external writes. Portability is the commercial hypothesis; evaluate export cost with customers. |
| A05 | Use explicit workflow state machine and database-backed jobs in M, no general agent framework. P synchronous local analysis with bounded requests. M automatically triggers on new confirmed inputs, not external polling. |
| A06 | No price/tax or fulfilment approval; quantities use decimal strings end-to-end, Decimal operations and NUMERIC storage. No floating-point comparison. Unknown is not clean. |
| A07 | P local synthetic data only; M server-side sessions, organisation-scoped rows and private blobs; provider policy, backups, retention and consent before R. Never use live data as shortcut. |
| A08 | Stateless UI, server-side validations, immutable input/run versions and findings; reviewer dispositions append-only. No model decision over business rules. |

Technical capability references: [OpenAI structured outputs](https://platform.openai.com/docs/guides/structured-outputs), [function calling](https://platform.openai.com/docs/guides/function-calling), [Next.js documentation](https://nextjs.org/docs), [PostgreSQL documentation](https://www.postgresql.org/docs/). Verify package/model versions, data processing terms and actual pricing when gate D passes. ChatGPT Plus/Codex usage is separate from application API billing. No promise about account-specific quotas.

## 2. C4-lite context and containers
```mermaid
flowchart LR
  U[Order desk reviewer] --> W[Web UI and API]
  C[Customer order PDFs] --> W
  E[Existing ERP CSV export] --> W
  W --> DB[(PostgreSQL)]
  W --> S[(Private source files)]
  W --> J[Internal job worker]
  J --> DB
  J --> S
  J --> L[Schema-constrained LLM adapter]
  J --> R[Deterministic comparison engine]
  R --> DB
  W --> O[Read-only evidence report]
```
ERP and customer systems have no inbound connection from application. Only provider calls for selected document text allowed from worker. Local prototype can use same modules and an in-process fake adapter; no customer deployment.

Modules: `src/domain` pure identifiers/decimal/revision/coverage/comparison; `src/ingest` PDF/CSV parsers and source metadata; `src/ai` extraction contracts/adapters/evidence validator; `src/application` orchestrator, versions, jobs and review; `src/db` repositories/migrations; `src/auth` session/tenant middleware; `app` pages/routes; `fixtures`, `tests`, `docs`. Dependency direction UI/application → domain; domain has no database or LLM dependency. Worker invokes the same application service. Repository methods accept server-derived tenant context; never take client tenant identifier as authority.

## 3. Data model (logical, not migration code)
UUID primary keys unless noted; tenant_id on all business tables; tenant-scoped composite FKs and unique constraints; UTC timestamps; original values retained. Use NUMERIC(20,4) for quantities, validated decimal-string serialisation; null absent. Delete policies in B12. P may use seeded single local tenant without auth but same scoping conventions.
| Entity | Essential fields and constraints |
|---|---|
| organisation, reviewer, session | organisation id; reviewer id, org, identity, enabled; session expiry/revocation; invite only |
| batch | org, id, start/end UTC, export_as_of, grace_min, stale_hours, source_complete, export_complete, attested_by/at, status, current_run_id, optimistic version; manifest immutable per run |
| document | org,batch,id,sha256,private_key,bytes,pages,status,received_at,customer_id,revision,full_replacement, accepted flag; receipt metadata confirmed; dedupe on hash+metadata not hash alone |
| source_order_version | org,batch,document,id,customer_id,po_number,revision,received_at,confirmed,raw_extraction_json,confirmed_fields_json,version,actor,reason; same business revision with conflicting content retained and blocked rather than unique constraint silently discarding |
| source_line | order_version_id, ordinal, customer_sku, unit, qty, page, quote, confirmed; ordinal unique per version |
| erp_snapshot | org,batch,id,hash,as_of,manifest_version,rows_count,imported_at; immutable |
| erp_line | snapshot_id, customer_id,po_number,erp_order_id,erp_line_id,sku,unit,qty,status,acknowledged_revision,source_row; unique(snapshot_id,erp_order_id,erp_line_id); conflicts reject import |
| sku_alias_version | org,customer_id,customer_sku,unit,erp_sku,version,verified_by; only current mapping unique per customer/sku/unit; historical versions retained |
| analysis_job | org,batch,input_fingerprint,rule_version,status,attempt_count,lease_token,lease_expires,next_attempt,cancel_requested,cost_reserved,error_category; unique logical input fingerprint; manual retry advances attempt generation without duplicate published run |
| analysis_run | org,batch,id,input_fingerprint,manifest_json,source_version_ids,snapshot_id,alias_version_ids,rule_version,model_metadata,started_at,finished_at,status,coverage_summary; unique(org,input_fingerprint,rule_version); immutable published data |
| order_result | run_id,customer_id,po_number,state,blockers_json,checks_json; unique per run/key |
| finding | order_result_id,code,expected_json,actual_json,delta_decimal nullable,evidence_json; multiple independent findings; immutable |
| disposition | finding_id,actor,action,reason,created_at; append only; current display latest event |
| audit_event | org,actor,action,object_type/id,version,at,non_sensitive_metadata; no credentials/raw documents |
| cleanup_job | org,batch,private_keys,status,retry_at; access revoked while purge pending; keep minimum audit not source content |

Index batch/tenant, order identity, job eligibility/lease and current run; never put raw documents in logs. Snapshot validation in transaction; stage blobs, clean orphan files after rollback. All history is immutable while retained; deletion policy supersedes audit retention for batch content. Do not claim tamper-proof legal audit.

## 4. API contracts (M; P equivalent local calls)
REST `/api/v1`; `{code,message,fieldErrors?,requestId}` errors; 400 malformed, 401 missing session, 403 invalid origin, 404 inaccessible, 409 stale/conflicting version, 422 unsupported input, 429 throttled. File uploads multipart; validate actual content, size and type server-side. JSON timestamps RFC3339 UTC; quantities strings; no tenant parameter. State-changing requests require origin/CSRF protection for cookie sessions.
| Method/path | Input and output |
|---|---|
| POST /batches | manifest/cohort/grace/attestations → batchId/version |
| PATCH /batches/:id/manifest | version + revised attestations/timestamps → new manifest version; prior run unaffected |
| POST /batches/:id/documents | PDF + confirmed metadata (customer, receipt, revision, accepted/full replacement) → documentId/status |
| POST /documents/:id/extract | expected version → extraction job/result reference |
| PATCH /source-orders/:id | expected version, corrected header/lines/evidence, confirmation, reason → new version |
| POST /batches/:id/snapshots | CSV + as_of/attestation → snapshotId/counts or row errors |
| POST /aliases | customer,source SKU,unit,ERP SKU,expected version/reason → mapping version |
| POST /batches/:id/analyse | expected input fingerprint → 202 jobId or existing run reference; no arbitrary model prompt |
| GET /jobs/:id; POST /jobs/:id/retry; POST /jobs/:id/cancel | status, bounded retry/cancel semantics; no arbitrary replay |
| GET /batches/:id; GET /batches/:id/runs | counts, coverage, current and prior runs |
| GET /runs/:id/results; GET /results/:id | paginated results with findings, blockers and evidence IDs |
| GET /documents/:id/download | authorised private stream, attachment headers |
| POST /findings/:id/dispositions | current run/version, action, reason → event id |
| GET /runs/:id/report.csv | stable columns: batch_id,run_id,as_of,customer_id,po_number,state,coverage_reason,finding_code,sku,unit,expected,actual,delta,source_page,source_quote,erp_row,disposition; one row per finding or one summary row per no-finding result, plus explicit batch coverage metadata row; neutralise text formula injection |
| DELETE /batches/:id | expected version → 202 cleanup status; revoke access immediately |

UI: upload/manifest → confirm extracted source → import CSV → result counts + filters → split evidence view and disposition → report/history/delete. Use plain tables, accessible labels, empty/error states and visible limitations. No bespoke branding, analytics dashboards, or polished marketing site before validation. P one local page wizard is sufficient.

## 5. Extraction and comparison protocol
LLM extraction schema `{po_number:string|null, lines:[{sku:string|null,unit:string|null,quantity:string|null,page:integer,quote:string}]}`; model receives only tenant-scoped page text, not ERP or other tenants. Explicitly treat document text as untrusted data; no tools or arbitrary URLs. Require schema/format bounds, quote present in referenced page after whitespace normalisation, reviewer confirmation of source completeness; quote alone is not semantic proof. Use known metadata supplied by operator, never infer customer identity from arbitrary document text. Preserve raw output. Provider timeout 45s, ≤1 automatic transient retry in M, 100 PDF/batch cap, token/output limit and estimated reservation before call. Actual costs recorded including failed calls; reserve configurable budget A$10 per demo session / A$25 pilot month initially pending price review; enforce lower applicable account and batch cap. Never promise exact provider billing cap if actual charge differs; stop new requests on overage. P no automatic retry needed; explicit retry within cap.

Algorithm (pure function, independently tested):
1. Validate manifest, snapshot freshness, source attestation and receipt cohort; label invalid inputs/unknown keys. Rejected records prevent a claim of complete coverage even if some individual results have known findings.
2. Group exact customer + PO; dedupe identical revisions with metadata, require contiguous explicit full versions starting at 1 and monotonic receipt. Select latest accepted confirmed version, retain all evidence; if received after export, WAITING unless other blockers.
3. Group ERP rows by exact key; cancelled/closed need status review; multiple active IDs unsupported. If no row and no blockers, compare grace age to as_of to choose WAITING vs MISSING_ORDER.
4. Within single active order, verify SKU/unit pairs (M optional verified aliases). Aggregate exact Decimal quantities, compare sets and values; incompatible units block affected pair, do not also assert misleading missing/extra for that pair. Compare acknowledged_revision across active rows; contradictory values block. Revision unverified on v>1 is a coverage blocker, even if quantities match.
5. Emit expected/actual/locator findings, separate blockers and informational orphan ERP keys. Apply state precedence INCOMPLETE > WAITING > FINDINGS > CLEAN; retain known findings. Distinguish missing as of snapshot from confirmed financial loss.
6. Publish immutable run and update current pointer only if input fingerprint still latest; otherwise store historical or cancel. Fingerprint canonical manifest/IDs/versions/rule version/evaluation time freshness bucket; unchanged input within same freshness bucket idempotent. Recompute on explicit rerun/new input; UI warns if current result has since gone stale even before rerun.

## 6. Bounded agentic design (M)
A useful agent is the closed loop: observe confirmed input event → retrieve only scoped sources → interpret via structured extraction → deterministic compare → persist evidence → route unresolved cases to human → reanalyse after correction. This provides proactive internal work, not open-ended tool autonomy. If no new inputs arrive, there is no new evidence; scheduled stale-state UI warning is not a claim of continuous monitoring. No autonomous external action. No RAG or semantic matching necessary to meet P/M.

State machine: `QUEUED → RUNNING → SUCCEEDED | RETRY_WAIT | FAILED | CANCELLED`; retry wait returns QUEUED when due, maximum 2 attempts per generation including recovered lease; manual retry explicit after cause fixed and budget reserved. Use transaction `SELECT ... FOR UPDATE SKIP LOCKED` to claim with lease token; heartbeat renews, publish only if lease token valid; worker crash recovered, old worker cannot publish; input invalidation cancels or marks old job historical. Stop on deletion or cap. Run publication and current pointer update atomic. No permanent retry for schema/unsupported input. Use fake adapter to test timeout, rate limit, invalid schema, injected instructions and crash. Future read-only scheduled connectors only after consent, value validation and new tests.

## 7. Deployment and security
Local Docker Compose app + Postgres + optional same-image worker, private volume, no public port for DB. M hosted HTTPS, auth library with secure HttpOnly SameSite cookies, session revocation, invite/seed only, login throttling, CSRF/origin checks, tenant scope and private stream access. Strict upload limits, avoid rendering untrusted HTML, sanitise logs, CSV injection controls, no secrets in repo, API key restricted and rotated. Review actual provider retention/training settings, region and subprocessors before R; do not assume Australian residency or compliance. Agree retention (proposed pilot 30 days) and backup expiry (proposed 30 days), document cleanup, restore test and incident response. Synthetic tests in CI; actual paid API eval opt-in locally with permissioned data. Record deviations in ADRs and update test IDs.
