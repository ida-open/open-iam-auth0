# Open IAM Auth0 Adapter

**Language:** [Deutsch](README.de.md)

## What is Open IAM Auth0 Adapter?

The Open IAM Auth0 Adapter is intended to become an independently publishable
library for provisioning identities, groups, and roles in Auth0 via the
Management API v2 (REST). Open IAM defines the desired state, approvals,
adoption, and verification; the adapter is intended to implement the public
`ProvisioningTarget` target contract without its own runtime or database and
without changes to the Open IAM core. Authentication, MFA, and single sign-on
remain Auth0's responsibility and are outside this adapter's scope.

## What can I do today?

Rules for this section: honest current state — what **now** works, not what
is planned. No success claim without executable evidence.

Current status: The requirements specification is available as a draft;
adapter code, completed technical and architecture views, and ADRs are not
yet available. The following harness commands are available:

- `make help` lists the available Make targets.
- `make baseline-verify` checks the vendored baseline `v7.2.0` offline for
  integrity and completeness.
- `make environment-check` checks the declared host tools against
  `tools/harness/environment-inventory.txt`.
- `make docs-check-host` checks documentation references once `d-check` has
  been provided via `make dcheck-fetch`.

## Why Open IAM Auth0 Adapter?

Auth0 can act as an identity provider itself; provisioning from Open IAM is
independent of that role. This adapter is intended to manage identities,
groups, and roles through the Management API v2 without replicating
authentication, MFA, or single sign-on. Connections, groups, and roles that
have not been approved remain unchanged.

## Core principle

Open IAM remains authoritative for desired state, approvals, and lifecycle;
the adapter implements only the approved target specification. Managed
accounts are marked using a fixed key in `app_metadata`; `user_metadata`
remains unchanged, and a matching name alone never results in the takeover of
an account owned by others.

## What makes it trustworthy?

- **Process:** [`AGENTS.md`](AGENTS.md) (hard rules), [`harness/README.md`](harness/README.md) (source precedence, gates).
- **Contracts:** [`spec/lastenheft.md`](spec/lastenheft.md) (`LH-*` IDs with acceptance criteria); the technical and architectural views are in [`spec/specification.md`](spec/specification.md) and [`spec/architecture.md`](spec/architecture.md).
- **Gates:** `make baseline-verify` (baseline integrity), `make environment-check` (host tools), `make docs-check-host` (documentation references), and `make gates` (full run); `make help` shows the targets and their prerequisites.
- **Auditability:** Decisions in `docs/plan/adr/`, planning in `docs/plan/planning/`.
