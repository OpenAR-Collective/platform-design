---
id: WAX-0016
title: "Data Access Architecture, Read Layer, and Direct Query Interface"
status: Accepted
version: 2.0
area: wax
date: 2026-12-25
supersedes: none
license: CC-BY-4.0
---

# Wax Design Decision 16: Data Access Architecture, Read Layer, and Direct Query Interface

## Decision

No INSERT, UPDATE, or DELETE operations are permitted on the platform's database tables by any user, tool, or connection other than the application's own service credentials operating through the command handler path. The database is a read surface for everyone except the application itself. All read access is provided through a view layer that resolves i18n labels and decrypts PII fields, presenting a clean SQL interface to authorized callers without exposing key material or requiring awareness of the underlying encryption and translation architecture. PII decrypts only in a database session that its reader has unlocked through a reporting session from the Security Module, and every other session reads PII as blank. Ending a reporting session ends the database session that redeemed it, and at each row a view checks the reporting session only for its organization and its expiry.

## The Write Surface: Application Only

All writes enter the system through command handlers as established in [Wax Design Decision 2](WAX-0002-cqrs-model.md). A command handler receives a command, validates it against current state, calls the WSM for any required encryption operations, produces an event, and writes the event and updated authoritative state table atomically through the application's dedicated service credentials. Those credentials are never distributed outside the application process.

No user account, no module, no BI tool, no administrative utility, and no direct database connection holds INSERT, UPDATE, or DELETE privileges on any HiveAR application table. This is enforced at the PostgreSQL role level, not by convention. A direct database connection made with any credential other than the application service account is physically incapable of writing to Wax tables. This design property means the entire discussion of transparent decryption, i18n resolution, and view architecture is exclusively a read concern. There is no write surface to protect at the database query level because no write surface exists there.

## The Read Layer: Views and SECURITY DEFINER Functions

Read access is provided through a view layer built on top of the authoritative state tables and read model tables. Every entity exposed for querying has a corresponding view. The view is the public SQL interface. The underlying table is an implementation detail that is not directly accessible to any read user or tool.

PII fields in the underlying tables are stored encrypted, as established in [Wax Design Decision 14](WAX-0014-encryption-and-data-protection.md). The corresponding view column calls a decryption function that opens the value only for a database session its reader has unlocked. To unlock, a reader asks the Security Module, defined in [Wax Design Decision 15](WAX-0015-security-module.md), to open a reporting session, which takes a permission of its own that the read-only role does not hold, so access to personal data is always granted on purpose. The module checks the reader's access, records the opening as an event, and issues a one-time token. The reader's database session redeems the token, and the redemption is recorded as an event too. Redemption gives that one database session a short-lived key of its own, which the decryption function uses. A reporting session that opens personal data lasts 15 minutes by default and one hour at most. A session that has not unlocked, or whose reporting session has expired, reads every PII column as blank, and destroying a subject's key still erases that subject's data for every session, unlocked or not.

The database session's key sits in a temporary table that only the schema owner can read and that ends with the database session, so a reader can never read the key that unlocks its own session. That key unseals the organization's reader master key, which opens the organization's personal data for reading. The reporting session keeps the reader master key sealed under the session's key in an unlogged table, on disk but out of the write-ahead log, base backups, and replicas. The seal also binds the organization the reporting session was opened for, so the sealed key can never be made to open another organization's data. Each organization has a reader master key of its own, so one organization's key opens nothing of another's.

Ending a reporting session before it expires ends the database session that redeemed it, so a statement or cursor already running on that connection reads nothing more. At each row, a view checks the reporting session only for its organization and, against the clock, its expiry. Expiry therefore needs no database session to be ended. A read that is cut short, whether by an ending or by expiry, raises an error rather than returning fewer rows, although rows that a sort had already read may still be returned. Ending another login's database session takes a privilege, so the schema owner must be a superuser or a member of the PostgreSQL role pg_signal_backend.

The result is that a developer, a reporting user, or a BI tool can select a national identity number from person_view, such as the ssn column that the US Locale Module contributes, and receive the plaintext value for any row their role permits them to see, after one unlock step for the session, without any knowledge of encryption, and without any application code involvement. After the unlock, the decryption is invisible.

> **DECRYPTION FUNCTION PROPERTIES**
>
> The function accepts the ciphertext column value and the subject primary key as parameters. It opens the value only with the key that the current database session holds from its reporting session, returns blank for a session that holds none, and never returns key material to the calling user. If the subject's key has been destroyed (retention-triggered erasure per [Wax Design Decision 13](WAX-0013-event-chain-integrity-and-tamper-evidence.md)), the function returns a typed null with a metadata indicator distinguishing a destroyed-key null from a legitimately null field. Application code and BI tools can detect and handle this condition explicitly. The function is called within the view definition. The view consumer never calls the function directly. The decryption is an implementation detail of the view. Functions that run with elevated privileges do so only for the specific operations they perform. They do not grant the calling user any other elevated access.

## i18n Label Resolution in Views

Reference value fields in the underlying tables store UUID surrogate keys as established in [Wax Design Decision 11](WAX-0011-internationalization-architecture-and-reference-value-system.md). The corresponding view column calls a locale-resolution SECURITY DEFINER function that joins through the i18n translation tables and returns the translated label for the calling user's configured locale. The user's locale is derived from their user profile row in core.user, which the function reads using the session's authenticated user identifier. No session variable setup is required.

The locale resolution follows the three-level fallback chain established in Wax Design Decision 11: the user's configured locale first, the installation's system default second, and the installation's base locale third. A developer writing SELECT status_label FROM debt_view receives the correctly translated status label for their locale without any awareness of the i18n architecture. The translation is invisible.

The view for a given entity composes multiple SECURITY DEFINER function calls: one per PII field for decryption, one per reference value field for i18n label resolution. The view definition is generated automatically based on the entity's registered field schema. Module authors and UDT definitions supply the field metadata. The view generator produces the corresponding view definition. Developers never write view definitions that call decryption or translation functions manually.

## Money Display Columns

A database shows a stored amount at the scale of its column, which is not necessarily the standard number of fraction digits of the currency. For each monetary value in an entity, as defined in [Wax Design Decision 34](WAX-0034-monetary-values-and-currency.md), the view generator emits a display column beside the exact amount. The display column rounds the amount to the currency's standard digits and writes it as text, as in "1500.00", and it stores nothing. The exact amount stays in its own column for calculation, so a reporting tool that sums amounts uses the exact column and a tool that shows an amount uses the display column. Symbol, grouping, and decimal mark depend on the viewer's locale and are not part of the display column.

## Row-Level Security as the Authorization Boundary

The decryption function handles the column-level concern: decrypting a field value for a session its reader has unlocked. Row-level security handles the row-level concern: determining which records a given principal is permitted to see at all. The two mechanisms are complementary and independent.

RLS policies on the underlying tables and views enforce that a principal only sees rows within their authorized scope: their organization, their assigned debts, their permitted debt types. The decryption function fires only for rows that RLS has already permitted. A principal cannot retrieve the decrypted national identity number for a record they are not authorized to see, because RLS prevents the record from appearing in their result set before the decryption function is ever called.

This provides defense in depth. A bug in the application layer that incorrectly grants a user access to a record they should not see would still need to pass through RLS before that record appears in any query result. RLS is enforced by the database, not by the application, and cannot be bypassed by any query the principal submits directly to the database.

One side channel is accepted for v1 and documented here. A reader's query plan, as EXPLAIN ANALYZE reports it for a query on a view, shows how many rows the view's organization filter removed. That tells the reader something of another organization's row counts, whether a key exists in another organization when the plan uses an index lookup, and, through range conditions on an indexed column, something of the values another organization holds. The views do not hide plan output in v1, and the channel is to be revisited with the work on the views' performance.

## WSM Table Isolation

The WSM's key store, the key audit log, and the checkpoint token table are owned exclusively by the WSM's dedicated database credential. No other role, including the application service account, holds any privilege on these tables. The application service account interacts with these tables only through the WSM's published interface, which calls into the WSM process rather than executing SQL directly.

This means a direct database connection made with any credential, including the application service account, cannot read, write, or modify WSM internal tables. The isolation is absolute and enforced entirely at the PostgreSQL privilege level.

## Read Model Tables and Projection Workers

Read model tables are populated by projection workers that subscribe to the event stream. A projection worker receives an event, extracts the relevant field values, and writes a denormalized read model row optimized for a specific query pattern. PII fields written to read model tables are encrypted by the projection worker through the WSM interface before the row is committed. The read model table therefore also stores ciphertext for PII fields. The corresponding read model view applies the same SECURITY DEFINER decryption pattern as the authoritative entity views. From the query consumer's perspective, querying a read model view and querying an entity view are identical experiences.

## UDT-Generated Views

When an agency creates a user-defined table, the view generator produces a corresponding UDT view. For UDT fields marked as PII at definition time, the generated view includes the decryption call, which opens values only in an unlocked session. For UDT fields backed by reference values, the generated view includes the appropriate i18n label resolution call. The UDT view presents the same transparent query interface as all other entity views. If the PII classification of a UDT field is changed after data has been written, the view must be regenerated and existing ciphertext must be migrated. This is a break-glass-level operation requiring administrative authorization.

## BI Tools, Reporting Tools, and Direct SQL Access

A BI tool, a reporting tool, or any direct SQL client connecting to the platform's database with valid read credentials can query the view layer and receive translated data using standard SQL, with PII decrypted once the session is unlocked. The one step beyond a valid database connection is a reporting session: the reader opens one, and the tool's database session redeems it. The reporting session is the one mechanism that ties a reader to an organization. A database session that holds no live reporting session sees no rows at all, and one that holds a live session sees only that session's organization, so no tool needs a database login of its own for each organization. A tool that reads only data that is not personal opens a reporting session of a second kind, which lasts longer and opens no personal data. The tool does not need to know about encryption, i18n, or the WSM. It connects, authenticates, unlocks, queries views, and receives clean data. A tool that holds its connection open, such as a business intelligence tool under [Wax Design Decision 32](WAX-0032-reporting-and-business-intelligence.md), must expect the server to close it when its reporting session is ended.

The authenticated database credential determines which views the tool can access, and the reporting session its database session holds determines the organization whose rows RLS permits within them. A reporting user with a narrow role sees only the records within their assigned scope, with all labels translated and PII decrypted in an unlocked session. A supervisor role sees a broader scope. An administrative reporting role may see the full organization scope. The authorization model is the same for direct SQL clients as for the API: roles, organization scope, and RLS, all enforced by the database.

Direct SQL clients cannot write to any table. They cannot access WSM internal tables. They cannot bypass RLS. They read PII only in a session they have unlocked, and only in rows RLS permits. Their access is read-only, scoped by their role, and transparent with respect to the underlying encryption and i18n architecture.

## What This Means for the Audit Trail

The core.event table and the key audit log are not exposed through the standard view layer for general querying. Direct access to the event store is restricted to the compliance audit query interface described in [Wax Design Decision 2](WAX-0002-cqrs-model.md), which is exposed through a specific API endpoint available only to roles granted audit access. This preserves the integrity of the audit trail: a reporting user cannot inadvertently modify their perception of the event history by querying it through a BI tool, because the event tables are not in their accessible schema.

A designated compliance auditor role may be granted read access to the event store view, which presents the event payload with PII fields decrypted through the same mechanism, in a session the auditor has unlocked. The event hash and prior_event_hash fields are always returned in their raw form, allowing an auditor to independently verify the hash chain without relying on the application's verification tooling. The auditor's view reads the event store one organization at a time, in that organization's scope and under the same row-level policies as every other reader, as [Wax Design Decision 18](WAX-0018-access-control.md) requires of all work that spans organizations. An auditor of several organizations reads each in turn, and nothing shows every organization's events at once.

## Implementation Phasing

**Wax v1 (MVP):** Application-only write surface (all writes through command handlers). Basic database views for common read patterns. No SECURITY DEFINER functions (no PII encryption to decrypt). No RLS enforcement. BI tool access guidance deferred.

**Wax v2:** Reporting sessions that unlock PII decryption in the views, and SECURITY DEFINER functions for i18n label resolution. RLS policies reaching the views, beside those that Wax Design Decision 18 puts on the event store and the tables in v1. BI tool connection guidance.

**Wax v3+:** UDT-generated views. Full read layer with all security boundaries enforced at the database level.

**Breaking change risk: LOW.** Views and functions are additive. The write-surface discipline (all writes through commands) must be in place from v1.

## Implications For Contributors

Module authors must not grant INSERT, UPDATE, or DELETE privileges on module-owned tables to any role other than the application service account. All writes to module tables go through the command handler path.

Every entity or read model that module authors expose for querying must have a corresponding view. Direct table access for read users is not permitted. The view is the public SQL contract.

Module authors must register PII fields in the field registry so the view generator can produce the correct decryption calls. A PII field exposed through a view other than through the decryption call is a data exposure defect.

Module authors must register reference value fields in the field registry so the view generator can produce the correct i18n label resolution calls. A reference value UUID exposed directly in a view without resolution is a usability defect.

Module authors must register monetary fields with the money kind in the field registry so the view generator can produce the display column beside each amount. An amount exposed through a view without its display column is a usability defect.

SECURITY DEFINER functions are owned and maintained by Wax. Module authors do not write SECURITY DEFINER functions. They declare their field types through the module contract and the view generator handles the rest.

The view generator is a Wax component. Module authors trigger view regeneration through the module installation and update lifecycle, not by writing SQL directly.
