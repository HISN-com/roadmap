# HISN Governance Baseline

**Status:** Owner-declared governance record  
**Effective scope:** HISN and, once adopted in each repository, the related SHAM DIGITAL, GEC, and KGNK.Ai projects.

## Owner and authority
- **Owner name:** بشار صالح الموسى
- **Authority basis:** Explicit owner declaration supplied in the project instructions.
- **Governance role:** Owner / highest project-level approval authority.
- This record documents the owner's declaration; it is not an independent legal or identity verification.

## Approval boundaries
1. Production deployments, security-policy changes, credential rotation, payment activation, data exports, and ownership changes require explicit owner approval.
2. No credential, payment identifier, personal phone number, recovery code, or secret may be committed to this repository.
3. Owner identity data must be minimized. Use the owner's name and role only where operationally necessary; keep contact and identity documents outside source control.
4. Each project must retain separate data stores, service identities, secrets, and access boundaries. Central governance does not imply shared unrestricted access.
5. Privileged access must use MFA, least privilege, auditable individual accounts, and time-bounded elevation where supported.
6. Security findings must be tracked with severity, evidence, remediation owner, test result, and verification date.
7. No control may be marked active until its configuration and operation have been independently verified.

## Initial security baseline
- Require protected default branches, pull-request review, and successful CI checks before merge.
- Enable secret scanning, push protection, dependency alerts, and code scanning where supported by the repository plan.
- Require MFA for repository administrators and use least-privilege tokens.
- Store runtime secrets only in an approved secret manager; never in Git history, frontend bundles, logs, or issue comments.
- Apply authentication and role-based authorization to every administrative API and sensitive operation.
- Encrypt sensitive data in transit and at rest; document key ownership, rotation, and recovery.
- Keep security audit events durable, access-controlled, time-synchronized, and tamper-evident.
- Maintain encrypted, isolated backups and perform documented restore tests.
- Test injection resistance, authorization boundaries, rate limits, tenant isolation, and incident recovery in a non-production environment.

## Current activation state
This document records governance and required controls only. It does **not** certify that any GitHub, cloud, application, database, DNS, or production security control has been enabled. Each control remains **NOT VERIFIED** until evidence is recorded.

## Change control
Changes to this baseline require an explicit owner-approved change, a reviewed commit, and a recorded verification result.
