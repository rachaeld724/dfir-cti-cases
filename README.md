\# DFIR \& CTI Case Files



Digital forensics, incident response and threat intelligence casework, performed on my own workstation. Cases are built on public evidentiary datasets (credited in each case file) and live captures from my own systems; all tool runs, commands, hashes and outputs are from my actual analyses.



\## Case Ledger



| Case # | Matter | Activities | Toolkit |

|---|---|---|---|

| PT-001 | Phishing triage — unsolicited bulk-mail campaign | Header analysis, SPF/DKIM/DMARC alignment, reputation corroboration, disposition | Gmail raw source, VirusTotal, urlscan.io, WHOIS |

| NB-BEC-001 | Vendor email compromise — payment verification | BEC triage, out-of-band verification, M365 scoping, vendor notification | M365 log sources, OOB callback procedure |

| EN-001 | IOC enrichment — corroborated attribution of sending infrastructure | Hash/IP/domain enrichment, confidence rating | VirusTotal, AlienVault OTX, urlscan.io |

| EV-001 | Evidence acquisition \& memory capture | Chain of custody, imaging, verification hashing, triage collections | FTK Imager, KAPE, Eric Zimmerman tools, Volatility 3 |

| TRI-2026-0417 | Email exfiltration investigation (M57 corpus) | Disk forensics, display-name spoofing analysis, infrastructure pivot, reporting | Autopsy, FTK Imager, KAPE/RECmd, Maltego |

| LM-001 | Lateral movement timeline reconstruction | Windows event log analysis, dwell-time assessment | EvtxECmd, Timeline Explorer |

| DT-001 | Credential-access detection engineering (T1003.001) | Sysmon telemetry, positive-control testing, rule tuning | Sysmon, Splunk |

| FT-001 | Threat-feed false-positive reduction (FireHOL Level 1) | Feed evaluation, CIDR logic, before/after validation | MISP, PowerShell |

| TI-001 | Threat intelligence products | ATT\&CK mapping, Diamond Model profiling, executive briefing | MITRE ATT\&CK, HIBP, CISA/Mandiant reporting |



Related: \[ti-ops](https://github.com/rachaeld724/ti-ops) — my MISP-to-SIEM IOC pipeline in Python.



\## Working Standard



Every case is documented to the same standard:



\- Evidence hashed and verified at acquisition (hashes recorded in the chain-of-custody record)

\- Findings separated from interpretation, each with a stated confidence

\- Confidence ratings: \*\*High\*\* (multiple independent sources agree) / \*\*Medium\*\* (evidence points one way, gaps exist) / \*\*Low\*\* (sparse or conflicting evidence)

\- Confidence and severity rated separately — how sure I am vs. how bad it is

\- Public datasets credited in the relevant case files



\## Contact



Questions on methodology: rachaeld724@gmail.com

