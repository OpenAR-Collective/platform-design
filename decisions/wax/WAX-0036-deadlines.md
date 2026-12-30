---
id: WAX-0036
title: "Deadlines"
status: Proposed
version: 0.1
area: wax
date: 2026-12-29
supersedes: none
license: CC-BY-4.0
---

# Wax Design Decision 36: Deadlines

## Decision

Wax will provide a deadline: a record that something must be done to or for one aggregate by a certain date. A deadline knows which rule set it, what started it, how its date was counted, who is responsible for it, what will show that it was met, and what follows when it is missed. A rule starts a deadline when a named event happens, and a deadline is met only by a named event or by proof that a person records. A missed deadline is never removed, and the work it called for is still owed unless its rule says otherwise. Wax supplies the mechanism and knows no number of days. The rules come from Compliance Packs, contracts, Modules, and the organization.

## Why a Deadline Is Its Own Record

The [Pending Event Register](WAX-0027-pending-event-register.md) makes something happen at a time. A deadline is about something that has to happen before a time, usually by a person's work, and that must be provable afterward. A reminder that fired says nothing about whether the letter went out. The Register supplies the timing, and the deadline supplies the meaning: what was owed, whether it was done, and when.

## What a Deadline Rule Says

> **What starts it**: an event, such as a request received or a first communication, with the fact in it from which the days are counted.
>
> **How long**: a number and a unit, in calendar days or business days, with the calendar and the zone of reference that [Wax Design Decision 12](WAX-0012-date-time-timezone-and-freeform-note-language.md) describes, and whether the first day counts.
>
> **What meets it**: the event that shows the work was done, such as a notice recorded as mailed.
>
> **What cancels it**: an event after which nothing is owed any more, such as the request being withdrawn.
>
> **What follows a miss**: an event that a domain layer acts on, or nothing beyond the record.
>
> **Who is responsible**: a role or a group of users.
>
> **How early to warn**: one or more points before the date.

Each rule is a pack value or a setting with a rule record, as [Wax Design Decision 8](WAX-0008-extensibility-construct-nomenclature.md) describes.

## The Life of a Deadline

> **RUNNING**: the date has not come, and nothing has met it.
>
> **MET**: the event that meets it happened on or before the date.
>
> **MISSED**: the date passed first. The work stays owed, and the deadline stays on the list of open work.
>
> **MET LATE**: the work was done after the date. The record shows both dates and never turns into MET.
>
> **CANCELED**: nothing is owed any more, for a recorded reason.

A person can meet a deadline by hand where no event shows the work, such as a letter that was sent outside the platform. The person names the date and gives proof, which is a document or a statement of what was done. The history shows that a person said so.

The day on which an act counts is the day it happened and not the day it was entered. A letter that was mailed on the third and recorded on the sixth meets a deadline of the fourth, and the record keeps both days.

## Counting

A deadline records the inputs behind its date in the way that Wax Design Decision 27 requires: the start fact, the interval, the unit, the calendar, the zone, and the rule with its version. When one of them changes, such as a corrected start date, the date is changed by an event that shows the old date, the new date, and the reason. No date moves silently.

A rule that changes does not change the deadlines that are already running. The new version's publisher says whether it reaches them, and where it does, each is changed by an event of its own.

A deadline runs until it is met or canceled. Nothing pauses it unless its rule names the event that pauses it and the event that resumes it. A hold that a domain layer places on work, such as the debt hold of [HiveAR Design Decision 21](../hivear/HIVE-0021-debt-holds-and-the-action-check.md), is not such an event by itself.

## Several Rules for the Same Work

Two jurisdictions may each require the same thing by different dates. Each rule keeps a deadline of its own, and one act can meet them all. The list shows them together under the earliest date. Keeping them apart means that each can be shown to have been met, and that one can be canceled while the other still runs. This is the default combination of [Wax Design Decision 35](WAX-0035-compliance-pack-findings-completeness-and-combination.md).

## The List

One list shows the deadlines that are open, with the missed ones first and then the nearest dates, by responsible group and by rule. An organization can show, for any period and any rule, how many deadlines were met, met late, and missed. When an aggregate is about to leave the organization, its running deadlines are shown with what follows a miss, so that nobody discovers one afterward.

## Where It Is Kept

The events of a deadline are recorded on the aggregate that it concerns, in core.event. The list is an operational projection built from those events, in the same way as the Pending Event Register, so it can be rebuilt. The Register holds the entries for the warnings and for the date itself.

The decision touches no Wax invariant. Events stay immutable, the hash chain of [Wax Design Decision 13](WAX-0013-event-chain-integrity-and-tamper-evidence.md) covers a deadline's events like any others, the new projection belongs to the core schema, and Modules use deadlines through a published interface.

## What This Decision Does Not Specify

It names no period and no rule of law. It does not define the notices, holds, or filings that a deadline is about. The calendar of a court case belongs to the open question on the legal module.

## Implementation Phasing

**Wax v1 (MVP):** The deadline with its states and its proof, counted in calendar days, with rules applied at setup. The list, which works out what is near and what is missed when it is read. The start, the end, and each change as events.

**Wax v2:** Business days and calendars. Warnings and the event on a miss, through the Pending Event Register. A task for the responsible person under [Wax Design Decision 29](WAX-0029-tasking.md). Rules delivered through the pack pipeline.

**Breaking change risk: LOW.** The list is rebuildable from events. The part to get right from the start is recording what started a deadline and how it was counted, because neither can be reconstructed later.

## Implications For Contributors

No code writes a number of days. A Module that needs a deadline declares the rule, and its value comes from a pack or a setting.

No code marks a deadline as met without an event or proof that a person recorded.

No code deletes a missed deadline or turns one that was met late into one that was met.

A deadline says what is owed. It never does the work, and what follows a miss belongs to the domain layer.
