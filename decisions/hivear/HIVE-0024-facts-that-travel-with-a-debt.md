---
id: HIVE-0024
title: "Facts That Travel With a Debt"
status: Proposed
version: 0.1
area: hivear
date: 2026-12-29
supersedes: none
license: CC-BY-4.0
---

# HiveAR Design Decision 24: Facts That Travel With a Debt

## Decision

HiveAR will send a defined set of facts with every debt that leaves the agency, whether the debt is returned, sold, or placed with an attorney or another agency, and will accept the same set with every debt that arrives. The set holds what the next holder must know to treat the person correctly: disputes, refusals of contact, representation, notices already sent, holds, and what was paid. A debt does not leave until the facts that a rule or a contract requires are present and included. Facts that arrive are kept as the earlier holder's facts, with their source and date, and never look like the agency's own work. A fact that arrives and limits what a collector may do takes effect at once. Which facts a jurisdiction requires to travel is Compliance Pack content.

## Why It Matters

A person who disputed a debt, asked not to be called at work, or hired an attorney has told somebody. When the debt moves and that knowledge stays behind, the person has to say it all again, and the next holder does what the last one was told not to do.

## The Set

> **THE DEBT**: the balance by bucket, the itemization, the dates that [HiveAR Design Decision 5](HIVE-0005-debt-structure-and-balance-composition.md) stores, the payments and adjustments since the debt arrived, and whether it was paid, settled, or discharged.
>
> **WHERE IT HAS BEEN**: the earlier owners and holders that the agency knows of, with their dates.
>
> **DISPUTES**: each dispute under [HiveAR Design Decision 12](HIVE-0012-disputes.md), its amounts, its outcome, and whether proof was asked for and sent.
>
> **THE PEOPLE**: who is responsible, who was released and why, any attorney or other representative, and a bankruptcy or a death.
>
> **LIMITS ON CONTACT**: each refusal under [HiveAR Design Decision 10](HIVE-0010-contact-windows-frequency-and-permission.md), with its date.
>
> **LANGUAGE AND FORMAT**: the preferences of [HiveAR Design Decision 17](HIVE-0017-contact-language-and-accessible-formats.md).
>
> **NOTICES**: each notice under [HiveAR Design Decision 22](HIVE-0022-required-notices-and-waiting-periods.md), when and how it was sent, whether it came back, and what the agency knows about the time to sue.
>
> **HOLDS AND DEADLINES**: each hold of [HiveAR Design Decision 21](HIVE-0021-debt-holds-and-the-action-check.md) that is still in force and what it waits for, and each deadline that is still running.
>
> **CREDIT REPORTING**: whether the debt was furnished to a credit bureau and what was said last.
>
> **DOCUMENTS**: a list of those the agency holds for the debt, and the documents themselves where the agreement or a rule calls for them.

Collectors' notes, recordings, contact scores, and commission are not in the set. An agency can add them where a contract calls for them.

Consent to be contacted travels only as history. A grant was given to one collector for one debt, so the next holder sees that it existed and does not have it, unless a pack that governs the new holder says otherwise.

## What Must Not Travel

The set covers one debt and the people on it. It never says anything about another debt, another client, or a person who is not on the debt. A refusal that a person gave while discussing a different debt travels as a refusal, without saying where it was given. Between clients that forbid mixing, only the facts that cross the line under [HiveAR Design Decision 2](HIVE-0002-entity-matching-golden-record-and-locale-aware-identity-resolution.md) can be included.

Some facts are safe to share only with the person's permission, such as the details behind a claim that someone forced the person into the debt. A fact can be marked as not to be passed on, by a pack's rule or by a person, and the set then says that something was withheld and not what it was. When one rule requires a fact to travel and another forbids it, the debt does not leave until a person decides.

## Leaving

Returning, selling, or placing a debt is the MOVE action of HiveAR Design Decision 21, so a hold can stop it. Three more things are checked for each debt:

> **MAY IT LEAVE**: a pack or a contract can forbid moving a debt, such as one that was paid or discharged, or can allow it only back to its owner.
>
> **IS THE SET COMPLETE**: every fact that a rule or the contract requires is known and included. A fact that is unknown is sent as unknown and never left out, and a required fact that is unknown stops the debt.
>
> **WHAT IS STILL RUNNING**: open deadlines and arranged payments are shown to the person who releases the debt, and they are sent with it.

A debt that fails is held back with the reason, and the rest of the file goes ahead.

HiveAR keeps a copy of exactly what was sent, to whom, and when. The file is made by the export engine of [Shared Design Decision 6](../shared/SHARED-0006-file-interface-engine.md) in a layout that HiveAR publishes, so that two agencies that both use HiveAR can exchange debts without a mapping, and in the receiver's own layout where it has one.

### After It Has Left

Facts keep arriving after a debt is gone: a returned letter, a late payment, a call from the person. HiveAR records each on the closed debt, tells whoever answers the call where the debt went, and lists the facts of the kinds in the set until they have been passed on to the new holder.

## Arriving

An arriving set is loaded with the placement or the purchase:

> **KEPT AS RECEIVED**: each fact is stored with the holder it came from, its date, and the file it arrived in. No contact, notice, or payment of an earlier holder is counted or shown as the agency's own.
>
> **LIMITS TAKE EFFECT**: a refusal becomes a refusal, a representative becomes a representative, and an open dispute becomes an open dispute, each marked as received. A hold becomes a hold when the agency's own rules know its kind. When they do not, a general hold waits for a person to read the reason.
>
> **NOTHING IS LOOSENED**: no received fact gives the agency a permission, satisfies its own duty to send a notice, or ends a hold, unless a governing pack says that it does.
>
> **GAPS ARE SHOWN**: a client's setting says which facts must arrive. A record that lacks one is held under Shared Design Decision 6, or goes ahead with the gap marked.

A person can correct a received fact that turns out to be wrong, and what was received stays in the history.

## A Debt That Comes Back

[HiveAR Design Decision 18](HIVE-0018-debt-identification-and-re-placement.md) relates a re-placement to the earlier debt, and which facts must follow from one to the other is still an open question in [OPEN-QUESTIONS.md](../../OPEN-QUESTIONS.md). The set and the way facts are received are the mechanism that the answer will use. Until then the rule of that decision stands: a re-placement whose earlier debt had an open dispute, a limited request about contact, or a representative of its own is held for a person.

## What This Decision Does Not Specify

It states no jurisdiction's requirement. It does not define the proof of ownership, which [Debt Purchase Module Design Decision 1](../modules/debt-purchase/MOD-PURCHASE-0001-chain-of-title-and-ownership-transitions.md) records and which travels among the documents. It does not say how files are transferred securely, which is open.

## Implementation Phasing

**HiveAR v1 (MVP):** The set for a debt that returns to its client or goes to an attorney or another agency, in the published layout, with the checks before it leaves and the copy of what was sent. Arriving facts accepted with a placement, kept as received, with limits taking effect.

**HiveAR v2:** Requirements delivered through the pack pipeline. The documents, as document storage arrives. The list of facts that arrive after a debt has left. The set for sales and purchases, as the debt-purchase module uses it.

**Breaking change risk: LOW.** The set is an export and an import of facts that already exist. Received facts must be kept apart from the agency's own from the first one.

## Implications For Contributors

A module that adds a fact limiting what may be done to a person or a debt adds it to the set.

No code records an earlier holder's contact, notice, or payment as the agency's own event.

No export names another debt, another client, or a person who is not on the debt.

No path moves a debt out of the agency without the checks of this decision.
