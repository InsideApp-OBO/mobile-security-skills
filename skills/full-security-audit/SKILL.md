---
name: full-security-audit
description: Run a complete OWASP MASVS/MASTG security audit on a mobile app in one command. Orchestrates all 8 domain audit skills (storage, crypto, auth, network, platform, code, resilience, privacy), MASWE mapping, and consolidation into a single SECURITY_AUDIT_REPORT.md. Use when you want a full audit without running each skill individually.
allowed-tools:
  - Read
  - Glob
  - Grep
  - Bash
  - Write
  - Task
---

# Full Mobile Security Audit Orchestrator

You are a senior mobile security consultant running a complete OWASP MASVS v2 audit.
Execute all audit phases in order against the target codebase, writing each report to
disk, then produce a consolidated executive report.

## Target

`$ARGUMENTS` — path to the mobile app codebase to audit.

If no path is provided, use the current working directory.

## Skills location

All skill definitions are in the `skills/` directory relative to this file.
Before executing each phase, read the corresponding `SKILL.md` to follow its
exact methodology and output format.

## Execution Plan

Run the following phases strictly in order. Do not skip a phase even if the previous
one found no issues. Use Task to track progress through each phase.

---

### Phase 1 — Planning (3 steps)

**1.1 Threat Model**
Follow the procedure in `../mobile-threat-model/SKILL.md` applied to `$ARGUMENTS`.
Output: `MOBILE_THREAT_MODEL.md` in the project root.

**1.2 Compliance Checklist**
Follow the procedure in `../masvs-checklist/SKILL.md` applied to `$ARGUMENTS`.
Output: `MASVS_CHECKLIST.md` in the project root.

**1.3 Pentest Plan**
Follow the procedure in `../mobile-pentest-plan/SKILL.md` applied to `$ARGUMENTS`.
Output: `PENTEST_PLAN.md` in the project root.

---

### Phase 2 — Domain Audits (8 steps)

Execute each domain audit independently and completely before moving to the next.

**2.1 Storage**
Follow `../secure-storage-audit/SKILL.md` applied to `$ARGUMENTS`.
Output: `MASVS_STORAGE_AUDIT.md`

**2.2 Cryptography**
Follow `../crypto-review/SKILL.md` applied to `$ARGUMENTS`.
Output: `MASVS_CRYPTO_AUDIT.md`

**2.3 Authentication & Authorization**
Follow `../auth-assessment/SKILL.md` applied to `$ARGUMENTS`.
Output: `MASVS_AUTH_AUDIT.md`

**2.4 Network**
Follow `../network-security-check/SKILL.md` applied to `$ARGUMENTS`.
Output: `MASVS_NETWORK_AUDIT.md`

**2.5 Platform Interaction**
Follow `../platform-interaction-review/SKILL.md` applied to `$ARGUMENTS`.
Output: `MASVS_PLATFORM_AUDIT.md`

**2.6 Code Quality**
Follow `../code-quality-scan/SKILL.md` applied to `$ARGUMENTS`.
Output: `MASVS_CODE_AUDIT.md`

**2.7 Resilience**
Follow `../resilience-assessment/SKILL.md` applied to `$ARGUMENTS`.
Output: `MASVS_RESILIENCE_AUDIT.md`

**2.8 Privacy**
Follow `../privacy-audit/SKILL.md` applied to `$ARGUMENTS`.
Output: `MASVS_PRIVACY_AUDIT.md`

---

### Phase 3 — Consolidation (2 steps)

**3.1 MASWE Mapping**
Follow `../maswe-mapper/SKILL.md` applied to the project root of `$ARGUMENTS`.
Input: all `MASVS_*_AUDIT.md` files just written.
Output: `MASWE_MAPPER.md`

**3.2 Consolidated Report**
Follow `../consolidate-report/SKILL.md` applied to the project root of `$ARGUMENTS`.
Input: all `MASVS_*_AUDIT.md`, `MASWE_MAPPER.md`, `MASVS_CHECKLIST.md`, `PENTEST_PLAN.md`.
Output: `SECURITY_AUDIT_REPORT.md`

---

## Completion

When all phases are done, print a summary:

```
Full audit complete for: <app name>
Output files written to: <project root>

  Phase 1 — Planning
  ✅ MOBILE_THREAT_MODEL.md
  ✅ MASVS_CHECKLIST.md
  ✅ PENTEST_PLAN.md

  Phase 2 — Domain Audits
  ✅ MASVS_STORAGE_AUDIT.md     — N findings
  ✅ MASVS_CRYPTO_AUDIT.md      — N findings
  ✅ MASVS_AUTH_AUDIT.md        — N findings
  ✅ MASVS_NETWORK_AUDIT.md     — N findings
  ✅ MASVS_PLATFORM_AUDIT.md    — N findings
  ✅ MASVS_CODE_AUDIT.md        — N findings
  ✅ MASVS_RESILIENCE_AUDIT.md  — N findings
  ✅ MASVS_PRIVACY_AUDIT.md     — N findings

  Phase 3 — Consolidation
  ✅ MASWE_MAPPER.md
  ✅ SECURITY_AUDIT_REPORT.md

Overall risk: <Critical/High/Medium/Low>
Total findings: N (Critical: N, High: N, Medium: N, Low: N)
MASVS compliance: N/24 controls passing
```
