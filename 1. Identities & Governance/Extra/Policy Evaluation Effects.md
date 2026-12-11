- **Synchronous:** `Deny`, `Modify`, `Append`, `DenyAction`, `Disabled` – evaluated during the resource request.

- **Asynchronous:** `Audit`, `AuditIfNotExists`, `DeployIfNotExists` – evaluated after the resource request.


**Exam tip:** Deny blocks deployment, Audit records non-compliance; DeployIfNotExists triggers remediation.