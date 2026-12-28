---
id: WAX-0014
title: "Encryption and Data Protection"
status: Accepted
version: 2.0
area: wax
date: 2026-12-27
supersedes: none
license: CC-BY-4.0
---

# Wax Design Decision 14: Encryption and Data Protection

## Decision

TLS is required and enforced for all API and UI connections. Column-level encryption for defined PII fields is provided through PostgreSQL's pgcrypto extension. Notes and other free text, national identity numbers and similar identifiers, and sensitive agency data such as bank account numbers are encrypted by default. The master key that protects every other key is kept in a key service apart from the database, OpenBao first and AWS Key Management Service next, and never in a file, and an installation with no key service connected refuses to store personal data. Infrastructure-level encryption is left to agency infrastructure choices. The Collective is responsible for building a platform that is securable. Security decisions beyond the platform mechanisms are agency responsibilities.

## Transport Security

TLS is required for all connections to the HiveAR application in every environment tier including development. The default installation configuration enforces TLS and does not permit plaintext connections.

## Column-Level PII Encryption

Defined PII fields in the data model will be encrypted at the column level using PostgreSQL's pgcrypto extension. Fields subject to column-level encryption will include national identity numbers, dates of birth, financial account numbers, and other fields designated as high-sensitivity PII in the Wax v2 security specification. The encryption key is never stored alongside the encrypted data.

Notes and every other field that takes free text are encrypted by default, because anybody can type a name or a number into them. An identifier that points to a person, such as a social security number, a driver's license number, a patient number, or a license plate, is encrypted too. The keys that the database itself uses, its primary and foreign keys, are not, since they say nothing about a person outside the database. Sensitive data of the agency itself, such as the number of its trust bank account and the credentials of its vendors, is encrypted under a key of the organization, so that erasing a person never touches it.

A user's password is never stored, encrypted or otherwise. Wax keeps a slow, salted one-way hash of it, from which recovering a strong password is impractical.

## The Master Key

The data keys of [Wax Design Decision 15](WAX-0015-security-module.md) are stored only in a form that a master key has encrypted, so whoever holds the master key can open everything and whoever takes a copy of the database without it can open nothing. The master key is therefore kept in a key service, which encrypts and decrypts the data keys on request and never hands the master key out. The key storage guidance that OWASP publishes prefers a dedicated service to a file or an environment variable, and asks for the key to be kept apart from the data it protects.

Wax will support OpenBao first. It is open source, costs nothing to license, and runs on an agency's own server or on a small server in the cloud, so any agency can have one. Support for AWS Key Management Service follows, for agencies that would rather rent the service than run it. Wax offers no key file, not even for a small agency, because a file beside the application is easily copied and offering one would encourage a practice the platform should not.

> **WHAT THE SETUP GUIDE ASKS OF AN AGENCY**
>
> **A server apart from the database**: OpenBao does not run on the database server, because one break-in would then reach both.
>
> **Unlocking**: OpenBao starts locked after every restart, and encrypted data cannot be opened until it is unlocked. An agency unlocks it by hand, or automates the step with a cloud key service or a hardware security device. The guide advises against OpenBao's static key option, which is a key file under another name.
>
> **A backup of its own**: data locked under a lost master key can never be recovered, so the key service is backed up, and its backup is kept apart from the database's.
>
> **A connection**: when the key service is reached over the internet, an outage of the connection keeps encrypted data closed until it returns.

Replacing the master key encrypts the data keys again under the new one and leaves the data as it is. A development or test installation has a master key of its own, so a copy of production data started there cannot open production's encrypted data. The master key that Wax's own tests use cannot be used outside them.

Running the key service is the deploying agency's responsibility. Because Wax runs under agency-controlled deployment by design, encryption keys never pass through Collective infrastructure.

## Infrastructure Encryption

Disk encryption, database volume encryption, and similar infrastructure-level controls are left to agency infrastructure choices. The platform's responsibility is column-level encryption for the most sensitive fields and TLS for transport.

## What The Foundation Is Not Responsible For

Infrastructure security, network topology and firewall configuration, secrets management practices, backup and recovery procedures, penetration testing, and the specific security controls required by an agency's contracts and certifications are agency responsibilities. The platform provides the mechanisms. Agencies configure and operate them in accordance with their own obligations.

## Implementation Phasing

**Wax v1 (MVP):** Transport security (TLS) required. Infrastructure encryption (disk-level) documented as a deployment recommendation. Column-level PII encryption deferred to v2; PII stored as plaintext in v1. Documented as a known limitation.

**Wax v2:** Column-level PII encryption via Wax Security Module (WSM). pgcrypto integration. Encryption envelope format in event payloads. The OpenBao adapter for the master key, then the AWS Key Management Service adapter, and the refusal to store personal data without one of them. Encryption of free text, identifiers, and sensitive agency data by default.

**Wax v3+:** Key rotation automation.

**Breaking change risk: LOW.** Encryption is additive to the storage layer. The envelope format in event payloads is a serialization concern that does not affect schema.

## Implications For Contributors

A field that takes free text, or that holds an identifier pointing to a person, is declared as personal data and is encrypted. A module does not keep such a value in clear so that it can be searched. How an encrypted value is searched is not decided here.

No code reads a master key from a file, an environment variable, or the database, and no adapter for a key service returns the master key to its caller.
