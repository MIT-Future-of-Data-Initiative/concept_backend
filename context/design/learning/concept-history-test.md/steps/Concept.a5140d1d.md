---
timestamp: 'Thu Dec 04 2025 16:21:02 GMT-0500 (Eastern Standard Time)'
parent: '[[..\20251204_162102.a9d75bee.md]]'
content_id: a5140d1dc1df8237e27968fb05bdbba09e030ae7bad6b32c706756f264a28a25
---

# Concept: Attestation

### Purpose

To allow parties to attest to report actions performed at a particular time on data about a specific data subject.

### State

#### Fields

* `attestor`: `Attestation` → `Party`
* `dataSubject`: `Attestation` → `DataSubject` (possibly `set[DataSubjects]`, all "parties" associated with a consent)
* `action`: `Attestation` → `Action`
* `timestamp`: `Attestation` → `Timestamp`

#### Global State

* `attestations`: `set Attestation`

### Actions

#### `attest(at: Attestor, a: Action, ds: Data Subject)`

* **Caller:** The `Attestor`
* **Description:** Creates a new attestation recording an action performed by an `Attestor` on data about a `DataSubject`.
* **Creates:** A fresh attestation `att` such that:
  * `att.party = p`
  * `att.action = a`
  * `att.timestamp = Timestamp.now()`
* **Modifies Global State:** `attestations.add(att)`

#### `getAll(ds: DataSubject)`

* **Description:** Retrieves all attestations related to a specific data subject.
* **Returns:** `attestations: set Attestation`

#### `upToDate(startDate: Date, endDate: Date, as: set Attestation)`

* **Caller:** A `Controller`
* **Description:** Generates an object attesting that the provided set of attestations (`as`) includes all actions between `startDate` and `endDate`.

### Operational Principle

After `attest(p, a) → att`, then `att` in `getAll()`.

Suggest a layout for a static website displaying our concepts and use cases

Describe uses for the attestation concept in one paragraph.
