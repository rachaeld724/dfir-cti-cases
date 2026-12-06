\# Case TRI-2026-0417 — Email Exfiltration Investigation



\*\*Classification:\*\* Internal matter — employee mailbox investigation

\*\*Examiner:\*\* R. \[surname]

\*\*Activity window:\*\* \[start date] – \[completion date]

\*\*Status:\*\* Closed — findings delivered



\## 1. Summary



Investigation into a suspected exfiltration of confidential material via corporate email from the subject's mailbox. Examination of the acquired disk image identified email traffic consistent with the unauthorized outbound transmission of \[document/materiel — match to your finding]. A display-name spoofing technique was identified in the related correspondence, supporting a social-engineering component to the activity.



\## 2. Evidence



| Item | Detail |

|---|---|

| Evidence item | Disk image, subject workstation (E01 format) |

| Dataset | NPS/M57 corporate mail corpus — public evidentiary image, used under its distribution terms |

| Acquisition hash | MD5 verified against vendor-recorded value at intake — see custody record |

| Working copy | Analysis performed on verified working copy only; original preserved |



Full acquisition and custody documentation: \[`04-evidence-acquisition`](../04-evidence-acquisition/)



\## 3. Findings



\### 3.1 Image verification



FTK Imager verification pass — computed MD5 matched the vendor-recorded hash, establishing integrity from acquisition onward.



!\[FTK hash verification](../04-evidence-acquisition/fig14-ftk-verify.png)



\### 3.2 Email artifact analysis



Raw message examination located the outbound transmissions. Request-header analysis showed the display name presented a trusted internal identity while originating from an external element — a classic display-name spoof pattern enabling the request to bypass casual scrutiny.



!\[Message request headers](fig31-request-headers.png)



\### 3.3 Attachment artifact



The transmitted attachment was recovered and catalogued with metadata for the findings record.



!\[Recovered attachment artifact](fig33-attachment.png)



\### 3.4 Communication timeline



A reconstructed activity timeline from registry and file-system offsets (KAPE/RECmd) placed the transmissions in context of system usage, distinguishing scripted behaviour from ordinary user activity.



!\[Activity timeline](fig30-email-timeline.png)



\### 3.5 Infrastructure pivot



Maltego pivoting on the external elements mapped the receiving infrastructure and its relationships, informing remediation scope.



!\[Infrastructure pivot](fig34-maltego.png)



\## 4. Assessment



| Dimension | Rating |

|---|---|

| Finding confidence | High — multiple independent artifacts corroborate (headers, attachment metadata, timeline) |

| Scope | Limited to identified transmissions; no indication of wider staging activity on the examined image |



\## 5. Recommendations



\- Targeted awareness refresher on display-name spoofing for distribution-list users

\- External-display tagging for inbound externally-originated mail

\- Retention of this case file as the reference exemplar for future mailbox investigations



\---

\*Tooling: FTK Imager, Autopsy, KAPE/RECmd, Maltego. Full command syntax and hashes retained in the working papers.\*

