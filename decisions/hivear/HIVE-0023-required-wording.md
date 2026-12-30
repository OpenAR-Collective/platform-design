---
id: HIVE-0023
title: "Required Wording"
status: Proposed
version: 0.1
area: hivear
date: 2026-12-29
supersedes: none
license: CC-BY-4.0
---

# HiveAR Design Decision 23: Required Wording

## Decision

HiveAR will keep every statement that a message must carry as a block of its own, separate from the letters, messages, and scripts that use it. A block holds the exact text in each language that its source provides, where the text has to appear, and which messages need it. Every message has a type that says what it is for. When a message is prepared, HiveAR works out from its type, its channel, the debt, and the governing packs which blocks it needs, puts them in, and refuses to release it while one is missing. A change in the law then means one new version of one block, and no template has to be edited. Blocks that a jurisdiction requires come from its Compliance Pack.

## Why the Wording Is Kept Apart

An agency may have hundreds of templates. When a required statement is pasted into each of them, a change means finding every copy, and the one that was missed goes out wrong until somebody complains. The messages most likely to lack a statement are the ones that nobody on the floor reads, such as a receipt or a text confirmation.

## Message Types

> **COLLECTION**: asks for payment or is part of collecting.
>
> **REPLY**: answers something that the person asked or sent.
>
> **REQUIRED NOTICE**: a rule says that it must be sent.
>
> **CONFIRMATION**: confirms a payment, an arrangement, or a request, such as a request to stop.
>
> **LOCATION**: asks somebody else how to reach the person.

These are the starting types. Packs, Modules, and agencies add narrower ones under them, such as a notice of rights. A message has one type, which is recorded with it, and the kinds of hold in [HiveAR Design Decision 21](HIVE-0021-debt-holds-and-the-action-check.md) and the rules of packs refer to messages by type. The type follows from what the message does. A reply that also asks for payment is a collection message.

## A Block

> **WHAT A BLOCK SAYS**
>
> **Text**: the wording, with places for facts such as an amount or a date.
>
> **How exact it is**: word for word, or substantially this text, in which case the agency may edit its copy and the platform shows the difference.
>
> **Languages**: a version for each language that its publisher provides, and which of them the source itself supplied.
>
> **Which messages need it**: by message type, channel, kind of debt, facts on the debt, and whether it goes in the first message only or in every one.
>
> **Where it goes**: such as the first page, beside the amount, before anything else is said, or anywhere.
>
> **How it looks**: such as a smallest type size or a heading, where the source requires one.
>
> **Source**: its rule record, with its effective dates and whether anyone has verified it.

A block is a pack value. The text of a law's required statement is copied exactly from its source and is flagged until someone with compliance standing verifies it.

## Putting Blocks Into a Message

A template has places for blocks and does not name the ones a jurisdiction requires. When a message is prepared, the blocks that apply are filled in. A block that names a position goes there, and the rest go to the template's general place for them. A template that has no place where a block must go cannot be used for that message, and the platform says so when the template is saved wherever it can, instead of on the day the letter is due.

Several packs can each require a block, and the message carries all of them side by side, as [Wax Design Decision 35](../wax/WAX-0035-compliance-pack-findings-completeness-and-combination.md) provides. When two blocks say the same thing in words that cannot both be used, the platform picks neither and holds the message for a person under that decision. A pack can say that one block satisfies another's rule, so that a person does not receive the same statement twice.

A template cannot remove a required block, and an agency's own blocks cannot stand in for one.

## The Release Check

Before a message leaves, HiveAR checks that every required block is there, in the right version, in a permitted language, and with all of its facts filled in. A message that fails is not sent, and it goes on a list with the reason. The check runs on the finished message, so it covers a message that a person typed as well as one that came from a template.

> **CALLS**: the script shows the blocks at the point where they have to be said. The collector marks each one as said, and the record shows that the collector marked it. A mark is not proof, and only a recording is.
>
> **OUTSIDE SENDERS**: a company that sends messages for the agency either receives the finished text or returns the text it will send so that the check can run. A company that can do neither is not used for a message type that needs a block.
>
> **DRAFTS WRITTEN BY SOFTWARE**: the same check applies. It is not a judgment of the rest of the message, which is part of the open question on generated content in [OPEN-QUESTIONS.md](../../OPEN-QUESTIONS.md).

## Language

The message uses the language that [HiveAR Design Decision 17](HIVE-0017-contact-language-and-accessible-formats.md) chooses. A required block is never translated by the platform on its own. When the block has no version in that language, the message goes to a person, who can send it in another language that the rule permits or arrange a translation, which becomes a version with its own record of who made it.

## The Name of the Collector

A block often has to say who is writing. The agency's registered legal name, and any trade name it is permitted to use, is kept in one place in the organization's settings, with the license number for each jurisdiction taken from [HiveAR Design Decision 11](HIVE-0011-collector-licensing.md). Templates insert the name and never hold it as typed text.

## What Is Forbidden

A rule that forbids a statement is different, because no check can read a message and be sure that it threatens nobody. Such a rule is shown to the people who write templates and scripts, beside the message types it concerns, and it stays marked as not enforced.

## What Is Kept

Each message records its type, the blocks it carried, their versions, the rules that required them, and the finished text. The agency can then show exactly what a person was told on any day, after every template has changed.

## What This Decision Does Not Specify

It states no required wording. It does not design the template editor, who approves a template, or the printing and sending of letters, which belong to the open question on the communications modules.

## Implementation Phasing

**HiveAR v1 (MVP):** Message types, recorded with every contact. Blocks with their versions, languages, and rules, applied at setup. The blocks put into the letters and messages that HiveAR itself renders, with the release check. Scripts that show the blocks. The registered name in one place.

**HiveAR v2:** Blocks delivered through the pack pipeline. The release check on messages that outside companies send, as the communications modules arrive. The warning when a template is saved without a place that a block needs.

**Breaking change risk: LOW.** Blocks are data. The message type and the finished text have to be recorded from the first message, because they cannot be added to past ones.

## Implications For Contributors

No template contains a jurisdiction's required statement as typed text.

Every path that sends a message gives it a type and passes the release check, integrations included.

No code translates, shortens, or rewords a required block.

A Compliance Pack that requires a statement supplies it as a block, with its source, and never as a finished letter alone.
