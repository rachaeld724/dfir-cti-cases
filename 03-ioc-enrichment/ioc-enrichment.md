# IOC Enrichment

I enriched three IOC types (a file hash, an IP and a domain) across multiple sources, then rated each verdict's confidence.

| IOC | Type | Sources | Verdict | Confidence |
|---|---|---|---|---|
| `275a021bbfb6489e54d471899f7db9d1663fc695ec2fe2a2c4538aabf651fd0f` | SHA-256 | VirusTotal: 65/67 detections, known distributor (OffSec/Kali), in NSRL, 3 YARA matches, first submitted 2006-05-22 | **Benign:** the EICAR antivirus test file | High |
| `136.147.231.94` | IP | AlienVault OTX: 0 pulses. Reverse DNS `mta.email.crowdstreet.com` matches the email's `Received` header. VirusTotal ASN owner: Salesforce/ExactTarget | Legitimate sending infrastructure | High (corroborated) |
| `crowdstreet.com` | Domain | WHOIS (created 2008), VirusTotal 0/92, urlscan.io | Legitimate | High |

## Lessons

- **Detection count isn't the verdict.** The EICAR hash scores 65/67 on purpose: it's a harmless test file built to trigger antivirus. Distributor info, NSRL and the vendors' labels are what show it's benign.
- **"No classification" isn't "clean."** On urlscan.io it means nobody has reviewed the page yet.
- **Corroborate across independent sources.** A reverse DNS name that matches the email header is stronger evidence than any single reputation score.
- I search hashes and URLs instead of uploading files. Anything uploaded to a public sandbox can be seen by others.
