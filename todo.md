# RailCall Builders Contest Submission

## Research & Setup
- [x] Research RailCall website and product details
- [x] Install RailCall CLI (curl install succeeded)
- [x] Run railcall audit on CSV (PII detection, signed receipt)
- [x] Run railcall build on metrics.csv (successful compile, receipt)
- [x] Verify receipts offline (SIGNATURE VALID confirmed)
- [x] Test webhook ingestion (CSRF guard confirmed)
- [x] Explore Studio APIs (/api/data, /api/receipts/list, /api/audit)
- [x] Explore companion daemon source code (build, audit, verify, lsof)
- [x] Study workflow receipt schemas and artifact HTML
- [x] Study library structure, combo components, and audited pieces

## Build & Test
- [x] Build a real, useful workflow (metrics compile via railcall build)
- [x] Run workflow and collect signed receipt JSON
- [x] Verify receipt offline (SIGNATURE VALID)
- [x] Test dry-run behavior (blocked build with missing headers)
- [x] Test edge cases: webhook CSRF, missing headers, fixture formats
- [x] Document all findings and feedback items

## Document & Submit
- [x] Write comprehensive Python submission code (railcall_contest_submission.py)
- [x] Include Best Program entry (local compliance audit workflow)
- [x] Include Best Use Case entry (AR collections for regulated industries)
- [x] Include Best Feedback entry (product audit with 9 findings)
- [x] Include Material Change findings (3 proposals)
- [x] Write RailCall mission paragraph
- [x] Generate final formatted submission (railcall_submission.txt)
- [x] Copy receipts to workspace (receipt_audit.json, receipt_build.json)
