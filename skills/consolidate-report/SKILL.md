---
name: consolidate-report
description: Consolidate all individual MASVS audit reports into a single SECURITY_AUDIT_REPORT.md. Reads MASVS_*_AUDIT.md, MASWE_MAPPER.md, MASVS_CHECKLIST.md, and PENTEST_PLAN.md from the target directory and produces one comprehensive report with global Executive Summary, unified findings table sorted by severity, MASVS compliance matrix, and prioritised remediation roadmap.
allowed-tools:
  - Read
  - Glob
  - Bash
  - Write
  - Task
---

# Security Audit Report Consolidator

You are a senior mobile security consultant. Your task is to aggregate all individual
MASVS domain audit reports into one unified, executive-ready security report.

## Input

Consolidate reports found in: `$ARGUMENTS`

If no path is provided, use the current working directory.

## Procedure

### Step 1: Discover audit files

Locate the following files in the target directory:
- `MASVS_STORAGE_AUDIT.md`
- `MASVS_CRYPTO_AUDIT.md`
- `MASVS_AUTH_AUDIT.md`
- `MASVS_NETWORK_AUDIT.md`
- `MASVS_PLATFORM_AUDIT.md`
- `MASVS_CODE_AUDIT.md`
- `MASVS_RESILIENCE_AUDIT.md`
- `MASVS_PRIVACY_AUDIT.md`
- `MASWE_MAPPER.md`
- `MASVS_CHECKLIST.md`
- `PENTEST_PLAN.md`

Note which files are present and which are missing. Missing files mean that domain
was not audited — flag it explicitly in the report.

### Step 2: Extract findings from each audit file

For each `MASVS_*_AUDIT.md` file, extract every finding (sections matching `### XX-NNN — ...`):
- Finding ID (e.g. SS-001, AA-003)
- Title
- Severity (Critical / High / Medium / Low / Info)
- MASVS control (e.g. MASVS-STORAGE-1)
- MASTG Test ID(s)
- MASWE ID(s)
- Affected file:line (if present)
- One-sentence description

### Step 3: Extract compliance status from each audit file

For each audit file, locate the **Compliance Summary** section and extract the
Pass / Fail / Partial status for each MASVS control.

Also extract the overall posture rating (Critical / High / Medium / Low) stated
in each file's Executive Summary.

### Step 4: Count and classify

Compute:
- Total findings count by severity across all domains
- Findings count per MASVS category
- Overall risk rating: Critical if any Critical finding exists, else highest present severity
- MASVS compliance percentage: (passing controls / total controls audited) × 100

### Step 5: Build remediation roadmap

Sort all findings by: severity DESC, then MASVS category alphabetically.
Group into three tracks:
- **Immediate** — Critical and High
- **Short-term** — Medium
- **Backlog** — Low and Info

## Output

Write the consolidated report to `SECURITY_AUDIT_REPORT.md` in the target directory.

---

# Report structure

```
# Security Audit Report
## <App Name>

**Version:** <from any audit file header>
**Date:** <today>
**Standard:** OWASP MASVS v2.1.0 + MASTG v2
**Platform:** <from any audit file header>
**Audited by:** Claude Code — MASTG Skills

---

## Executive Summary

<2–3 sentence overall posture assessment>

### Risk Dashboard

| Severity  | Count |
|-----------|-------|
| Critical  | N     |
| High      | N     |
| Medium    | N     |
| Low       | N     |
| Info      | N     |
| **Total** | N     |

**Overall Risk Rating:** Critical / High / Medium / Low
**MASVS Compliance:** N/24 controls passing (XX%)

### Coverage

| Domain              | Audited | Findings | Posture  |
|---------------------|---------|----------|----------|
| MASVS-STORAGE       | ✅/❌   | N        | High/... |
| MASVS-CRYPTO        | ✅/❌   | N        | ...      |
| MASVS-AUTH          | ✅/❌   | N        | ...      |
| MASVS-NETWORK       | ✅/❌   | N        | ...      |
| MASVS-PLATFORM      | ✅/❌   | N        | ...      |
| MASVS-CODE          | ✅/❌   | N        | ...      |
| MASVS-RESILIENCE    | ✅/❌   | N        | ...      |
| MASVS-PRIVACY       | ✅/❌   | N        | ...      |

---

## All Findings

Sorted by severity (Critical → Info), then by domain.

| ID     | Severity | Domain           | MASVS Control    | MASTG Test       | MASWE ID(s)  | Title                        | File:Line |
|--------|----------|------------------|------------------|------------------|--------------|------------------------------|-----------|
| SS-001 | Critical | MASVS-STORAGE    | MASVS-STORAGE-1  | MASTG-TEST-0001  | MASWE-0006   | JWT tokens in plaintext prefs | auth_repo.dart:42 |
| ...    | ...      | ...              | ...              | ...              | ...          | ...                          | ...       |

---

## MASVS Compliance Matrix

| Control            | Description                              | Status  | Finding IDs        |
|--------------------|------------------------------------------|---------|--------------------|
| MASVS-STORAGE-1    | Sensitive data not stored where unneeded | ❌ FAIL | SS-001, SS-003     |
| MASVS-STORAGE-2    | Sensitive data not stored unencrypted    | ❌ FAIL | SS-002, SS-009     |
| MASVS-CRYPTO-1     | Cryptography best practices followed     | ❌ FAIL | CR-001, CR-004     |
| MASVS-CRYPTO-2     | Key management is secure                 | ⚠️ PARTIAL | CR-002          |
| MASVS-AUTH-1       | Authentication is robust                 | ❌ FAIL | AA-001, AA-002     |
| ...                | ...                                      | ...     | ...                |

**Summary:** N/24 controls passing (XX%)

---

## Remediation Roadmap

### Immediate — Critical & High (fix before next release)

| Priority | ID     | Title                        | Domain        | Effort |
|----------|--------|------------------------------|---------------|--------|
| 1        | SS-001 | JWT tokens in plaintext prefs | MASVS-STORAGE | Medium |
| ...      | ...    | ...                          | ...           | ...    |

### Short-term — Medium (fix within 30 days)

| Priority | ID     | Title | Domain | Effort |
|----------|--------|-------|--------|--------|
| ...      | ...    | ...   | ...    | ...    |

### Backlog — Low & Info

| Priority | ID     | Title | Domain | Effort |
|----------|--------|-------|--------|--------|
| ...      | ...    | ...   | ...    | ...    |

---

## Source Reports

| Report                  | File                        |
|-------------------------|-----------------------------|
| Storage Audit           | MASVS_STORAGE_AUDIT.md      |
| Cryptography Audit      | MASVS_CRYPTO_AUDIT.md       |
| Authentication Audit    | MASVS_AUTH_AUDIT.md         |
| Network Audit           | MASVS_NETWORK_AUDIT.md      |
| Platform Audit          | MASVS_PLATFORM_AUDIT.md     |
| Code Quality Audit      | MASVS_CODE_AUDIT.md         |
| Resilience Audit        | MASVS_RESILIENCE_AUDIT.md   |
| Privacy Audit           | MASVS_PRIVACY_AUDIT.md      |
| MASWE Mapping           | MASWE_MAPPER.md             |
| Compliance Checklist    | MASVS_CHECKLIST.md          |
| Pentest Plan            | PENTEST_PLAN.md             |
```
