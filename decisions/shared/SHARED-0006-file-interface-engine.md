---
id: SHARED-0006
title: "File Interface Engine"
status: Accepted
version: 4.0
area: shared
date: 2026-12-29
supersedes: none
license: CC-BY-4.0
---

# Shared Design Decision 6: File Interface Engine

## Decision

Wax will include a file interface engine that supports bidirectional data exchange between the platform and external systems. The engine defines a layout definition model for file grammar, a two-phase import pipeline with staging review and approval, an exceptions queue for change import conflicts, an export engine driven by the event store and read models, and a mapping and conditional logic layer shared with the workflow engine. The engine keeps every file as it was received, tracks it from its arrival until it is finished, and checks that it arrived whole. The organization decides for each import definition whether a person approves its files or whether files that pass every check load by themselves, and it can change that choice at any time. The engine targets any registered aggregate root; it is not restricted to debt records. HiveAR registers AR-specific aggregate types, import category rules, and a mandatory balancing gate as domain contributions to this engine.

## Wax Layer: File Interface Infrastructure

The Wax layer provides the file interface engine's structural foundations: the layout definition model, import and export pipelines, mapping and conditional logic, post-record trigger mechanism, pre-approval gate hook interface, auto-approve configuration, and custom parser extension point.

Layout Definition Model

A layout definition describes the grammar of a file independent of direction. The same definition governs both inbound parsing and outbound writing. A layout definition is a tree of record type definitions. Each record type carries a discriminator rule, a role (header, detail, subtotal, or trailer), and an ordered list of field definitions. Field definitions specify position and length for fixed-width formats, or delimiter position for delimited formats, plus format masks for dates, numbers, and typed values. A field that holds money maps to a typed monetary value, so a layout supplies an amount and either a currency field or a fixed currency, and a layout used in an installation whose Region Packs name one currency supplies neither, because the default currency applies, as defined in [Wax Design Decision 34](../wax/WAX-0034-monetary-values-and-currency.md). Hardcoded values, calculated subtotals, record counters, and run-date stamps are declared as synthetic fields and resolved during the write pass. The layout engine is implemented natively in C# with no external ETL library dependency.

Agencies whose file formats cannot be expressed in the standard layout model may implement a published C# interface as a custom parser and register it through the module registry. Custom parsers bypass Collective review and are the installing agency's responsibility.

Import Pipeline: Two Phases

The import pipeline operates in two phases. In the load phase, the layout engine parses the source file and the mapping layer evaluates each parsed record against mapping rules and conditional logic, producing a queue of pending commands rather than raw source rows. For change imports, each command records the observed field value at evaluation time as a precondition. The staging area holds this command queue. Reviewers see commands expressed in domain terms: old and new values for field mutations, plain-language descriptions for domain operations.

In the approval phase, the command handler processes each pending command. For change imports, the precondition is re-evaluated immediately before execution. Commands whose preconditions are no longer satisfied route to an exceptions queue rather than executing silently on stale data. The precondition check is optimistic concurrency applied at the file interface layer: it detects that another process modified the same record while the import sat in staging, and routes the conflict for human resolution rather than applying a potentially incorrect mutation.

The Source File and the Staged Commands

Every change that an import makes is recorded in the event store like any other change and is kept as the rest of it is. The source file and the staged commands are not such changes. The staged commands are a working copy that a reviewer reads before approving the import, and they are not part of the hash chain.

The source file is kept from the first version, exactly as it was received. The import's record in the database holds the file's name, its size, its location, and its content hash, so a changed file can be recognized. In Wax v1 the bytes sit in a folder outside the database that the agency chooses for imported files, and protecting that folder is the agency's task, in line with the limits that [Wax Design Decision 14](../wax/WAX-0014-encryption-and-data-protection.md) states for v1. From Wax v2 the file is an encrypted document under [Wax Design Decision 30](../wax/WAX-0030-document-storage.md), and the files kept until then are taken in as documents with their hashes checked. It is encrypted under a key of its own, because it covers many people.

A file is kept until the agency sets a retention period for imported files, and when one is destroyed the record shows that it existed, when it was destroyed, and under which policy. An agency backs up its files together with the database. The import counts as a record that references its file, so opening the file takes the permission to read the import. When the agency has to change a file before it can be loaded, the changed version is kept as a second file beside the original, with who changed it and why, and the original is never altered.

The staged commands are cleared from the database once the import is finished, that is, when every command has been applied, skipped, or rejected. The import's own events keep the outcome of each line, and a rejected line can be read in the source file. Until then the staged values are personal data like any other and are encrypted.

Tracking a File

The engine records each file from its arrival and gives it one of these states:

> **RECEIVED**: the file has arrived and is stored.
>
> **CHECKING**: the load phase is reading and staging it.
>
> **ON HOLD**: a finding about the whole file stopped it.
>
> **WAITING FOR APPROVAL**: it passed its checks and a person has to approve it.
>
> **APPLYING**: its commands are being applied.
>
> **WAITING ON RECORDS**: everything that passed is applied, and some records are held or in the exceptions queue.
>
> **FINISHED**: every record is applied, skipped, or rejected.
>
> **WITHDRAWN**: a person withdrew it before any of it was applied.

One screen lists every file with its state, its source, its age, and its totals, and leads to its findings and its records. Each change of state is an event. Wax v2 adds the time before a file arrives: a schedule for each import definition, a grace period, a calendar of business days, a state for a file that is expected and one for a file that is late, and an order between files, so that a file waits until another one that it depends on has finished. Until then an agency watches for missing files with its own scheduling tools.

Checking a File

Every check has a stated purpose and one of three severities:

> **ERROR**: stops the file or the record that it concerns.
>
> **WARNING**: needs attention. The import definition says, for each warning, whether the file or the record waits for a person or goes ahead with the warning recorded.
>
> **NOTICE**: information for the agency, such as a file that contains addresses abroad. It never stops anything.

The engine checks every file before any record is staged for approval:

> **LAYOUT**: the file has the record types, the header, and the trailer that its layout declares, and the header's date and identifiers are what the import definition expects.
>
> **COMPLETE LAST ROW**: the last row of the file is whole. A last row that ends before its last required field, or that leaves a quoted value open, shows that the file was cut off partway, and the finding is an error that stops the file. A missing line break after a whole last row is not a finding.
>
> **TRAILER**: when the layout declares a trailer, the file ends with one. A missing trailer is an error that stops the file.
>
> **REPEATED FILE**: no earlier file of the same source has the same content hash, whatever its name. A repeated file is stopped, and withdrawn files do not count as earlier ones.

A file that is cut off exactly at the end of a row and that has no trailer passes these checks, because nothing in it is broken. A domain layer that needs to catch that case adds a check of its own.

Withdrawing a File and Running It Again

A person with the permission can withdraw a file as long as none of its commands has been applied. The file is kept, and nothing in it takes effect. After the first command has been applied, the import can no longer be withdrawn, and its remaining records are resolved one by one.

When a file was stopped because the layout, the mapping, or another setting was wrong, the agency corrects the setting and runs the same file again from the stored original. Nobody renames it, splits it, or asks for it a second time. The same holds for a held record. A command that was applied is never applied again by a second run.

Exceptions Queue

The exceptions queue holds commands from change imports whose preconditions were no longer satisfied at execution time. The reviewer can drill into exceptions by aggregate, command type, or field. Three resolution options are available: apply anyway (override the precondition check and execute the command), skip (cancel the pending command without applying it), and re-evaluate (run the mapping rules against the current state of the record to produce a new pending command if the rules still fire). Demographic field conflicts on change imports are resolved by the golden record engine rather than the exceptions queue; see the HiveAR Layer section below.

Held Records

A domain layer or a module can register a record check with an import category. The check runs in the load phase, after the mapping rules, and can hold a record by returning a reason and the resolutions it offers. A held record's command stays in staging and is not applied, while the approval of the file applies the rest. Someone with the permission resolves each held record, the resolution is recorded with who, when, and why, and a released record passes its checks again before it is applied. Holding a record is not a failure of the file: a pre-approval gate still judges the file as a whole and counts the held records in it. An import with a held record is not finished, so its staged commands for the held records remain until each is applied or rejected. Automatic approval applies the records that passed and leaves the held ones waiting.

Held records differ from the exceptions queue, which receives commands of a change import whose record changed after staging. Both appear on the same list of work for a person.

Export Engine

Two export types are defined. Delta exports are driven by the event store: the export definition specifies a target aggregate type, qualifying event types, and a date range. The engine queries the event store for events matching the criteria and produces a file of records where qualifying activity occurred within the window. Inventory exports are driven by a read model query: the export definition specifies a target aggregate type and a scope filter using the same field picker and query builder used by batch workflows, producing a full population file constrained to the declared scope.

Both export types support optional write-back events. After the output file is produced, the export engine fires configurable actions against included records through normal command handlers.

An export definition is also exposed as a workflow action type. Workflows may initiate an export run as part of their action graph, with the export definition selected as a parameter.

Mapping and Conditional Logic Engine

The mapping layer handles three constructs: field assignments, value translation tables, and conditional rules. Field assignments map source field positions or delimiter columns to target aggregate fields or command parameters. Value translation tables provide explicit input-to-output substitutions, such as client status codes to internal reason codes or external disposition values to internal closure types. Conditional rules evaluate one or more field conditions and, when met, execute actions: set a staging variable, override a field assignment, skip the record, or select an alternate command type.

The condition evaluator and action dispatch for the mapping layer are shared with the workflow engine ([Wax Design Decision 23](../wax/WAX-0023-workflow-automation-engine.md)). Contributors familiar with the workflow designer will recognize the condition and action model.

Post-Record Trigger Mechanism

Each import definition declares an optional post-record trigger. The trigger is scoped to the import definition and is distinct from triggers on any other definition for the same aggregate type. The trigger fires after a record's full command set is applied during the approval phase. Workflows attach using the standard workflow engine subscription model. Agencies with multiple import definitions for the same aggregate type configure independent triggers per definition, so downstream workflows are isolated by source.

Pre-Approval Gate hook

Wax provides a pre-approval gate hook mechanism for import definitions. A gate registered against an import definition is evaluated before the approval action becomes available to reviewers. If the gate condition is not satisfied, approval is blocked. A supervisor with appropriate RBAC privilege may override a blocked gate, but doing so requires a mandatory comment that is written to the audit record. Gate implementations are provided by domain layers and modules; Wax defines the interface and the enforcement mechanism.

Auto-Approve Configuration

Each import definition says how its files are approved:

> **REVIEWED**: a person approves every file. This is the default for a new import definition.
>
> **AUTOMATIC**: a file that passes every check is applied as soon as the load phase ends.

The organization decides when to switch, for each import definition. A user with the permission can turn automatic loading on or off at any time, before the first file or after the hundredth, and the switch is recorded with who made it and when. The platform requires no number of files first. How much a format can be trusted depends on who sends it, how often, and what is at stake, and the organization knows those things. An organization can also change the default for its new import definitions.

To help with that choice, the screen that holds the setting shows how the recent files of the import definition went: which ones loaded cleanly, which ones stopped and why, and when the layout or the mapping last changed. This is information and never a condition.

A change to the layout or the mapping leaves the setting as it was. The first file after such a change carries a NOTICE that says so, which stops nothing.

A person can also approve a single file in advance, for example a one-off file that should load overnight. The file loads as soon as it has passed every check, or at a time that the person chose, and the import definition keeps its own setting.

A file that fails a check stops and waits for a person, and the import definition stays automatic for the next file. An import that is applied without a person goes through the same checks and gates as any other, and its record says that no person approved it, or who approved it in advance.

Aggregate Scope

The file interface engine is not restricted to debts. Any aggregate root registered with the module registry is a valid import and export target. Module authors register their aggregate types to make them available for file interface operations.

Pipeline mechanics including chunked processing, parallel workers, fault isolation, and retry are provided by the Wax batch execution engine.

## HiveAR Layer: AR-Specific Registrations and Rules

HiveAR registers AR-specific content with the file interface engine: import category definitions, a mandatory balancing gate for new business and payment imports, aggregate registrations, value translation table content, and post-record trigger defaults.

Import Categories and Class Hierarchy

HiveAR defines four import categories organized in a class hierarchy. The base class is the net-new import, which produces creation commands for records that do not yet exist. Net-new imports carry no precondition checking and no balancing requirement. Three types extend or derive from the base:

Record Addition Import: a pure instance of the net-new base class. Covers any aggregate type that is neither debt nor payment, including users, clients, and legal cases. No balancing requirement.

New Business Import: produces debt creation commands. Inherits net-new pipeline behavior. Adds the mandatory balancing gate as a pre-approval control. A debt creation command carries the identifiers that place the debt in its debt groups at every level of its grouping scheme, as [HiveAR Design Decision 4](../hivear/HIVE-0004-debt-groups.md) describes, and the import's layout maps file columns to those identifiers. The command also carries the lines of the debt's itemization when the client sends them, as [HiveAR Design Decision 5](../hivear/HIVE-0005-debt-structure-and-balance-composition.md) describes, and the layout maps the client's detail records to those lines. An agency that has turned on the itemization check described there has it run as each debt creation command is built, sees a failure flagged in staging review, and can have the debt rejected from the load. The check is separate from the balancing gate, which balances the file to its control totals.

Payment Import: produces payment posting commands. Inherits net-new pipeline behavior. Adds the mandatory balancing gate. Control totals typically represent net payment amounts balanced to a bank deposit register or client remittance total.

HiveAR registers two record checks. One finds the debt that each record names by the client's debt key and catches duplicates, as [HiveAR Design Decision 18](../hivear/HIVE-0018-debt-identification-and-re-placement.md) describes, on every import that names a debt. The other proposes the person for each party on a new debt, as [HiveAR Design Decision 2](../hivear/HIVE-0002-entity-matching-golden-record-and-locale-aware-identity-resolution.md) describes.

Change Import is a distinct class, not a subclass of net-new. It produces field mutation and domain action commands against existing records of any aggregate type. Precondition checking applies to all commands. Staging review presents the full pending command set as a diff before approval. The exceptions queue and three-option resolution are specific to this class. Domain operations such as removing a debt from a debt group or marking a user inactive are expressed as pending commands alongside field mutations, not as a separate mechanism.

Mandatory Balancing Gate

The mandatory balancing gate on New Business and Payment imports is implemented as a Wax pre-approval gate hook with HiveAR-provided balancing logic. The gate calculates the actual record count and the net amount total, per currency, from the loaded records and compares them to declared control totals, and each declared amount total states its currency. In a single-currency installation a declared total states none, and the default currency applies. Totals in different currencies are never added together, so a file that holds more than one currency balances in each. The lines of a debt's itemization are informational, so the gate neither counts nor sums them. The control total source is declared on the import definition with four options: a trailer record in the file, a manually entered value at review time, a companion control file delivered alongside the import file, or none, for a client that sends no totals. With none, the gate compares the loaded records with totals that the engine calculated when it first read the file, and labels them as calculated. The approve action is unavailable until the totals match exactly, and automatic approval stops in the same way. A supervisor with appropriate RBAC privilege may override the gate with a mandatory comment. For placements, [HiveAR Design Decision 19](../hivear/HIVE-0019-placement-balancing-and-reconciliation.md) adds totals for each balance bucket and for people and debts, keeps an overridden difference on a list until it is explained, and shows how the records that were loaded, held, and rejected add up to the file.

This design reflects the industry convention that collection agencies balance new business and payment batches to client-provided control totals. The balancing gate enforces this as a structural control rather than a manual checklist item.

Demographic Field Conflict Resolution

Demographic field conflicts on change imports are resolved by the golden record engine ([HiveAR Design Decision 2](../hivear/HIVE-0002-entity-matching-golden-record-and-locale-aware-identity-resolution.md) and [HiveAR Design Decision 3](../hivear/HIVE-0003-demographic-history-golden-record-and-contact-intelligence.md)) rather than the standard exceptions queue. The import definition declares a source type and optional recency date, enabling the golden record engine to evaluate incoming values against existing demographic history using source reliability, recency, and corroboration scoring. Conflicts route through the scoring engine rather than surfacing as manual exceptions.

Aggregate Registrations

HiveAR registers debts, entities, and payments as import and export targets with the file interface engine's aggregate registry. Additional aggregate types introduced by HiveAR modules are registered by those modules.

Value Translation Content

HiveAR contributes industry-specific value translation table content for the mapping engine, including standard mappings for debt type codes, debt status transitions, and common client-reported disposition values. Agencies extend these defaults with their own client-specific mappings using the same mapping designer tool.

AR-Specific Workflow Triggers

HiveAR provides default post-record trigger registrations for new business and payment import definitions, aligned with standard AR collection workflow patterns. Agencies configure additional triggers per import definition using the standard workflow engine subscription model.

## Implementation Phasing

**Wax v1 (MVP)**: Layout engine and native C# parser. Two-phase import pipeline with staging area, exceptions queue, and three-option resolution. The staged commands cleared once the import is finished. Export engine (delta and inventory). Mapping and conditional logic layer. Post-record trigger interface. Pre-approval gate hook interface. Record checks and held records. The source file kept as it was received. The states of a file and the screen that lists them, the checks on a whole file, and the three severities. Withdrawing a file and running it again. Auto-approve configuration, with the history of recent files beside it, and approving a single file in advance. Custom parser registration interface. Schema for import and export definitions. Not included in v1: layout designer UI, mapping designer UI, value translation table management UI.

**Wax v2**: The source file kept as an encrypted document, and the staged values encrypted, as document storage and the encryption of personal data arrive. Schedules for expected files, alerts for late ones, the order between files, and a chosen time for a file that was approved in advance, as the job scheduler arrives.

**HiveAR v1 (MVP)**: Import category registrations (net-new base class and four subtypes). Mandatory balancing gate for New Business and Payment imports, with calculated totals for clients that send none. Aggregate registrations for debts, entities, and payments. The record checks for debts and for people.

**HiveAR v2**: Layout designer UI. Mapping designer UI. Value translation table management UI. Inventory file reconciliation and exception reporting, with the full inventory file and its limits. AR-specific post-record trigger defaults. The optional itemization check at new business import.

Breaking change risk: LOW. The pipeline architecture and import and export definition schema are stable. UI tooling additions in v2 do not require schema migration or interface changes in v1 code.

## Implications For Contributors

The file interface engine is a Wax component. Module authors extend it by registering aggregate types through the module registry, contributing import category subclasses, and providing value translation table content. Modules may not bypass the two-phase pipeline or the pre-approval gate mechanism.

Custom parsers registered through the module registry bypass Collective code review. Module authors shipping custom parsers accept full responsibility for parser correctness, including input validation and resource limits.

Post-record triggers must use the standard workflow engine subscription model. Direct execution of side effects from within the import pipeline is not permitted.

HiveAR domain authors adding new aggregate types to the AR platform must register those types with the aggregate registry to make them available for file interface import and export operations.

The mapping and conditional logic layer is shared with the workflow engine. Changes to the shared condition evaluator or action dispatch subsystem require review under the Wax contribution threshold, not the HiveAR threshold.

Control totals are declared and compared per currency, and no layout or gate adds amounts of different currencies.

A check that a module adds states its purpose and its severity. No code alters a source file, and no second run of a file applies a command that was already applied.
