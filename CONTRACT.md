# Privacy public contract

| Item | Target |
|---|---|
| Package | `@nuxt-layers/privacy` |
| Capability | Privacy, foundation, contract compatibility 1 |
| Version | 1.0.0-target (proposed) |
| Implementation, release, verification | None established: documentation-only repository; no package manifest or production source on master |
| Authority | Approved Privacy conceptual record (see [RESOURCES.md](RESOURCES.md)); this contract defines the target for rebuilding |

This is the independent consumer and implementation specification, not evidence of an operational service. The normative requirements below reproduce the approved behavioural design; the concrete signatures and wire conventions in §8 specify its intended public boundary. The existing Booking and Message Queue facets in §9 remain signature-compatible. No consumer reads implementation files or writes Privacy tables.

## Installation and composition

When accepted and packaged, install the compatible package through the host's declared dependencies. It has a framework-independent server entry `@nuxt-layers/privacy` with the single `composePrivacy` entry point; optional Nuxt registration uses `@nuxt-layers/privacy/nuxt`. These are target entry points, not currently installable examples. The host supplies selected provider instances, scoped PostgreSQL resources and verified authority, and registers the returned declarative contributions. It does not implement Privacy rules, queries, state machines, relays, pages or policy validation. No browser import exposes server services, proof or raw records. See §8 for types, composition and optional embedded UI; §5 for modes and binding requirements. Mandatory bindings must be compatible before readiness; tests alone never qualify production providers.

## 1. Purpose and ownership

Privacy is a stateful Foundation capability (PRIV-01–08). Its native service is framework-independent and usable without a hosted privacy supplier or graphical interface. Controllers, processors, privacy officers, case handlers, individuals, representatives and source capabilities use it to establish applicable constraints, record choices, coordinate rights and verify the scope of actual enforcement.

Privacy owns the processing and recipient register, specialist purpose and retention policies, consent and preference decisions, disclosure and transfer constraints, privacy assessments, rights and complaint cases, scoped owner instructions and attributable receipts. It owns its own records and their disposal. It provides source-qualified decisions, never a permission grant, a legal opinion, a global record search or an assertion of compliance.

| Responsibility outside the artefact | Owner |
|---|---|
| Legal applicability, lawful-basis qualification, exemptions, deadlines, transfer mechanisms and holds | Legal Compliance; accountable controller approves applicable decisions |
| Principal, group, tenant, membership, account standing, sessions, assurance and access decisions | IAM suite; Verification supplies applicable attested proof |
| Descriptive personal data, transaction facts, correction, disclosure, deletion and custody of original records | Profile and respective source owners |
| Notices and authorised publication | Publisher; Content Editor for editing; Localisation for translation |
| Operational settings; policy governance and required approval procedures | Configuration; designated policy and procedure owners under ADR-0018 |
| Safety investigations and incident response | Content Security, Moderation and responsible incident owners |
| Independent evidence, diagnostics, telemetry, reporting and discovery | Audit, Logging, Observability, Reporting and Search respectively |
| Transport, task execution, messaging, external connectivity and infrastructure | Message Queue, Workflow, Scheduler, Notifications, Integrations and installation operator |

Every source owner enforces its own access and privacy constraints and remains responsible for the accuracy of its storage register and its processing facts. The host selects authorised context and binds providers; it does not recreate Privacy's rules. A processing register or published notice does not prove lawful processing. PRIV-01–08 apply in both headless and optional native presentation modes.

## 2. Functional design and lifecycle

### 2.1 Processing register, assessment and policy (PRIV-01, PRIV-05, PRIV-08)

Register each processing activity with the responsible entity, controller/processor/joint-controller role and contact, purposes, subject and data categories, operations, custodians, recipient classes, storage mechanisms, countries, applicable qualified legal basis and special-category conditions, notice, retention and security constraints. Record actual source declarations separately from reviewed policy; a missing register or stale owner declaration is a coverage gap. Include cookies, browser storage, pixels, fingerprinting, telemetry, exports, derived indexes, caches, backups and subprocessors. Maintain explicit owner and processor coverage, not a universal inventory of people. Source revisions, removals and changes trigger reconciliation.

A policy starts draft, is submitted for qualification and applicable procedure, becomes effective only on approved evidence and its effective date, and may be suspended, superseded or retired. Keep necessary historical versions, not editable historical facts. Activate a coherent version atomically; reject conflicting effective rules rather than choosing a permissive one. A material change of purpose, recipients, legal basis, notice or risk requires fresh qualification and where necessary new consent. Suspension blocks affected new processing; retirement does not extinguish outstanding obligations.

For each operation evaluate the exact installation, authorised context, responsible controller, activity, purpose, categories, subject or applicable class, recipient, destination, time and relevant rule revision. Apply mandatory prohibitions, purpose and necessity limits, applicable legal conditions, restrictions and qualified holds before optional choices. Apply the most restrictive compatible condition where multiple rules apply; refer incompatible mandatory instructions to Legal Compliance without unsafe action. Consent is not a universal lawful basis. Non-consent processing may proceed only within its own qualified conditions. Return allowed, restricted, consent-required, denied or unknown with permitted categories/actions and review reasons. Allowed means the specialist conditions are met at the stated revision/time, not IAM authorisation. Unknown mandatory qualification blocks the affected action. Recheck before actual processing, release and reuse; a changed purpose or withdrawal invalidates a prior decision.

Provide assessment records for necessity and proportionality, legitimate interests, storage/access exemption, children's and sensitive data, profiling, automated decisions, data protection impact assessment (DPIA), recipients and transfers. Identify risks, affected persons, mitigations, residual risk, evidence, qualified reviewer and review date. Require assessment where the legal qualification requires it; do not approve high residual risk without required consultation or approval evidence. Reopen on material change or expiry. Do not infer adequacy, age threshold or exemption from a locale or country alone. Cross-border transfers require qualified destination, recipient and onward-transfer conditions; recipient access is separately authorised. Provide minimised processing register and assessment exports for accountable controllers and authorised reviewers.

### 2.2 Choices, notices and withdrawal (PRIV-02)

Define choices by controller, activity, purpose, subject or scoped device/guest claim, notice revision, scope of processing and applicable qualification. Separate consent from non-consent preferences (such as optional communications), objections and storage/access exceptions; do not switch the lawful basis simply to defeat withdrawal. Display effective notice in an accessible language before an affirmative choice; no preselection, bundled unrelated purposes, implied acceptance or consent conditioned on unrelated service access. Reject and withdraw are as easy as accept. Allow granular choices and an explicit reject-all optional purposes action. Where a qualified exception requires a simple objection mechanism, provide it even without consent. Optional technologies are inactive until the required choice or exception is established. Necessary technology still requires transparent inventory and qualification.

Capture exact notice revision/language, purposes, choice, channel, trusted time, actor/subject proof and evidence reference. Accept, refuse, withdraw or replace only the exact authorised scope; expiry, dispute, missing proof or material change makes prior positive choice unusable. States are absent, valid, refused, withdrawn, expired, disputed, invalid or not-required (derived from qualified rule). The last effective verified decision in the same scope governs; a late import cannot revive a later withdrawal. Where evidence ordering is uncertain, suppress consent-dependent processing and reconcile. Anonymous/device choice is purpose-bound, expiring and not silently joined to a person or another device; explicit verified linking only where qualified. A refusal or withdrawal is recorded durably before acknowledgement; no optional provider may veto it. Notify impacted owners and track cessation separately. Withdrawal affects future eligible processing, not lawful prior records or required preservation automatically. Return local effective time and owner status, not a promise of global deletion.

Support authorised consent receipt retrieval, current choices and their history; imported choice evidence is qualified to the same standard as native evidence, or rejected/quarantined. One local decision authority survives external provider migration.

### 2.3 Rights, complaints and owner coordination (PRIV-03, PRIV-04, PRIV-08)

Accept access, information/transparency, portability, rectification, erasure, restriction, objection (including direct marketing), withdrawal, applicable automated-decision safeguards (information, representations, human review and challenge), and privacy complaints. Accept requests from a person, verified guest, authorised representative or controller channel without requiring an account; support written and assisted requests. Record receipt time immediately, including incomplete or unverified requests. Issue a safe acknowledgement and unguessable case reference; never reveal record existence before authority is established. Guest proof uses relevant channel/transaction evidence, short-lived scoped claims and no forced permanent Profile. Representatives require independent verification of scope, standing and expiry. Identity owns identity linkage and dispute resolution. Account closure and rights fulfilment are separate; IAM Integration may route the journey but cannot decide privacy eligibility.

Case states: received → verifying → assessing → executing → reviewing → resolved → closed. A case can be awaiting clarification, authority, owner or qualified legal decision within those stages; mark overdue independently of state. A verified subject or handler may clarify scope; a handler may reject unsupported scope only with qualified reason and recourse. Authorised assisted intake preserves actual receipt time and channel rather than resetting the deadline to data entry. Where legally justified fees or manifestly unfounded or excessive request exceptions apply, record the qualified basis, amount if applicable, notice, deadline effect, review and recourse; no default charge or automatic rejection for repetition. The responsible billing owner handles payment; Privacy records the qualified condition and confirmed outcome only. A subject may cancel unneeded outstanding actions, but cancellation never undoes committed processing or mandatory obligations. Reopen or appeal through a linked review with new attributable decisions, preserving the original outcome. Complaint intake is distinct from a rights request even if both arrive together: create linked cases with independent deadlines and decisions, accept complaints in ordinary language through written, verbal or assisted channels, record actual receipt and acknowledgement, investigate proportionately, keep the complainant informed, record findings and remedial actions, and communicate a reasoned outcome without undue delay. The controller owns the investigation and any required procedural approval. For applicable UK complaints, acknowledgement is due within 30 days starting on the day after receipt; this is not the deadline for a linked rights request. Maintain a separately qualified response obligation, provide supervisory-authority recourse, and retain a minimal evidence trail. Do not require an account or legal terminology.

Compute deadlines from actual receipt, qualified jurisdiction, right, calendar/zone and permitted extensions or pauses. Verification or clarification does not reset the clock unless a qualified rule specifically permits it. Preserve original deadline and reason, start/end and revised deadline for each lawful change; send timely notices of extensions and reasons. For UK access, support the qualified one-month rule, lawful extension, reasonable and proportionate search, and applicable clarification/identity-verification timing rules; do not hard-code these globally. Escalate approaching deadlines and missing responses; inability to establish a deadline is a visible urgent exception, not an indefinite case.

Resolve scope and eligibility, enumerate each expected custodian from authoritative source declarations (including processors, backups and derived copies), issue narrow idempotent actions and track each separately. Where direct marketing objection applies, suppress the affected marketing processing immediately upon established objection and coordinate cessation without awaiting case closure. For access, obtain releasable data and required supplementary information on purpose, categories, recipients, retention, sources, rights and relevant automated decisions/transfers; distinguish unknown and not held. For portability, apply eligibility and scope to provided data, not all inferred data, produce structured machine-readable results, and support direct transfer where qualified and secure. Correction routes to owners and affected recipients; restriction prevents disallowed processing while allowing qualified preservation; objection and withdrawal suspend applicable processing; erasure requests identify hold/exemption subsets separately. Automated-decision safeguards route to the decision owner for meaningful human intervention and response. A controller can fulfil low-risk verified requests automatically where qualified; sensitive, contested, exceptional or third-party cases require independent review and applicable procedure, dual approval only when required by risk or policy.

Owner task states: pending, dispatched, acknowledged, executing, completed, not-held, refused, restricted, failed, unknown or cancelled. Only an authenticated owner receipt with matching scope, instruction, revision and evidence changes factual outcome; reject conflicting or stale receipts and reconcile. Acknowledgement is not execution. Track live, replica, index, cache, backup and processor copy states separately. Before release, review exemptions, redactions, third-party rights, identity, current disclosure authority and scope. Store a minimal manifest and protected result references, not a permanent subject dossier. A release or register export is queued, preparing, ready, failed, expired, revoked or cancelled. Only a ready, unexpired result may be disclosed after fresh recipient authority and applicable independent evidence checks. Preparation failure is recoverable without creating duplicate releases; revocation stops further access and pending transfers, not already delivered copies. Permit cancellation before release, authorised re-preparation after expiry and status retrieval by the authorised initiator. For direct portability transfers, record destination validation, attempted delivery and attributable acceptance or uncertainty. A case result is complete, partial, restricted, refused, failed, cancelled or unknown with coverage, redactions, reasons, remaining obligations and recourse. Complete requires all required owners accounted for and actual qualified outcomes; closure with partial or restricted result requires explicit review and accurate explanation. Never represent a missing reply, restored copy or provider acknowledgement as deletion. A new adverse receipt reopens reconciliation even after closure.

### 2.4 Retention and disposition (PRIV-03, PRIV-05)

Version rules by controller, activity, category and jurisdiction. Define trigger, calendar basis, earliest/latest qualified disposition, permitted retention purpose, action (review, restrict, anonymise, erase), exception, approval and next review. No universal retention duration; absent qualified mandatory rule prevents irreversible or unrestricted processing and raises review. A hold specifies owner, exact record/category subset, qualified reason, issuer, start, review/release and evidence. It prevents only conflicting disposition; it does not extend unrelated retention or grant access. On release recalculate against original trigger and effective rules, not a fresh arbitrary period. Require current authority and owner preconditions before irreversible actions.

Source owners perform retention, recipient notifications, anonymisation and deletion; Privacy coordinates and records receipts. Restrict access during justified preservation. Distinguish live deletion from backup expiry; quarantine restored data and replay outstanding erasures/restrictions before normal access. Acknowledged irreversible prior downloads are outside revocation control; document limits and required recipient follow-up. Anonymisation requires qualified re-identification assessment; pseudonymisation is not erasure.

Privacy applies the same rules to its own records: remove raw verification proof promptly once standing is established unless qualified retention requires it; retain minimum decision and receipt evidence for the justified challenge period, with explicit review/expiry. Result artefacts expire at the earlier of the qualified release period or configured availability; revoke links on expiry or loss of authority. Expiry cannot destroy held evidence; restrict it instead. No indefinite log/evidence exemption. Migration and restoration preserve withdrawal, restrictions and minimum tombstones until all applicable copy obligations expire.

### 2.5 Information model

Logical namespace `privacy`; all records below are Privacy-owned except referenced source evidence. UUID identifiers are opaque, unique within the installation, immutable and not credentials. Each persistent record has an envelope:

| Field | Type | Required / cardinality | Meaning, authority and constraints |
|---|---|---|---|
| id, installationId | opaque identifier | each one | Installation-owned identity; immutable |
| tenantId, owningGroupId | opaque identifier | both for tenant records; absent for genuine installation records | Server-resolved ownership; installation records have explicit installation access scope |
| controllerRef, controllerRole | qualified entity reference, controller/processor/joint-controller | one each for processing/subject scope | Controller responsibility; not IAM permission |
| revision, schemaVersion | positive integer | each one | Monotonic aggregate revision; schema compatibility |
| createdAt, recordedAt, effectiveFrom, effectiveUntil | UTC instant | first three required; end optional | Clock provenance; effective interval half-open; no backdating without qualified correction |
| actorRef, sourceRef, sourceRevision, evidenceRefs | opaque references and revision | actor/source required, evidence zero or more | Attributed trusted provenance; protected when identifying |
| classification, dispositionRef | classified value, rule reference | each one | Governs access and retention; legal qualification may be pending |

Model fields below are required unless marked optional (?) or repeated (*, zero or more; +, one or more). Text is bounded plain text or safe structured content; references include owner, scope, identifier and revision. No private foreign-store joins. Sensitive subject and proof references are separately protected; public outputs contain only explicitly releasable projections.

| Model / fields | Type | Required / cardinality | Meaning, authority and constraints |
|---|---|---|---|
| Activity: purposeId, operations+, subjectClasses+, dataCategories+, custodianRefs+, recipientRefs*, mechanismRefs*, jurisdictionRefs+, basisRefs*, noticeRef?, retentionRefs*, state, reviewAt | identifiers, enumerations, refs, instant | as marked | Declared facts, qualified rule references; effective requires all mandatory evidence |
| Custodian/recipient: ownerRef, role, contactRef, categories+, locations*, storageRegisterRef, processorRefs*, capabilities+, coverage, reviewedAt | refs, enumerations, instant | as marked | Source-declared scope, copy types and action support; coverage verified/declared/missing/stale |
| Rule: activityRef, purposeId, action, categories+, subjectClass?, recipientRef?, jurisdictionRefs+, qualificationRef, conditions*, exceptionRefs*, procedureRef?, state, reviewAt | refs, enum, structured constraints, instant | as marked | Versioned specialist policy; no arbitrary executable expressions |
| Assessment: activityRef, kind, necessity, impact, risks+, mitigations*, residualRisk, qualificationRef?, reviewerRef?, decision, reviewAt | controlled categories, bounded text, refs, instant | as marked | Draft/review/effective/reopened/retired; qualified assessment, not legal authority |
| Notice binding: activityRef, purposeId, publicationRef, language, contentRevision, effectiveFrom | refs, BCP 47 tag, revision, instant | one each | Published version and material change provenance |
| Choice: subjectRef, subjectKind, activityRef, purposeId, noticeBindingRef, scope, choiceKind, decision, proofRef, channel, chosenAt, expiryAt?, previousRef? | refs, enums, scoped value, instant | as marked | Append-only decision history; unique effective choice per exact scope; proof not reusable identity |
| RetentionRule: activityRef, category, triggerKind, duration/absoluteBound, zone, action, qualificationRef, reviewInterval, exceptionRefs* | refs, duration or instant, IANA zone, enums | as marked | No unqualified effective rule; earliest/latest bounds explicit |
| Hold: ruleRef, ownerRef, targetScope, instructionRef, startAt, reviewAt, releasedAt?, ownerStatus | refs, scope, instants, enum | as marked | Independently qualified, narrow, owner enforcement separate |
| Case: subjectRef?, claimantProofRef?, contactRef, kind, rights*, activityScope*, requestRef, receiptChannel, receivedAt, acknowledgedAt?, acknowledgementDueAt?, deadline?, deadlineHistory*, assignedTo?, state, waitReason?, decision?, feeConditionRef?, relatedCaseRefs*, parentCaseRef?, reviewedBy?, outcome?, recourseRef? | refs, enums, scope, instants, structured history | as marked | Kind rights or complaint; at least one right for a rights case; complaint and rights cases linked rather than combined. Unverified case cannot disclose; deadline unknown explicitly; protected complaint and case narrative references |
| Task: caseRef? or ruleRef/choiceRef, ownerRef, action, scope, instructionRevision, dueAt?, state, attemptCount, nextAttemptAt?, idempotencyRef, receiptRefs* | refs, enums, scope, instants, integer | exactly one initiating authority | Unique logical action per owner/scope/revision; no duplicated execution on retry |
| Receipt: taskRef, ownerRef, ownerRevision, disposition, copyStatuses*, observedAt, evidenceRefs*, reason?, nextReviewAt? | refs, revision, enum, structured copy results, instant | as marked | Attributed source fact, immutable; supersession explicit |
| Release: caseRef? or registerExportScope, manifest?, artefactRefs*, format, redactionSummary?, authorisedRecipientRef, requestedAt, expiresAt?, releaseState, releasedAt?, deliveryReceiptRef? | refs, structured manifest, instant, enum | as marked | Exactly one case or authorised register export scope; ready requires manifest, one or more artefact references and expiry; manifest includes source, categories, format, digest, version and coverage |
| Operational records: idempotency scope/key/fingerprint/resultRef/expiry, outbox event/revision/delivery state, work lease/attempt/deadline | bounded values and references | per accepted operation/event/work item | Private operational state; no raw subject payload |

Activity to rules, choices, assessments and tasks is one-to-many; case to tasks/releases is one-to-many; task to receipts one-to-many. Validate same installation and authorised controller/tenant boundaries, existence and version through source ports. Do not cascade-delete independent evidence or source records. A correction appends attributable supersession, never rewrites a historical choice. Derived case summaries, coverage, deadline queues and reports are revisioned, reconstructible and never authoritative.

### 2.6 Consistency, recovery and capacity

Use durable transactional storage for decisions, requests, idempotency and source outbox together. Serialise conflicting writes to an aggregate with expected revision; concurrent withdrawal wins over earlier uncommitted positive choice, and contradictory same-revision evidence restricts until reconciled. Idempotency is scoped by caller, operation and resource; identical retry returns original outcome, different intent conflicts. Retain keys for at least 24 hours and for long-running instructions until their reconciliation/qualified disposal. No external call inside an unbounded transaction; persist intent first, then obtain receipt. Timeouts after submission produce unknown or pending, not failure implying no effect.

Continuously admit bounded work; durable workers claim with expiring leases, retry transient failures with exponential backoff (1 minute to 1 hour, maximum eight automatic attempts before explicit intervention; deadlines override delay), reconcile expired claims and unknown owner results without duplicate action. Scan due work at least every five minutes in unattended operation, deadline risks at least hourly; missed runs catch up, overlapping runs coalesce by logical key. Cancellation stops uncommitted future tasks; already accepted owner actions require explicit cancellation acknowledgement. Durable work and delivery states remain independently visible. On recovery replay withdrawal/restriction/disposition evidence before affected service becomes ready; unknown or irreconcilable outcomes stay restricted. No ephemeral store fallback or speculative positive decision.

Default operational bounds: 100 items per query page, 100 bulk items, 64 KiB command envelope excluding streamed evidence, 100 recipients/custodians per dispatch batch, 20 concurrent owner calls per installation and 4 per tenant, 10-second owner call timeout. Larger work paginates or streams asynchronously; report capacity refusal and retry guidance without truncating silently. Rate-limit unauthenticated intake and proof attempts without discarding a genuinely received rights request. Target p95 ≤250 ms for local decision reads and ≤500 ms for durable command admission at 50 reads/s and 10 writes/s, 20 concurrent clients, 100 tenants, one million choice records and 10,000 open cases using a conforming local relational provider, excluding upstream qualification/owner latency; return dependency status within bounded timeout. Measure end-to-end separately. Scale workers with per-tenant fairness; do not weaken isolation. Use no shared or persistent decision cache for positive choices, legal decisions, protected results or authority. Bounded request-local memoisation only within one unchanged revision and authorised operation; optional presentation caches contain no protected data and invalidate on revision.

## 3. Public interfaces

Intended typed contracts, not implemented exports; the exact method signatures are in §8. The five stable interfaces are `privacy-policy`, `consent-choice`, `disclosure-constraint`, `retention-coordination` and `rights-request`. A single server command/query implementation serves headless and HTTP consumers. Commands return committed revision and outcome or a typed failure; asynchronous commands return durable case/task reference and pending status. Query results identify owner, authorised scope, revision, effective/observed time, source coverage and uncertainty. Caller context is supplied by trusted server binding, never a client assertion.

Shared inputs: Context = installation, tenant/group or installation scope, controller, authenticated actor or scoped guest proof, correlation; DecisionInput = activity, purpose, operation, category set, subject/class, recipient/destination if applicable, as-of instant; Change = model fields, expected revision for updates, reason and idempotency key. List = authorised filters, cursor, limit (default 25/max 100), sort by recorded time or deadline plus ID, optional effective/as-known time. Result = status, ref, revision, effective time, evidence/coverage and safe reason; Decision adds allowed categories/actions, conditions, qualification refs, expiry and choice state. A historical query is never a live authorisation. Payloads and results use versioned JSON, explicit UTC ISO instants, IANA zones and opaque references. Permission suffixes below are prefixed `privacy.`.

| Typed operation | HTTP method and path | Permission | Input → Output |
|---|---|---|---|
| listActivities / getActivity | GET /api/privacy/v1/activities ; GET /api/privacy/v1/activities/:id | register.read | List / id → activity projection |
| declareActivity | POST /api/privacy/v1/activities | register.write | Change(Activity) → draft |
| transitionActivity | POST /api/privacy/v1/activities/:id/transitions | policy.manage | Change(action submit/activate/suspend/retire/revise, qualification/procedure refs) → revision |
| upsertCustodian / listCustodians | PUT /api/privacy/v1/custodians/:id ; GET /api/privacy/v1/custodians | register.write / register.read | Change(Custodian) / List → record / page |
| putRule / transitionRule / listRules | PUT /api/privacy/v1/rules/:id ; POST /api/privacy/v1/rules/:id/transitions ; GET /api/privacy/v1/rules | policy.manage / policy.manage / policy.read | Change(Rule) / transition / List → revision / page |
| putAssessment / reviewAssessment / listAssessments | PUT /api/privacy/v1/assessments/:id ; POST /api/privacy/v1/assessments/:id/reviews ; GET /api/privacy/v1/assessments | assessment.manage / assessment.review / assessment.read | Change(Assessment) / decision+evidence / List → record / page |
| bindNotice / getNotice / listNotices | POST /api/privacy/v1/notices ; GET /api/privacy/v1/notices/:id ; GET /api/privacy/v1/notices | policy.manage / public notice scope / public notice scope | binding / id / authorised activity, purpose and locale → version / releasable notice reference / bounded current public notices |
| resolveProcessing / resolveDisclosure | POST /api/privacy/v1/decisions/processing ; POST /api/privacy/v1/decisions/disclosure | decision.evaluate | DecisionInput → Decision |
| getChoices / recordChoice / withdrawChoice | GET /api/privacy/v1/choices ; POST /api/privacy/v1/choices ; POST /api/privacy/v1/choices/withdraw | choice.self or choice.delegate | subject scope / Choice evidence / exact purpose scope → page or effective receipt |
| importChoices | POST /api/privacy/v1/choices/import | exchange.manage | bounded versioned evidence records → accepted/rejected/conflicting per item |
| putRetentionRule / listRetentionRules | PUT /api/privacy/v1/retention-rules/:id ; GET /api/privacy/v1/retention-rules | retention.manage / retention.read | Change(RetentionRule) / List → record / page |
| applyHold / releaseHold / listHolds | POST /api/privacy/v1/holds ; POST /api/privacy/v1/holds/:id/release ; GET /api/privacy/v1/holds | retention.manage / retention.manage / retention.read | qualified Hold / release evidence / List → rule and owner task status / page |
| resolveRetention | POST /api/privacy/v1/decisions/retention | decision.evaluate | activity/category/trigger/subject scope → applicable bounds, holds, action, certainty |
| submitCase | POST /api/privacy/v1/cases | public intake or case.submit | kind, rights where applicable, scoped claim/contact, request and receipt channel; trusted actual receipt time for assisted intake → safe acknowledgement |
| verifyClaim / clarifyCase | POST /api/privacy/v1/cases/:id/verify ; POST /api/privacy/v1/cases/:id/clarify | scoped pre-verification claim or case.self or case.handle / case.self or case.handle | proof tied to original claim / clarification → safe verification outcome or authorised case status; no disclosure before proof |
| listCases / getCase | GET /api/privacy/v1/cases ; GET /api/privacy/v1/cases/:id | case.self or case.read | List / id → authorised summary / detail |
| transitionCase | POST /api/privacy/v1/cases/:id/transitions | case.handle or case.self for permitted cancellation/appeal | Change(assess, assign, dispatch, extend, review, resolve, close, cancel, appeal, reopen) + scope, reason, qualification and procedure refs → case and tasks |
| requestDisposition | POST /api/privacy/v1/tasks | retention.manage or case.handle | initiating ref, scope, owner, action, due → durable task |
| listTasks / getTask | GET /api/privacy/v1/tasks ; GET /api/privacy/v1/tasks/:id | case.read or owner.task | List / id → authorised task projection |
| recordReceipt | POST /api/privacy/v1/tasks/:id/receipts | owner.receipt | Receipt with trusted owner identity → accepted or conflict, task revision |
| reconcileTask | POST /api/privacy/v1/tasks/:id/reconcile | operations.manage or case.handle | reason, expected revision, retry/cancel/reconcile → pending or qualified outcome |
| prepareRelease / getRelease / downloadRelease / transitionRelease | POST /api/privacy/v1/cases/:id/releases ; GET /api/privacy/v1/releases/:id ; GET /api/privacy/v1/releases/:id/content ; POST /api/privacy/v1/releases/:id/transitions | case.release / case.self or case.release or exchange.manage / same / case.release or exchange.manage, or case.self for own cancellation | approved scope and recipient / id / id / expected revision, cancel, revoke or reprepare and reason → pending reference, scoped status, authorised stream or revised state |
| listCoverage / getSummary | GET /api/privacy/v1/coverage ; GET /api/privacy/v1/summary | register.read / report.read | List / period+grouping → source coverage / qualified measures |
| exportRegister | POST /api/privacy/v1/exports | exchange.manage | authorised scope, model selection, format → pending release reference; use getRelease and downloadRelease for status and content |
| getWorkStatus / runDueWork | GET /api/privacy/v1/status ; POST /api/privacy/v1/work | operations.read / operations.manage | scope / bounded due-work request → status / accepted work |

Each command validates exact input shape, bounded strings, identifier and reference ownership, version, timestamps, allowed states and field applicability; reject unrecognised actions and conflicting keys. Filtering supports controller, activity, category, owner, state, right, effective interval and due-date ranges as relevant; text search only within authorised register/case references and titles, never proof material or unauthorised counts. Cursor binds scope/filter/sort; reject changed or invalid cursor. Bulk imports return per-item outcomes, do not imply atomic success across owners. Exports stream versioned UTF-8 JSON and CSV for tabular data (escape formula injection), accessible human-readable result plus machine-readable portability data; import validates schema, evidence and provenance before applying. External transfers use approved Integrations binding with secure destination and release receipts.

HTTP uses 200 for committed query/action, 201 for created resource, 202 for durable acceptance, 400 validation, 401 missing authentication for protected operations, 403 denied or indistinguishable 404 for hidden resource, 409 revision/idempotency conflict, 413 limit, 429 throttling, 503 unavailable; normalised problem details and explicit outcome certainty. No GET mutates state. All transports enforce identical procedural gates and authority, including API Gateway; no direct API bypass. Protect downloads against replay, guessing and stale grants; no public bearer export URL. Use bounded, encrypted result streaming with no-store responses.

### Errors

Use the designated Error Normalisation contract, preserving observed outcome and correlation; map validation/transition to invalid, authentication/proof to unauthenticated, authorisation/restriction/consent to forbidden, not found/expired release to not_found, revision/receipt conflict to conflict, limits to throttled, unavailable/qualification/coverage/unknown outcome to unavailable, unexpected to internal or unclassified. Outcome certainty uses the normalisation contract's observed values; pending/partial is separately reported as domain state. catalogue source `privacy`, stable source-prefixed codes (the uppercase input codes below map to privacy.<lower-kebab-suffix>), message keys `privacy.errors.<lower-kebab-suffix>`. No private identifiers, legal evidence, stack or provider secrets in public text. Unknown/malformed errors map to safe unexpected outcome, with diagnostics separate. Retry only when idempotency or verified non-commit permits.

| Code | Meaning / category | Outcome and retry | Message reference / disclosure |
|---|---|---|---|
| PRIVACY_INVALID_INPUT | validation | no change; correct | invalid-input; field only |
| PRIVACY_NOT_AUTHENTICATED | authentication | no change; establish proof | not-authenticated |
| PRIVACY_ACCESS_DENIED | authorisation | no change; no automatic retry | access-denied; conceal existence |
| PRIVACY_NOT_FOUND | not found or concealed | no change | not-found |
| PRIVACY_CONFLICT | revision or key conflict | no change; reload/reconcile | conflict |
| PRIVACY_INVALID_TRANSITION | domain constraint | no change; correct state | invalid-transition |
| PRIVACY_QUALIFICATION_REQUIRED | missing/stale/conflicting legal qualification | restricted/pending review | qualification-required |
| PRIVACY_CONSENT_REQUIRED | valid choice missing | no processing; obtain valid choice | consent-required |
| PRIVACY_RESTRICTED | hold, purpose, disclosure or procedure blocks act | restricted; qualified review | restricted |
| PRIVACY_PROOF_REQUIRED | subject/representative proof insufficient | pending; verify | proof-required |
| PRIVACY_COVERAGE_INCOMPLETE | owner/copy coverage missing | partial/unknown; reconcile | coverage-incomplete |
| PRIVACY_RECEIPT_CONFLICT | mismatched or disputed receipt | unknown; reconcile | receipt-conflict |
| PRIVACY_LIMIT_EXCEEDED | request or capacity bound | no admission; reduce/rate-limit retry | limit-exceeded |
| PRIVACY_DEPENDENCY_UNAVAILABLE | provider/time/persistence/audit unavailable | refused or existing pending; retry safely | dependency-unavailable |
| PRIVACY_OUTCOME_UNKNOWN | timeout/interruption after admission | unknown; lookup by key | outcome-unknown |
| PRIVACY_EXPORT_EXPIRED | release revoked/expired | no disclosure; reassess | export-expired |
| PRIVACY_UNEXPECTED | unexpected or malformed failure | unknown unless established; reconcile | unexpected |

### Events, evidence and reporting

Durable source outbox emits `privacy.activity.changed`, `privacy.rule.changed`, `privacy.assessment.changed`, `privacy.choice.changed`, `privacy.choice.withdrawn`, `privacy.case.changed`, `privacy.task.issued`, `privacy.receipt.accepted`, `privacy.coverage.invalidated`, `privacy.release.revoked` on committed corresponding changes. Envelope: event ID, schema version, source owner, installation/authorised scope, aggregate reference/revision, occurred/recorded instant, correlation/causation, change kind and minimal target reference. No subject proof or result contents. Message Queue transports, never owns decisions. At-least-once, ordering by aggregate revision, consumer deduplication by event ID; gaps trigger authorised current-state fetch. Replay does not grant authority or revive choice. Consume authenticated owner receipt, declaration revision, notice change, qualified legal/hold change and applicable IAM revocation through public ports; validate scope and revision, reconcile missing or duplicate events. Polling/reconciliation remains available when no distributed transport is selected.

Audit source vocabulary `privacy.policy.change`, `privacy.assessment.review`, `privacy.choice.record`, `privacy.choice.withdraw`, `privacy.case.access`, `privacy.case.decision`, `privacy.hold.change`, `privacy.task.disposition`, `privacy.release.access`, `privacy.export`, `privacy.authority.denied`, `privacy.reconciliation`, `privacy.configuration.change`: capture committed/rejected outcome, actor, action, protected resource reference, scope, source revision, reason category, time, correlation and evidence reference, not raw payload. Required privileged release or irreversible authorisation refuses if accountable evidence cannot be durably recorded; withdrawal and rights intake must not be lost due to remote Audit outage: commit local attributable evidence/outbox, retain pending independent receipt and block dependent privileged release until required evidence is confirmed. Audit owns independent custody; never fabricate receipt.

Logging codes `privacy.validation.rejected` (warning, sampled abuse), `privacy.provider.timeout`, `privacy.delivery.retry`, `privacy.coverage.stale`, `privacy.deadline.risk` (warning), `privacy.receipt.conflict`, `privacy.persistence.failed`, `privacy.audit.pending`, `privacy.recovery.blocked`, `privacy.unexpected` (error; critical when isolation/readiness is threatened), `privacy.lifecycle.ready` (information). Structured context is source, component, safe error category, correlation, attempt, duration, provider kind and outcome; no subject/contact, evidence, export, secret, exact request text or identifying metric labels. Logging failure reports degraded diagnostics independently; no recursive logging or rollback of committed business outcome.

Report source offers authorised scoped counts by activity, controller, purpose, right, state, owner, deadline band and period: declarations/expected owners and gaps; valid/withdrawn/refused choices within declared denominator; requests received/resolved/overdue, elapsed time, pending tasks, partial/restricted outcomes and receipt coverage. Include observation time, known denominator, revision, exclusions and unknowns; no compliance score. Native summary is current authoritative projection, Reporting owns reusable report execution/export. Suppress small or identifying cross-group aggregates unless explicitly authorised and qualified; report output, cache and re-use require current disclosure checks. Search may receive minimised source-owned projections only through approved discovery contract; no private case index or public snippets.

## 4. Roles, permissions and data protection

Apply Identity and Access, Security, Privacy Standards and installation architecture SEC-01–20. Domain 1 infrastructure access grants no case access; Domain 2 oversight needs explicit authorised installation/target scope; Domain 3 subjects and tenant officers operate only in permitted contexts. Tenant/group hierarchy, payer or corporate office grants no implicit inheritance. Controllers and joint controllers have explicitly qualified sharing scope; separate tenant and group ownership from legal entity. Cross-tenant cases require independently authorised target scope and qualified disclosure for each owner; no global subject matching. Public notices are public only by authorised publication. Guests use limited proof, not broad account access.

| Permission | Purpose / action | Resource and scope | Authority / constraints |
|---|---|---|---|
| privacy.register.read / write | view / declare processing and owners | authorised controller/activity | officer or scoped source workload; writes attributable |
| privacy.policy.read / manage | inspect / revise specialist rules, bind notices | authorised controller/activity | officer; qualified approval for activation |
| privacy.assessment.read / manage / review | inspect / prepare / review assessment | scoped activity | reviewer independent where required |
| privacy.decision.evaluate | current constraint query | exact authorised activity/action | source service or authorised controller; no subject enumeration |
| privacy.choice.self / delegate | view/change own or represented choices | exact subject/purpose | verified subject or expiring delegated authority |
| privacy.case.submit / self | submit, inspect own case, clarify, cancel/appeal | verified claim scope | unverified intake only safe acknowledgement |
| privacy.case.read / handle / release | scoped worklist, decisions, release | assigned/controller case | handler; release step-up and applicable review |
| privacy.retention.read / manage | rules, holds and dispositions | exact controller/category/owner | qualification and procedure before irreversible actions |
| privacy.owner.task / receipt | receive task / supply source outcome | workload-owned task only | trusted service identity and source revision |
| privacy.exchange.manage | import/export register and choices | authorised controller scope | step-up; qualified destination and provenance |
| privacy.report.read | scoped measures | authorised report scope | suppress unauthorised aggregation |
| privacy.operations.read / manage | redacted health and bounded recovery | installation or assigned scope | no business access by operator title |

Authorisation owns role assignment and resource decisions. All protected reads, commands, events, work, download and presentation use current server authority and resource context; unknown or unavailable authority fails closed. Sensitive disclosure, export, representative grant, policy/hold override and privileged case resolution require recent phishing-resistant authentication (maximum 10 minutes unless stricter qualified policy); workload operations require scoped service identity, not a human session. Ordinary self-service choices use proportionate verified proof; withdrawal remains easy. Expired delegation, lost membership or account standing invalidates ongoing access and release; recheck before each sensitive action and download. Required procedural completion evidence is validated, never recreated in Privacy.

Encrypt data in transit and at rest with scoped keys through approved cryptographic facilities; separate proof, contact, subject and result access; no secrets or raw proof in logs, events or URLs. Protect against forged consent, replay, CSRF, enumeration, confused deputies, cross-tenant aggregate inference, unsafe imported content, malicious release recipients and restored deleted records. Use scoped transactions, least privilege, RLS where appropriate, output encoding, bounded request/worker budgets and non-enumerating errors. Privacy does not invent universal legal deadlines, retention periods or age thresholds. Privacy's own storage register includes server state, guest proof, consent mechanism, temporary results and any browser storage; no optional telemetry by default.

Apply UK GDPR, Data Protection Act 2018 and PECR as amended by Data (Use and Access) Act 2025 for applicable UK processing; EU GDPR where applicable; controller/processor duties, individual rights, complaints, DPIA, transparency, breach coordination and transfer constraints are qualified by Legal Compliance, with accountable controller decisions. Preserve legal effective dates. Apply ICO [storage/access guidance] (see RESOURCES.md) (finalised 29 April 2026), [subject access guidance] (see RESOURCES.md) (updated 16 July 2026), and [DUAA guidance] (see RESOURCES.md). Support complaint acknowledgement and response as specified in §2.3. No generic banner or certification claim. Use ISO/IEC 27701:2025, 29100:2024, 29134:2023 and ISO/IEC TS 27560:2023 as privacy management, terminology, impact assessment and consent evidence references respectively; ISO/IEC 27001:2022, NIST SP 800-53 Rev. 5, ISO 31700-1:2023 and NIST Privacy Framework inform controls. Apply governing ASVS 5 Level 2 and relevant Level 3, WCAG 2.2 AA. DPV vocabulary and ODRL interchange are optional mappings, not legal authorities; cookie semantics follow applicable HTTP/browser standards. Do not claim certification.

## 5. Dependencies and composition

The service owns its data, public ports and lifecycle; use ADR-0012, ADR-0016, ADR-0018, ADR-0022 and the Information/Persistence models. Do not create reverse imports to source owners or providers that themselves need Privacy. Bind narrowly scoped host ports with provenance and safe failure, not private source or fabricated runtime APIs.

| Dependency or contribution | Public contract / resource | Required or optional / applicability | Inputs, outputs and behaviour when unavailable or failing |
|---|---|---|---|
| Host IAM | trusted caller/access decision and verified proof | required protected operations | deny unknown; guest intake remains non-disclosing |
| Legal Compliance | qualified-constraint, rule-qualification, hold-instruction | required for applicable legal decisions | pending qualification; no unsafe processing |
| Clock | current-time, temporal arithmetic | required | no new time-dependent positive decision if untrusted; preserve already received intent as time-uncertain and reconcile |
| Error Normalisation | normalise-error | required | safe local fail-closed fallback for malformed error; no duplicated domain outcome |
| PostgreSQL resource | scoped relational transaction, migrations and recovery | required | no ephemeral substitution; unavailable or unknown outcome |
| Source owners | activity/custody declarations, qualified action and receipt ports | required for their covered processing/rights | mark missing coverage; no claimed completion |
| Configuration | setting-declaration, effective-settings via host | required for governed settings | last valid unexpired non-security operational settings only; restrictive failure for required policy |
| Audit | evidence-intake through host | required where independent evidence mandated | durable pending evidence, gated release as §3 |
| Publisher | published notice reference | required for consent needing notice | no positive choice without qualified effective notice |
| Scheduler | schedule-registration, occurrence-dispatch | required for unattended selected execution mode; otherwise operator-driven runDueWork | no silent missed deadlines; overdue escalation; no second orchestration engine |
| Message Queue | source outbox/consumer handoff | required distributed mode; optional local direct owner exchange | pending delivery, reconcile; no exactly-once assumption |
| Notifications/Mailer | notice-intake / mail-dispatch, scoped notice delivery | required where selected notice channel depends on it | retain pending/failed delivery; offer authorised alternate channel |
| Integrations | approved external recipient/processor adapter | optional unless selected external transfer/processor | local authority stays effective; external result unknown |
| Logging/Observability | diagnostic intake, minimised signals | selected operational sinks | degraded status, no reversal |
| Reporting/Search | source projections and qualified read contracts | optional reusable views | native authorised queries remain; no stale positive claims |
| Theme Manager/UI | effective theme, reusable components | required when native GUI selected | protected actions remain headless; presentation unavailable if required styling provider absent |
| Help and localisation | source resource contribution/resolution | native resources always; host help resolver where selected | local accessible messages and documentation; no mandatory remote content provider |

The intended provider exchanges are defined independently of their implementation:

| Provider operation | Input → output | Authority and failure |
|---|---|---|
| Qualify processing, retention, rights or transfer constraint | Scoped controller, activity, operation, jurisdiction, relevant categories, purpose, effective date and evidence references → attributed qualification with applicable rule revision, allowed/prohibited conditions, deadline or retention bounds where relevant, exceptions, review/expiry and certainty | Legal Compliance owns qualification; disputed, missing or stale mandatory evidence prevents affected unsafe action. |
| Resolve hold | Scoped owner/resource or category, disposition action, effective instant → applicable qualified hold instructions, exact scope, start, review/release and provenance, or explicit no applicable hold/unknown | Legal Compliance owns the instruction; absence of a response is not release. |
| Discover custodian coverage | Authorised controller, purpose, category, activity and subject scope where verified → source owner declaration, supported actions, copy locations/classes, register revision, coverage and known omissions | Owner supplies its own facts; no global identity matching or private-store query. |
| Request source action | Task ID, revision, authorised scope, action, qualified conditions, due time and idempotency reference → accepted/refused/unknown with owner operation reference | Source validates its own authority and executes its own action; acceptance does not prove completion. |
| Retrieve or receive source outcome | Authorised task/owner operation reference and revision → attributed receipt and, for access/portability, protected releasable result reference and manifest | Source attests its own disposition and copy coverage; incomplete or conflicting receipt stays partial/unknown. |
| Reconcile or cancel source action | Task reference, expected revision, reason and requested cancellation/reconciliation → current attributable receipt or explicit unknown | No reversal of a committed owner action by Privacy; unknown remains restricted. |

Other cooperating owners include Profile, Identity, Booking/Attendance, Party, Payroll, Workforce Scheduling, Publisher, Reviews, Site Hosting, Shopping Basket, Media, Storage, Caching, Search, Reporting, Logging, Audit, Moderation, Federation and Theme Manager. Each retains actual source decisions and disposition evidence. Shopping Basket's approved 30-day guest/90-day authenticated inactivity defaults apply only if qualified; Theme Manager preference storage may operate session-only/default when optional persistence lacks qualification; Profile owns cross-device preference reference. Search and Reporting recheck disclosure at query/reuse, invalidate derived results and report actual copy disposition; Storage reports live, replica, backup expiry and restore-erasure separately. Retention never forces public exposure. No global matching of Party, payroll or roster records. These exchanges do not authorise additional data or force cyclic package dependencies.

Configuration declares its schema to Configuration, while Privacy owns policy records. Effective precedence: mandatory qualified constraints, installation security floors, scoped controller settings and safe defaults; tenant choices cannot waive law or inherited safety floors. Changes apply atomically by revision after validation, authorised review and applicable procedure. No secret values in settings.

| Setting | Type / default | Scope / constraints | Authority and activation |
|---|---|---|---|
| controller-role, controller-contact, jurisdiction-profile | qualified refs; required per controller | no inferred default; valid current qualifications | controller officer; reviewed activation |
| enabled-purposes, consent-policy, retention-policy, rights-policy | policy refs; required when applicable | effective reviewed revision; no default consent | privacy.policy.manage, qualified procedure |
| presentation-enabled | boolean false | installation; optional mode | installation admin; compose or remove native surface |
| execution-mode | operator-driven / unattended; operator-driven | installation; unattended requires scheduler binding; operator-driven requires documented operator cadence meeting deadlines | operator; readiness validated |
| deadline-warning-hours | positive integer 48 | tenant 1–168; must not extend deadline | officer; next scan |
| result-availability-hours | positive integer 72 | tenant 1–168, shorter qualified limit prevails | officer; new releases and stricter existing limit |
| proof-lifetime-minutes | positive integer 10 | installation 1–30, stricter authority prevails | officer; new claims, never extend old |
| page-limit, bulk-limit, owner-concurrency, owner-timeout | bounded positive integers; §2.6 defaults | installation; may lower limits; capacity increases require accepted evidence | operator; next admission |
| notice-channel, external-provider-binding | approved reference; optional | scoped, no secrets; no unqualified external destination | officer; validated before use |

Initialise by checking provider contract versions, scoped connections, settings, migrations, IAM authority and time; readiness is per operating mode and affected operation. Host provisions PostgreSQL 18 application database with separate migration/runtime/diagnostic roles and owner schema; no Temporal database or shared business schema. Desktop catalogue application-postgresql DB-01 and UTC-01 (where trusted time evidence required), installation backup/recovery and APP-03 gates apply; DB search extensions unnecessary. Use the infrastructure catalogue and scoped connection schema at selected environment revision; production or uncatalogued environments require published equivalent contracts, not guessed settings. No direct Temporal dependency; Scheduler owns its execution resource bindings; Workflow owns applicable approval cases. Storage for temporary large results uses protected owner-scoped placement, delivery and deletion contracts if selected; otherwise stream from scoped durable owner storage. Privacy owns the release eligibility, manifest and disposal instruction, and Storage owns byte custody and attributable deletion results. Missing selected storage refuses affected release, preserves pending disposal and never confirms erasure. Do not provision infrastructure. The target resource declaration is infrastructure-requirements.json. Publish root STORAGE-REGISTER.md with the actual implementation, including browser and temporary storage. No shared cache requirement.

On startup reconcile leases, outbox and outstanding withdrawals; refuse affected reads/releases until recovery and migrations safe. On shutdown stop admission, checkpoint claimed work, allow bounded in-flight completion or release leases, preserve pending outcomes. Expose redacted readiness, queue depth/oldest age, deadline risk, uncertain receipts, invalid policy count, delivery lag, audit pending, latency and error counts, dependency status and last reconciliation time; separate diagnostic and business evidence. Recover within 15 minutes after providers become available for normal backlog of 1,000 pending tasks, with no lost committed choice/case. Backup recovery target is owner-approved installation protection profile; any potential recovery-point loss is detected and restricted, never treated as consent. Migration preserves versions and replay keys; support compatible additive interfaces and versioned messages, reject incompatible major versions before admission; old clients cannot bypass newly mandatory rules. Provide single documented composition entry point and declarative interface, settings, permissions, resources, source contribution and optional screen registration under ADR-0012; applicable 50-line host composition ceiling.

## 6. Presentation, help and internationalisation

Optional native workspace and reusable embedded consent/rights components; headless host must provide an accessible equivalent if it offers the user journeys. Native UI consumes public operations only, no fixture or private table access. Host places officer workspace in Capabilities → Privacy and optional admin card; personal Privacy Centre belongs under account/privacy or public guest entry, not officer navigation. Keep contextual consent controls available before optional tracking and subsequently from the privacy entry. Default routes below are independently embeddable. Apply Theme Manager semantic tokens, UI components, WCAG 2.2 AA, keyboard and screen-reader flows, visible focus, reduced motion, responsive layout and accessible error/status announcements. Recheck permissions and clear sensitive state on context change; no protected detail in route metadata or browser history beyond opaque identifier.

| Screen / route | Content and interactions | Public operations / permissions |
|---|---|---|
| Dashboard /privacy | coverage, deadlines, partial/unknown counts, scoped date/status filters, drill-down | getSummary/listCoverage; report.read/register.read |
| Processing /privacy/processing | entity/role, purposes, categories, recipients, inventory gaps, revisions; create, submit, activate, suspend, retire; conflict reload | activity/custodian/rule operations; register.read/write, policy.manage |
| Consent /privacy/consent | notice versions/languages, choice scopes, evidence coverage, withdrawal reconciliation; bind/review notice; no bulk personal disclosure | bindNotice/getNotice, listActivities, getSummary; policy.manage/report.read |
| Requests /privacy/requests and /:id | scoped worklist, filters, deadline, proof status, owner task/copy outcomes, redaction, release, extension/review, recourse; assignment and review with reasons | list/get/transitionCase, tasks, releases; case.read/handle/release |
| Retention /privacy/retention | trigger, qualified bounds, holds, review dates, copy outcomes; revise, release hold, reconcile | retention/hold/task operations; retention.read/manage, operations.manage |
| Transfers /privacy/transfers | recipient, jurisdiction, assessments, qualification and residual risk; submit and review | assessment/custodian/rule operations; assessment.read/manage/review |
| Operations /privacy/operations | redacted readiness, overdue work, retry and reconciliation controls | getWorkStatus/runDueWork/reconcileTask; operations.read/manage |
| Personal centre /privacy/centre (or /account/privacy) | effective notices, granular accept/reject/withdraw and preference choices, submit all rights/complaints, guest verification, clarification, progress, secure result, cancel/appeal | listNotices/getNotice/getChoices/recordChoice/withdrawChoice, submit/verify/clarify/get/list/transitionCase, getRelease/downloadRelease/transitionRelease; choice.self/delegate, case.self |
| Contextual consent | purpose, necessity, recipients, notice link, equal accept/reject and manage; return to same task, withdraw later | listNotices/getNotice/getChoices/recordChoice/withdrawChoice; public notice/verified scoped choice |

Every screen supports loading, empty, unavailable, denied, validation, stale revision, success, pending, partial and unknown states as applicable. Lists use server filtering, sorting and pagination. Confirm irreversible actions and explain qualified hold/restriction; never require extra friction for refusal/withdrawal. Prevent duplicate submission and preserve unsent non-sensitive input during recoverable failure. Use accessible field labels, inline errors and summary focus; live status is not merely colour. Provide secure download expiry and alternative assisted channel. Native GUI absence does not disable server enforcement.

Native help under ADR-0011: `privacy.overview` (all, purpose/limits), `privacy.choices` (subjects, notice, reject/withdraw), `privacy.rights` (subjects/representatives, proof, deadlines, complaints, appeals and results), `privacy.register`, `privacy.assessments`, `privacy.retention`, `privacy.case-handling` (authorised officers, qualification, review, partial outcomes and holds), `privacy.operations` (operators, dependency/recovery), `privacy.integration` (developers, composition, permissions, storage, contracts, events and failure semantics). Link contextual screen/action/error help by namespace; no sensitive case details in help. Supply en-GB native help and message catalogue at launch, source-owned root resources under Capability Standard §3, compatible locale variants via standard contributions, fallback en-GB for interface messages only. Message namespace `privacy`: `screens.<screen-id>`, `fields.<model-field>`, `actions.<operation>`, `states.<state>`, `rights.<right>`, `choices.<decision>`, `errors.<code-suffix>`, `notices.<status>`, `validation.<constraint>`, `feedback.<outcome>` with complete coverage, including accessible labels. Parameters: named field label, bounded count, safe purpose display name, formatted instant/duration, correlation reference only; no raw proof or personal evidence. Locale selection via authorised user/host context, BCP 47 fallback, direction-aware layout and Clock locale/time-zone formatting. Published legal notice translations remain content-owned, reviewed and version-linked; do not silently machine-translate legally material text or substitute an unqualified language variant for consent. Developer root CONTRACT.md independently documents installation, modes, operations, types, errors, authority, providers, storage, resources, versioning and examples.

## 7. Acceptance criteria

| Gate | Outcome / requirement reference | Acceptance condition |
|---|---|---|
| G2 | Complete ownership and contract (§1–5) | Every model, operation, permission, state, error, event, setting and required mode has implementation and public contract coverage; no source private access, duplicated IAM/legal/procedure authority or hidden host logic. |
| G3 | Purpose and qualification (§2.1) | Declared optional analytics cannot activate without valid consent; qualified necessary storage can operate without false consent; unknown transfer/special-category qualification restricts; stale notices and material changes invalidate old choices. |
| G3 | Choice lifecycle (§2.2) | Granular accept/refuse/withdraw, guest and representative scope, disputed imports and concurrent writes preserve latest valid outcome. During provider outage local withdrawal is durable and remote cessation remains pending; restart cannot revive it. |
| G3 | Rights and complaints (§2.3) | Demonstrate each right and complaint from intake through verified outcome, appropriate deadlines, qualified pause/extension, appeal, redaction, portable format and secure release; missing owner, unknown deadline, failed/late receipt and partial outcome remain explicit; no forced account for guest. |
| G3 | Retention and recovery (§2.4–2.6) | Narrow hold preserves only qualified subset; unrelated disposal continues; source live/backup status remains distinct; restore replays withdrawals and restrictions before access; no false completed erasure. |
| G3 | Data and interfaces (§2.5–3) | Validate all public types and HTTP parity, limits, idempotent retries/conflicts, revision concurrency, cursor isolation, error certainty, streaming and import provenance; no arbitrary cross-owner writes; events duplicate/reorder safely. |
| G3 | Security and evidence (§3–4) | Negative tests for cross-tenant/group/context, guessed case, expired guest/delegation, direct API bypass, stale authority, unqualified release, replay and sensitive logs; required audit evidence gates release while outage does not lose withdrawal/intake. |
| G3 | Real persistence and performance (§2.6, §5) | Conforming scoped PostgreSQL restart, migration, backup/restore and transaction failure; measure stated workload, p95 limits, worker bounds and recovery target; no lost committed records, fallback or unbounded work. |
| G3 | Independent consumption (§5–6) | Headless and optional GUI consume root CONTRACT.md alone, actual compatible providers and declared resources; settings failure, owner/clock/legal/audit outage, worker interruption and shutdown produce specified outcomes; composition within applicable ceiling. |
| G3 | Presentation (§6) | Complete user and officer journeys using real operations, keyboard/screen reader/mobile/theme, equal choice controls, protected downloads, locale fallback, help and state feedback; direct invocation cannot bypass controls. |
| G4 | End-to-end integration (§1–6) | IAM and qualified legal decisions, Publisher notice, source custodians including Profile/guest domain, derived Search/Cache/Storage and external processor where selected cooperate through published interfaces. Verify scope, withdrawal, access/correction/erasure, hold, restoration, attributable independent audit, report freshness, deadline delivery and revocation. Actual owner receipts and applicable infrastructure gates are required; provider declarations alone are not evidence. |

The approved design records no unresolved conceptual decisions. The coordinated provider contract revisions and mode acceptance gates are tracked in §10; they do not establish production readiness. Workflow approval-case and approval-outcome are required when the applicable procedure selects Workflow; Privacy validates completion evidence without owning the approval process. G1 establishes the intended provider contracts and operating behaviour; conforming implementations and actual operational bindings are required at the applicable subsequent gates, not for conceptual acceptance. Absent providers never authorise unsafe operations.

## 8. Executable boundary specification (target declarations)

All declarations below are public TypeScript shapes, not code delivered by this PR. `PrivacyService` is server-only; values never confer authority. All calls use the trusted context supplied by the composition's resolver. The context parameter is an opaque server request/workload handle, not a serialisable request body. Identifiers generated by Privacy are UUIDs; foreign IDs are opaque bounded strings. Canonical instants have UTC millisecond precision. A reference with an optional revision denotes a source identity, not evidence of currentness. Arrays are readonly; fields shown as optional may be omitted, not null unless explicitly stated. Records are returned as authorised projections, not as unrestricted persistence rows.

```ts
export type Instant = string
export type Identifier = string
export type Revision = number
export type Scope = { installationId: Identifier; kind: 'installation' }
  | { installationId: Identifier; kind: 'tenant'; tenantId: Identifier; ownerGroupId: Identifier }
export type SourceRef = { owner: string; type: string; id: Identifier; scope: Scope; revision?: string }
export type ControllerRole = 'controller' | 'processor' | 'joint-controller'
export type Authority = { scope: Scope; controller: SourceRef; actor: SourceRef;
  purpose: string; assurance?: SourceRef; correlationId: Identifier; deadline: Instant;
  kind: 'person'|'representative'|'guest'|'workload'|'public-intake'; proof?: SourceRef }
export type PolicyState = 'draft'|'submitted'|'effective'|'suspended'|'superseded'|'retired'
export type PolicyAction = 'submit'|'activate'|'suspend'|'retire'|'revise'
export type ChoiceState = 'absent'|'valid'|'refused'|'withdrawn'|'expired'|'disputed'|'invalid'|'not-required'
export type Right = 'access'|'information'|'portability'|'rectification'|'erasure'|'restriction'|
  'objection'|'direct-marketing-objection'|'withdrawal'|'automated-decision-information'|
  'automated-decision-representation'|'automated-decision-human-review'|'automated-decision-challenge'
export type CaseState = 'received'|'verifying'|'assessing'|'executing'|'reviewing'|'resolved'|'closed'
export type CaseAction = 'assess'|'assign'|'dispatch'|'extend'|'review'|'resolve'|'close'|'cancel'|'appeal'|'reopen'
export type CaseOutcome = 'complete'|'partial'|'restricted'|'refused'|'failed'|'cancelled'|'unknown'
export type TaskState = 'pending'|'dispatched'|'acknowledged'|'executing'|'completed'|'not-held'|
  'refused'|'restricted'|'failed'|'unknown'|'cancelled'
export type ReleaseState = 'queued'|'preparing'|'ready'|'failed'|'expired'|'revoked'|'cancelled'
export type Disposition = 'review'|'retain'|'restrict'|'anonymise'|'erase'
export type CopyKind = 'live'|'replica'|'index'|'cache'|'backup'|'processor'
export type CoverageState = 'verified'|'declared'|'missing'|'stale'
export type Format = 'json'|'csv'|'human-readable'
export type Interval = { start: Instant; end?: Instant }
export type RecordMeta = { ref: SourceRef; revision: Revision; schemaVersion: 1;
  controller: SourceRef; controllerRole: ControllerRole; createdAt: Instant;
  recordedAt: Instant; effectiveFrom: Instant; effectiveUntil?: Instant;
  actorRef: SourceRef; sourceRef: SourceRef; sourceRevision: string;
  evidenceRefs: readonly SourceRef[]; classification: string; dispositionRef: SourceRef }
export type Activity = { purposeId: Identifier; operations: readonly string[];
  subjectClasses: readonly string[]; dataCategories: readonly string[];
  custodianRefs: readonly SourceRef[]; recipientRefs: readonly SourceRef[];
  mechanismRefs: readonly SourceRef[]; jurisdictionRefs: readonly SourceRef[];
  basisRefs: readonly SourceRef[]; noticeRef?: SourceRef; retentionRefs: readonly SourceRef[];
  state: PolicyState; reviewAt: Instant }
export type Custodian = { ownerRef: SourceRef; role: ControllerRole; contactRef: SourceRef;
  categories: readonly string[]; locations: readonly string[]; storageRegisterRef: SourceRef;
  processorRefs: readonly SourceRef[]; capabilities: readonly string[];
  coverage: CoverageState; reviewedAt: Instant }
export type Rule = { activityRef: SourceRef; purposeId: Identifier; action: string;
  categories: readonly string[]; subjectClass?: string; recipientRef?: SourceRef;
  jurisdictionRefs: readonly SourceRef[]; qualificationRef: SourceRef;
  conditions: readonly SourceRef[]; exceptionRefs: readonly SourceRef[];
  procedureRef?: SourceRef; state: PolicyState; reviewAt: Instant }
export type Assessment = { activityRef: SourceRef; kind: 'necessity'|'legitimate-interests'|
  'storage-access'|'children'|'sensitive-data'|'profiling'|'automated-decision'|'dpia'|'recipient'|'transfer';
  necessity: string; impact: string; risks: readonly string[]; mitigations: readonly string[];
  residualRisk: 'low'|'medium'|'high'|'unknown'; qualificationRef?: SourceRef;
  reviewerRef?: SourceRef; decision: 'draft'|'review'|'effective'|'reopened'|'retired'; reviewAt: Instant }
export type NoticeBinding = { activityRef: SourceRef; purposeId: Identifier;
  publicationRef: SourceRef; language: string; contentRevision: string; effectiveFrom: Instant }
export type ChoiceScope = { subjectRef: SourceRef; subjectKind: 'person'|'guest'|'device';
  activityRef: SourceRef; purposeId: Identifier; categories: readonly string[] }
export type Choice = ChoiceScope & { noticeBindingRef: SourceRef;
  choiceKind: 'consent'|'preference'|'objection'; decision: 'accept'|'refuse'|'withdraw'|'replace';
  proofRef: SourceRef; channel: string; chosenAt: Instant; expiryAt?: Instant; previousRef?: SourceRef }
export type ChoiceView = ChoiceScope & { state: ChoiceState; effectiveAt: Instant;
  receiptRef?: SourceRef; noticeBindingRef?: SourceRef; ownerStatuses: readonly TaskState[] }
export type RetentionRule = { activityRef: SourceRef; category: string; triggerKind: string;
  earliest?: { duration: string } | { instant: Instant };
  latest?: { duration: string } | { instant: Instant };
  zone: string; action: Disposition; qualificationRef: SourceRef;
  reviewInterval: string; exceptionRefs: readonly SourceRef[] }
export type Hold = { ruleRef: SourceRef; ownerRef: SourceRef; targetScope: TargetScope;
  instructionRef: SourceRef; startAt: Instant; reviewAt: Instant; releasedAt?: Instant;
  ownerStatus: TaskState }
export type TargetScope = { subject?: SourceRef; subjectClass?: string; activityRef: SourceRef;
  categories: readonly string[]; targets: readonly SourceRef[]; copyKinds: readonly CopyKind[] }
export type DeadlineChange = { original: Instant; revised: Instant; reason: string;
  qualificationRef: SourceRef; startsAt: Instant; endsAt?: Instant }
export type Case = { subjectRef?: SourceRef; claimantProofRef?: SourceRef; contactRef: SourceRef;
  kind: 'rights'|'complaint'; rights: readonly Right[]; activityScope: readonly SourceRef[];
  requestRef: SourceRef; receiptChannel: string; receivedAt: Instant; acknowledgedAt?: Instant;
  acknowledgementDueAt?: Instant; deadline?: Instant; deadlineHistory: readonly DeadlineChange[];
  assignedTo?: SourceRef; state: CaseState; waitReason?: 'clarification'|'authority'|'owner'|'legal';
  decision?: SourceRef; feeConditionRef?: SourceRef; relatedCaseRefs: readonly SourceRef[];
  parentCaseRef?: SourceRef; reviewedBy?: SourceRef; outcome?: CaseOutcome; recourseRef?: SourceRef;
  overdue: boolean; deadlineStatus: 'qualified'|'unknown'; coverage: readonly Coverage[] }
export type Task = { initiation: { caseRef: SourceRef } | { ruleRef: SourceRef } | { choiceRef: SourceRef };
  ownerRef: SourceRef; action: string; scope: TargetScope; instructionRevision: Revision;
  dueAt?: Instant; state: TaskState; attemptCount: number; nextAttemptAt?: Instant;
  idempotencyRef: string; receiptRefs: readonly SourceRef[] }
export type CopyStatus = { kind: CopyKind; target: SourceRef; state: TaskState;
  evidenceRefs: readonly SourceRef[]; nextReviewAt?: Instant }
export type Receipt = { taskRef: SourceRef; ownerRef: SourceRef; ownerRevision: string;
  instructionRevision: Revision; disposition: TaskState; copyStatuses: readonly CopyStatus[];
  observedAt: Instant; evidenceRefs: readonly SourceRef[]; reason?: string; nextReviewAt?: Instant;
  resultRef?: SourceRef; manifest?: Manifest }
export type Manifest = { sources: readonly SourceRef[]; categories: readonly string[];
  format: Format; digest: string; version: 1; coverage: readonly Coverage[] }
export type Release = { origin: { caseRef: SourceRef } | { registerExportScope: TargetScope };
  manifest?: Manifest; artefactRefs: readonly SourceRef[]; format: Format; redactionSummary?: string;
  authorisedRecipientRef: SourceRef; requestedAt: Instant; expiresAt?: Instant;
  releaseState: ReleaseState; releasedAt?: Instant; deliveryReceiptRef?: SourceRef }
export type Coverage = { owner: SourceRef; activityRef: SourceRef; categories: readonly string[];
  copyKinds: readonly CopyKind[]; state: CoverageState; observedAt: Instant;
  sourceRevision?: string; omissions: readonly string[] }
export type DecisionInput = { activity: SourceRef; purpose: string; operation: string;
  categories: readonly string[]; subject?: SourceRef; subjectClass?: string;
  recipient?: SourceRef; destination?: SourceRef; at: Instant }
export type Decision = { status: 'allowed'|'restricted'|'consent-required'|'denied'|'unknown';
  allowedCategories: readonly string[]; actions: readonly string[]; conditions: readonly SourceRef[];
  qualification: readonly SourceRef[]; reasons: readonly string[]; expiry: Instant;
  choiceState: ChoiceState }
export type RetentionInput = { activity: SourceRef; category: string; trigger: SourceRef;
  subject: SourceRef; at: Instant }
export type RetentionDecision = { action: Disposition|'unknown'; earliest?: Instant; latest?: Instant;
  holds: readonly SourceRef[]; qualification: readonly SourceRef[]; reviewAt?: Instant; dueAt?: Instant }
export type FailureCode = 'invalid-input'|'not-authenticated'|'access-denied'|'not-found'|'conflict'|
  'invalid-transition'|'qualification-required'|'consent-required'|'restricted'|'proof-required'|
  'coverage-incomplete'|'receipt-conflict'|'limit-exceeded'|'dependency-unavailable'|'outcome-unknown'|
  'export-expired'|'unexpected'
export type Problem = { type: string; title: string; status: number;
  code: `privacy.${FailureCode}`; messageKey: `privacy.errors.${FailureCode}`;
  correlationId: Identifier; certainty: 'not-committed'|'committed'|'unknown'; retryAfterSeconds?: number }
export type Failure = { status: 'refused'|'unknown'|'unavailable'; problem: Problem }
export type Observation<T> = { status: 'verified'|'partial'; value: T; scope: Scope;
  revision: Revision; observedAt: Instant; effectiveAt: Instant; validUntil?: Instant;
  coverage: readonly Coverage[]; evidence: readonly SourceRef[] }
export type Query<T> = Observation<T> | Failure
export type CommandResult<T> = { status: 'committed'; value: T; ref: SourceRef; revision: Revision;
  effectiveAt: Instant; evidence: readonly SourceRef[] } | { status: 'pending'; ref: SourceRef;
  revision: Revision } | Failure
export type Change<T> = { value: T; key: string; expectedRevision?: Revision; reason: string;
  evidence: readonly SourceRef[] }
export type Target<T> = Change<T> & { id: Identifier; expectedRevision: Revision }
export type Upsert<T> = Change<T> & { id: Identifier } // expectedRevision required if record exists
export type List = { cursor?: string; limit?: number; sort?: 'recordedAt'|'deadline';
  direction?: 'asc'|'desc'; controller?: Identifier; activity?: Identifier; category?: string;
  owner?: string; state?: string; right?: Right; effectiveInterval?: Interval; dueInterval?: Interval;
  search?: string; asOf?: Instant; asKnownAt?: Instant }
export type Page<T> = { items: readonly T[]; nextCursor?: string }
export type View<T> = { meta: RecordMeta; value: T }
export type Transition = { action: PolicyAction; qualificationRefs: readonly SourceRef[];
  procedureRef?: SourceRef; effectiveFrom?: Instant }
export type CaseIntake = { kind: 'rights'|'complaint'; rights: readonly Right[];
  activityScope: readonly SourceRef[]; contactRef: SourceRef; requestRef: SourceRef;
  claimRef?: SourceRef; receiptChannel: string; assistedReceiptAt?: Instant }
export type Acknowledgement = { caseId: Identifier; receivedAt: Instant; status: 'received';
  claimRef?: SourceRef } // never disclose matching records/identity
export type CaseTransition = { action: CaseAction; scope?: TargetScope; assignee?: SourceRef;
  qualificationRefs: readonly SourceRef[]; procedureRef?: SourceRef;
  deadlineChange?: DeadlineChange; outcome?: CaseOutcome; decisionRef?: SourceRef;
  feeConditionRef?: SourceRef; recourseRef?: SourceRef }
export type ReleaseRequest = { scope: TargetScope; recipient: SourceRef; format: Format;
  approvalRefs: readonly SourceRef[]; redactionSummary?: string; destination?: SourceRef }
export type SummaryRequest = { period: Interval; grouping: readonly ('activity'|'controller'|'purpose'|'right'|'state'|'owner'|'deadline-band')[] }
export type Measure = { dimensions: Readonly<Record<string,string>>; metric: string; count: number;
  denominator?: number; excluded: number; unknown: number; observationAt: Instant; revision: Revision }
export type WorkStatus = { readiness: 'ready'|'degraded'|'unavailable'; queueDepth: number;
  oldestAt?: Instant; deadlineRisk: number; uncertainReceipts: number; invalidPolicies: number;
  deliveryLagSeconds: number; auditPending: number; lastReconciledAt?: Instant;
  dependencies: readonly { name: string; status: 'ready'|'degraded'|'unavailable' }[] }
export type Download = { body: AsyncIterable<Uint8Array>; contentType: string;
  contentLength?: number; expiresAt: Instant; manifest: Manifest }
```

```ts
export interface PrivacyService<C> {
  listActivities(c:C, q:List):Promise<Query<Page<View<Activity>>>>
  getActivity(c:C, id:Identifier):Promise<Query<View<Activity>>>
  declareActivity(c:C, x:Change<Activity>):Promise<CommandResult<View<Activity>>>
  transitionActivity(c:C, x:Target<Transition>):Promise<CommandResult<View<Activity>>>
  upsertCustodian(c:C, x:Upsert<Custodian>):Promise<CommandResult<View<Custodian>>>
  listCustodians(c:C,q:List):Promise<Query<Page<View<Custodian>>>>
  putRule(c:C,x:Upsert<Rule>):Promise<CommandResult<View<Rule>>>
  transitionRule(c:C,x:Target<Transition>):Promise<CommandResult<View<Rule>>>
  listRules(c:C,q:List):Promise<Query<Page<View<Rule>>>>
  putAssessment(c:C,x:Upsert<Assessment>):Promise<CommandResult<View<Assessment>>>
  reviewAssessment(c:C,x:Target<{decision:Assessment['decision']; qualificationRef:SourceRef;
    procedureRef?:SourceRef}>):Promise<CommandResult<View<Assessment>>>
  listAssessments(c:C,q:List):Promise<Query<Page<View<Assessment>>>>
  bindNotice(c:C,x:Change<NoticeBinding>):Promise<CommandResult<View<NoticeBinding>>>
  getNotice(c:C,id:Identifier):Promise<Query<NoticeBinding>>
  listNotices(c:C,q:List & {purpose?:Identifier; locale?:string}):Promise<Query<Page<NoticeBinding>>>
  resolveProcessing(c:C,x:DecisionInput):Promise<Query<Decision>>
  resolveDisclosure(c:C,x:DecisionInput):Promise<Query<Decision>>
  getChoices(c:C,q:List & {subject:SourceRef; purpose?:Identifier}):Promise<Query<Page<ChoiceView>>>
  recordChoice(c:C,x:Change<Choice>):Promise<CommandResult<ChoiceView>>
  withdrawChoice(c:C,x:Change<ChoiceScope>):Promise<CommandResult<ChoiceView>>
  importChoices(c:C,x:Change<{schemaVersion:1; items:readonly Change<Choice>[]}>) :
    Promise<CommandResult<readonly {key:string; result:CommandResult<ChoiceView>}[]>>
  putRetentionRule(c:C,x:Upsert<RetentionRule>):Promise<CommandResult<View<RetentionRule>>>
  listRetentionRules(c:C,q:List):Promise<Query<Page<View<RetentionRule>>>>
  applyHold(c:C,x:Change<Hold>):Promise<CommandResult<{hold:View<Hold>; tasks:readonly View<Task>[]}>> 
  releaseHold(c:C,x:Target<{instructionRef:SourceRef}>):Promise<CommandResult<{hold:View<Hold>; tasks:readonly View<Task>[]}>> 
  listHolds(c:C,q:List):Promise<Query<Page<View<Hold>>>>
  resolveRetention(c:C,x:RetentionInput):Promise<Query<RetentionDecision>>
  submitCase(c:C,x:Change<CaseIntake>):Promise<CommandResult<Acknowledgement>>
  verifyClaim(c:C,x:Target<{proofRef:SourceRef}>):Promise<CommandResult<{verified:boolean; caseId:Identifier}>>
  clarifyCase(c:C,x:Target<{clarificationRef:SourceRef; scope?:TargetScope}>):Promise<CommandResult<View<Case>>>
  listCases(c:C,q:List):Promise<Query<Page<View<Case>>>>
  getCase(c:C,id:Identifier):Promise<Query<View<Case>>>
  transitionCase(c:C,x:Target<CaseTransition>):Promise<CommandResult<{case:View<Case>; tasks:readonly View<Task>[]}>> 
  requestDisposition(c:C,x:Change<Pick<Task,'initiation'|'ownerRef'|'action'|'scope'|'dueAt'>>):Promise<CommandResult<View<Task>>>
  listTasks(c:C,q:List):Promise<Query<Page<View<Task>>>>
  getTask(c:C,id:Identifier):Promise<Query<View<Task>>>
  recordReceipt(c:C,x:Target<Receipt>):Promise<CommandResult<View<Task>>>
  reconcileTask(c:C,x:Target<{action:'retry'|'cancel'|'reconcile'}>):Promise<CommandResult<View<Task>>>
  prepareRelease(c:C,x:Target<ReleaseRequest>):Promise<CommandResult<View<Release>>>
  getRelease(c:C,id:Identifier):Promise<Query<View<Release>>>
  downloadRelease(c:C,id:Identifier):Promise<Download|Failure>
  transitionRelease(c:C,x:Target<{action:'cancel'|'revoke'|'reprepare'}>):Promise<CommandResult<View<Release>>>
  listCoverage(c:C,q:List):Promise<Query<Page<Coverage>>>
  getSummary(c:C,q:SummaryRequest):Promise<Query<readonly Measure[]>>
  exportRegister(c:C,x:Change<{scope:TargetScope; models:readonly ('activity'|'custodian'|'rule'|'assessment'|'notice'|'retention-rule'|'hold')[]; format:Format}>):Promise<CommandResult<View<Release>>>
  getWorkStatus(c:C):Promise<Query<WorkStatus>>
  runDueWork(c:C,x:Change<{limit:number; dueBefore?:Instant}>):Promise<CommandResult<WorkStatus>>
}
```

### Transport and input rules

The §3 operation table is exhaustive. All paths are relative to the host origin. GET by ID passes the path parameter; list GET accepts the List keys as query parameters, with interval start/end encoded as `effectiveFrom`, `effectiveUntil`, `dueFrom`, `dueUntil`; summary uses `periodFrom`, `periodUntil` and repeated `grouping`; choices use the caller's verified subject scope (an optional delegated subject ID must resolve server-side). Repeated grouping values are validated, not comma-split. Unknown query keys fail validation. POST and PUT consume UTF-8 JSON matching the corresponding method input (path supplies id, never duplicate it); command body contains value, key, reason, evidence and expectedRevision when updating. Public case intake and verification return safe minimal acknowledgement, never the internal case or proof reference. Context, server actor, controller, timestamps of observation, owner status, review authority, revision and system-generated fields cannot be set by a client; model inputs containing such values are checked against authoritative source evidence or rejected. The server derives actual receipt time except qualified assisted intake, validates proposed state transitions, and creates records in initial states. Path IDs are not credentials. All responses except the protected content path are JSON using the exact corresponding Query or CommandResult shape; errors use application/problem+json with the Problem fields and the refusal status conveyed by HTTP. No-store for sensitive responses; stream authorised content with its validated media type and attachment disposition, abort on cancellation or revoked authority. Failed streams never constitute completed delivery. Pending replies identify committed resource/work reference and revision; lookup via its authorised GET or identical key when no status endpoint applies. Typed failure status and certainty are distinct from domain outcome. A normalised Error Normalisation error supplies observed outcome; map to the safe transport certainty without ever assuming no effect after timeout.

Codes in §3 are exhaustive. Use 200 for successful operations not creating a resource, 201 for confirmed created record, 202 for durable pending, and §3 status mappings for failures. Invalid transition is 400; missing proof 401 for authentication or 403 insufficient qualification, hidden resource 404; expired release 404; cap envelope or bulk size 413; rate or capacity 429 with Retry-After if known. Unknown outcome uses 503 and operation identity if safely known. No unsupported success state is projected from incomplete coverage. JSON integer revisions are positive safe integers; for existing updates exact revision is required. Idempotency key 1–128 printable ASCII, source refs/IDs max 512 characters, purpose/action codes 1–96 chars, language BCP 47, zone IANA, ISO durations non-negative and validated by Clock. All text bounded by 64 KiB command envelope; no raw proof or export bytes in commands. Page defaults to 25, hard maximum 100; sort by recorded instant descending then ID ascending (deadline ascending when selected), absent deadline last; cursor opaque, bound to caller, scope, filters, order, snapshot and expires no later than applicable authority. Reject invalid or expired cursors. Model cardinalities in §2.5 apply; required sets nonempty, duplicate values rejected, references must exist and match scope unless expressly qualified shared. For create-only inputs no expected revision; upsert must fail if existing and no expected revision, or absent and a revision is asserted. No partial success for single aggregate mutations. Mixed import outcomes explicitly per item. Do not accept arbitrary executable rules or instructions.

### Public event and work boundary

```ts
export type EventKind = 'privacy.activity.changed'|'privacy.rule.changed'|'privacy.assessment.changed'|
 'privacy.choice.changed'|'privacy.choice.withdrawn'|'privacy.case.changed'|'privacy.task.issued'|
 'privacy.receipt.accepted'|'privacy.coverage.invalidated'|'privacy.release.revoked'
export type PrivacyEvent = { eventId:Identifier; schemaVersion:1; source:'privacy'; scope:Scope;
  aggregate:SourceRef; revision:Revision; occurredAt:Instant; recordedAt:Instant;
  correlationId:Identifier; causationId?:Identifier; kind:EventKind; target:SourceRef }
export type SourceChange = { eventId:Identifier; schemaVersion:1; source:string; scope:Scope;
  target:SourceRef; sourceRevision:string; observedAt:Instant;
  kind:'owner-declaration'|'owner-receipt'|'notice'|'legal'|'hold'|'iam-revocation' }
export type PrivacyInvocation = {scope:Scope; handler:'privacy.due-work'|'privacy.deadline-risk';
  handlerVersion:1; source:SourceRef; occurrenceId:Identifier; attemptId:Identifier; fence:string;
  plannedAt:Instant; actualAt:Instant; deadline:Instant; correlationId:Identifier; signal:AbortSignal}
export type PrivacyWorkOutcome = {status:'completed'|'not-eligible'|'retryable-failure'|'permanent-failure'|'unknown';
  sourceOutcomeRef?:SourceRef; evidence?:SourceRef; code?:string}
export interface PrivacyWork<C> {
  invokeScheduled(c:C, invocation:PrivacyInvocation):Promise<PrivacyWorkOutcome>
  receiveSourceChange(c:C, event:SourceChange):Promise<CommandResult<SourceRef>>
  committedEvents(c:C, cursor?:string, limit?:number):Promise<Query<Page<PrivacyEvent>>>
  acknowledgeHandoff(c:C, eventId:Identifier, receipt:SourceRef):Promise<CommandResult<SourceRef>>
}
```

Only bound source/worker identities can invoke these server-only hooks. Re-read authoritative source instead of trusting payload as proof; verify source revision/order. Durable event pages contain undispatched events, not arbitrary subject queries; acceptance by MQ marks transport custody only. In local mode scope-bound direct delivery remains pending until qualified receipt. Repeated event or handoff returns prior observation, contradictory duplicate remains unknown; no loss of committed source event. Periodic due-work and status commands follow §2.6. invokeScheduled is the server-only source handler for the two native Scheduler registrations. Verify the registered handler version, genuine scope, source reference, current workload and occurrence/attempt fence, qualified time, deadline and signal. Use the occurrence identity as the stable work key; persist the checkpoint and safe outcome before confirming completed. Completed means the bounded source scan/work committed, not a rights case or owner disposition completed. The deadline-risk handler scans/escalates overdue obligations and never changes a deadline by inference. Cancellation before effect cancels admission; after accepted work reconcile by the original occurrence and preserve unknown. An invalid/expired fence refuses; no positive result from a pending or lost reply. Host registers the published contribution using Scheduler's HandlerDeclaration, mapping sourceCheck and reconciliation to the same trusted owner work/checkpoint rules. No new HTTP operation.

### Configuration, resources and presentation

```ts
export interface PrivacySettings {
  'controller-role':SourceRef; 'controller-contact':SourceRef; 'jurisdiction-profile':SourceRef;
  'enabled-purposes'?:SourceRef; 'consent-policy'?:SourceRef; 'retention-policy'?:SourceRef;
  'rights-policy'?:SourceRef; 'presentation-enabled':boolean;
  'execution-mode':'operator-driven'|'unattended'; 'deadline-warning-hours':number;
  'result-availability-hours':number; 'proof-lifetime-minutes':number;
  'page-limit':number; 'bulk-limit':number; 'owner-concurrency':number; 'owner-timeout':number;
  'notice-channel'?:SourceRef; 'external-provider-binding'?:SourceRef
}
export type Screen = 'dashboard'|'processing'|'consent'|'requests'|'retention'|'transfers'|'operations'|'centre'
export type PrivacyWorkspaceProps = { screen:Screen; caseId?:Identifier }
export type PrivacyCentreProps = { initialView?:'choices'|'rights'|'complaints' }
export type PrivacyConsentProps = { activityId:Identifier; purposeIds:readonly Identifier[] }
export type PrivacyUiEvent = { kind:'committed'|'pending'|'cancelled'|'unavailable'; ref?:Identifier }
```

Optional Nuxt registration exposes `PrivacyWorkspace`, `PrivacyCentre` and `PrivacyConsent` as components with the corresponding props, an emitted `outcome` event carrying PrivacyUiEvent and no consumer slots. Workspace and centre include their own navigation, form state and accessible errors. Contextual consent emits only an outcome signal, never authority or raw receipt. Use the §6 route map and operation permissions; screens auto-resolve authority and locale, refresh on context or notice change, suppress optional technology until verified decision. Host renders the component, not its internal forms. No direct client-side policy engine or security decisions; no standalone client composable required. Register native messages/help, settings declarations, source permission vocabulary and screen metadata through composition; en-GB fallback and approved resource keys as §6. Settings units: owner-timeout milliseconds, default 10000; owner-concurrency 20 globally and 4 per tenant; page and bulk limits 100. The §5 limits and activation rules bind all consumers.


### Composition and source cooperation

The following are Privacy-owned consumer port projections, reconciled to the provider-owned structural target facets and public operations in §10. Bind them once at composition, without a reverse package dependency. The provider returns its matching facet from the owner composition or approved typed binding adapter. An adapter maps source-qualified values, cannot create a qualification, conceal uncertainty, implement other domain decisions, or require a host to reproduce Privacy logic. Provider implementations and independent substitutes satisfy exactly the same projection. Missing active mode binding makes affected operation unavailable, not permissive.

```ts
export type ExternalResult<T> = { status:'verified'; value:T; source:SourceRef;
  observedAt:Instant; validUntil:Instant; revision:string } |
  { status:'refused'|'unknown'|'unavailable'; code:string }
export type LegalRequest = { controller:SourceRef; activity:SourceRef; operation:string;
  jurisdictions:readonly SourceRef[]; categories:readonly string[]; purpose:string;
  effectiveAt:Instant; evidence:readonly SourceRef[]; target?:TargetScope; recipient?:SourceRef;
  receivedAt?:Instant; triggerAt?:Instant; deadlineChange?:SourceRef }
export type LegalQualification = { permitted:'permitted'|'restricted'|'not-applicable';
  conditions:readonly SourceRef[]; prohibitions:readonly SourceRef[];
  exceptions:readonly SourceRef[]; procedureRefs:readonly SourceRef[];
  deadline?:Instant; earliestRetention?:Instant; latestRetention?:Instant; reviewAt?:Instant }
export type QualifiedHold = {ruleRef:SourceRef; ownerRef:SourceRef; targetScope:TargetScope;
  instructionRef:SourceRef; startAt:Instant; reviewAt:Instant; releasedAt?:Instant}
export interface LegalPort {
  qualify(c:Authority,x:LegalRequest):Promise<ExternalResult<LegalQualification>>
  holds(c:Authority,x:{target:TargetScope; action:Disposition; at:Instant}):
    Promise<ExternalResult<readonly QualifiedHold[]>>
}
export interface SourceOwnerPort {
  coverage(c:Authority,x:TargetScope):Promise<ExternalResult<readonly Coverage[]>>
  request(c:Authority,x:View<Task>):Promise<ExternalResult<{operation:SourceRef; state:'accepted'|'refused'|'unknown'}>>
  outcome(c:Authority,x:{task:SourceRef; operation:SourceRef; revision:Revision}):Promise<ExternalResult<Receipt>>
  reconcile(c:Authority,x:{task:SourceRef; operation:SourceRef; revision:Revision; action:'cancel'|'reconcile'; reason:string}):Promise<ExternalResult<Receipt>>
}
export type IndependentEvidence = { eventId:Identifier; action:string; target:SourceRef;
  actor:SourceRef; scope:Scope; revision:Revision; outcome:'committed'|'rejected'|'unknown';
  reason:string; occurredAt:Instant; correlationId:Identifier; evidenceRefs:readonly SourceRef[] }
export type PrivacyCaller = Omit<Authority,'controller'|'kind'> & {
  kind:'person'|'representative'|'guest'|'workload'; authenticatedAt?:Instant;
  phishingResistant?:boolean; delegation?:SourceRef; allowedOperations?:readonly string[];
  proofExpiresAt?:Instant; proofResource?:SourceRef }
export interface PrivacyCallerFacet<C> {
  resolveCaller(c:C):Promise<PrivacyCaller|null>
  decide(c:PrivacyCaller, permission:string, target:SourceRef):Promise<ExternalResult<{allowed:boolean; assurance?:SourceRef}>>
}
export interface PrivacyAuthorityPort<C> {
  resolve(c:C):Promise<Authority|null>
  decide(c:Authority, permission:string, target:SourceRef):Promise<ExternalResult<{allowed:boolean; assurance?:SourceRef}>>
}
export interface PrivacyClockPort {
  now():Instant
  assurance():Promise<ExternalResult<{quality:'qualified'|'degraded'|'unknown'}>>
  add(instant:Instant,duration:string,zone:string):Instant
}
export interface PrivacyConfigurationPort {
  effective(c:Authority, keys:readonly (keyof PrivacySettings)[]):Promise<ExternalResult<Partial<PrivacySettings>>>
}
export interface PrivacyAuditPort {
  submit(c:Authority, evidence:IndependentEvidence):Promise<ExternalResult<{receipt:SourceRef}>>
  reconcile(c:Authority, eventId:Identifier):Promise<ExternalResult<{receipt:SourceRef}>>
}
export interface PrivacyPublicationPort {
  current(c:Authority, binding:NoticeBinding):Promise<ExternalResult<{publication:SourceRef; language:string; contentRevision:string; effectiveFrom:Instant}>>
}
export type ApprovalBinding = { procedure:SourceRef; source:SourceRef; subject:SourceRef; target:SourceRef; action:string; operationKey:string;
  requestId:Identifier; targetRevision:string; intentDigest:string; profile:'sha256-v1';
  requiredRoutes:readonly SourceRef[]; policyRevisions:readonly SourceRef[]; participants:readonly SourceRef[] }
export interface PrivacyApprovalPort {
  status(c:Authority, binding:ApprovalBinding):Promise<ExternalResult<{completed:boolean; outcomeRef:SourceRef}>>
}
export type PrivacySchedule = {key:string; source:SourceRef; start:Instant; intervalSeconds:number;
  handler:'privacy.due-work'|'privacy.deadline-risk'; handlerVersion:1}
export interface PrivacySchedulePort {
  register(c:Authority, x:{key:string; intervalSeconds:number; handler:'privacy.due-work'|'privacy.deadline-risk'}):Promise<ExternalResult<SourceRef>>
}
export interface PrivacySchedulePortV1 {
  register(c:Authority, x:PrivacySchedule):Promise<ExternalResult<SourceRef>>
}
export interface PrivacyTransportPort {
  handoff(c:Authority, event:PrivacyEvent):Promise<ExternalResult<{custodyReceipt:SourceRef}>>
  reconcile(c:Authority, eventId:Identifier):Promise<ExternalResult<{custodyReceipt:SourceRef}>>
}
export type NoticeIntent = {key:string; recipient:SourceRef; template:SourceRef; target:SourceRef; expiresAt:Instant; locale:string}
export type NoticeStatus = {attempt:SourceRef; state:'accepted'|'delivered'|'pending'|'failed'|'unknown'; evidence?:SourceRef}
export interface PrivacyNoticePort {
  request(c:Authority, x:NoticeIntent):Promise<ExternalResult<NoticeStatus>>
  status(c:Authority, attempt:SourceRef):Promise<ExternalResult<NoticeStatus>>
}
export type TransferIntent = {key:string; release:SourceRef; destination:SourceRef; manifest:Manifest;
  connection:SourceRef; operation:string; operationVersion:string; expiresAt:Instant}
export type TransferStatus = {attempt:SourceRef; state:'accepted'|'pending'|'refused'|'unknown'; receipt?:SourceRef}
export interface PrivacyTransferPort {
  transfer(c:Authority, x:TransferIntent):Promise<ExternalResult<TransferStatus>>
  status(c:Authority, attempt:SourceRef):Promise<ExternalResult<TransferStatus>>
}
export interface PrivacyStoragePort {
  place(c:Authority, x:{key:string; release:SourceRef; body:AsyncIterable<Uint8Array>; manifest:Manifest}):Promise<ExternalResult<{artefact:SourceRef}>>
  deliver(c:Authority, artefact:SourceRef):Promise<ExternalResult<Download>>
  dispose(c:Authority, x:{key:string; artefact:SourceRef; instruction:SourceRef}):Promise<ExternalResult<readonly CopyStatus[]>>
}
export interface PrivacyStoragePortV2 {
  place(c:Authority, x:{key:string; release:SourceRef; body:AsyncIterable<Uint8Array>; manifest:Manifest; contentType:string; byteLength:number}):Promise<ExternalResult<{artefact:SourceRef}>>
  deliver(c:Authority, artefact:SourceRef):Promise<ExternalResult<Download>>
  dispose(c:Authority, x:{key:string; artefact:SourceRef; instruction:SourceRef}):Promise<ExternalResult<{operation:SourceRef; copies:readonly CopyStatus[]}>>
  dispositionStatus(c:Authority, operation:SourceRef):Promise<ExternalResult<{operation:SourceRef; copies:readonly CopyStatus[]}>>
}
export interface PrivacyDiagnosticsPort {
  record(x:{code:string; severity:'information'|'warning'|'error'|'critical'; correlationId:Identifier;
    component:string; category:string; attempt?:number; durationMs?:number; providerKind?:string; outcome:string}):void
}
export interface PrivacySignalsPort {
  record(x:{name:string; value:number; unit:string; observedAt:Instant; scope:Scope}):void
}
export interface PgConnection {
  query<R extends Record<string,unknown>>(sql:string, values?:readonly unknown[]):Promise<{rows:R[]; rowCount:number|null}>
  release():void
}
export interface PgPool { connect():Promise<PgConnection> }
export interface PrivacyComposition<C> {
  database:{ pool:PgPool; migrationPool?:PgPool; schema:'privacy'; runtimeRole:string };
  authority:PrivacyAuthorityPort<C>; clock:PrivacyClockPort; legal:LegalPort;
  configuration:PrivacyConfigurationPort; audit:PrivacyAuditPort;
  owners:Readonly<Record<string,SourceOwnerPort>>;
  publication?:PrivacyPublicationPort; approval?:PrivacyApprovalPort; scheduler?:PrivacySchedulePort | PrivacySchedulePortV1; schedulerContractVersion?:1;
  transport?:PrivacyTransportPort; notice?:PrivacyNoticePort; transfer?:PrivacyTransferPort;
  storage?:PrivacyStoragePort | PrivacyStoragePortV2; storageContractVersion?:1|2; diagnostics?:PrivacyDiagnosticsPort; signals?:PrivacySignalsPort;
  executionMode:'operator-driven'|'unattended'; presentationEnabled:boolean;
  distributedTransport:boolean
}
export interface PrivacyContribution {
  scheduledHandlers:readonly {name:'privacy.due-work'|'privacy.deadline-risk'; version:1;
    maximumIntervalSeconds:300|3600; allowedScopes:readonly ('installation'|'tenant')[]}[];
  interfaceIds:readonly string[]; permissions:readonly string[]; settings:readonly (keyof PrivacySettings)[];
  eventKinds:readonly EventKind[]; helpIds:readonly string[]; messageNamespace:'privacy';
  screens:readonly {screen:Screen; route:string; permissions:readonly string[]}[]
}
export interface PrivacyRuntime<C> {
  service:PrivacyService<C>; work:PrivacyWork<C>;
  booking:BookingCompatibility.Facet; transport:TransportCompatibility.Facet;
  contributions:PrivacyContribution;
  readiness():Promise<WorkStatus>; shutdown():Promise<void>
}
export declare function composePrivacy<C>(options:PrivacyComposition<C>):Promise<PrivacyRuntime<C>>
```

The host supplies approved connection credentials through the scoped pool, never through public JSON. Startup validates migrations, role, transactional access and recovery, required provider versions, mode settings, qualification and clock evidence. A missing mandatory resource rejects initialisation or gives explicitly unavailable readiness; an optional selected condition does not allow unsafe processing. Where no migration authority is supplied, already-applied compatible schema is required; runtime must not migrate using elevated rights. Each source must be registered, scoped and independently authorised; unknown owner is missing coverage. Approved encryption and secret facilities are supplied by installation security; no raw cryptographic keys in public settings or context. The core uses Error Normalisation's public `normaliseError` directly for known catalogue failures; no alternate format engine. The caller adapter binds IAM Integration's PrivacyCallerFacet to PrivacyAuthorityPort: compare the independently resolved caller's scope, purpose, actor, assurance, delegation, expiry and resource with the Privacy-owned controller and task selection. Resolve the controller using the current authorised Privacy register; IAM does not select lawful controller or legal eligibility. Only positively unauthenticated public intake creates a server-issued non-disclosing intake context; provider failure never becomes an anonymous caller. Recheck scoped guest proof, revocation and assurance, including Privacy's stricter 10-minute requirement. Do not retain authentication or raw proof in Privacy; source reference only. Composition registers its settings with Configuration using the provider's declaration interface where available; source evidence and exact mode readiness are not proved by a successful registration. All dependencies remain independently owned; no reverse package import or synchronous cycle. For instance MQ privacy decisions are evaluated from committed local state without waiting on transport. A provider callback may not synchronously require its own admission/result to complete a current Privacy decision.

Explicit reject-all optional purposes uses the same verified per-purpose refusal operation with a stable key per purpose. Do not display completed rejection until each local refusal has committed; show unresolved purposes as inactive and pending. No optional technology is enabled by a failed or partial refusal. A choice replacement does not revive a withdrawn or disputed decision through late evidence. 

Selected GUI is a Nuxt contribution only, requiring UI and Theme Manager; the host includes the contribution once and uses the published token and component interfaces. Headless use does not instantiate Nuxt. There is no second service entry point. The independent minimal host will compose the service and register these contributions within the governing 50-line budget; no code or verification is claimed here.

## 9. Existing compatible Booking and Message Queue projections

The pre-existing consumer facets below remain unchanged as separately named compatibility surfaces on the returned runtime (`booking`, `transport`). Their narrower results are not the full Privacy decision model. Map only a fully and currently allowed exact category/action set to an allowed decision; restricted, consent-required, missing or stale inputs must not yield a positive projection. The same state, procedural gates and permissions apply. Existing consumer callers retain all previous types and semantics. The TypeScript blocks in the two facets use declaration-merged namespaces, `BookingCompatibility` (Facet = BookingPrivacyFacet) and `TransportCompatibility` (Facet = TransportPrivacyFacet), avoiding collision with the richer §8 types; their original named interfaces are also exported as aliases for consumers, neither wraps a separate policy engine.

### Booking common boundary

```ts
export namespace BookingCompatibility {
  export type ID = string
  export type Instant = string // canonical UTC
  export type Scope = { installationId: ID; tenantId: ID; ownerGroupId: ID }
  export type Ref = { owner: string; type: string; id: ID; scope: Scope; revision?: string }
  export type Context = { scope: Scope; actor: Ref; purpose: string; correlationId?: ID; deadline: Instant }
  export type Interval = { start: Instant; end: Instant }
  export type QueryResult<T> = { status: 'verified'; value: T; observedAt: Instant; validUntil: Instant; revision: string }
    | { status: 'refused'|'unknown'|'unavailable'; code: string }
  export type CommandResult<T> = { status: 'committed'; value: T; receipt: Ref; revision: string }
    | { status: 'rejected'; code: string }
    | { status: 'pending'|'unknown'; operation: Ref; code?: string }
  export type Command = { operationKey: string; expectedRevision?: string; evidence: readonly Ref[] }
  
}
```

These are local public projection shapes, not new shared runtime dependencies. Adapters map the provider's source-owned result and vocabulary losslessly; no positive projection from a partial, unauthorised, stale, contradictory or pending result. Request context is established from server authority, verified for exact installation, tenant, group, target, purpose and operation; no cross-scope disclosure by identifier. Caller deadline is a bounded upper limit, never evidence of cancellation. Source revisions are opaque. Reads are side-effect-free except required accountable observation; verify currentness on each consequential invocation. Commands bind operation key (1–128 ASCII characters), scope, actor, immutable content and target revision; where existing target is mutated, expectedRevision mandatory. Same key/content reconciles under current authority, changed content conflicts; unknown effect is reconciled by exact stable operation identity, never blind new mutation. Existing commitments survive provider failure and remain recoverable. No owner-specific rules are implemented in the host or Booking. Independent substitutes must enforce these conditions and refusal/unknown/expiry paths in test-only composition; production activation requires accepted compatibility and real-provider evidence.

### Booking processing, disclosure, retention and rights coordination

```ts
export namespace BookingCompatibility {
  export type DecisionInput = { activity: Ref; purpose: string; operation: string; categories: readonly string[];
    subject?: Ref; subjectClass?: string; recipient?: Ref; destination?: Ref; at: Instant }
  export type Decision = { ref: Ref; status: 'allowed'|'denied'|'unknown'; allowedCategories: readonly string[];
    actions: readonly string[]; conditions: readonly Ref[]; qualification: readonly Ref[]; expiry: Instant }
  export type RetentionDecision = { ref: Ref; action: 'retain'|'erase'|'de-identify'|'restrict'|'unknown'; dueAt?: Instant; holds: readonly Ref[] }
  export type OwnerTask = { ref: Ref; owner: string; subject: Ref; scope: Scope; action: string; dueAt: Instant; qualification: readonly Ref[] }
  export interface BookingPrivacyFacet {
    resolveProcessing(c: Context, input: DecisionInput): Promise<QueryResult<Decision>>
    resolveDisclosure(c: Context, input: DecisionInput): Promise<QueryResult<Decision>>
    resolveRetention(c: Context, input: { activity: Ref; category: string; trigger: Ref; subject: Ref }): Promise<QueryResult<RetentionDecision>>
    recordReceipt(c: Context, input: { task: Ref; command: Command; outcome: 'committed'|'refused'|'pending'|'unknown'; evidence?: Ref }): Promise<CommandResult<Ref>>
  }
  
  export type Facet = BookingPrivacyFacet
  
}
```

decision.evaluate and owner.receipt (trusted bound owner). Privacy supplies verified disposition/rights task over authorised server channel; Booking verifies current instruction, exact subject, hold and permission through Privacy's authority, owns source data change and returns qualified receipt. No disclosure or erasure from stale/uncertain permission or task alone; retention and legal holds respected. A positive processing decision is not source IAM permission. No duplicate rights workflow, consent store or central Booking contact disclosure. Verify scope, withdrawn choice, active hold, expiry, duplicate rights receipt and loss after commit.


### Message Queue target binding (version 1)

Additive server-only owner facet for the approved Message Queue design (see [RESOURCES.md](RESOURCES.md)). Existing Booking-facing signatures remain unchanged. This specifies a target interface, not an implementation or operational acceptance. The owner provides the facet through its composed service; no additional browser route, cross-owner store or synchronous call back into Message Queue.
```ts
export namespace TransportCompatibility {
  export type TransportScope = { installationId:string; kind:'installation' } |
    { installationId:string; kind:'tenant'; tenantId:string; ownerGroupId:string }
  export type TransportRef = { owner:string; type:string; id:string; scope:TransportScope; revision?:string }
  export type TransportContext = { scope:TransportScope; actor:TransportRef; purpose:string;
    correlationId?:string; deadline:string }
  export type TransportBinding = { target:TransportRef; action:string; purpose:string;
    policyRevision:string; operationId:string; recipient?:TransportScope; intentDigest?:string }
  export type TransportQualification<T> = { status:'verified'; binding:TransportBinding; evidence:TransportRef;
    observedAt:string; validUntil:string; revision:string; value:T } |
    { status:'refused'|'unknown'|'unavailable'; code:string }
  
}
```

Scope, actor and purpose are verified from trusted server/workload context; requested scope never grants authority. Tenant and group identify actual ownership; installation uses no invented tenant/group. Resource and recipient scopes must be same installation, and tenant data cannot be presented as installation-owned. Recheck current authority, exact immutable binding and source revision before a consequential operation; partial, conflicting, expired or unknown results cannot permit. UTC canonical millisecond instants, bounded IDs/references (maximum 512 characters), purpose/action codes (maximum 96), operation identity stable; deadline is not proof of cancellation. Only positive complete qualification can be projected. No cross-owner transaction or recursive MQ dependency.

```ts
export namespace TransportCompatibility {
  export interface TransportPrivacyFacet {
    resolveTransportDisclosure(c:TransportContext, input:TransportBinding & {
      activity:TransportRef; categories:readonly string[]; subject?:TransportRef;
      subjectClass?:string; destination?:TransportRef; at:string
    }):Promise<TransportQualification<{decision:'allowed'|'denied'; allowedCategories:readonly string[];
      actions:readonly string[]; conditions:readonly TransportRef[]; holdActive:boolean}>>
    resolveTransportRetention(c:TransportContext, input:TransportBinding & {
      activity:TransportRef; category:string; trigger:TransportRef; subject:TransportRef;
      at:string
    }):Promise<TransportQualification<{action:'retain'|'erase'|'de-identify'|'restrict';
      dueAt?:string; holds:readonly TransportRef[]; holdActive:boolean}>>
  }
  
  export type Facet = TransportPrivacyFacet
  
}
```

These are scoped projections of resolveDisclosure/resolveRetention (decision.evaluate), including installation-owned technical data when authorised, not alternate policy engines. Activity/category/subject/recipient facts must be independently established by the responsible source; MQ transport classification alone is not a processing basis. Allowed actions and categories must cover the exact requested disclosure; conditional/unmet decisions refuse. Retention must positively authorise the exact requested physical disposition, be due and have no active hold; de-identification is not erasure and cannot authorise identity or payload removal unless the exact action is qualified. Restriction or retain never authorises disposal. For preservation/release, qualify current applicable coordination and holds; Legal Compliance controls lawful holds. The custodian retains local fence, source closure and actual receipt obligations. A lack of applicable categories is not permission. Privacy must not wait on MQ handoff, dispatch or deletion to resolve current decisions.

The root server entry also exports the original facet names as type aliases: `BookingPrivacyFacet = BookingCompatibility.BookingPrivacyFacet` and `TransportPrivacyFacet = TransportCompatibility.TransportPrivacyFacet`. No consumer is required to migrate an existing named facet.

## 10. Provider reconciliation and compatibility record

The coordinated source-owned target bindings are documented in [RESOURCES.md](RESOURCES.md). Architecture PR #216 is merged and records the conceptual refinement of the existing interfaces without introducing a new artefact, capability identifier, dependency or ownership boundary. The published IAM Integration, Legal Compliance, Publisher, Scheduler, Workflow, Notifications, Integrations, Mailer, Observability, Storage and UI target bindings govern their corresponding interfaces. Policy #2 has published the conditional source custodian binding; it is not a Privacy runtime dependency. All required contract definitions are published at their authoritative sources. Theme Manager's accepted default-branch contract already defines SemanticPresentationTheme compatibility 1, its public Nuxt layer, `presentation.css` and bundled default/effective token vocabulary. Theme Manager #50 is an additive clarification, deliberately outside this reconciliation; its non-publication is not a missing Privacy interface. Privacy needs neither managed-theme administration nor private Theme Manager integration ports. Existing accepted default-branch contracts remain normative. No host-level emulation, source inspection or fabricated positive projection is allowed.

| Provider / required interfaces | Public binding (target compatibility) | Exact use and safe failure |
|---|---|---|
| Clock: current-time, temporal-arithmetic | `ClockPort.now()`, `createRequiredClock` from `@nuxt-layers/clock/core` (1) | Current UTC assurance is separately supplied by Infrastructure; map elapsed and zoned calendar arithmetic through Clock, preserving gap/overlap and uncertainty; calendar qualification remains Legal Compliance-owned. Refuse positive time-sensitive decisions on untrusted time. |
| Error Normalisation: normalise-error | `normaliseError(request: NormaliseRequest): Result` (1) | Declare Privacy code catalogue and preserve observed outcome; no alternative semantics. |
| IAM Integration: caller-resolution, access-decision-port | `PrivacyBinding.PrivacyCallerFacet<C>`, owner binding (iam-integration published revision in RESOURCES.md; PR #34) (1) | Resolve scoped trusted caller/guest/workload and exact decision, project via PrivacyAuthorityPort against authorised Privacy controller register. Distinguish positively unauthenticated from unavailable; enforce 10-minute source assurance, revoke expired grants. |
| Legal Compliance: qualified-constraint, rule-qualification, hold-instruction | `PrivacyBinding.LegalPort`, owner binding (legal-compliance published revision in RESOURCES.md; PR #3) (1) | Exact controller, activity, jurisdiction, operation/evidence, receipt/trigger and qualified deadlines/retention/transfer, conditions and holds. Map QualifiedHold without inferring owner enforcement; Legal Compliance reserve/admit/receipt before irreversible work at the actual custodian fence. Verified empty hold coverage differs from unknown. |
| Configuration: setting-declaration, effective-settings | `ConfigurationSettingDeclaration`, `resolveEffective(caller,{context,keys,atomicRequired:true})` (2) | Register source declarations; project exact atomic effective scoped answer with current revision, source provenance and validity. No recursive dependency on Privacy to calculate the same snapshot; validated committed settings before evaluation. Unknown or missing required setting blocks affected work. |
| Audit: evidence-intake | `Audit<E>.submit(event,assertion)`, `reconcileReceipt(event,{sourceEventId,assertionFingerprint})` (1) | Map catalogue source definition, stable event ID, exact scope/actor/resource/revision, minimal evidence and observed outcome. Only matching independently durable receipt satisfies custody; requery by original fingerprint. |
| Publisher: publication-query | `PrivacyBinding.PrivacyPublicationPort`, owner binding (publisher published revision in RESOURCES.md; PR #39) (PublisherService 2) | Current publication and exact language/content revision; no stale or other-language fallback. No address-only proof or inferred consent. |
| Scheduler: schedule-registration, occurrence-dispatch | `PrivacyBinding.PrivacySchedulePort`, `SchedulerService.registerSchedule`, `Invocation` / `HandlerDeclaration`, owner binding (scheduler published revision in RESOURCES.md; PR #4) (1) | Exact scope, versioned source handlers, key, start, interval and source reference; invokeScheduled binds source checkpoint to occurrence/fence. Operator-driven mode remains independent. |
| Workflow: approval-case, approval-outcome | `PrivacyBinding.PrivacyApprovalPort` / `getTransportOutcome`, owner binding (workflow published revision in RESOURCES.md; PR #1) (1) | Source and Policy supply exact operation/target revision/digest/required routes and participants; current approved stages and Audit evidence qualify only exact binding. No case ID-only approval. |
| Message Queue: message-handoff | `MqService<C>.handoff(context,claim,source)`, `reconcileCustody(context,claim)` (1) | Map source claim to exact event ID, immutable digest, scope and revision; only actual custody receipt acknowledges. No synchronous cycle or exactly-once claim; local mode remains available. |
| Notifications: notice-intake | `PrivacyBinding.PrivacyNoticePort` / submit/status, owner binding (notifications published revision in RESOURCES.md; PR #1) (1) | Registered immutable notice, exact recipient/template/locale/expiry, stable attempt and qualified delivery distinction. No arbitrary directory, inferred delivery or retry under a new key. |
| Integrations: provider-operation | `PrivacyBinding.PrivacyTransferPort`, owner binding (integrations published revision in RESOURCES.md; PR #2) (1) | Approved destination/connection/operation version and immutable release digest; actual attributable destination acceptance and exact attempt reconciliation. No raw results or arbitrary provider. |
| Logging: diagnostic-intake | `LoggingService.submit`, `submitDurable`, `getReceipt` (1) | Register Privacy codes; convert information/warning/error/critical to info/warn/error/fatal as appropriate; bounded redacted attributes. Pending/failed receipt degrades diagnostics; no business rollback. |
| Observability: signal-intake | `PrivacyBinding.PrivacySignalsPort` / `TelemetryProvider.recorder`, `submitTelemetry`, owner binding (observability published revision in RESOURCES.md; PR #1) (1) | Registered Privacy technical instruments, bounded approved labels, current time and scope; no raw data or business/receipt claims. Best-effort failure degrades monitoring. |
| Theme Manager: effective-theme; UI: component-library | SemanticPresentationTheme 1 and UI component compatibility 1; published SemanticPresentationTheme v1 and `@nuxt-layers/theme-manager/presentation.css` (see RESOURCES.md); owner binding (ui published revision in RESOURCES.md; PR #14) | Compose owner-maintained default/effective semantic tokens and published UI components once. UiWorkspace/UiNavigation/UiTable/UiInput/UiSelectMenu/UiButton/UiAlert/UiBadge/UiEmptyState/UiAdaptiveRow support native screens; use native accessible controls where a specialist primitive is absent. No parallel palette, no dependence on managed-theme administration, no business logic in UI. |
| Mailer: mail-dispatch | `PrivacyBinding.PrivacyNoticePort` / `MailerService.submitMail/getDispatch`, owner binding (mailer published revision in RESOURCES.md; PR #2) (2) | Selected direct source-approved notice only; target v2 mode. Qualified recipient and rendered content, approved sender, stable key, correct expiry and dispatch reconciliation. v1 remains synthetic-only; provider acceptance is not delivery. |
| Storage: file-delivery, file-placement, file-deletion | `PrivacyBinding.PrivacyStoragePort` / Files v2 put/get/remove/disposalStatus, owner binding (storage published revision in RESOURCES.md; PR #19) (2) | Registered privacy consumer, actual scope/region, verified bytes/digest, protected streaming and current disclosure. Disposal has exact source authority, current hold check, reservation/fence and actual copy status with stable operation. Unknown remains unknown; no claim of remote deletion. |
| Source owners (conditional cooperation) | SourceOwnerPort, matching owner declarations, task admission and receipts in §§5, 8; architecture PR #216 | Each selected custodian registers its own coverage, current declarations, supported actions and exact qualified receipt. Absence/missing coverage means explicit partial or unknown, not permission or completion. No universal directory, fabricated source or data duplication. |
| Reporting and Search (optional downstream) | authorised source summary / discovery contributions under ADR-0022 | Current authority and qualification at read/reuse; no private case index. |
| Help / Localisation (optional host resolution) | native source resource namespace and locale fallback, ADR-0011 | source-owned accessible resources remain locally available. |
| Infrastructure | application-postgresql PostgreSQL 18 DB-01, UTC evidence UTC-01, APP-03; no direct Temporal, shared cache or search requirement | Host provisions scoped connection and evidence, no readiness inference from catalogue. Equivalent environment contract required for production. |

For all provider facets, compose using the existing owner's service or approved typed structural adapter. Use the matching public signatures, not provider-private stores or an unqualified caller-supplied object. The qualified result's source and revision must be actual owner evidence; negative/partial or unknown results never become verified positive outcomes. An accepted notice or transfer is not delivered until the matching required source evidence establishes it. Storage disposal status must enumerate outstanding eligible copies; Privacy completes a case only on actual attributable outcomes. Workflow admission remains source/Policy-selected and independent of outcome verification. The defining contract version is the binding version (not a package release). Explicitly select Storage Files compatibility 2 and the general Scheduler compatibility 1 when binding their target facets. The unchanged narrow PrivacyStoragePort and PrivacySchedulePort remain development compatibility shapes; adapt only from the exact independently qualified source details below. Never silently downgrade a selected target binding or accept a narrower interface as full target conformance. Current provider legacy implementations may not implement these target facets. All modes remain conditional on actual conformance evidence and current authority; independent consumer and mock development use the documented target contracts without requiring those implementations.

Architecture #216, Privacy #2 and all coordinated Privacy-facing owner contract publications other than the excluded Theme Manager clarification are merged. Headless composition remains independent of optional presentation and selected conditional custodians. Optional presentation uses only the published semantic interface and the owner-maintained default when no qualified custom selection is available; do not depend on unsupported managed-theme composition or enable non-essential preference persistence without applicable Privacy qualification. Missing compatible presentation composition refuses presentation, never headless operation. Publication establishes the target contract, not compatibility of a deployed implementation. Do not enable production providers based on a PR or test substitute alone. No existing Booking or Message Queue facet signature changes. Any future incompatible change requires a major version, impact assessment, transition plan and owner approval under ADR-0008. Obsolete clients never bypass newly mandatory rules.


### Storage v2 disposal and result custody binding

The approved Files compatibility 2 is the target of PrivacyStoragePortV2; retain PrivacyStoragePort unchanged for previously pinned development until explicit migration. `place` maps to Files.put with exact scope, source release reference, manifest verified bytes/digest/type, current authority, all applicable allowances and stable command key. Only confirmed ObjectFacts maps to ExternalResult verified with actual committed artefact ref. Persist operationId and stable source/idempotency key before retry; accepted/pending/unknown without committed custody map to unknown or unavailable, never fabricate a reference. `deliver` maps to Files.get under current read authority; stream only confirmed verified custody (do not collapse unknown into missing). `dispose` maps to Files.remove with current exact object reference, expected revision, independent Legal Compliance hold/retention qualification and Privacy disposition instruction; receipt stages map individually to CopyStatus. Confirmed live removal is not confirmed global erasure; backup/replica/cache/grant and independent snapshot exposure are distinct. Query disposalStatus/operationStatus until qualified actual effects are reconciled. Retain unresolved or blocked stages.

Privacy retention projection: only verified complete current RetentionDecision for exact target and action, validUntil, effective time, qualification refs, hold list and earliest/latest bounds permits the source to build Storage DisposalInstruction. Non-dispose, held, conflicting or missing coverage maps hold/unknown, not clear. Use source-authorised instruction with immutable revision/reference, earliest lawful disposition and deleteBy only when supported by qualification; no invented legal period. Validate currentness by source revision/reference, never by browser input. If a failed source commit requires release, the same disposal qualification applies; source tracks claim operation until release receipt confirms effects. No reverse dependency from Storage to Privacy.



### Policy custodian coordination (compatibility 1)

Policy is a source owner selected through SourceOwnerPort; it is not a personal-data broker or a Privacy runtime dependency. The following target projection is additive and is supplied by the owning Policy service/adapter; Privacy dispatches the exact qualified task, does not implement Policy's mutation.

~~~ts
import type { CustodialInstruction, Disposition as PolicyDisposition, Ref as PolicyRef,
  PolicyService, Result } from '@nuxt-layers/policy'
export interface PolicyCustodian<C> {
  applyCustodialInstruction(c:C,input:CustodialInstruction):Promise<Result<PolicyDisposition>>
}
~~~

Use authenticated Privacy workload context, actual source task revision, policy.custodian:manage and independently current controller/issuer authority for the exact record/revision. Map task reference and revision to instructionId (stable opaque identity, not a newly generated ID on retry), issuer to Privacy's scoped source ref, issuerEvidence to current approved task/evidence reference, basis to qualified disposition or rights decision, expiry to its independently verified validity, policyId/revision and exact scope from the registered source coverage. Map restriction/release only to restrict/release with the exact earlier instruction for release; rectification uses correct with an owner-authorised complete replacement draft, export uses export with scope and qualified disclosure, archive/erase only with explicit applicable retention authority and current legal preservation constraints. A request for review or retain does not instruct erasure; unsupported actions remain explicitly refused. Policy's correction creates an inactive revision and never rewrites history. Hold/release_hold is reserved for separately qualified legal authority, not inferred from a Privacy task. No raw assessment, request narrative, fact values or proof payload in identifiers. Map receipt to Privacy SourceOwnerPort outcome and recordReceipt: applied only after Policy confirms the exact instructed change (or protected export custody, not delivery); restricted maps restricted; refused maps refused; unknown maps unknown; retain exact Policy receipt and task revision. No effect on task acknowledgement alone, no implied complete case or erasure of other copies. A failed/replayed command reconciles same instruction and target under current authority. Privacy's own request eligibility, scope and controller accountability remain its responsibility; Policy checks its own authority and current local restrictions, plus the Legal Compliance admission fence for irreversible disposition as required by the approved legal hold design.


### Scheduler target interoperation (version 1)

The general PrivacyService resolveDisclosure(c,DecisionInput) and resolveRetention(c,RetentionInput) are the provider-owned operations for Scheduler's applicable protected disclosures and disposition. Use the actual Scheduler resource and subject (including installation scope only when genuinely installation-owned), verified controller and actor, explicit purpose/action, classification categories, recipient/destination where applicable, exact source revision and qualified instant. Privacy owns activity, category and policy registration (Scheduler declares its event/record categories); no default permission from a scheduler work item. Only verified complete current allowed categories and exact actions may be projected to permitted; restricted acts may expose only explicitly permitted fields, and consent-required/denied/unknown refuse. Retention must qualify the exact subject, trigger and record category, timing and holds; retain or any hold blocks removal, erase/de-identify/restrict applies only to the specific instructed action and current evidence. Unknown/stale or omitted qualification holds. Neither privacy decision grants IAM access or legal permission.

PrivacySchedulePortV1.register uses Scheduler's general registerSchedule with owner privacy, registrationKey = key, verified scope, registered handler and source ref at current revision, intervalSeconds * 1000 and a qualified fixed anchor; no guessed tenant. Exact occurrence identity and fence passed to Privacy's bounded owner handler; source rechecks eligibility, deadlines and held tasks. Only committed matching Scheduler receipt resolves ExternalResult positively; unknown retains original identity. Operator-driven mode remains independent. No reverse package dependency. Retain existing legacy facets.


### Compatibility of selected provider bindings

The expanded local PrivacySchedulePortV1 and PrivacyStoragePortV2 are structural matches for the respective provider-owned PrivacyBinding facets. Legacy local PrivacySchedulePort and PrivacyStoragePort stay unchanged. The minimal registration adapter derives source, start and handler version only from the same verified immutable local declaration; otherwise refuse. The legacy storage adapter may be used only for isolated earlier development and only the supported operations; it cannot project unknown, incomplete copy evidence or an unverified object to a completed target outcome. Select version 2 for the full target custody/disposition contract and maintain stable operation status. A failed source commit requires the same current disposal qualification, not an unchecked deletion. No new package entry or reverse dependency.

## 11. Contract conformance checklist

Independent mocks implement the service, work and both compatibility projections and selected provider failure states using isolated synthetic fixtures, controlled time and scoped identities. Mocks must not be enabled in production or claim legal evidence, source receipt, audit custody, real infrastructure or global deletion. A host integration must demonstrate all selected operations using only this document, the published provider contracts and declared composition. Static documentation preparation does not execute tests, builds or CI.

| Requirement | Consumer-visible verification |
|---|---|
| PRIV-01 policy | Activity, register, rule, notice states, incompatible rules refused, assessment qualification required; current processing result exact to purpose/category/subject. |
| PRIV-02 choices | Accept, refuse, withdraw, replace, expiry, material notice change, guest/device scope, import order and concurrent withdrawal; optional technologies stay inactive when unknown. |
| PRIV-03 rights | Every right, actual receipt time, verification and representative claims, qualified deadline/extension, owner scope and partial acknowledgement; secure releases, cancellation and appeal. |
| PRIV-04 custody coordination | Complete only with all required owners and copy outcomes; reject mismatched receipt, retry with same logical identity, distinguish backup expiry/restoration. |
| PRIV-05 retention/disclosure | Holds preserve exact subset; unknown legal or authority blocks irreversible processing; source custody, qualified evidence and original trigger preserved. |
| PRIV-06 integration | Selected mode gates, no cyclic import, source outcomes, failure and bounded cancellation, settings/procedure/authority freshness. |
| PRIV-07 reporting/presentation | Current qualified scoped summaries, accessible equal choice paths, independent rights/complaint journeys, locale and help; no cross-scope counts, leakage or false compliance claim. |
| PRIV-08 governance | Independent Audit custody and safe diagnostics, no lost accepted intake/withdrawal, exact permissions, negative direct-invocation tests and restore gates. |

The detailed G2–G4 conditions in §7 are normative acceptance criteria for the eventual implementation and consumer evidence. Verify complete type/HTTP/permission mapping, declared resource and provider modes, consistency under failure/deadline/concurrency and test doubles independently; no execution or acceptance is represented by this target contract.


## Process source cooperation facet (target compatibility 1)

These are additive, server-only, compatibility-1 target projections of this owner's existing public service, not a replacement contract, new runtime dependency on Process, new HTTP route, new permission, alternative owner, or claim of implementation. The source's context and reference types are structural projections; a recipient validates them, does not trust request values or widen scope. The source event identifies the registered workload and current actor/authority independently; authenticate the invoking workload, re-establish current authority, deadline and purpose, validate the exact source, subject, scope, revision and allowed operation using owner-public bindings. Source Scope remains the actual source scope; provider-owned references use their actual context and a separately qualified association to the source; do not fabricate a tenant/group, elevate personal use to installation, or assume scope from identity, a UUID, role, membership or reference. Tenant-wide uses the exact independently verified tenant and authority anchor only; personal uses the permanent group and its actual tenant or null. An optional mode unsupported in the actual scope refuses; mandatory unavailable operations fail closed. Scope, revision, observedAt, validUntil and provenance on verified query results reflect independently qualified current facts; partial, stale, denied or unrepresentable facts do not become confirmed. Safe codes only; no sensitive data or protected existence in refusal. Command UUID is stable, exact input and source fingerprint; same identity and content reconciles original result, conflicting identity refuses, unknown is reconciled before any repeat. Provider implementation owns this projection and native mapping; host only supplies composed owner projection, never access, retry, data or business mappings.

The following projection is supplied by the owner through its composed service, retaining the native target's operations and behaviour.

```ts
export type ProcessSourceScope =
  | { installationId: string; kind: 'installation' }
  | { installationId: string; kind: 'tenant'; tenantId: string }
  | { installationId: string; kind: 'group'; tenantId: string; groupId: string }
  | { installationId: string; kind: 'personal'; tenantId: string | null; groupId: string }
export type ProcessSourceRef = { owner: string; type: string; id: string; scope: ProcessSourceScope; revision?: string }
export type ProcessBindingCall<E> = { event: E; scope: ProcessSourceScope; purpose: string; correlationId: string; deadline: string; signal?: AbortSignal }
export type ProcessQualification<T> =
  | { status: 'verified'; value: T; scope: ProcessSourceScope; source: ProcessSourceRef; revision: string; observedAt: string; validUntil: string }
  | { status: 'refused' | 'unavailable' | 'unknown'; code: string }
export type ProcessBindingCommand = { commandId: string; expectedRevision?: string; source: ProcessSourceRef }
export type ProcessBindingReceipt<T> =
  | { status: 'committed'; value: T; receipt: ProcessSourceRef; revision: string }
  | { status: 'pending' | 'unknown'; reconciliation: ProcessSourceRef; code: string }
  | { status: 'refused'; code: string }
export type ProcessPrivacyDecision = { outcome: 'allowed'|'restricted'|'consent-required'|'denied'|'unknown'; categories: readonly string[]; conditions: readonly ProcessSourceRef[] }
export type ProcessRetention = { disposition: 'review'|'retain'|'restrict'|'anonymise'|'erase'|'unknown'; holds: readonly ProcessSourceRef[]; earliest?: string; latest?: string }
export type ProcessDispositionInstruction = { instruction: ProcessSourceRef; target: ProcessSourceRef; action: 'preserve'|'restrict'|'correct'|'anonymise'|'erase'; correction?: { field: string; value: string|number|boolean|null }; holds: readonly ProcessSourceRef[]; notBefore?: string }
export interface ProcessPrivacyFacet<E> {
  disclosure(c: ProcessBindingCall<E>, i: { resource: ProcessSourceRef; activity: ProcessSourceRef; operation: string; categories: readonly string[]; subject?: ProcessSourceRef; recipient?: ProcessSourceRef; at: string }): Promise<ProcessQualification<ProcessPrivacyDecision>>
  retention(c: ProcessBindingCall<E>, i: { resource: ProcessSourceRef; activity: ProcessSourceRef; category: string; trigger: ProcessSourceRef; subject: ProcessSourceRef; at: string }): Promise<ProcessQualification<ProcessRetention>>
  qualifyDisposition(c: ProcessBindingCall<E>, i: { instruction: ProcessSourceRef; target: ProcessSourceRef }): Promise<ProcessQualification<ProcessDispositionInstruction>>
  acknowledgeDisposition(c: ProcessBindingCall<E>, i: ProcessBindingCommand & { instruction: ProcessSourceRef; target: ProcessSourceRef; state: 'preserved'|'restricted'|'corrected'|'anonymised'|'erased'|'held'|'pending'|'refused'|'unknown' }): Promise<ProcessBindingReceipt<{ instruction: ProcessSourceRef; target: ProcessSourceRef }>>
}
```

Project resolveDisclosure/resolveRetention and verified rights/disposition source-owner coordination. Resolve the actual authorised controller and applicable activity independently, preserve Process target scope, including personal installation, with qualified controller association. Do not infer consent from permission or legal basis from retention defaults. Complete current coverage and holds required; unknown/partial restricts disclosure and blocks disposal. Qualify exact instruction, purpose, target revision, permitted field correction and holding state; verify legal and procedural reservations before irreversible effect. Process owns enforcement of its records; Privacy records actual outcome separately, never claims erasure merely from dispatch. File custody is separately qualified by Storage. No duplicate Privacy rules or new general disposition service.
