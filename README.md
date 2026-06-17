# MASTG Skills — Mobile App Security Testing Skills for Claude Code

A shareable collection of [Claude Code Agent Skills](https://code.claude.com/docs/en/skills) for mobile application security testing, built on:

- **OWASP MASVS v2** — Mobile Application Security Verification Standard
- **OWASP MASTG** — Mobile Application Security Testing Guide
- **NowSecure** — Secure Mobile Development best practices

## Skills

### Security Audit Skills (per MASVS category)

| Skill | MASVS Category | Description |
|-------|---------------|-------------|
| [secure-storage-audit](skills/secure-storage-audit/) | MASVS-STORAGE | Audit data-at-rest: local storage, logs, backups, clipboard, keyboard cache |
| [crypto-review](skills/crypto-review/) | MASVS-CRYPTO | Review encryption algorithms, key management, RNG, hardcoded secrets |
| [auth-assessment](skills/auth-assessment/) | MASVS-AUTH | Assess login flows, biometric auth, session management, step-up auth |
| [network-security-check](skills/network-security-check/) | MASVS-NETWORK | Check TLS config, certificate pinning, cleartext traffic, cert validation |
| [platform-interaction-review](skills/platform-interaction-review/) | MASVS-PLATFORM | Review IPC, WebViews, deep links, content providers, UI security |
| [code-quality-scan](skills/code-quality-scan/) | MASVS-CODE | Scan dependencies, input validation, injection flaws, platform versions |
| [resilience-assessment](skills/resilience-assessment/) | MASVS-RESILIENCE | Assess anti-tampering, root/jailbreak detection, obfuscation, anti-debug |
| [privacy-audit](skills/privacy-audit/) | MASVS-PRIVACY | Audit permissions, tracking, consent, data minimization, user controls |

### Planning & Compliance Skills

| Skill | Description |
|-------|-------------|
| [mobile-threat-model](skills/mobile-threat-model/) | Generate STRIDE threat models mapped to MASVS controls with NowSecure risk tiering |
| [masvs-checklist](skills/masvs-checklist/) | Generate tailored MASVS v2 compliance checklists with MASTG test mappings |
| [secure-mobile-dev-guide](skills/secure-mobile-dev-guide/) | Interactive secure development guidance with code examples for Android and iOS |
| [mobile-pentest-plan](skills/mobile-pentest-plan/) | Generate comprehensive penetration testing plans based on MASTG methodology |

### Reporting & Orchestration Skills

| Skill | Description |
|-------|-------------|
| [maswe-mapper](skills/maswe-mapper/) | Map all audit findings to canonical MASWE weakness IDs for standardised, traceable reporting |
| [consolidate-report](skills/consolidate-report/) | Aggregate all MASVS_*_AUDIT.md files into a single SECURITY_AUDIT_REPORT.md with Executive Summary, unified findings table, compliance matrix, and remediation roadmap |
| [full-security-audit](skills/full-security-audit/) | One-command orchestrator: runs all 13 skills in order and produces a complete audit report |

## Installation

### Option 1: As a project plugin

Add to your project's `.claude/settings.json`:

```json
{
  "plugins": [
    "/path/to/mastg-skills"
  ]
}
```

### Option 2: Copy into your project

Copy the `skills/` directory into your project's `.claude/skills/` directory:

```bash
cp -r skills/* /path/to/your-project/.claude/skills/
```

### Option 3: Personal skills

Copy into your personal Claude Code skills directory:

```bash
cp -r skills/* ~/.claude/skills/
```

## Usage

Skills are invoked automatically by Claude Code when relevant, or manually:

```
# Full audit in one command (recommended)
/full-security-audit                        # targets current directory
/full-security-audit ./path/to/mobile/app   # explicit path

# Consolidate existing audit reports into one document
/consolidate-report                         # targets current directory

# Run a specific domain audit
/secure-storage-audit ./path/to/mobile/app
/crypto-review ./path/to/mobile/app
/auth-assessment ./path/to/mobile/app
/network-security-check ./path/to/mobile/app
/platform-interaction-review ./path/to/mobile/app
/code-quality-scan ./path/to/mobile/app
/resilience-assessment ./path/to/mobile/app
/privacy-audit ./path/to/mobile/app

# Generate compliance artifacts
/masvs-checklist ./path/to/mobile/app
/mobile-threat-model ./path/to/mobile/app
/mobile-pentest-plan ./path/to/mobile/app

# Map findings to MASWE weakness IDs
/maswe-mapper ./path/to/mobile/app

# Get secure development guidance
/secure-mobile-dev-guide how to store tokens securely
/secure-mobile-dev-guide certificate pinning implementation
```

## MASVS v2 Coverage

All 8 MASVS control groups are covered with 24 individual controls:

| Category | Controls | Skills |
|----------|----------|--------|
| MASVS-STORAGE | 2 controls | secure-storage-audit |
| MASVS-CRYPTO | 2 controls | crypto-review |
| MASVS-AUTH | 3 controls | auth-assessment |
| MASVS-NETWORK | 2 controls | network-security-check |
| MASVS-PLATFORM | 3 controls | platform-interaction-review |
| MASVS-CODE | 4 controls | code-quality-scan |
| MASVS-RESILIENCE | 4 controls | resilience-assessment |
| MASVS-PRIVACY | 4 controls | privacy-audit |

## NowSecure Risk Tiering

Skills apply NowSecure's tiered security policy model:

- **Tier 1** — No Sensitive Data: Basic network and code quality controls
- **Tier 2** — Handles PII: Full storage, crypto, auth, platform, and privacy controls
- **Tier 3** — Flagship / High-Value: All controls including resilience, pinning, and advanced privacy

## References

- [OWASP MASVS v2](https://mas.owasp.org/MASVS/)
- [OWASP MASTG](https://mas.owasp.org/MASTG/)
- [OWASP MAS Checklist](https://mas.owasp.org/checklists/)
- [NowSecure Secure Mobile Development](https://github.com/nowsecure/secure-mobile-development)
- [Claude Code Skills Documentation](https://code.claude.com/docs/en/skills)
