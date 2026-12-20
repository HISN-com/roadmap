# HISN Security and Incident Governance

**Policy:** HISN Governance, Sovereignty & Ownership Policy

**Version:** 4.1

**Declared Owner:** بشار صالح الموسى

## Security Baseline

- Governance and ownership files require review before modification.
- Sensitive changes require explicit owner authorization.
- Do not store secrets, private keys, credentials or tokens in repository content.
- Keep audit evidence for sensitive changes and external dependencies.
- Use HTTPS and signed or verified commits where available.
- Treat unexplained integrity changes as security incidents.

## AI Boundary

AI assistance is limited to analysis, drafting, validation and execution within explicit authorization.

AI tools must not:

- Change owner identity or ownership records.
- Approve changes involving governance or external integration independently.
- Expose secrets or transfer data outside approved environments.
- Bypass branch protection or approval controls.
- Interpret popularity or automated analysis as authorization.

## Incident Response

1. Stop unauthorized changes.
2. Preserve logs and affected file hashes.
3. Record repository, branch, commit, actor and time.
4. Disable exposed credentials and rotate affected secrets.
5. Investigate the integrity and access scope.
6. Notify the declared owner.
7. Restore only after owner approval and verification.

## Reporting

Security findings must be reported privately to the repository owner. Do not publish credentials or personal data in an issue or public record.

## Principle

الذكاء الاصطناعي يخدم HISN، ولا يحكم HISN.

والمالك يحتفظ بالقرار النهائي:

بشار صالح الموسى
