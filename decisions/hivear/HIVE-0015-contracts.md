---
id: HIVE-0015
title: "Contracts"
status: Proposed
version: 0.1
area: hivear
date: 2026-12-07
supersedes: none
license: CC-BY-4.0
---

# HiveAR Design Decision 15: Contracts

## Decision

HiveAR will keep each contract as a record of its own that holds the terms on which the agency works the debts it governs: a contract type, a currency, a commission rate, and the settings that the other decisions place on the contract. A bridge with effective dates records which clients a contract covers, so a client can work under several contracts and a contract can cover several clients, and when more than one contract covers a client, one of them is the client's default. A debt names its contract when it is placed, and a second bridge with effective dates, from the debt to its contract, lets a new contract replace a prior one for an inventory of debts from a given date. A payment posts under the contract that governs its debt on the payment's effective date, and a reversal posts under the contract of the posting it reverses.

## Why a Contract Is a Record of Its Own

The decisions before this one speak of a contract beside its client. [HiveAR Design Decision 8](HIVE-0008-client-billing-invoicing-and-statements.md) sets a contingency rate for each contract, [HiveAR Design Decision 5](HIVE-0005-debt-structure-and-balance-composition.md) lets the contract turn on a bucket's interest and gives a debt the currency of its contract, and [HiveAR Design Decision 7](HIVE-0007-payment-application-and-waterfall.md) puts a contract's settings ahead of its client's. A contract kept only as an attribute of its client would give each client one set of terms. A client can work under several contracts, however, and one contract can cover several client codes, so the contract is a record of its own, and the terms that govern a debt can change from a date without rewriting the debt or its history.

## What a Contract Holds

> **CONTRACT**
>
> **Contract type**: servicing, third-party contingency, or purchase, the classifier of [HiveAR Design Decision 5](HIVE-0005-debt-structure-and-balance-composition.md), supplied by a contract-type module under [HiveAR Design Decision 14](HIVE-0014-collections-module-types-and-the-seed-package.md). It selects how a payment posts under [HiveAR Design Decision 6](HIVE-0006-gaap-journal-and-general-ledger.md) and whether the agency earns commission under [HiveAR Design Decision 8](HIVE-0008-client-billing-invoicing-and-statements.md).
>
> **Currency**: the one currency of every debt the contract governs, a currency of [Wax Design Decision 34](../wax/WAX-0034-monetary-values-and-currency.md). A debt takes its denomination currency from the contract it names when it is placed.
>
> **Commission rate**: the flat contingency rate of [HiveAR Design Decision 8](HIVE-0008-client-billing-invoicing-and-statements.md), which earns commission on the debt paid down under the contract.
>
> **Settings**: the terms that other decisions place on the contract: its waterfall and its defaults for the scope of undirected money and for the level a payment is posted at, which come ahead of the client's and the agency's under [HiveAR Design Decision 7](HIVE-0007-payment-application-and-waterfall.md), and the interest setting and rate that it gives a bucket under [HiveAR Design Decision 5](HIVE-0005-debt-structure-and-balance-composition.md). The commission rounding rule of [HiveAR Design Decision 8](HIVE-0008-client-billing-invoicing-and-statements.md) becomes one of them in a later version.

## Contracts and Clients

A client, identified by its client code, can work under several contracts at once, and one contract can cover several clients. A bridge between contracts and clients records each link with the date it takes effect and, once it ends, the date it ends, so the record shows which contracts covered a client on any day. When more than one contract covers a client on a given day, one of them is the client's default. A placement names the contract that each of its debts falls under, and a placement that names none takes the default of the debt's client.

## Contracts and Debts

A debt names its contract when it is placed, from the contracts that cover its client on that day. A second bridge, from debts to contracts, records which contract governs the debt from which date, so a new contract can replace a debt's contract from a given date, as when a client and the agency agree new terms for an inventory of debts. The prior contract governs the debt up to that date, and the new one governs it from that date on. A replacement contract brings its own terms, its contract type among them.

Two changes are refused. A replacement contract in a currency other than the debt's is refused, because a debt keeps one denomination currency for life. A replacement dated before the effective date of a payment already posted on the debt is refused too, so a payment that has posted never moves to another contract.

## Payments and Reversals Under a Contract

A payment posts under the contract that governs its debt on the payment's effective date, which is the civil accounting date of [HiveAR Design Decision 6](HIVE-0006-gaap-journal-and-general-ledger.md). That contract supplies the contract type that selects the posting and its cash account, the commission rate of the paydown, and the settings that [HiveAR Design Decision 7](HIVE-0007-payment-application-and-waterfall.md) reads. A payment that pays several debts posts under each debt's own contract. A held credit applied to a debt is debt paydown just as a payment is, so it posts under the contract that governs that debt on the application's effective date.

A reversal posts under the contract of the posting it reverses, whatever contract governs the debt by then, so it backs out exactly what the original posting booked, on the original terms.

## Scope and Boundaries

This decision defines the contract record, its bridges to clients and to debts, a client's default contract, and which contract a payment, a credit application, and a reversal post under. The terms themselves belong to the decisions that use them: the contract type to [HiveAR Design Decision 5](HIVE-0005-debt-structure-and-balance-composition.md) and [HiveAR Design Decision 6](HIVE-0006-gaap-journal-and-general-ledger.md), the commission rate and the rules that calculate commission to [HiveAR Design Decision 8](HIVE-0008-client-billing-invoicing-and-statements.md), and the waterfall and the payment settings to [HiveAR Design Decision 7](HIVE-0007-payment-application-and-waterfall.md). The client stays the posting-driven aggregate of HiveAR Design Decision 8, to which the collections under each of its contracts are remitted and billed. Relationships between parent and subsidiary clients remain an open question in [OPEN-QUESTIONS.md](../../OPEN-QUESTIONS.md).

## Implementation Phasing

**HiveAR v1 (MVP):** The contract record with its contract type, currency, commission rate, and settings. The bridge with effective dates between contracts and clients, and a client's default contract. A debt's contract named at placement, and the bridge with effective dates between debts and contracts, with the refusal of a replacement in another currency or dated before a payment already posted on the debt. Payments and credit applications posted under the contract that governs the debt on their effective date, and reversals posted under the contract of the posting they reverse.

**HiveAR v2:** The commission rounding rule as a setting of the contract.

**Breaking change risk: LOW if contracts ship in v1. Moving a debt's terms from its client to a contract after deployment would mean assigning a contract to every debt and every payment already posted, which is why the contract is a v1 record.**

## Implications For Contributors

A debt's terms come from its contract. Code reads the contract type, the currency, the commission rate, and the contract's settings from the contract that governs the debt on the date in question, never from the client.

A payment and a credit application post under the contract that governs the debt on their effective date, and a reversal posts under the contract of the posting it reverses. No code moves a posted payment to another contract.

A debt's contract changes only through a dated replacement on the debt's bridge, which is refused in another currency or when dated before a payment already posted on the debt.
