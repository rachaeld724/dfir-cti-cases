\# Case TRI-2026-0417 — Email Compromise Investigation



\*\*Classification:\*\* Internal matter — executive mailbox investigation

\*\*Examiner:\*\* R. D.

\*\*Activity window:\*\* 2026-11-10 – 2026-11-14

\*\*Status:\*\* Closed — findings delivered



\## 1. Summary



Investigation into a suspected mailbox compromise affecting an executive assistant's corporate email account, following anomalous payment-related correspondence. Examination of the acquired disk image identified email activity consistent with fraudulent bank-detail change requests issued under the display name of a known internal contact — a display-name spoof pattern indicative of business email compromise (BEC). Supporting artifacts indicate the exchange preceded an attempted misdirection of an outgoing vendor payment.



\## 2. Evidence



| Item | Detail |

|---|---|

| Evidence item | EV-0417-A — disk image, subject workstation (Dell OptiPlex 9020, E01 format) |

| Dataset | NPS/M57 corporate mail corpus — public evidentiary image, used under its distribution terms |

| Acquisition hash | MD5 verified against vendor-recorded value at intake — see custody record |

| Working copy | Analysis performed on verified working copy only; original preserved |



Full acquisition and custody documentation: \[`04-evidence-acquisition`](../04-evidence-acquisition/)



\## 3. Findings



\### 3.1 Image verification



FTK Imager verification pass — computed MD5 matched the vendor-recorded hash, establishing integrity from acquisition onward.



!\[FTK hash verification](../04-evidence-acquisition/fig14-ftk-verify.png)



\### 3.2 Email artifact analysis



Raw message examination located the fraudulent correspondence. Request-header analysis showed the display name presented a trusted internal identity while originating from an external element — a classic display-name spoof pattern enabling the payment-change request to bypass casual scrutiny.



!\[Message request headers](fig31-request-headers.png)



\### 3.3 Attachment artifact



The transmitted attachment associated with the fraudulent request was recovered and catalogued with metadata for the findings record.



!\[Recovered attachment artifact](fig33-attachment.png)



\### 3.4 Communication timeline



A reconstructed activity timeline from registry and file-system artifacts (KAPE/RECmd) placed the transmissions in context of ordinary mailbox usage, distinguishing the compromise window from routine user activity.



!\[Activity timeline](fig30-email-timeline.png)



\### 3.5 Infrastructure pivot



Maltego pivoting on the external sender elements mapped the receiving infrastructure and its relationships, informing remediation scope and watchlist additions.



!\[Infrastructure pivot](fig34-maltego.png)



\## 4. Assessment



| Dimension | Rating |

|---|---|

| Finding confidence | High — multiple independent artifacts corroborate (headers, attachment metadata, timeline) |

| Scope | Limited to the identified correspondence; no indication of wider staging activity on the examined image |



\## 5. Recommendations



\- Targeted awareness refresher on display-name spoofing for executive-support and payments staff

\- Out-of-band bank-detail verification requirement for all vendor payment changes

\- External-display tagging for inbound externally-originated mail

\- Retention of this case file as the reference exemplar for future mailbox investigations



\---

\*Tooling: FTK Imager, Autopsy, KAPE/RECmd, Maltego. Full command syntax and hashes retained in the working papers.\*

