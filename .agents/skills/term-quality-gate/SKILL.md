---
name: term-quality-gate
description: Review test plans, QA/QC evidence, CI status, contract compatibility or release readiness; does not deploy.
---

# term-quality-gate

## Abstract
Review test plans, QA/QC evidence, CI status, contract compatibility or release readiness; does not deploy.

## Contents
- Procedure
- References

## Procedure
Read docs/06-test-quality-cicd.md, relevant design and contract. Map changes to R01–R07 and concrete checks, including RP01–RP07 and approved contract/package versions, cross-repository dependency and integration evidence. Distinguish docs v1.6 from API contract and planned product codename Australopithecus; do not infer released product or remote configuration. Distinguish mock vs live results and PASS/FAIL/NOT RUN. Report blocking defects, risk, evidence and human signoff needs. Never claim unexecuted tests passed; no real AI/production tests unless authorized. No approval, merge or deployment. Record handoff.

## References
- Repository root instructions and referenced project guides.
