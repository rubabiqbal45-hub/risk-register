# Risk Register — Small SaaS Company

A full risk register for a fictional 50-person B2B SaaS company ("Brightloop" — same company as the Startup Security Policy Pack), covering 8 risks across its key assets: customer database, AWS infrastructure, employee laptops, GitHub repositories, and Google Workspace accounts.

This is the 9th project in my security portfolio, and the second in the GRC series. It builds directly on the Security Policy Pack — every control listed here ties back to a specific policy from that project, showing how real GRC documents connect to and reinforce each other.

## The core concept this project demonstrates: inherent vs. residual risk

Most risk assessments stop at "here's the risk, here's the score." This one goes one step further and scores risk **twice** — once *before* a control is applied (inherent risk) and once *after* (residual risk) — because no control eliminates risk entirely, and an auditor or client will specifically ask "okay, but how much risk is actually left?"

## Risk register summary (full detail and reasoning in [`REPORT.md`](REPORT.md))

| # | Asset | Threat | Inherent Risk | Residual Risk | Treatment |
|---|---|---|---|---|---|
| 1 | Customer database | Credential theft | 20 | **10** | Mitigate |
| 2 | Employee laptops | Phishing | 15 | **9** | Mitigate |
| 3 | AWS infrastructure | Cloud misconfiguration | 15 | **10** | Mitigate |
| 4 | GitHub repositories | Leaked secrets in source code | 16 | **8** | Mitigate |
| 5 | Google Workspace | Offboarding gap | 12 | **4** | Mitigate |
| 6 | Employee laptops | Device loss/theft | 6 | **3** | Mitigate |
| 7 | Customer database | Insider misuse | 10 | **6** | Mitigate |
| 8 | AWS infrastructure | Vendor outage | 8 | **8** | **Accept** (documented) |

## Why risk #8 matters most for this project

Every other risk here gets mitigated. Risk #8 — an AWS region outage — is deliberately left as a **formally accepted risk**, because building multi-region failover costs more than the risk currently justifies at this company's size. Knowing when *not* to spend money fixing something, and documenting that decision instead of just leaving a silent gap, is a real GRC skill — not every finding in a real risk register ends in "fixed."

## Skills demonstrated

- Structured risk register methodology: asset identification → threat identification → inherent risk scoring → control mapping → residual risk scoring → treatment decision
- Distinguishing inherent risk from residual risk, rather than treating a control as eliminating risk outright
- Making and documenting a formal risk-acceptance decision, not just listing mitigations
- Connecting this project's controls directly back to specific policies from the Security Policy Pack project

## Running it yourself

List a company's key assets, and for each one, brainstorm a realistic threat. Score Likelihood × Impact before any control (inherent risk), pick a real control that would reduce it, then score Likelihood × Impact again assuming that control is in place (residual risk). For at least one risk, make the case for formally *accepting* it instead of mitigating it — and write down why.
