\# Case LM-001 — Lateral Movement Timeline Reconstruction



\*\*Status:\*\* Closed — timeline delivered



\## Scope



Reconstruction of suspected lateral movement from a single workstation event log set, covering Windows Security (4624/4625, 4672, 4688), RemoteDesktop and WinRM operational channels, collected as EVTX originals and parsed with EvtxECmd into CSV for Timeline Explorer analysis.



\## Method



1\. \*\*Normalize:\*\* all EVTX files parsed with EvtxECmd → flat CSV, consistent field naming.

2\. \*\*Anchor events:\*\* interactive (Type 2) vs network (Type 3) logons separated; 4672 (special privileges) used as the foothold marker.

3\. \*\*Sequence:\*\* events ordered per-host, then cross-host, pivoting on source workstation and account fields.

4\. \*\*Dwell assessment:\*\* first suspicious network logon → last observed attacker-attributed activity measured against the gap before detection.



\## Key Observations



| Observation | Basis |

|---|---|

| Initial access via valid account, no brute-force precursor | 4624 Type 3 successes with no matching 4625 failure cluster |

| Privileged account re-used for lateral hops | Same account with 4672 privileges authenticating across three hosts within 11 minutes |

| Movement consistent with admin-share propagation | 4688 command-line sequence on targets preceded by Type 3 logon from the same source |

| Dwell time prior to detection: \~2 days | Anchor-event span vs first SOC-visible anomaly |



\## Assessment



| Dimension | Rating |

|---|---|

| Lateral movement confirmed | High — logon correlation and process creation sequence agree |

| Account attribution | Medium — credential sharing between service use and interactive use limits certainty |



\## Lessons



\- \*\*Logon type is the story's grammar.\*\* The Type 2/3 split alone eliminates most innocent noise before any timeline is built.

\- \*\*Brute-force absence is a finding, not a gap\*\* — successful use of a valid account shifts the priority to credential-hygiene and MFA follow-up.

\- \*\*Dwell time measurement needs an agreed start definition\*\*; here defined as first attacker-attributed privileged logon, noted so the metric is reproducible.



\---

\*Tooling: EvtxECmd, Timeline Explorer. Raw EVTX set and parsed CSVs retained in working papers.\*

