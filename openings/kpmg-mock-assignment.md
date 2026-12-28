# KPMG Mock Assignment

## Questions and Assumptions

1. What's the IT architecture of the professional services firm? Is user authentication already cloud-based? I'll assume it is.

1. "The vendor says the tool can respect SharePoint permissions, but the project team hasn’t tested that claim."

    How long would it take the project team to test that claim? Is this a matter for my final recommendation or can it be a precondition?

## Prioritized risks

### Compromised anonymity of questioner

### Use by unauthorized user / Information leakage

- Improperly configured SharePoint permissions result in users accessing **Restricted** documents.

### Opening of attack vector (via prompt injection)

### Contamination of information sources
  (Not sure what the professional jargon for this is)

## Controls

### Systems

- All security updates applied; all vulnerabilities patched (special attention to SharePoint)

- All OS hardening applied according to organizational security policies

- All SharePoint permissions configured according to policy; no individual permissions configured.

- Users access tool using OIDC federated identities.

- Access to connector limited to this tool. Access to this tool limited to employees in firm's tenant.

- No write access permitted to production tool code. If modifications must be made to the tool, all code must be written only to a development version, which may only be written to production after code review (by the firm? by the vendor?).

- Write inputs to production tool (that is, search and question text strings) must be validated to prevent code injection attacks.

- Tool connector accesses SharePoint using federated workload identity dedicated to firm's tenant

- Connector scoped to access only folders containing Confidential documents

### Policies

- Vendor must have relevant security certifications and be in compliance. All vendor's systems must have all security patches applied.

- Request review of vendor's most recent security audit; note any unaddressed gaps

- Tool must obscure any PII from search requests. Any PII in search logs must not be made available to any humans except under such circumstances as approved by Legal. (Admission of criminal behavior? Imminent threat? etc.)