# secure-pbac

### Policy-Based Authorization & Organizational Governance for TypeScript

**Designing a more complete authorization model for modern Node.js applications.**

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)
[![Language: TypeScript](https://img.shields.io/badge/Language-TypeScript-blue.svg)](https://www.typescriptlang.org/)

`secure-pbac` is an open-source project exploring a framework-independent authorization and organizational governance platform for TypeScript and Node.js.

It aims to bring together Role-Based Access Control (RBAC), Claim-Based Authorization, Policy-Based Authorization (PBAC), resource-level permissions, and corporate hierarchical governance in one extensible architecture.

**We are currently seeking feedback from experienced developers and authorization specialists before committing to full-scale implementation.**

---

## Why secure-pbac?

Many applications need more than simple role checks.

Consider a corporate application with:

- A General Administrator responsible for the entire organization.
- Department Administrators responsible for individual departments.
- Managers responsible for assigned resources.
- Resource owners with defined personal access.
- Administrative appointments and authority transitions that must be recorded.

A Department Administrator should not automatically have authority over every department. A Manager should not be able to modify resources belonging to another Manager. Administrative responsibilities should be explicitly assigned, scoped, and auditable.

These requirements become difficult to maintain when authorization rules are scattered throughout application controllers, middleware, and business logic.

`secure-pbac` aims to provide a consistent authorization and governance foundation for these applications.

## Proposed capabilities

The following capabilities describe the architectural direction. They are not a claim that every feature is already implemented.

### 1. Role-Based Authorization (RBAC)

Define organizational and application roles, including:

- DefaultAdmin
- ActingAdmin
- GeneralAdmin
- DepartmentAdmin
- Manager
- Supervisor (planned extension)

Roles represent positions and authority categories. They do not automatically grant unrestricted access.

### 2. Claim-Based Authorization

Use claims to represent permissions, responsibilities, and authorization attributes.

The proposed model supports:

- Claim types and values.
- Exact claim matching.
- Claim-type-only requirements.
- Multiple accepted values.
- Runtime registration of permitted claims.
- Application-specific claim extensions.

### 3. Policy-Based Authorization (PBAC)

Compose authorization rules from reusable policies and requirements.

The intended policy model supports:

- ALL requirements.
- ANY requirements.
- NOT requirements.
- Nested policy references.
- Custom application-defined requirements.

The goal is explicit, predictable policy evaluation rather than scattered conditional authorization logic.

### 4. Resource-Level Authorization

Support authorization based on resource context, including:

- Resource ownership.
- Assigned resource managers.
- Departmental scope.
- Custom operations.
- Administrative overrides within permitted boundaries.

The application retains ownership of its business data. `secure-pbac` evaluates authorization using the resource context supplied by the application.

### 5. Organizational Governance

Model administrative authority as a controlled organizational structure.

The proposed hierarchy is:

```text
DefaultAdmin
    |
ActingAdmin
    |
GeneralAdmin
    |
DepartmentAdmin
    |
Manager
    |
Supervisor (future)
```

The hierarchy represents appointment and governance relationships, not unrestricted automatic permission inheritance.

### 6. Administrative History

Provide a protected history of important administrative events:

- Appointments and resignations.
- Role and responsibility changes.
- Department creation and retirement.
- Manager assignments.
- Privileged administrative modifications.
- Administrative decisions.

The target design is append-only, with appropriate integrity and deployment protections.

---

## Architecture principles

The proposed architecture follows these principles:

| Principle | Direction |
|---|---|
| Framework independent | No mandatory NestJS, Express, or Fastify dependency |
| Database independent | Persistence implemented through separate providers |
| Authentication independent | External identity providers supply authenticated identity context |
| Explicit authorization | No implicit permission grants |
| Deny by default | Missing or invalid authorization context does not grant access |
| Stable identifiers | Resource ownership and management use stable IDs |
| Extensible | Custom claims, policies, operations, and requirements |
| Auditable | Administrative changes have protected history |

## Proposed package ecosystem

The initial package family is planned as:

| Package | Purpose |
|---|---|
| `@dreamzit/authz` | Core authorization and governance |
| `@dreamzit/authz-memory` | In-memory provider |
| `@dreamzit/authz-sqlite` | SQLite persistence |
| `@dreamzit/authz-postgres` | PostgreSQL persistence |
| `@dreamzit/authz-express` | Express integration |
| `@dreamzit/authz-nestjs` | NestJS integration |

Potential authentication-provider translators may be developed separately for Auth0, Microsoft Entra, and Keycloak.

These are proposed package names and boundaries, not a declaration that all packages are currently available.

## Relationship with existing implementations

The project originates from an existing C# PBAC implementation used in real-world .NET applications.

A TypeScript implementation was subsequently developed as a reference port.

We are now treating both implementations as bounded references and reconsidering the architecture independently.

The objective is not to reproduce the original implementation line by line. It is to preserve valuable business rules while developing a cleaner, more extensible, and more maintainable authorization platform.

## Current development status

**Early-stage architectural proposal.**

We are currently:

- Reviewing the domain model and authorization semantics.
- Defining the organizational governance architecture.
- Evaluating the relationship between roles, claims, policies, and resource permissions.
- Identifying security invariants and testing requirements.
- Seeking feedback from experienced developers.

The proposed architecture should not yet be considered a production-ready authorization framework.

We welcome critical feedback before implementation expands.

---

## Community participation

We are particularly interested in feedback from developers working with:

- TypeScript and Node.js.
- CASL.
- Apache Casbin.
- Open Policy Agent (OPA).
- OpenFGA.
- Enterprise authorization systems.
- Identity and access management.
- Multi-tenant and organizational access control.

### Questions we would like to discuss

1. Does this proposed combination of PBAC, resource authorization, and organizational governance solve a meaningful problem?
2. Is the separation between authorization and organizational governance technically sound?
3. What important security risks or architectural weaknesses should be addressed?
4. How does this proposal compare with existing authorization frameworks?
5. Would you be interested in reviewing the architecture or contributing?

Please use GitHub Discussions and Issues to share your ideas.

**Constructive criticism is especially welcome.**

---

## Contributing

We welcome developers interested in helping shape the architecture and implementation.

At this early stage, architecture reviews, design discussions, security feedback, and constructive criticism are particularly valuable.

Before submitting substantial implementation changes, please open a discussion so we can agree on the relevant architectural direction.

---

## License

MIT License. See [LICENSE](LICENSE).

---

**Repository:** https://github.com/DreamzIt02/secure-pbac

**Maintained by:** DreamzIt02
