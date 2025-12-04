[@concept-design-overview](../background/concept-design-overview.md)

[@attestation](../concepts/otrace/attestation.md)

[@consent](../concepts/otrace/consent.md)

[@data](../concepts/otrace/data.md)

[@dataAuthorization](../concepts/otrace/dataAuthorization.md)

[@dataReceipt](../concepts/otrace/dataReceipt.md)

[@dataUse](../concepts/otrace/dataUse.md)

[@disclosure](../concepts/otrace/disclosure.md)

[@identification](../concepts/otrace/identification.md)

[@introduction](../concepts/otrace/introduction.md)

[@term](../concepts/otrace/term.md)

[@traceAgent](../concepts/otrace/traceAgent.md)

[@use-case-1](../examples/use-case-1.md)

[@use-case-2](../examples/use-case-2.md)


What are some other potential use cases for this system that could support justice for people?
# response:

The OTrace protocol, built on concept design principles, offers robust capabilities for transparency, accountability, and user control over data. Beyond financial services and car insurance, here are several other potential use cases that could significantly support justice for people, particularly in situations where power imbalances or opaque data practices can lead to harm:

---

### 1. **Gig Economy Worker Protection & Fair Compensation**

**Summary:** Gig workers (e.g., delivery drivers, ride-share drivers) often face opaque algorithms that determine their pay, task assignments, ratings, and even termination. This can lead to algorithmic wage theft, unfair deactivation, or discriminatory practices, with little recourse for the worker to understand *why* a decision was made.

**Justice Supported:**
*   **Algorithmic Fairness:** Ensures workers understand how their data is used in critical decisions.
*   **Preventing Wage Theft/Exploitation:** Provides transparency into payment calculations and task allocations.
*   **Right to Explanation:** Workers can demand explanations for low ratings, deactivations, or pay discrepancies.
*   **Improved Working Conditions:** Empowers workers to challenge unfair practices.

**OTrace Application:**
*   **`Identification`:** For the Worker, the Gig Platform, and possibly sub-contractors or dispatching services.
*   **`Introduction`:** Worker introduces the Gig Platform to MyTrace.
*   **`Data`:** Concepts for worker location data, task completion rates, customer ratings, idle time, driving speed, delivery success metrics, etc.
*   **`Term`:** Gig Platform defines specific terms for data usage, e.g., "for task matching," "for quality assurance," "for calculating base pay," "for bonus eligibility," "for account deactivation review."
*   **`Consent`:** Worker provides granular consent to *each* specific data use purpose. For instance, they might consent to location data for task matching but *not* for monitoring personal breaks or calculating fines.
*   **`DataUse`:** The Gig Platform attests to using specific data for specific purposes (e.g., using "task completion rate" data for "bonus eligibility").
*   **`DataReceipt`:** The platform issues receipts for decisions, like "paid for task #123," "account deactivated due to X reasons," or "task offer generated based on Y factors."
*   **`TraceAgent`:**
    *   **Rule 1 (Consent Compliance):** Checks that all `DataUse` attestations by the platform are backed by a valid and unexpired `Consent` from the worker for that specific `Term`.
    *   **Rule 2 (Decision Explanation):** Flags `DataReceipt` attestations related to negative decisions (e.g., deactivation, pay reduction) that don't clearly link to the specific `DataUse` instances and `Term` that justify the decision.
    *   **Rule 3 (Discrimination Detection):** Advanced agents could monitor patterns of data use and outcomes across different worker demographics (e.g., if particular groups consistently receive lower-paying tasks despite similar performance data) and flag potential bias.

**Example Scenario:** A delivery driver is deactivated. They use MyTrace to review `DataUse` attestations related to their account. They find a `DataUse` where their "idle time between tasks" was used for "deactivation review," but their `Consent` explicitly excluded "idle time" from being used for negative performance evaluation. The `TraceAgent` flags this as a violation, providing evidence for the worker to challenge the deactivation.

---

### 2. **Healthcare Data Sharing & Research Ethics**

**Summary:** Patients' sensitive health data is increasingly collected, analyzed, and shared for research, drug development, and AI training. Patients often lack clarity on who accesses their de-identified or anonymized data, for what precise purposes, and if those purposes align with their initial consent or ethical guidelines.

**Justice Supported:**
*   **Patient Autonomy:** Empowers individuals to control how their very sensitive data is used.
*   **Ethical Research:** Ensures data usage aligns with patient consent and research ethics.
*   **Preventing Exploitation:** Protects against unauthorized commercialization or misuse of health data.
*   **Right to Revoke Consent:** Allows patients to withdraw specific data uses if they change their mind or new research purposes emerge.

**OTrace Application:**
*   **`Identification`:** For the Patient, Healthcare Provider (hospital, clinic), Research Institution, Pharmaceutical Company.
*   **`Introduction`:** Patient introduces all relevant parties to MyTrace.
*   **`Data`:** Concepts for specific medical records, genetic data, lab results, imaging scans, treatment histories, etc.
*   **`Term`:** Defines detailed purposes for health data use, e.g., "for diabetes research," "for AI model training for disease diagnosis," "for drug efficacy studies for X condition," "for aggregated statistical analysis."
*   **`Consent`:** Patient gives explicit consent for *each specific data type* and *purpose*, with clear expiry dates. This moves beyond vague "agree to terms and conditions" checkboxes.
*   **`Disclosure` / `DataAuthorization`:** Tracks when a Healthcare Provider shares data with a Research Institution or Pharma company, ensuring it's tied to the patient's specific consent.
*   **`DataUse`:** Each time a research team accesses or processes the patient's data, they attest to the specific `Data`, `Operation`, and `Basis` (`Consent`).
*   **`TraceAgent`:**
    *   **Rule 1 (Purpose Drift):** Flags if `DataUse` for a particular `Data` deviates from the original `Term` defined in the `Consent` (e.g., data consented for "diabetes research" being used for "fertility studies").
    *   **Rule 2 (Unauthorized Access):** Flags `DataUse` by any party that does not have a `DataAuthorization` or `Disclosure` linked to the patient's `Consent`.
    *   **Rule 3 (Consent Expiry):** Automatically flags any `DataUse` occurring after the `Consent` for that data and purpose has expired or been revoked.

**Example Scenario:** A patient consents to their anonymized genetic data being used for "Alzheimer's disease research" for five years. Three years later, a pharmaceutical company, having acquired the research institution, begins using this data to develop a new cosmetic product. The `TraceAgent` detects that the `DataUse` by the pharma company for a "cosmetic product development" `Operation` is not covered by the original "Alzheimer's disease research" `Term` in the patient's `Consent`, flagging a violation and notifying the patient.

---

### 3. **Fair Housing & Rental Application Decisions**

**Summary:** Algorithms are increasingly used to screen potential tenants, setting rents, and processing evictions. These systems can embed biases based on race, socioeconomic status, or past credit issues, leading to discriminatory housing practices that are difficult for applicants to identify or challenge.

**Justice Supported:**
*   **Anti-Discrimination:** Provides transparency into factors influencing housing decisions, helping to uncover biased algorithms.
*   **Equitable Access:** Ensures fair and non-discriminatory access to housing opportunities.
*   **Right to Information:** Applicants can understand why they were denied or offered specific terms.

**OTrace Application:**
*   **`Identification`:** For the Applicant, Property Management Company, Landlord, and potentially Credit Reporting Agencies or Tenant Screening Services.
*   **`Introduction`:** Applicant introduces the Property Management Company (or main decision-maker) to MyTrace.
*   **`Data`:** Concepts for applicant's credit score, rental history, eviction records, income verification, employment history, references, demographic data (if collected).
*   **`Term`:** Defines specific purposes for using applicant data, e.g., "for creditworthiness assessment," "for income verification," "for rental history check," "for lease offer generation."
*   **`Consent`:** Applicant provides explicit consent for *each piece of data* to be used for *specific purposes*. (e.g., "My credit score for creditworthiness," "My income for ability to pay rent").
*   **`DataAuthorization`:** Tracks authorization for Property Management to pull data from Credit Reporting Agencies or Tenant Screening Services.
*   **`DataUse`:** When the Property Management Company processes an application, it attests to using specific data points for the defined terms.
*   **`DataReceipt`:** Issues a receipt for "rental application decision" (e.g., accepted, denied, waitlisted) with references to the `DataUse` instances.
*   **`TraceAgent`:**
    *   **Rule 1 (Irrelevant Data Use):** Flags `DataUse` of data not directly relevant to rental criteria (e.g., using "social media activity" for "creditworthiness assessment" if not consented).
    *   **Rule 2 (Consent Overreach):** Checks if `DataUse` exceeds the specific `Term` consented to by the applicant (e.g., using income data to predict likelihood of future lease violations, if not explicitly consented).
    *   **Rule 3 (Decision Rationale):** For denied applications, requires a `DataReceipt` that clearly links to the *specific* `DataUse` instances that led to the denial, enabling applicants to challenge the rationale.
    *   **Rule 4 (Pattern of Bias):** (More advanced) Could analyze aggregated, anonymized `DataUse` and `DataReceipt` patterns across many applicants to detect if certain demographic data (if legally collected and consented to for analysis, or inferred) correlates with discriminatory outcomes that aren't justified by consented, relevant `DataUse`.

**Example Scenario:** An applicant is denied housing and uses MyTrace. The `DataReceipt` for their denial shows that their "social media activity" was used for a "character assessment" `DataUse`. However, their `Consent` only allowed "social media activity" for "identity verification" and explicitly *denied* its use for "character assessment." The `TraceAgent` identifies this as a violation of consent, giving the applicant strong grounds for appeal or legal action against discriminatory practices.

---

These use cases highlight how Concept Design and the OTrace protocol's focus on granular consent, detailed attestations, and automated rule-checking can empower individuals, promote transparency, and enable enforcement of fairness in complex, data-driven systems.


Reformat all of the concept documents in /concepts/otrace (that I have linked above) to look nice in a Markdown preview, so I can eventually  make a nice static site.
# response:

Here's a reformatting of your OTrace concepts into a clean Markdown preview, suitable for a static site.

---

# OTrace Concepts

## Concept: Attestation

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
* **Caller:** A `Party`
* **Description:** Creates a new attestation recording an action performed by an `Attestor` on data about a `DataSubject`.
* **Creates:** A fresh attestation `att` such that:
    * `att.party = p`
    * `att.action = a`
    * `att.timestamp = Timestamp.now()`
* **Modifies:** `attestations.add(att)`

#### `getAll(ds: DataSubject)`
* **Description:** Retrieves all attestations related to a specific data subject.
* **Returns:** `attestations: set Attestation`

#### `upToDate(startDate: Date, endDate: Date, as: set Attestation)`
* **Caller:** A `Controller`
* **Description:** Generates an object attesting that the provided set of attestations (`as`) includes all actions between `startDate` and `endDate`.

### Operational Principle
After `attest(p, a) → att`, then `att` in `getAll()`.

---

## Concept: Consent

### Purpose
To form and manage consent agreements governing a controller’s use of a subject’s personal data.

### State

#### Type Definitions
* `Term`: `(Data, Purpose)`
* `ConsentStatus`: `REQUESTED | ACCEPTED | DENIED | REVOKED | EXPIRED`

#### Fields
* `controller`: `Consent` → `Controller`
* `subject`: `Consent` → `Subject`
* `terms`: `Consent` → `set Term`
* `expiry`: `Consent` → `Timestamp`
* `status`: `Consent` → `ConsentStatus`

### Actions

#### `request(c: Controller, s: Subject, ts: set Term, e: Timestamp)`
* **Caller:** A `Controller`
* **Description:** Creates a new consent request from a controller to a subject for specified terms and an expiry date.
* **Creates:** A fresh consent `consent` such that:
    * `consent.controller = c`
    * `consent.subject = s`
    * `consent.terms = ts`
    * `consent.expiry = e`
    * `consent.status = REQUESTED`
* **Returns:** `consent: Consent`

#### `accept(s: Subject, c: Consent)`
* **Caller:** A `Subject`
* **Description:** The subject accepts a pending consent request.
* **Requires:** `c.status = REQUESTED`
* **Modifies:** `c.status = ACCEPTED`
* **Returns:** `c: Consent`

#### `deny(s: Subject, c: Consent)`
* **Caller:** A `Subject`
* **Description:** The subject denies a pending consent request.
* **Requires:** `c.status = REQUESTED` and `c.subject = s`
* **Modifies:** `c.status = DENIED`
* **Returns:** `c: Consent`

#### `revoke(s: Subject, c: Consent)`
* **Caller:** A `Subject`
* **Description:** The subject revokes an accepted consent.
* **Requires:** `c.status = ACCEPTED` and `c.subject = s`
* **Modifies:** `c.status = REVOKED`
* **Returns:** `c: Consent`

#### `expire(c: Consent)`
* **Caller:** Background action (system)
* **Description:** Marks an accepted consent as expired if its expiry timestamp has passed.
* **Requires:** `c.status = ACCEPTED` and `c.expiry is before now`
* **Modifies:** `c.status = EXPIRED`

#### `permit(c: Controller, s: Subject, t: Term)`
* **Caller:** A `Controller`
* **Description:** Checks if a controller is permitted to use data for a specific term for a subject.
* **Requires:** Some consent `c` where `c.status = ACCEPTED` and `t` in `c.terms`.

### Operational Principle
After a controller requests consent for use of a subject’s data under some terms, and the subject accepts that consent, then so long as the subject does not revoke the consent and the consent does not expire, the controller is permitted to use the subject’s data on those terms.

---

## Concept: Data

### Purpose
To identify a specific dataset.

### State

#### Fields
* `dataType`: `Data` → `DataType`
* `dataTypeOntology`: `Data` → `DataTypeOntology`
* `controller`: `Data` → `Controller`
* `subject`: `Data` → `Subject`
* `start`: `Data` → `Start` (optional for timeseries)
* `end`: `Data` → `End` (optional for timeseries)

### Actions

#### `define(dt: DataType, dto: DataTypeOntology, c: Controller, s: Subject [st: Start, e: End])`
* **Description:** Defines a dataset, with data of type `dt` as defined by `dto`, collected by `c` concerning `s`.
* **Creates:** A new defined dataset.

### Operational Principle
After `define(dt, dto, c, s)`, the defined dataset can be referenced in the future.

---

## Concept: DataAuthorization

### Purpose
To authorize a provider to share data about a subject with a recipient (initiated by subject).

### State

#### Fields
* `subject`: `DataAuthorization` → `Subject`
* `provider`: `DataAuthorization` → `Provider`
* `recipient`: `DataAuthorization` → `Recipient`
* `data`: `DataAuthorization` → `set Data`
* `expiration`: `DataAuthorization` → `Timestamp`
* `consent`: `DataAuthorization` → `Consent`
* `protocol`: `DataAuthorization` → `Protocol`

### Actions

#### `authorize(s: Subject, p: Provider, r: Recipient, d: set Data, e: Expiration, c: Consent, pr: Protocol)`
* **Caller:** A `Subject`
* **Description:** Creates a new data authorization allowing a provider to share data with a recipient.
* **Creates:** A fresh dataAuthorization `a` such that:
    * `a.subject = s`
    * `a.provider = p`
    * `a.recipient = r`
    * `a.data = d`
    * `a.expiration = e`
    * `a.consent = c`
    * `a.protocol = pr`
* **Returns:** `a: DataAuthorization`

#### `revoke(s: Subject, a: DataAuthorization)`
* **Caller:** A `Subject`
* **Description:** Revokes an existing data authorization by setting its expiration to now.
* **Modifies:** `a.expiration = Timestamp.now()`
* **Returns:** `a: DataAuthorization`

#### `grant(a: DataAuthorization)`
* **Caller:** A `Controller` (implied, likely the provider's system)
* **Description:** The provider provides the recipient access to the authorized data.
* **Effects:** `a.provider` provides `a.recipient` access to `a.data`.

#### `access(a: DataAuthorization)`
* **Caller:** A `Controller` (implied, likely the recipient's system)
* **Description:** The recipient pulls the authorized data from the provider.
* **Effects:** `a.recipient` pulls `a.data` from `a.provider`.

### Operational Principle
After `authorize(s,p,r,d,e,c,pr)` and `grant(a,d)`, and until `revoke(s,a)` or `Time.now >= e`, `p` must share `d` with `r`.

---

## Concept: DataReceipt

### Purpose
To proclaim a set of dataUses as a complete action or decision.

### State

#### Fields
* `controller`: `DataReceipt` → `Subject`
* `subject`: `DataReceipt` → `Subject`
* `dataUses`: `DataReceipt` → `set DataUse`

### Actions

#### `create(c: Controller, s: Subject, dus: DataUses)`
* **Caller:** A `Controller`
* **Description:** Creates a new data receipt, grouping several data uses into a single complete action or decision.
* **Creates:** A fresh dataReceipt `r` such that:
    * `r.controller = c`
    * `r.subject = s`
    * `r.dataUses = dus`
* **Returns:** `r: DataReceipt`

### Operational Principle
Controllers create data receipts for a user to view through a `traceService`.

---

## Concept: DataUse

### Purpose
To use data about a subject for a specific purpose in association with a \[legal] basis.

### State

#### Fields
* `controller`: `DataUse` → `Controller`
* `subject`: `DataUse` → `Subject`
* `data`: `DataUse` → `Data`
* `operation`: `DataUse` → `Operation`
* `operationOntology`: `DataUse` → `OperationOntology`
* `basis`: `DataUse` → `Basis`

### Actions

#### `use(c: Controller, s: Subject, d: Data, o: Operation, b: Basis)`
* **Caller:** A `Controller`
* **Description:** Records that a controller has used specific data about a subject for a particular operation and with a given basis.
* **Creates:** A fresh data use `u` such that:
    * `u.controller = c`
    * `u.subject = s`
    * `u.data = d`
    * `u.operation = o`
    * `u.basis = b`
* **Returns:** `u: DataUse`

#### `getBasis(u: DataUse)`
* **Caller:** A `Subject` (implied, often for traceability queries)
* **Description:** Retrieves the basis for a given data use.
* **Returns:** `u.basis: Basis`

### Operational Principle
Pair `use` and `basis`.

---

## Concept: Disclosure

### Purpose
Represents a provider sharing data about a subject with a recipient (initiated by provider).

### State

#### Fields
* `subject`: `Disclosure` → `Subject`
* `provider`: `Disclosure` → `Provider`
* `recipient`: `Disclosure` → `Recipient`
* `data`: `Disclosure` → `set Data`
* `expiration`: `Disclosure` → `Timestamp`
* `consent`: `Disclosure` → `Consent`
* `protocol`: `Disclosure` → `Protocol`

### Actions

#### `grant(s: Subject, p: Provider, r: Recipient, dd: set Data, e: Expiration, c: Consent, pr: Protocol)`
* **Caller:** A `Provider`
* **Description:** Creates a new disclosure, indicating that a provider is granting a recipient access to specific data.
* **Creates:** A fresh disclosure `d` such that `p` is provided access to `dd`:
    * `d.subject = s`
    * `d.provider = p`
    * `d.recipient = r`
    * `d.data = dd`
    * `d.expiration = e`
    * `d.consent = c`
    * `d.protocol = pr`
* **Returns:** `d: Disclosure`

#### `revoke(d: Disclosure)`
* **Caller:** A `Subject` (or potentially a `Provider`)
* **Description:** Revokes an existing disclosure by setting its expiration to now.
* **Modifies:** `d.expiration = Timestamp.now()`
* **Returns:** `d: Disclosure`

#### `access(d: Disclosure)`
* **Caller:** A `Controller` (implied, likely the recipient's system)
* **Description:** The recipient pulls the disclosed data from the provider.
* **Effects:** `d.recipient` pulls `d.data` from `d.provider`.

### Operational Principle
After `grant(s,p,r,dd,e,c,pr)` and until `revoke(s,a)` or `Time.now >= e`, `p` shares `d` with `r`.

---

## Concept: Identification

### Purpose
To identify different parties.

### State

#### Fields
* `identifier`: `Identification` → `Identifier`

### Actions

#### `create(i: identifier)`
* **Caller:** A `Subject` or `Controller`
* **Description:** Creates a new identification associated with some link (e.g., `mailto`).
* **Creates:** A new `Identification` instance.
* **Returns:** `ii: Identification`

### Operational Principle
Associates an identity with an identifier link (e.g., `mailto`).

---

## Concept: Introduction

### Purpose
To introduce a controller to the subject’s traceability service.

### State

#### Fields
* `subject`: `Introduction` → `Subject`
* `controller`: `Introduction` → `Controller`
* `traceService`: `Introduction` → `TraceService`

### Actions

#### `introduce(s: Subject, c: Controller, t: TraceService)`
* **Caller:** A `Subject`
* **Description:** A subject requests a controller to use a specific traceability service for their data interactions.
* **Creates:** A fresh introduction `i` such that:
    * `i.subject = s`
    * `i.controller = c`
    * `i.traceService = t`
* **Returns:** `i: Introduction`

#### `acknowledge(c: Controller, s: Subject, j: introduction)`
* **Caller:** A `Controller`
* **Description:** A controller agrees to trace their data interactions with a subject according to a given introduction.
* **Requires:** An existing `introduction j` where `j.subject = s` and `j.controller = c`.

### Operational Principle
After `introduce(s,c,t)` and `acknowledge (c,s,t)`, `c` and `s` must both use `t` to trace their data interactions.

---

## Concept: Term

### Purpose
To define a clear and specific purpose for which a specific set of data could be used.

### State

#### Fields
* `data`: `Term` → `Data`
* `purpose`: `Term` → `Purpose`
* `purposeOntology`: `Term` → `PurposeOntology`

### Actions

#### `define(d: Data, p: Purpose, po: PurposeOntology)`
* **Description:** Defines a potential agreement to use `d` for `p` as defined by `po`.
* **Creates:** A new defined `Term`.

### Operational Principle
After `define(d,p,po)`, the defined term can be referenced in consent-related attestations.

---

## Concept: TraceAgent

### Purpose
Represents an algorithm that checks sets of attestations against a set of rules.

### State

#### Fields
* `rules`: `TraceAgent` → `set Rule`

### Actions

#### `eval(a: set Attestations)`
* **Description:** Evaluates a set of attestations against the agent's rules, returning any detected issues.
* **Returns:** `i: set Issues` (empty if none)

#### `addRule(r: Rule)`
* **Description:** Adds a new rule to the `TraceAgent`'s set of rules.
* **Modifies:** `rules` is updated to include `r`.

### Operational Principle
`eval(a)` evaluates `a` against `rules` and returns any issues, to be shown in the traceability service client according to user settings.

---
# response:

The OTrace protocol, built on concept design principles, offers robust capabilities for transparency, accountability, and user control over data. Beyond financial services and car insurance, here are several other potential use cases that could significantly support justice for people, particularly in situations where power imbalances or opaque data practices can lead to harm:

***

### 1. **Gig Economy Worker Protection & Fair Compensation**

**Summary:** Gig workers (e.g., delivery drivers, ride-share drivers) often face opaque algorithms that determine their pay, task assignments, ratings, and even termination. This can lead to algorithmic wage theft, unfair deactivation, or discriminatory practices, with little recourse for the worker to understand *why* a decision was made.

**Justice Supported:**

*   **Algorithmic Fairness:** Ensures workers understand how their data is used in critical decisions.
*   **Preventing Wage Theft/Exploitation:** Provides transparency into payment calculations and task allocations.
*   **Right to Explanation:** Workers can demand explanations for low ratings, deactivations, or pay discrepancies.
*   **Improved Working Conditions:** Empowers workers to challenge unfair practices.

**OTrace Application:**

*   **`Identification`:** For the `Worker`, the `Gig Platform`, and possibly sub-contractors or dispatching services.
*   **`Introduction`:** Worker introduces the `Gig Platform` to MyTrace, requiring the platform to use the service for their data.
*   **`Data`:** Concepts for worker location data, task completion rates, customer ratings, idle time, driving speed, delivery success metrics, etc. These would be `define`d by the `Gig Platform`.
*   **`Term`:** `Gig Platform` defines specific `Term`s for data usage, e.g., "for task matching," "for quality assurance," "for calculating base pay," "for bonus eligibility," "for account deactivation review."
*   **`Consent`:** `Worker` provides granular `consent` to *each* specific `Data` and `Term` pair. For instance, they might `accept` location data for task matching but *not* for monitoring personal breaks or calculating fines.
*   **`DataUse`:** The `Gig Platform` `attest`s to `use`ing specific `Data` for specific `Operation`s, citing the appropriate `Consent` as the `basis`. (e.g., using "task completion rate" data for "bonus eligibility").
*   **`DataReceipt`:** The platform `create`s `DataReceipt`s for decisions, like "paid for task #123," "account deactivated due to X reasons," or "task offer generated based on Y factors."
*   **`TraceAgent`:**
    *   **Rule 1 (Consent Compliance):** A `TraceAgent` `eval`uates all `DataUse` attestations by the platform, checking that each is backed by a valid and unexpired `Consent` from the `Worker` for that specific `Data` and `Term`.
    *   **Rule 2 (Decision Explanation):** Flags `DataReceipt` attestations related to negative decisions (e.g., deactivation, pay reduction) that don't clearly link to the specific `DataUse` instances and `Term` that justify the decision.
    *   **Rule 3 (Discrimination Detection):** Advanced `TraceAgent`s could monitor patterns of `DataUse` and outcomes across different `Worker` demographics (e.g., if particular groups consistently receive lower-paying tasks despite similar performance data) and flag potential bias.

**Example Scenario:** A delivery driver is deactivated. They use MyTrace to review `DataUse` attestations related to their account. They find a `DataUse` where their "idle time between tasks" was used for "deactivation review," but their `Consent` explicitly excluded "idle time" from being used for negative performance evaluation. The `TraceAgent` flags this as a violation, providing evidence for the `Worker` to challenge the deactivation.

***

### 2. **Healthcare Data Sharing & Research Ethics**

**Summary:** Patients' sensitive health data is increasingly collected, analyzed, and shared for research, drug development, and AI training. Patients often lack clarity on who accesses their de-identified or anonymized data, for what precise purposes, and if those purposes align with their initial consent or ethical guidelines.

**Justice Supported:**

*   **Patient Autonomy:** Empowers individuals to control how their very sensitive data is used.
*   **Ethical Research:** Ensures data usage aligns with patient consent and research ethics.
*   **Preventing Exploitation:** Protects against unauthorized commercialization or misuse of health data.
*   **Right to Revoke Consent:** Allows patients to withdraw specific data uses if they change their mind or new research purposes emerge.

**OTrace Application:**

*   **`Identification`:** For the `Patient`, `Healthcare Provider` (hospital, clinic), `Research Institution`, `Pharmaceutical Company`.
*   **`Introduction`:** `Patient` introduces all relevant parties to MyTrace.
*   **`Data`:** Concepts for specific medical records, genetic data, lab results, imaging scans, treatment histories, etc., `define`d by the `Healthcare Provider`.
*   **`Term`:** `Research Institution` or `Pharmaceutical Company` `define`s detailed `Term`s for health data use, e.g., "for diabetes research," "for AI model training for disease diagnosis," "for drug efficacy studies for X condition," "for aggregated statistical analysis."
*   **`Consent`:** `Patient` gives explicit `consent` for *each specific data type* and `Term` (purpose), with clear expiry dates. This moves beyond vague "agree to terms and conditions" checkboxes.
*   **`Disclosure` / `DataAuthorization`:** Tracks when a `Healthcare Provider` `grant`s `Disclosure` or `Patient` `authorize`s `DataAuthorization` for `Data` sharing with a `Research Institution` or `Pharmaceutical Company`, ensuring it's tied to the `Patient`'s specific `Consent`.
*   **`DataUse`:** Each time a research team `access`es or processes the `Patient`'s `Data`, they `attest` to the specific `Data`, `Operation`, and `Basis` (`Consent`).
*   **`TraceAgent`:**
    *   **Rule 1 (Purpose Drift):** A `TraceAgent` flags if `DataUse` for a particular `Data` deviates from the original `Term` defined in the `Consent` (e.g., data consented for "diabetes research" being used for "fertility studies").
    *   **Rule 2 (Unauthorized Access):** Flags `DataUse` by any party that does not have a `DataAuthorization` or `Disclosure` linked to the `Patient`'s `Consent`.
    *   **Rule 3 (Consent Expiry):** Automatically flags any `DataUse` occurring after the `Consent` for that `Data` and `Term` has expired or been `revoke`d.

**Example Scenario:** A patient `consent`s to their anonymized genetic `Data` being used for "Alzheimer's disease research" for five years. Three years later, a pharmaceutical company, having acquired the research institution, begins `use`ing this `Data` to develop a new cosmetic product. The `TraceAgent` detects that the `DataUse` by the pharma company for a "cosmetic product development" `Operation` is not covered by the original "Alzheimer's disease research" `Term` in the `Patient`'s `Consent`, flagging a violation and notifying the `Patient`.

***

### 3. **Fair Housing & Rental Application Decisions**

**Summary:** Algorithms are increasingly used to screen potential tenants, setting rents, and processing evictions. These systems can embed biases based on race, socioeconomic status, or past credit issues, leading to discriminatory housing practices that are difficult for applicants to identify or challenge.

**Justice Supported:**

*   **Anti-Discrimination:** Provides transparency into factors influencing housing decisions, helping to uncover biased algorithms.
*   **Equitable Access:** Ensures fair and non-discriminatory access to housing opportunities.
*   **Right to Information:** Applicants can understand why they were denied or offered specific terms.

**OTrace Application:**

*   **`Identification`:** For the `Applicant`, `Property Management Company`, `Landlord`, and potentially `Credit Reporting Agencies` or `Tenant Screening Services`.
*   **`Introduction`:** `Applicant` introduces the `Property Management Company` (or main decision-maker) to MyTrace.
*   **`Data`:** Concepts for `Applicant`'s credit score, rental history, eviction records, income verification, employment history, references, demographic data (if legally collected). These would be `define`d by the `Property Management Company`.
*   **`Term`:** `Property Management Company` `define`s specific `Term`s for using `Applicant` `Data`, e.g., "for creditworthiness assessment," "for income verification," "for rental history check," "for lease offer generation."
*   **`Consent`:** `Applicant` provides explicit `consent` for *each piece of data* to be used for *specific purposes*. (e.g., "My credit score for creditworthiness," "My income for ability to pay rent").
*   **`DataAuthorization`:** Tracks `authorization` for `Property Management` to pull `Data` from `Credit Reporting Agencies` or `Tenant Screening Services`.
*   **`DataUse`:** When the `Property Management Company` processes an application, it `attest`s to `use`ing specific `Data` points for the `define`d `Term`s.
*   **`DataReceipt`:** `Property Management Company` `create`s `DataReceipt`s for "rental application decision" (e.g., accepted, denied, waitlisted) with references to the `DataUse` instances involved.
*   **`TraceAgent`:**
    *   **Rule 1 (Irrelevant Data Use):** A `TraceAgent` flags `DataUse` of `Data` not directly relevant to rental criteria (e.g., using "social media activity" for "creditworthiness assessment" if not consented).
    *   **Rule 2 (Consent Overreach):** Checks if `DataUse` exceeds the specific `Term` consented to by the `Applicant` (e.g., using income `Data` to predict likelihood of future lease violations, if not explicitly consented).
    *   **Rule 3 (Decision Rationale):** For denied applications, requires a `DataReceipt` that clearly links to the *specific* `DataUse` instances that led to the denial, enabling `Applicant`s to challenge the rationale.
    *   **Rule 4 (Pattern of Bias):** (More advanced) Could analyze aggregated, anonymized `DataUse` and `DataReceipt` patterns across many `Applicant`s to detect if certain demographic `Data` (if legally collected and consented to for analysis, or inferred) correlates with discriminatory outcomes that aren't justified by consented, relevant `DataUse`.

**Example Scenario:** An `Applicant` is denied housing and uses MyTrace. The `DataReceipt` for their denial shows that their "social media activity" was used for a "character assessment" `DataUse`. However, their `Consent` only allowed "social media activity" for "identity verification" and explicitly *denied* its use for "character assessment." The `TraceAgent` identifies this as a violation of consent, giving the `Applicant` strong grounds for appeal or legal action against discriminatory practices.

***

These use cases highlight how Concept Design and the OTrace protocol's focus on granular consent, detailed attestations, and automated rule-checking can empower individuals, promote transparency, and enable enforcement of fairness in complex, data-driven systems.

***

# OTrace Concepts

Here's a reformatting of your OTrace concepts into a clean Markdown preview, suitable for a static site.

---

## Concept: Attestation

### Purpose

To allow parties to attest to report actions performed at a particular time on data about a specific data subject.

### State

#### Fields

*   `attestor`: `Attestation` → `Party`
*   `dataSubject`: `Attestation` → `DataSubject` (possibly `set[DataSubjects]`, all "parties" associated with a consent)
*   `action`: `Attestation` → `Action`
*   `timestamp`: `Attestation` → `Timestamp`

#### Global State

*   `attestations`: `set Attestation`

### Actions

#### `attest(at: Attestor, a: Action, ds: Data Subject)`

*   **Caller:** A `Party`
*   **Description:** Creates a new attestation recording an action performed by an `Attestor` on data about a `DataSubject`.
*   **Creates:** A fresh attestation `att` such that:
    *   `att.attestor = at`
    *   `att.action = a`
    *   `att.timestamp = Timestamp.now()`
*   **Modifies:** `attestations.add(att)`

#### `getAll(ds: DataSubject)`

*   **Description:** Retrieves all attestations related to a specific data subject.
*   **Returns:** `attestations: set Attestation`

#### `upToDate(startDate: Date, endDate: Date, as: set Attestation)`

*   **Caller:** A `Controller`
*   **Description:** Generates an object attesting that the provided set of attestations (`as`) includes all actions between `startDate` and `endDate`.

### Operational Principle

After `attest(at, a) → att`, then `att` in `getAll()`.

---

## Concept: Consent

### Purpose

To form and manage consent agreements governing a controller’s use of a subject’s personal data.

### State

#### Type Definitions

*   `Term`: `(Data, Purpose)`
*   `ConsentStatus`: `REQUESTED | ACCEPTED | DENIED | REVOKED | EXPIRED`

#### Fields

*   `controller`: `Consent` → `Controller`
*   `subject`: `Consent` → `Subject`
*   `terms`: `Consent` → `set Term`
*   `expiry`: `Consent` → `Timestamp`
*   `status`: `Consent` → `ConsentStatus`

### Actions

#### `request(c: Controller, s: Subject, ts: set Term, e: Timestamp)`

*   **Caller:** A `Controller`
*   **Description:** Creates a new consent request from a controller to a subject for specified terms and an expiry date.
*   **Creates:** A fresh consent `consent` such that:
    *   `consent.controller = c`
    *   `consent.subject = s`
    *   `consent.terms = ts`
    *   `consent.expiry = e`
    *   `consent.status = REQUESTED`
*   **Returns:** `consent: Consent`

#### `accept(s: Subject, c: Consent)`

*   **Caller:** A `Subject`
*   **Description:** The subject accepts a pending consent request.
*   **Requires:** `c.status = REQUESTED` and `c.subject = s` (added `c.subject = s` for robustness, though implied by `Caller: A Subject`)
*   **Modifies:** `c.status = ACCEPTED`
*   **Returns:** `c: Consent`

#### `deny(s: Subject, c: Consent)`

*   **Caller:** A `Subject`
*   **Description:** The subject denies a pending consent request.
*   **Requires:** `c.status = REQUESTED` and `c.subject = s`
*   **Modifies:** `c.status = DENIED`
*   **Returns:** `c: Consent`

#### `revoke(s: Subject, c: Consent)`

*   **Caller:** A `Subject`
*   **Description:** The subject revokes an accepted consent.
*   **Requires:** `c.status = ACCEPTED` and `c.subject = s`
*   **Modifies:** `c.status = REVOKED`
*   **Returns:** `c: Consent`

#### `expire(c: Consent)`

*   **Caller:** Background action (system)
*   **Description:** Marks an accepted consent as expired if its expiry timestamp has passed.
*   **Requires:** `c.status = ACCEPTED` and `c.expiry is before now`
*   **Modifies:** `c.status = EXPIRED`

#### `permit(c: Controller, s: Subject, t: Term)`

*   **Caller:** A `Controller`
*   **Description:** Checks if a controller is permitted to use data for a specific term for a subject.
*   **Requires:** Some consent `c_inst` (renamed to avoid conflict with `c` in signature) where `c_inst.status = ACCEPTED` and `t` in `c_inst.terms`, and `c_inst.controller = c`, `c_inst.subject = s`. (Added consistency checks for `c` and `s` as they are arguments to the action).

### Operational Principle

After a controller requests consent for use of a subject’s data under some terms, and the subject accepts that consent, then so long as the subject does not revoke the consent and the consent does not expire, the controller is permitted to use the subject’s data on those terms.

---

## Concept: Data

### Purpose

To identify a specific dataset.

### State

#### Fields

*   `dataType`: `Data` → `DataType`
*   `dataTypeOntology`: `Data` → `DataTypeOntology`
*   `controller`: `Data` → `Controller`
*   `subject`: `Data` → `Subject`
*   `start`: `Data` → `Start` (optional for timeseries)
*   `end`: `Data` → `End` (optional for timeseries)

### Actions

#### `define(dt: DataType, dto: DataTypeOntology, c: Controller, s: Subject [st: Start, e: End])`

*   **Caller:** A `Controller`
*   **Description:** Defines a dataset, with data of type `dt` as defined by `dto`, collected by `c` concerning `s`. The `start` and `end` parameters are optional for timeseries data.
*   **Creates:** A new `Data` instance representing the defined dataset.

### Operational Principle

After `define(dt, dto, c, s)`, the defined dataset can be referenced in the future.

---

## Concept: DataAuthorization

### Purpose

To authorize a provider to share data about a subject with a recipient (initiated by subject).

### State

#### Fields

*   `subject`: `DataAuthorization` → `Subject`
*   `provider`: `DataAuthorization` → `Provider`
*   `recipient`: `DataAuthorization` → `Recipient`
*   `data`: `DataAuthorization` → `set Data`
*   `expiration`: `DataAuthorization` → `Timestamp`
*   `consent`: `DataAuthorization` → `Consent`
*   `protocol`: `DataAuthorization` → `Protocol`

### Actions

#### `authorize(s: Subject, p: Provider, r: Recipient, d: set Data, e: Expiration, c: Consent, pr: Protocol)`

*   **Caller:** A `Subject`
*   **Description:** Creates a new data authorization allowing a provider to share data with a recipient.
*   **Creates:** A fresh dataAuthorization `a` such that:
    *   `a.subject = s`
    *   `a.provider = p`
    *   `a.recipient = r`
    *   `a.data = d`
    *   `a.expiration = e`
    *   `a.consent = c`
    *   `a.protocol = pr`
*   **Returns:** `a: DataAuthorization`

#### `revoke(s: Subject, a: DataAuthorization)`

*   **Caller:** A `Subject`
*   **Description:** Revokes an existing data authorization by setting its expiration to now.
*   **Requires:** `a.subject = s`
*   **Modifies:** `a.expiration = Timestamp.now()`
*   **Returns:** `a: DataAuthorization`

#### `grant(a: DataAuthorization)`

*   **Caller:** The `DataAuthorization`'s `provider` (which is a `Controller` or `Party`)
*   **Description:** The provider provides the recipient access to the authorized data.
*   **Effects:** `a.provider` provides `a.recipient` access to `a.data`.

#### `access(a: DataAuthorization)`

*   **Caller:** The `DataAuthorization`'s `recipient` (which is a `Controller` or `Party`)
*   **Description:** The recipient pulls the authorized data from the provider.
*   **Effects:** `a.recipient` pulls `a.data` from `a.provider`.

### Operational Principle

After `authorize(s,p,r,d,e,c,pr)` and `grant(a)`, and until `revoke(s,a)` or `Time.now >= e`, `p` must share `d` with `r`. (Corrected `grant(a,d)` to `grant(a)` as per action signature).

---

## Concept: DataReceipt

### Purpose

To proclaim a set of dataUses as a complete action or decision.

### State

#### Fields

*   `controller`: `DataReceipt` → `Subject` (This field appears to store the `Subject` representing the `Controller` party)
*   `subject`: `DataReceipt` → `Subject`
*   `dataUses`: `DataReceipt` → `set DataUse`

### Actions

#### `create(c: Controller, s: Subject, dus: DataUses)`

*   **Caller:** A `Controller`
*   **Description:** Creates a new data receipt, grouping several data uses into a single complete action or decision.
*   **Creates:** A fresh dataReceipt `r` such that:
    *   `r.controller = c`
    *   `r.subject = s`
    *   `r.dataUses = dus`
*   **Returns:** `r: DataReceipt`

### Operational Principle

Controllers create data receipts for a user to view through a `traceService`.

---

## Concept: DataUse

### Purpose

To use data about a subject for a specific purpose in association with a \[legal] basis.

### State

#### Fields

*   `controller`: `DataUse` → `Controller`
*   `subject`: `DataUse` → `Subject`
*   `data`: `DataUse` → `Data`
*   `operation`: `DataUse` → `Operation`
*   `operationOntology`: `DataUse` → `OperationOntology`
*   `basis`: `DataUse` → `Basis`

### Actions

#### `use(c: Controller, s: Subject, d: Data, o: Operation, b: Basis)`

*   **Caller:** A `Controller`
*   **Description:** Records that a controller has used specific data about a subject for a particular operation and with a given basis.
*   **Creates:** A fresh data use `u` such that:
    *   `u.controller = c`
    *   `u.subject = s`
    *   `u.data = d`
    *   `u.operation = o`
    *   `u.basis = b`
*   **Returns:** `u: DataUse`

#### `getBasis(u: DataUse)`

*   **Caller:** A `Subject` (implied, often for traceability queries)
*   **Description:** Retrieves the `basis` for a given data use.
*   **Returns:** `u.basis: Basis`

### Operational Principle

Pair `use` and `basis`.

---

## Concept: Disclosure

### Purpose

Represents a provider sharing data about a subject with a recipient (initiated by provider).

### State

#### Fields

*   `subject`: `Disclosure` → `Subject`
*   `provider`: `Disclosure` → `Provider`
*   `recipient`: `Disclosure` → `Recipient`
*   `data`: `Disclosure` → `set Data`
*   `expiration`: `Disclosure` → `Timestamp`
*   `consent`: `Disclosure` → `Consent`
*   `protocol`: `Disclosure` → `Protocol`

### Actions

#### `grant(s: Subject, p: Provider, r: Recipient, dd: set Data, e: Expiration, c: Consent, pr: Protocol)`

*   **Caller:** A `Provider`
*   **Description:** Creates a new disclosure, indicating that a provider is granting a recipient access to specific data.
*   **Creates:** A fresh disclosure `d` such that `p` is provided access to `dd`:
    *   `d.subject = s`
    *   `d.provider = p`
    *   `d.recipient = r`
    *   `d.data = dd`
    *   `d.expiration = e`
    *   `d.consent = c`
    *   `d.protocol = pr`
*   **Returns:** `d: Disclosure`

#### `revoke(d: Disclosure)`

*   **Caller:** A `Subject` (or potentially the `Provider` or `Recipient` who initiated the disclosure, depending on policy)
*   **Description:** Revokes an existing disclosure by setting its expiration to now.
*   **Modifies:** `d.expiration = Timestamp.now()`
*   **Returns:** `d: Disclosure`

#### `access(d: Disclosure)`

*   **Caller:** The `Disclosure`'s `recipient` (which is a `Controller` or `Party`)
*   **Description:** The recipient pulls the disclosed data from the provider.
*   **Effects:** `d.recipient` pulls `d.data` from `d.provider`.

### Operational Principle

After `grant(s,p,r,dd,e,c,pr)` and until `revoke(d)` or `Time.now >= e`, `p` shares `d` with `r`. (Corrected `revoke(s,a)` to `revoke(d)` for consistency).

---

## Concept: Identification

### Purpose

To identify different parties.

### State

#### Fields

*   `identifier`: `Identification` → `Identifier`

### Actions

#### `create(i: Identifier)`

*   **Caller:** A `Subject` or `Controller`
*   **Description:** Creates a new identification associated with some unique identifier link (e.g., `mailto:`).
*   **Creates:** A new `Identification` instance `ii` such that `ii.identifier = i`.
*   **Returns:** `ii: Identification`

### Operational Principle

Associates an identity with an identifier link (e.g., `mailto`).

---

## Concept: Introduction

### Purpose

To introduce a controller to the subject’s traceability service.

### State

#### Fields

*   `subject`: `Introduction` → `Subject`
*   `controller`: `Introduction` → `Controller`
*   `traceService`: `Introduction` → `TraceService`

### Actions

#### `introduce(s: Subject, c: Controller, t: TraceService)`

*   **Caller:** A `Subject`
*   **Description:** A subject requests a controller to use a specific traceability service for their data interactions.
*   **Creates:** A fresh introduction `i` such that:
    *   `i.subject = s`
    *   `i.controller = c`
    *   `i.traceService = t`
*   **Returns:** `i: Introduction`

#### `acknowledge(c: Controller, s: Subject, j: Introduction)`

*   **Caller:** A `Controller`
*   **Description:** A controller agrees to trace their data interactions with a subject according to a given introduction.
*   **Requires:** An existing `introduction j` where `j.subject = s` and `j.controller = c`.
    *   *(Note: The original concept definition does not specify what state is modified or created by this action. In practice, this agreement might implicitly enable further attestations or be itself attested to by the `Controller`.)*

### Operational Principle

After `introduce(s,c,t)` and `acknowledge (c,s,j)`, `c` and `s` must both use `t` to trace their data interactions.

---

## Concept: Term

### Purpose

To define a clear and specific purpose for which a specific set of data could be used.

### State

#### Fields

*   `data`: `Term` → `Data`
*   `purpose`: `Term` → `Purpose`
*   `purposeOntology`: `Term` → `PurposeOntology`

### Actions

#### `define(d: Data, p: Purpose, po: PurposeOntology)`

*   **Caller:** A `Controller` (implied, typically who defines data uses for consent)
*   **Description:** Defines a potential agreement to use `d` for `p` as defined by `po`.
*   **Creates:** A new `Term` instance `term_inst` such that `term_inst.data = d`, `term_inst.purpose = p`, `term_inst.purposeOntology = po`.

### Operational Principle

After `define(d,p,po)`, the defined term can be referenced in consent-related attestations.

---

## Concept: TraceAgent

### Purpose

Represents an algorithm that checks sets of attestations against a set of rules.

### State

#### Fields

*   `rules`: `TraceAgent` → `set Rule`

### Actions

#### `eval(a: set Attestations)`

*   **Caller:** A `Controller` (e.g., the traceability service)
*   **Description:** Evaluates a set of attestations against the agent's rules, returning any detected issues.
*   **Returns:** `i: set Issues` (empty if none)

#### `addRule(r: Rule)`

*   **Caller:** A `Controller` (e.g., an administrator of the traceability service)
*   **Description:** Adds a new rule to the `TraceAgent`'s set of rules.
*   **Modifies:** `rules` is updated to include `r`.

### Operational Principle

`eval(a)` evaluates `a` against `rules` and returns any issues, to be shown in the traceability service client according to user settings.

---