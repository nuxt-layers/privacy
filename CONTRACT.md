# Privacy public contract — Booking and Message Queue target facets

| Status | Value |
|---|---|
| Version | 1.0.0-target (proposed) |
| Scope | Approved Privacy interfaces consumed by Booking and Message Queue |
| Implementation / release / verification | Not established; this is a target proposal, not an accepted operational dependency |

The approved [conceptual record](https://github.com/nuxt-layers/architecture/blob/de36c73ea30f89d5e925d991cdfc10e8079408be/docs/capabilities/privacy/capability-record.md) governs all other owner functionality. This is a bounded owner-side reconciliation, not the complete contract of unrelated owner operations. Proposed TypeScript signatures specify the directly composed server facet; no new browser routes or private imports. The owner provides the compatible service from its composition; the host selects the provider and verified scoped authority. No caller may substitute a body assertion for trusted request context. Target package: `@nuxt-layers/privacy`.

## Common boundary

```ts
type ID = string
type Instant = string // canonical UTC
type Scope = { installationId: ID; tenantId: ID; ownerGroupId: ID }
type Ref = { owner: string; type: string; id: ID; scope: Scope; revision?: string }
type Context = { scope: Scope; actor: Ref; purpose: string; correlationId?: ID; deadline: Instant }
type Interval = { start: Instant; end: Instant }
type QueryResult<T> = { status: 'verified'; value: T; observedAt: Instant; validUntil: Instant; revision: string }
  | { status: 'refused'|'unknown'|'unavailable'; code: string }
type CommandResult<T> = { status: 'committed'; value: T; receipt: Ref; revision: string }
  | { status: 'rejected'; code: string }
  | { status: 'pending'|'unknown'; operation: Ref; code?: string }
type Command = { operationKey: string; expectedRevision?: string; evidence: readonly Ref[] }
```

These are local public projection shapes, not new shared runtime dependencies. Adapters map the provider's source-owned result and vocabulary losslessly; no positive projection from a partial, unauthorised, stale, contradictory or pending result. Request context is established from server authority, verified for exact installation, tenant, group, target, purpose and operation; no cross-scope disclosure by identifier. Caller deadline is a bounded upper limit, never evidence of cancellation. Source revisions are opaque. Reads are side-effect-free except required accountable observation; verify currentness on each consequential invocation. Commands bind operation key (1–128 ASCII characters), scope, actor, immutable content and target revision; where existing target is mutated, expectedRevision mandatory. Same key/content reconciles under current authority, changed content conflicts; unknown effect is reconciled by exact stable operation identity, never blind new mutation. Existing commitments survive provider failure and remain recoverable. No owner-specific rules are implemented in the host or Booking. Independent substitutes must enforce these conditions and refusal/unknown/expiry paths in test-only composition; production activation requires accepted compatibility and real-provider evidence.

## Processing, disclosure, retention and rights coordination

```ts
type DecisionInput = { activity: Ref; purpose: string; operation: string; categories: readonly string[];
  subject?: Ref; subjectClass?: string; recipient?: Ref; destination?: Ref; at: Instant }
type Decision = { ref: Ref; status: 'allowed'|'denied'|'unknown'; allowedCategories: readonly string[];
  actions: readonly string[]; conditions: readonly Ref[]; qualification: readonly Ref[]; expiry: Instant }
type RetentionDecision = { ref: Ref; action: 'retain'|'erase'|'de-identify'|'restrict'|'unknown'; dueAt?: Instant; holds: readonly Ref[] }
type OwnerTask = { ref: Ref; owner: string; subject: Ref; scope: Scope; action: string; dueAt: Instant; qualification: readonly Ref[] }
interface BookingPrivacyFacet {
  resolveProcessing(c: Context, input: DecisionInput): Promise<QueryResult<Decision>>
  resolveDisclosure(c: Context, input: DecisionInput): Promise<QueryResult<Decision>>
  resolveRetention(c: Context, input: { activity: Ref; category: string; trigger: Ref; subject: Ref }): Promise<QueryResult<RetentionDecision>>
  recordReceipt(c: Context, input: { task: Ref; command: Command; outcome: 'committed'|'refused'|'pending'|'unknown'; evidence?: Ref }): Promise<CommandResult<Ref>>
}
```

decision.evaluate and owner.receipt (trusted bound owner). Privacy supplies verified disposition/rights task over authorised server channel; Booking verifies current instruction, exact subject, hold and permission through Privacy's authority, owns source data change and returns qualified receipt. No disclosure or erasure from stale/uncertain permission or task alone; retention and legal holds respected. A positive processing decision is not source IAM permission. No duplicate rights workflow, consent store or central Booking contact disclosure. Verify scope, withdrawn choice, active hold, expiry, duplicate rights receipt and loss after commit.


## Message Queue target binding (version 1)

Additive server-only owner facet for the approved [Message Queue design](https://github.com/nuxt-layers/architecture/blob/84976b2ffca079744857db5e713bcba56f2c1639/docs/services/message-queue/services-record.md). Existing Booking-facing signatures remain unchanged. This specifies a target interface, not an implementation or operational acceptance. The owner provides the facet through its composed service; no additional browser route, cross-owner store or synchronous call back into Message Queue.
```ts
type TransportScope = { installationId:string; kind:'installation' } |
  { installationId:string; kind:'tenant'; tenantId:string; ownerGroupId:string }
type TransportRef = { owner:string; type:string; id:string; scope:TransportScope; revision?:string }
type TransportContext = { scope:TransportScope; actor:TransportRef; purpose:string;
  correlationId?:string; deadline:string }
type TransportBinding = { target:TransportRef; action:string; purpose:string;
  policyRevision:string; operationId:string; recipient?:TransportScope; intentDigest?:string }
type TransportQualification<T> = { status:'verified'; binding:TransportBinding; evidence:TransportRef;
  observedAt:string; validUntil:string; revision:string; value:T } |
  { status:'refused'|'unknown'|'unavailable'; code:string }
```

Scope, actor and purpose are verified from trusted server/workload context; requested scope never grants authority. Tenant and group identify actual ownership; installation uses no invented tenant/group. Resource and recipient scopes must be same installation, and tenant data cannot be presented as installation-owned. Recheck current authority, exact immutable binding and source revision before a consequential operation; partial, conflicting, expired or unknown results cannot permit. UTC canonical millisecond instants, bounded IDs/references (maximum 512 characters), purpose/action codes (maximum 96), operation identity stable; deadline is not proof of cancellation. Only positive complete qualification can be projected. No cross-owner transaction or recursive MQ dependency.

```ts
interface TransportPrivacyFacet {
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
```

These are scoped projections of resolveDisclosure/resolveRetention (decision.evaluate), including installation-owned technical data when authorised, not alternate policy engines. Activity/category/subject/recipient facts must be independently established by the responsible source; MQ transport classification alone is not a processing basis. Allowed actions and categories must cover the exact requested disclosure; conditional/unmet decisions refuse. Retention must positively authorise the exact requested physical disposition, be due and have no active hold; de-identification is not erasure and cannot authorise identity or payload removal unless the exact action is qualified. Restriction or retain never authorises disposal. For preservation/release, qualify current applicable coordination and holds; Legal Compliance controls lawful holds. The custodian retains local fence, source closure and actual receipt obligations. A lack of applicable categories is not permission. Privacy must not wait on MQ handoff, dispatch or deletion to resolve current decisions.
