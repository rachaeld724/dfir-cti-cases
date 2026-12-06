# BEC Response Checklist v1

A first-response checklist for business email compromise (BEC), tested on a simulated case (below).

## Checklist

1. **Mailbox rules:** look for external forwarding; rules that hide, delete or move payment or security emails; mailbox-level forwarding and delegated access; OAuth app consents. Preserve the rules as evidence before deleting them.
2. **Sign-in logs:** look for unusual locations, IPs or devices; impossible travel; repeated failures; MFA bypassed, changed or unexpectedly approved.
3. **Payment request:** verify out-of-band at a phone number already on file, never one in the email. Check for changed bank details, urgency, unusual amounts and new recipients. If money was sent, call the bank immediately to try to recall it.
4. **Notify:** SOC; Finance/AP and the manager; the bank and IR; the vendor or client involved; Legal/Privacy.
5. **Containment and scope:** reset the password; revoke sessions and tokens; remove unrecognized MFA methods; preserve, then remove, malicious rules and apps; search Sent Items and run a message trace, and warn every recipient.

**Microsoft 365 data sources:** Entra ID sign-in logs, inbox rules, Unified Audit Log (Purview), MFA methods and OAuth app consents, message trace.

## Case NB-BEC-001 (simulated)

**Scenario:** an accounts payable analyst received a bank-change request from a real vendor contact (Harbor Logistics) ahead of an $84,200 invoice payment. SPF, DKIM and DMARC all **passed**.

**Key insight:** DMARC passing on the vendor's *real* domain means this isn't spoofing. The most likely explanation is that **the vendor's own mailbox was compromised**. Email authentication proves which domain sent a message, not who was typing.

**Actions taken:**

- Held the payment.
- Called the vendor at the number on file, not by replying, because if the mailbox is compromised, the attacker answers the email. Gave their security team the sender, time and subject, and asked them not to confirm any changes by email.
- Scoped our side:
  - who else received mail from that sender;
  - other targets in Finance;
  - anyone who replied or acted;
  - the **vendor master file**, checked for bank details already changed.
- Logged the new bank account number as an IOC.
- Quarantined new mail from the vendor's domain until they confirmed they were clean.

**Outcome:** no payment was made. The compromise was on the vendor's side, and this checklist came out of the case.
