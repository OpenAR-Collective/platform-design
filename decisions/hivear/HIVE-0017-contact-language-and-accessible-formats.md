---
id: HIVE-0017
title: "Contact Language and Accessible Formats"
status: Proposed
version: 0.3
area: hivear
date: 2026-12-29
supersedes: none
license: CC-BY-4.0
---

# HiveAR Design Decision 17: Contact Language and Accessible Formats

Domain input from Sthevens Rodriguez, President & CEO, Debt Dynamics Solutions ([issue 49](https://github.com/OpenAR-Collective/platform-design/issues/49)).

## Decision

HiveAR will record the language in which a person wants to be spoken to, the language in which the person wants to be written to, and any accessible format the person needs, such as large print, Braille, or audio. All three belong to the person and not to a debt, so they follow the person to every debt at the agency, and each person who owes the same debt has their own. The person's own word outranks any other source, a new answer never erases an earlier one, and the platform never infers a preference. Whether the person has been asked is recorded apart from the answer, so that "not asked yet," "asked, no answer," and "English" are three different states. The preferences are shown before anyone calls or writes, every contact records the language and the format it actually used, and the preferences go along when a debt leaves the agency. Whether the law requires an agency to ask, to record, or to use a language or a format is Compliance Pack content.

## Why It Belongs to the Person

A person who cannot read a notice or follow a call may not learn what is owed or what they can do about it. A preference kept on one debt is lost when the next debt is placed for the same person, and a preference kept on a debt that two people owe can be right for only one of them. HiveAR therefore keeps it with the person, with a history in the pattern of [HiveAR Design Decision 3](HIVE-0003-demographic-history-golden-record-and-contact-intelligence.md). When records are linked under [HiveAR Design Decision 2](HIVE-0002-entity-matching-golden-record-and-locale-aware-identity-resolution.md), a preference recorded on any of them is the person's.

It departs from HiveAR Design Decision 3 in one way: a preference is not scored. The confidence score weighs sources against each other to estimate which address or phone number is true. A preference is not a fact to estimate, because the person decides it. A business can have a preference too, recorded in the same way.

## What Is Recorded

> **LANGUAGE PREFERENCE**
>
> **Use**: spoken or written. The two are recorded separately, because a person can want calls in one language and letters in another. An answer about one is not copied to the other.
>
> **Language**: an IETF BCP 47 tag, the same kind of tag that [Wax Design Decision 12](../wax/WAX-0012-date-time-timezone-and-freeform-note-language.md) puts on a note.
>
> **Provenance**: the date, who recorded it, whose word it is, and how it was learned, such as a call, a letter, an email, or the client's file.

> **FORMAT REQUEST**
>
> **Format**: a reference value under [Wax Design Decision 11](../wax/WAX-0011-internationalization-architecture-and-reference-value-system.md). The core seeds large print, Braille, and audio, and packs and agencies extend the list. A person can have more than one.
>
> **Provenance**: what the person asked for, the date, how the person asked, and who took the request.
>
> **Fulfillment**: each letter or other contact sent in the format, taken from the contact records described below. A request that nothing has yet been sent under is listed, so that it is not forgotten.

A format request records what the person needs and never a medical reason. The screen that takes the request does not ask for one.

A format request does not say how to reach the person. Someone who is hard of hearing may want email instead of calls, which is a restriction on a channel and is recorded as a contact permission under [HiveAR Design Decision 10](HIVE-0010-contact-windows-frequency-and-permission.md).

Both kinds of record are classified as PII and encrypted under the person's key, because a language can hint at a person's origin and a format at a disability.

## Whether the Person Has Been Asked

Each time someone asks a person for a language, the platform records the attempt with its date, who asked, how, and the outcome. The state follows from those records:

> **NOT ASKED YET**: no attempt is on record.
>
> **ASKED, NO ANSWER**: at least one attempt is on record and the person has not stated a preference. The attempts are kept, because they show that the agency tried.
>
> **ANSWERED**: the person stated a language, which may be the agency's usual one.

A language that arrives in a client's file does not change the state. The agency can use it, and the person still has not been asked. A blank is never read as English or as any other language.

The time to ask is early: in the first real conversation, once the collector knows that this is the right person and before the debt is discussed. The platform shows the collector that the person has not been asked, and the wording and the place of the question in a script are Boilerplate Pack content.

## Which Value Wins

The person's most recent statement wins. A value from the client's file, or from any other source, is used only until the person has stated a preference, and the most recent such value is used when there are several. A collector records what the person said, never a guess from a name, an address, or an accent, and no part of the platform derives a preference from other data. The person can change or withdraw a preference at any time, and the earlier values stay in the history, so an agency can show which language it knew of on the day a letter went out.

## Using the Preference

The preferences, the formats, and the state of asking appear wherever a person is about to be contacted: on the collector's screen, in a work queue, and in the answer that a dialer, a letter vendor, or another integration receives when it calls the check of [HiveAR Design Decision 10](HIVE-0010-contact-windows-frequency-and-permission.md). They are not a fourth check, and they do not decide whether a contact is permitted.

An agency will not always have a letter or a collector in the person's language, or a way to produce a format. Neither gap may pass silently:

> **FORMAT NOT AVAILABLE**: an automated letter or message that cannot be produced in the format the person asked for is held for a person to decide on, together with any date by which it must go out. The person can arrange the format or release the item as it is with a reason, which is recorded.
>
> **LANGUAGE NOT AVAILABLE**: an automated letter or message goes out in the agency's usual language and is listed, so that the agency can see how often it happens and for which languages.

An agency can change either default to the other.

Every call, letter, email, and text message records the language and the format it actually used, beside the evidence that HiveAR Design Decision 10 keeps with the contact. A preference shows what the person wanted, and only the contact shows what the agency did.

## When a Debt Leaves the Agency

When a debt is returned to the client, sold, or placed with an attorney, the preferences of each person responsible for it go along: the languages, the formats, the source and date of each, and the state of asking. The next holder then does not start over in the wrong language. An inbound placement can carry the same fields. They are part of the set of facts that [HiveAR Design Decision 24](HIVE-0024-facts-that-travel-with-a-debt.md) defines.

## What This Decision Does Not Specify

This decision states no jurisdiction's rule. Some jurisdictions may require a collector to ask for or record a language, to pass it along, to offer a notice in a given language or form, or to make its communications accessible (needs verification by someone with compliance standing). Such a rule is Compliance Pack content that reads these records. Translating letters, choosing a template by language, routing a call to a collector who speaks the language, and working with interpreters belong to the communications modules, which remain an open question in [OPEN-QUESTIONS.md](../../OPEN-QUESTIONS.md). When a client forbids mixing its consumers' data with other clients', a preference does not cross that line, as HiveAR Design Decision 2 describes.

## Implementation Phasing

**HiveAR v1 (MVP):** Spoken and written languages, format requests, and attempts to ask, each with its history and provenance. The rule that the person's word wins. The display before a contact. The language and the format used, recorded with every contact. The fields accepted with a placement. One preference across linked records.

**HiveAR v2:** The hold and the list for automated letters and messages, as the communications modules arrive. The preferences sent along with returns, sales, and attorney placements.

**Breaking change risk: LOW.** The records are additive. The parts to get right from the start are the state of asking and the language and format recorded with each contact, because neither can be reconstructed for past contacts.

## Implications For Contributors

No code infers a language or a format from a name, an address, a phone number, or any other data, and no code treats a blank as a language.

A communications module or a Vendor Integration Module reads the person's preferences before it sends and reports the language and the format it used. It keeps no copy of the preferences.

No field, screen, or import asks for the reason behind a format request.

A Compliance Pack that requires asking, recording, or a particular language or format reads these records and does not keep its own.
