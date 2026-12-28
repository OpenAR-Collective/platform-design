---
id: HIVE-0016
title: "Roles and Permissions"
status: Proposed
version: 0.1
area: hivear
date: 2026-12-27
supersedes: none
license: CC-BY-4.0
---

# HiveAR Design Decision 16: Roles and Permissions

## Decision

HiveAR will control access to its commands and queries through the mechanism of [Wax Design Decision 18](../wax/WAX-0018-access-control.md) and add no mechanism of its own. Each HiveAR module declares in its manifest a permission for every command and query it offers, and marks as administrative each permission that changes the agency's configuration or the terms on which it works, so that the manager role Wax ships does the day-to-day collections work and none of its administration. Permissions are granular: each action that a person would recognize has a permission of its own, so that an agency can give one without the others, and a permission is not split where no agency would separate what it covers. Disputes, and the moves of money out of dispute, have permissions of their own rather than sharing the permission that changes debts. Viewing tasks takes a permission of its own, which every HiveAR role that works tasks holds, the collector among them. No shipped role holds every permission, and the system administrator sees no financials. Beside the administrator, manager, and read-only roles that Wax ships in every organization, HiveAR defines five roles of its own in every organization: finance, operations, compliance, executive, and the collector. The collector holds the permissions to add and change people, businesses, and their contact points, to record contacts and contact permissions, to record disputes, and to post payments. Resolving a dispute, which can adjust balances, stays with the manager. A read of a confidential value, such as a debt's purchase price, takes a permission that Wax withholds from the read-only role. The roles HiveAR ships are suggested settings by position: an agency can define roles of its own and change the shipped ones.

## The Mechanism Is Wax's

[Wax Design Decision 18](../wax/WAX-0018-access-control.md) gives every command a permission and refuses a command that no permission covers. A permission's declaration marks whether it is administrative and whether it acts on the whole installation. A declaration can also mark a permission as reserved, which keeps it out of every role that Wax ships until a domain layer or an agency gives it to a role. The administrator holds the administrative permissions that are not reserved, the manager holds every permission that is neither administrative nor reserved, a module's included, and the read-only role holds every permission that only reads and is not reserved. A role that belongs to a domain comes from the domain layer, and HiveAR's five roles are such roles. Wax lets a domain layer declare a role of its own, and lets a permission that only reads be withheld from the read-only role.

HiveAR names each permission under its module's schema, as in hivear_debt.debts.change, the counterpart of the core.resource.operation names that Wax gives its own permissions. Every HiveAR command acts in one organization, so HiveAR declares no permission that acts on the whole installation.

## The Shipped Roles

An agency's head of finance often objects that the head of IT can read the profit and loss figures and the trust accounts, which running the system does not require. HiveAR therefore ships roles that follow positions, and between them they divide what one all-powerful role would hold. The table says what each role is for as shipped.

| **Role** | **Holds** | **Does not hold** |
| --- | --- | --- |
| Administrator | System settings, users, and roles | Financials, and work on debts |
| Finance | Trust, the ledger, contracts and commission rates, client billing, and statements | Users, roles, and system settings |
| Operations | Debts, payments, and workflows | Trust, and profit and loss |
| Compliance | Legal holds, the review of disputes, audits, and erasure | Payments, balances, and system settings |
| Executive | Reports across the agency, financials included | Any permission that changes something |
| Manager | The day-to-day collections work | Trust, profit and loss, and administration |
| Collector | People, contacts, disputes, and taking payments | Everything else |
| Read-only | Reading what is not reserved | Trust, profit and loss, and any change |

The permissions over trust, the ledger, and profit and loss are reserved, and so are those over a client's terms, such as its contracts, commission rates, and billing settings, and those over legal holds and erasure. Viewing payments has a permission of its own, which every role that works with payments holds, the collector among them, because collectors discuss payments with people every day. An agency can define a role that holds everything, and HiveAR ships none.

One person can hold several roles, so a small agency gives one person as many as the person needs. In an agency of one, that person holds them all. How access is given, approved, and recovered is the mechanism of Wax Design Decision 18, and the permissions over financials are the ones for which HiveAR asks for approval.

An administrator of the database server can read whatever the database holds in clear, amounts included, whatever roles HiveAR gives. Roles govern access through the platform, and [Wax Design Decision 14](../wax/WAX-0014-encryption-and-data-protection.md) says what is encrypted.

## Which Permissions Are Administrative

> **ADMINISTRATIVE**
>
> **Configuration**: registering clients, and defining buckets, line types, identifier types, grouping schemes, and waterfalls.
>
> **Terms**: contracts, which clients a contract covers, the replacement of a debt's contract, commission rates, and client billing settings. These are reserved as well.
>
> **Payment settings**: the settings that decide how a payment is applied, such as the default scope and the default posting level.

> **NOT ADMINISTRATIVE**
>
> **People and debts**: adding and changing people, businesses, and contact points, placing and adjusting debts, and changing groups.
>
> **Disputes**: recording a dispute, resolving one, and moving money out of one, each with a permission of its own.
>
> **Payments**: posting a payment, reversing one, and refunding a credit, each with a permission of its own.

Every query takes a permission that only reads.

Applying a payer's held credit shares the permission to post payments, so a collector who takes payments also applies held credits. Forgiving a settlement's remainder waits on the settlement rules, where the authority to approve a settlement is an open question in [OPEN-QUESTIONS.md](../../OPEN-QUESTIONS.md). Whether the collector also records the consumer's direction that moves an amount out of dispute is open too, and that move has a permission of its own so that it can be given to the collector or withheld.

## Implementation Phasing

**HiveAR v1 (MVP):** A permission for every HiveAR command and query, declared in its module's manifest, with the permissions that change configuration or terms marked administrative, the contract commands of HiveAR Design Decision 15 among them. The finance, operations, compliance, executive, and collector roles, holding the permissions this decision gives them, with the financial permissions, legal holds, and erasure reserved. A permission to view payments. A permission that covers actions an agency could want to give separately is split into one permission for each, and the roles that held it keep what they could do before, except where the shipped roles above take it away, as they do from the administrator.

**HiveAR v2:** Permissions for the commands and queries that later decisions add, each marked administrative or not when it is declared.

**Breaking change risk: LOW. Permissions are declared in manifests and roles are configuration, so the collector's holdings can change without changing stored data. Marking the configuration permissions administrative before agencies assign roles avoids taking a permission away from managers later.**

## Implications For Contributors

A HiveAR module declares a permission for every command and query it offers, and each command and query is covered by exactly one.

A permission that changes the agency's configuration or the terms on which it works is marked administrative, and one that does the day-to-day work is not.

A permission that shows or changes trust, the ledger, profit and loss, or a client's terms is marked reserved, and it asks for approval when it is given. No code gives a shipped role every permission.

A command that an agency could want to give without the rest of a permission's commands gets a permission of its own, and a new one is added to the shipped roles by what each position does.
