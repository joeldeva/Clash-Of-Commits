# STRATUM: Dependency Mapper & Graph Intelligence (Individual Submission)

Production dependency mapping, multi-tier package resolution, evidence provenance archival, PostgreSQL persistence, and root-scoped graph intelligence engine inside [`risk/`](risk/).

- Module Overview & Setup: [`risk/README.md`](risk/README.md)
- Integration & Schema Handoff: [`risk/HANDOFF.md`](risk/HANDOFF.md)
- Audit & Remediation Reports: [`risk/AUDIT_REPORT.md`](risk/AUDIT_REPORT.md), [`risk/REMEDIATION_REPORT.md`](risk/REMEDIATION_REPORT.md)
- Verified Dataset Bundle: [`risk/data/bundles/snapshot-20261204T151000Z.tar.gz`](risk/data/bundles/snapshot-20261204T151000Z.tar.gz)

## Quickstart

```bash
cd risk
python -m venv .venv
# Windows: .\.venv\Scripts\Activate.ps1 | Linux/macOS: source .venv/bin/activate
pip install -r requirements.txt
pytest
```
