# Risk Register — Brightloop (Fictional SaaS Company)

**Company:** Brightloop — 50-person B2B SaaS startup. Assets: customer database, AWS infrastructure, employee laptops, GitHub repositories, Google Workspace accounts.
**Date:** 2026-11-30

## 1. Purpose

A risk register is the core working document of a GRC/Risk Analyst — a structured, per-asset record of what could go wrong, how bad it would be, what's being done about it, and how much risk is left over after that control is applied. This register builds directly on the policies written in the Startup Security Policy Pack (Project 8): the controls referenced here are the ones those policies require.

## 2. Key concepts used throughout

- **Asset** — something valuable the business must protect
- **Threat** — something that could cause harm to that asset
- **Likelihood / Impact (1–5 each)** — how probable, and how damaging, as in the earlier NIST CSF assessment
- **Inherent risk** — the risk score *before* any control is applied (Likelihood × Impact)
- **Residual risk** — the risk score *after* the control is applied — almost never zero, because no control is perfect
- **Risk treatment** — Mitigate (reduce with a control), Accept (formally live with it), Transfer (insurance/contract), or Avoid (stop the risky activity)

## 3. Risk register

| # | Asset | Threat | Inherent Likelihood | Inherent Impact | Inherent Risk | Control Applied | Residual Likelihood | Residual Impact | Residual Risk | Treatment |
|---|---|---|---|---|---|---|---|---|---|---|
| 1 | Customer database | Credential theft leading to unauthorized access | 4 | 5 | **20** | MFA enforced on all database-admin accounts (Password Policy); least-privilege access (Access Control Policy) | 2 | 5 | **10** | Mitigate |
| 2 | Employee laptops | Phishing leading to malware or credential compromise | 5 | 3 | **15** | Security awareness training; email filtering; endpoint protection required (Acceptable Use Policy) | 3 | 3 | **9** | Mitigate |
| 3 | AWS infrastructure | Misconfigured cloud storage/permissions exposing data publicly | 3 | 5 | **15** | Least-privilege IAM roles; periodic access reviews (Access Control Policy); infrastructure change review process | 2 | 5 | **10** | Mitigate |
| 4 | GitHub repositories | Secrets (API keys, credentials) accidentally committed to source code | 4 | 4 | **16** | Secrets scanning on every commit; secrets stored in a dedicated secrets manager, never in code (Password Policy) | 2 | 4 | **8** | Mitigate |
| 5 | Google Workspace accounts | Departing employee retains access after leaving | 3 | 4 | **12** | Same-day offboarding checklist revoking all access (Access Control Policy) | 1 | 4 | **4** | Mitigate |
| 6 | Employee laptops | Device lost or stolen while containing company/customer data | 2 | 3 | **6** | Full-disk encryption required on all company devices (Acceptable Use Policy) | 1 | 3 | **3** | Mitigate |
| 7 | Customer database | Insider misuse — an employee with legitimate access misusing or exfiltrating customer data | 2 | 5 | **10** | Access logging and review; least privilege limiting how much data any one person can reach | 2 | 3 | **6** | Mitigate |
| 8 | AWS infrastructure | Vendor-side outage (AWS region failure) disrupting Brightloop's own service | 2 | 4 | **8** | Multi-region backup/failover is costly relative to current company size; monitored but not yet built | 2 | 4 | **8** | **Accept** (formally — see note below) |

**Note on Risk #8:** This is the one risk in the register the company has chosen to **Accept** rather than mitigate right now — a deliberate, documented business decision, not an oversight. At Brightloop's current size, building multi-region failover costs more (in engineering time and cloud spend) than the risk currently justifies. This is exactly the kind of judgment call a real Risk Register should show: not every risk gets "fixed," and knowing which ones to formally accept — and documenting *why*, so it's a decision rather than a gap — is itself a core GRC skill.

## 4. Priority order (by residual risk, highest first)

1. Customer database — credential theft (residual 10)
2. AWS infrastructure — misconfiguration (residual 10)
3. Employee laptops — phishing (residual 9)
4. GitHub repositories — leaked secrets (residual 8)
5. AWS infrastructure — vendor outage (residual 8, accepted)
6. Customer database — insider misuse (residual 6)
7. Google Workspace — offboarding gap (residual 4)
8. Employee laptops — device loss (residual 3)

## 5. What this demonstrates

- Distinguishing inherent risk from residual risk — showing that a control reduces risk, rather than claiming it eliminates it (a common and important distinction auditors specifically check for)
- Formally accepting a risk with documented reasoning, rather than treating every entry as something that must be "fixed"
- Tying every control directly back to a specific policy from the Security Policy Pack, showing how GRC documents connect to and reinforce each other rather than existing in isolation
- Prioritizing by residual risk (what's left after controls), not inherent risk — the correct way to decide what actually needs attention next
