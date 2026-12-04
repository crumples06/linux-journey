# AWS IAM

Controls who can access AWS resources and what they can do. Source: weeks 24-25.

| Component | What it is |
|---|---|
| User | A person or application needing long-term access |
| Group | Collection of users; permissions assigned once |
| Role | Temporary, auto-rotated credentials for a trusted entity |
| Policy | JSON document defining permissions |

- Users, groups and roles are **identities**. A policy is not; it is attached to them.
- Statement parts: **Effect** (Allow/Deny), **Action** (e.g. `s3:GetObject`), **Resource**.

## Evaluation priority
1. **Explicit Deny** wins over everything.
2. **Explicit Allow**, if there is no explicit deny.
3. **Implicit (default) Deny**: identities start with no access.

## Programmatic access
- AWS SDKs (Java, Ruby, .NET, iOS, Android and others).
- IAM Query API (GET and POST). Requests are signed with an access key ID and secret access key.
