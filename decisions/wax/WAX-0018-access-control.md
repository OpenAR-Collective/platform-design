---
id: WAX-0018
title: "Access Control"
status: Accepted
version: 2.0
area: wax
date: 2026-12-27
supersedes: none
license: CC-BY-4.0
---

# Wax Design Decision 18: Access Control

## Decision

Wax ships with a complete, non-bypassable role-based access control model. Roles are assigned to principals. Principals include human users and API service accounts, treated identically by the permission evaluation path. Row-level security is enforced at the PostgreSQL database layer as the primary access boundary. API service accounts may be scoped to a specific subset of endpoints in addition to their role permissions. Each organization's data is held apart in the database: the event store and every organization-scoped table carry row-level policies, no login bypasses them, and work that spans organizations acts in one organization's scope at a time. Permissions are granular, the roles that Wax and HiveAR ship are suggested settings by position, and an agency may make roles of its own or change the shipped ones. No shipped role holds every permission: the administrator runs the system and its users, and does not thereby see everything in it. Nobody changes their own access except by self-approval, which is allowed where the agency's setting permits it and is always audited, and an agency that has lost an access can recover it with two codes held by two people. Viewing tasks takes a permission of its own, which the read-only role holds.

## Role-Based Access Control

Permissions are defined at the resource and operation level within a specific organization scope. Roles are defined per organization and are user-configurable items subject to the version control model from [Wax Design Decision 21](WAX-0021-configuration-management-and-environment-lifecycle.md). A role might grant the ability to change one kind of record and only to read others, and an administrator role grants configuration access. Role definitions are configuration, not code. As a general rule, permissions are granular, so that an agency can give one without another. A shipped role is a suggested setting for a position, which an agency may change, so what this or any other decision says a shipped role holds is what it holds as shipped.

Every command has a permission. A module declares the permissions for its commands in its manifest, and Wax declares the permissions for its own commands in the same way, so the framework's commands are checked exactly as a module's are. Wax names its own permissions core.resource.operation: the resource is a plural snake_case noun for what the framework holds, and the operation is read for queries, change for day-to-day writes, administer for administration, or a verb of its own, such as create or destroy, where one operation stands apart from the rest of its resource, as in core.tasks.change, core.users.administer, and core.organizations.create. The API serves the framework's commands behind those checks, as [Shared Design Decision 3](../shared/SHARED-0003-api-surface.md) describes. Wax ships three roles: administrator, manager, and read-only. A role that belongs to a domain comes from the domain layer: the collector role, for example, is a collections concept, and HiveAR supplies it.

Every organization receives these three roles when it is created.

A permission's declaration marks whether it is administrative, whether it is reserved, and whether it acts on the whole installation rather than on one organization. A reserved permission is one that running the system does not require and that an agency gives deliberately, such as a domain layer's permission to see financials, and Wax reserves its own permissions over legal holds and erasure. The administrator holds the administrative permissions over settings, users, and roles that are not reserved, and none that acts on the whole installation. It holds no permission over a domain's records unless the agency gives it one.

The manager does the organization's day-to-day work and none of its administration. In v1 it holds every permission that is marked neither administrative nor reserved, a module's included, so it holds none over reference values, user-defined table and window definitions, legal holds, batch runs, or document destruction. The read-only role holds every permission that only reads and is not reserved, except those withheld from it. Wax withholds core.document_content.read, so a user with only that role does not fetch a document's content, as [Wax Design Decision 30](WAX-0030-document-storage.md) describes. Viewing tasks takes a permission of its own, core.tasks.read, apart from core.tasks.change, and the read-only role holds it. [Wax Design Decision 29](WAX-0029-tasking.md) makes a task attachment a reference, so this is also the read permission that Wax Design Decision 30 takes for a task that references a document. Permissions that act on the whole installation, such as creating organizations, belong to a fourth role that Wax ships, the installation administrator, which exists only in the installation's first organization, and no organization's administrator role holds them. Installation setup gives the first user both the administrator role and the installation administrator role, as [Wax Design Decision 19](WAX-0019-organizational-model.md) describes. An organization created after setup names its first administrator as it is created, as installation setup names the first user, so no organization begins without someone who can administer it.

Reserved permissions belong to roles that a domain layer ships or that an agency makes. Creating an organization, the first one at installation setup or a later one, names who will hold each such role, and one person may be named for all of them. An organization therefore never begins without somebody who can approve.

A record type is shown in a reporting view only to a user who holds the read permission that its module declares. A type whose module declares none, like a document that nothing references, is read only by a holder of the reserved permission core.undeclared_records.read. The administrator role does not hold it, since what it opens can be anything.

## Giving, Approving, and Recovering Access

A person who assigns roles could otherwise assign any role to themselves, which would make the limits of the administrator role a matter of trust. Two rules close that path. Nobody changes their own access, and a permission whose declaration asks for approval, as the financial permissions of HiveAR do, is given only when a person who already holds it approves.

An agency can be a single person, so self-approval is an allowed path. It is a setting: it is on by itself while only one person holds the access in question, and turning it on in a larger agency needs a second person's approval. Every self-approval asks for a reason and is recorded as one, so that an audit finds them all. This applies to access. The break-glass process of [Wax Design Decision 13](WAX-0013-event-chain-integrity-and-tamper-evidence.md) keeps its requirement of two people, with a 24-hour wait in place of the second person in an agency of one.

An agency must also survive the loss of the only person who holds an access. Installation setup creates a recovery kit of two sealed codes, which the agency gives to two different people, who need not be users: an agency of one might choose an attorney and a relative. Neither code does anything alone. Together they give a named person the access that is missing, the use is recorded with who was given what, and every user is told. The kit's instructions also cover unlocking the key service of [Wax Design Decision 14](WAX-0014-encryption-and-data-protection.md), because an agency that recovers its access and not its keys still cannot read its encrypted data. Wax keeps no copy of the codes and offers no other way in, since any other way would be a back door. An agency that loses both the codes and every holder of an access has lost that access.

A signed-in person changes their own locale, time zone, and password, and switches their session to another organization they may work in, through routes of their own. Those routes act only on the caller's own account and session, so a person needs no user administration permission to keep their own settings.

## API Service Account Scoping

Service accounts are principals in the RBAC model and hold roles like any other principal. Each service account may additionally be scoped to a specific subset of API endpoints from the published API catalog. A payment processor integration cannot close debts or modify reference values, even if its assigned role would otherwise permit those operations, if those endpoints are excluded from its endpoint scope. Agency administrators create and manage service accounts through a dedicated administration dashboard. Authentication method is configurable per service account, with supported methods including shared secret and OAuth 2.0 client credentials.

## Row-Level Security

PostgreSQL row-level security is enforced at the database layer on the event store and on every table that holds an organization's data. Application-layer authorization checks are a second line of defense. A session acts in one organization's scope, and the policies limit it to that organization's rows. Every event carries the organization its aggregate belongs to, as [Wax Design Decision 1](WAX-0001-enriched-event-sourcing.md) defines, so the event store is held apart in the same way as the tables.

Work that spans organizations, such as processing the event stream, scheduled work, erasure, chain verification, hash checkpoints, and the compliance auditor's view of the event store, acts in one organization's scope at a time, working through the organizations in turn, and never reads or writes several organizations' data in one scope. No login holds a right to bypass the policies, including the logins the platform uses for its own system work, and no such work reads around them by running as the owner of the tables. The one exception is work that comes before any organization is known, such as sign-in: it reaches what it needs through narrow functions that run with the owner's rights, each returning only what its caller needs. RLS is a design-time architectural decision because it affects how every query in the platform is written and how every module author must structure data access.

## Implementation Phasing

**Wax v1 (MVP):** Basic RBAC with the roles Wax ships, Administrator, Manager, and Read-Only in every organization and Installation Administrator in the first, and permissions that Wax declares for its own commands as modules declare theirs. The reserved mark. The rule that nobody changes their own access, approval of a permission that asks for it, self-approval as an audited setting, and the recovery kit of two codes, each in a simple form. The kit covers unlocking the key service once Wax v2 brings one. HiveAR adds roles of its own. Simple permission checks in API endpoints. Row-level policies on the event store and on every organization-scoped table, as the Row-Level Security section describes. The RBAC tables (user-to-role assignments, permission definitions, role hierarchy) come under those policies from day one.

**Wax v2:** API service account scoping. Per-organization role assignments for multi-org deployments.

**Wax v3+:** Field-level security (PII visibility by role). Dynamic permission sets.

**Breaking change risk: MEDIUM.** If v1 uses a simplistic permission model (a single is_admin flag), retrofitting proper RBAC touches every authorization check. Ship the role and permission tables in v1.

## Implications For Contributors

All database queries in Wax and in modules must be written with awareness of the RLS model. A query that does not correctly participate in the session context will fail in production.

Module authors who expose new API endpoints must register those endpoints in the published API catalog so they can be included in or excluded from service account endpoint scopes.

Module authors declare a permission for every command their module offers, in the module's manifest. A command with no declared permission is refused. A module marks each permission that administers rather than does day-to-day work, and marks as reserved each one that running the system does not require and an agency should give deliberately, since the manager holds every module permission that is marked neither way.

Module authors also declare a read permission for their module's aggregates, since [Wax Design Decision 30](WAX-0030-document-storage.md) requires it of anyone who reads a document that those aggregates reference.

Module authors keep their permissions granular, so that an agency's roles can give one without another.
