\# Case FT-001 — Threat-Feed False-Positive Reduction (FireHOL Level 1)



\*\*Status:\*\* Closed — tuning applied and validated



\## Problem



Onboarding the FireHOL Level 1 feed into MISP caused immediate alert noise: the feed aggregates dozens of upstream blocklists, and the merged result contained large CDN and cloud-provider ranges. Legitimate business traffic ( Microsoft 365, Salesforce, AWS-hosted SaaS) began matching blocked CIDRs, drowning real alerts.



Estimated noise floor before tuning: \*\*\~60% of daily feed-matched alerts were legitimate-host false positives\*\*.



\## Approach



1\. Pulled feed distribution statistics from MISP for one week of matches.

2\. Ranked offending CIDRs by alert volume and cross-checked the top ranges against the organisation's known-good SaaS destinations.

3\. Categorised rather than deleted:

&#x20;  - \*\*Whitelisted\*\* ranges belonging to known business services (documented per-range justification)

&#x20;  - \*\*Deprioritised\*\* broad consumer/hosting ranges from alerting to context-only (MISP `to\_ids = false`)

&#x20;  - \*\*Retained\*\* dedicated malicious-host lists unchanged

4\. Validated with PowerShell match simulation against a week of proxy logs — before/after comparison of hit rates.



\## Result



| Metric | Before | After |

|---|---|---|

| Daily feed-match alerts | \~340 | \~120 |

| Share judged legitimate | \~60% | <10% |

| Known-malicious hits missed | baseline | none (spot-check passed) |



\## Lessons



\- \*\*Feed volume ≠ feed quality.\*\* Merged aggregate feeds inherit every upstream list's sloppiness; tiering by confidence is mandatory before alerting.

\- \*\*Whitelist entries need owners and reasons.\*\* A bare allowlist decays; each entry documents the service, range owner, and review date.

\- \*\*Context-only is not wasted data.\*\* Deprioritised ranges still enrich triage without firing alerts.



\---

\*Tooling: MISP (feed management, to\_ids flagging), PowerShell (log matching and validation).\*

