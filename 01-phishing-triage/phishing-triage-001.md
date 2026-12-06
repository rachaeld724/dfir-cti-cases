\# Phishing Triage 001: Crowd Street webinar email



\*\*Status:\*\* Live triage — real email from my own mailbox, analysed on receipt. This is not a training scenario.



\*\*Source:\*\* a real email from my own spam folder, analysed from the raw message (Gmail → Show original).



\*\*Subject:\*\* "REMINDER - Hamilton Lane Private Infrastructure Fund | Exclusive Webinar for Crowd Street Members"



\*\*From:\*\* `ir@email.crowdstreet.com`



\*\*Received:\*\* 2026-11-30, 11:15 ET



\## Findings



| Finding | What it proves |

|---|---|

| SPF \*\*pass\*\* (136.147.231.94) | The sending server is authorized to send for the domain |

| DKIM \*\*pass\*\*, `email.crowdstreet.com` (plus a Salesforce signature) | The message wasn't altered in transit |

| DMARC \*\*pass\*\*, `p=REJECT` | The domain vouches for the message and rejects failures |

| From / Reply-To / Return-Path all align to `crowdstreet.com` | No impersonation at the organizational-domain level |

| WHOIS created 2008-09-29 | A long-established domain, not a freshly registered phishing domain |

| VirusTotal 0/92 | No vendor flags the domain |

| urlscan.io: `crowdstreet.com`, Amazon AS16509, "No classification" | Not reviewed. That's not the same as clean, so I used it as context only |

| `X-SFMC-Stack`, `Feedback-ID ... sfmktgcld` | Sent through Salesforce Marketing Cloud, consistent with legitimate bulk marketing |

| `Content-Type: multipart/alternative` | Plain-text and HTML versions only, no attachment |

| User relationship | I'm a registered Crowd Street member, so the email was solicited |



\## Method Notes



\- \*\*Alignment is checked at the organizational domain.\*\* `email.crowdstreet.com` and `crowdstreet.com` are different subdomains, and that's normal for bulk mail. What matters is that they share the organizational domain.

\- \*\*Sending IP vs hosting IP:\*\* the mail came from Salesforce's sending infrastructure, while the website is hosted on AWS. The two are expected to differ.

\- \*\*Links:\*\* I checked them by searching urlscan and scanning a clean URL. I never submitted my personal `click.` tracking links, because those can identify me.

\- \*\*Content-Type:\*\* read from the top-level header, above the first blank line, not from the MIME parts further down.



\## Verdict



| | |

|---|---|

| \*\*Verdict\*\* | Legitimate, solicited marketing |

| \*\*Confidence\*\* | High: several independent signals agree |

| \*\*Action\*\* | No security action needed. Unsubscribe through the verified `List-Unsubscribe` header if wanted |

