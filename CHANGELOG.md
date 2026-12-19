# Changelog

## 0.2.0-beta.7 — 2026-12-19

- Add execution identity to the five-case `conformance-turns` report (version 2).
  Separate intents with identical inputs and timestamps need distinct approvals and receipts.
  Consumers that parse the report should check its version and select scenarios by ID.
  The wire protocol and four-case `turn-demo` are unchanged.
- Ship the turn test suite, including two second-crash regressions around receipt persistence.
  Both verify one provider effect and a spent grant during a lookup outage.
- Update the optional MCP stdio example to SDK 2.6.0, Zod 4.6.7 and locked cross-spawn 7.1.2.
  The core retains zero runtime dependencies. CI actions now use Node 24 while project tests use Node 22.

## 0.2.0-beta.6 — 2026-10-26

- Add eight deterministic provider-gate regression tests for expiry across asynchronous authentication and consumption, immutable input/grant snapshots, spent-grant retention, pre-execution mutation and replay.
- Reconfirm the existing beta.5 protections; no runtime authorization or recovery behavior changes.
- Clarify the immutable JSON provider callback contract and the spent-grant behavior when expiry occurs before dispatch.

## 0.2.0-beta.5 — 2026-09-27

- Add durable approval turns, independent receipt readback, explicit denied and
  unknown outcomes, and a runnable four-scenario SIGKILL recovery walkthrough.
- Preserve a newer verified completion and receipt when an older provider
  response subsequently fails; add a deterministic concurrency regression.
- Expose `conformance-turns` for adapters implementing the reference workflow
  contract, including a negative test for invented completion.
- Include a separately installed official MCP SDK 2.1.0 stdio example with
  client death after provider commit and recovery over a fresh connection.
- Document test authority, synthetic effects, storage limits and integration
  steps. The core keeps zero runtime dependencies.

## 0.2.0-beta.4 — 2026-09-27

- Harden provider-gate handling of approval data across asynchronous checks.
- Recheck approval validity at the execution boundary and consistently require
  single-use consumption for approval-gated policies.
- Preserve audit metrics while preventing zero-weight evidence from increasing
  earned authority; existing small-edit graduation policy is unchanged.
- Clarify that the incomplete Python and Go alpha ports support planning and
  do not authorize gated or unknown effects.
- Expand authorization, expiry, replay, and evidence regression coverage.
- Add a private security-reporting contact and include security guidance in
  the package.
- Update the separately published Mission Schemas package to 0.1.1 with exact
  request-payload commitment checks; schema identifiers are unchanged.

## 0.2.0-beta.3 — 2026-08-17

- Hardened `createProviderGate()` so the canonical action is snapshotted before
  asynchronous authority checks and the exact approved object reaches the
  provider unchanged.
- Advanced the provider conformance result to `0.2` and added adversarial
  coverage for post-authorization input transformation, caller mutation,
  issuer rejection, store failure, replay, and simultaneous consumers.
- Added a packed-package fifteen-minute scaffold and stopwatch path, plus the
  MCP hold-to-provider bridge used with `@gomission/mcp@0.3.0-beta.2`.
- Added strict local Stagehand 4.0.1 boundary examples. They require observed
  action data and downstream provider evidence, and treat ambiguous browser
  outcomes as unknown rather than confirmed.
- Verified A2A 1.0 ProtoJSON compatibility against the released
  `@a2a-js/sdk@1.0.1` without adding a runtime dependency.
- Kept the package, schemas, examples, and included documentation Apache-2.0;
  hosted Mission services and the private Mission engine remain outside this
  package.

## 0.2.0-beta.2

- Added a provider-bound `createProviderGate()` composition API with mandatory
  issuer authentication, atomic grant consumption, provider invocation, and
  result-linked receipt callbacks.
- Added a non-overwriting `init-adapter` scaffold and machine-readable
  `conformance` runner for missing approval, mutation, authentication failure,
  store failure, replay, and simultaneous-consumer cases.
- Added an explicit fifteen-minute integration guide and runnable adapter
  template; passing it remains a local contract proof rather than adoption or
  certification.
- Reject unbound approval flags for consequential actions.
- Add deterministic exact action bindings and expiring, revocable, single-use grants with required nonces.
- Make matching grants pending until `consumeApprovalGrant()` wins a shared atomic store operation; add process-local demo store and concurrent replay fixtures.
- Add the experimental A2A v1 exact action authorization extension, schemas, helpers, and runnable continuation example.
- Document the existing portable snake_case versus JavaScript camelCase schema boundary instead of presenting the two different schema IDs as aliases.
- Document the beta npm tag explicitly and keep entitlement helpers outside the authority profile.

## 0.2.0-beta.1 — 2026-08-04

- Promoted the JavaScript core from alpha to beta without changing the v0.1 portable decision contract.
- Added `packages/mission-schemas` as the canonical public source for Mission Gate's current protocol vocabulary and conformance CLI.
- Documented shipped receipt v2 behavior: deterministic canonicalization, exact-input and cross-object digests, Ed25519 workspace signatures, trace correlation, outcome attribution, and authority interruptions.
- Added positive and adversarial fixtures for the current schemas and cross-object conformance rules.
- Reframed receipt federation as future design while accurately marking local signed receipts as implemented.

## 0.1.0-alpha.8

- Added the Mission reference implementation profile for steward moves, approval-gated workflow installation, receipts, attributed outcomes, proof reports, and model-routing telemetry.
- Clarified which Mission features are protocol objects, implementation evidence, and product-level orchestration so adopters can remain interoperable without copying Mission's storage model.
- Refreshed the protocol packet and package preview against the current reference implementation.

## 0.1.0-alpha.7

- Added machine-readable graduation paths to gated decisions: evidence still needed, the next safe action, and a lower-consequence fallback action class.
- Extended the decision schema and reference implementation tests for agent-native recovery from review, defer, block, and human-only decisions.

## 0.1.0-alpha.6

- Set `https://trustgraduation.org/` as the canonical protocol homepage for GitHub and npm package metadata.
- Added public crawler resources to the README: v0.1 spec, `llms.txt`, `humans.txt`, and `/.well-known/trust-graduation`.
- Corrected package repository and issue URLs to the active GitHub repo.

## 0.1.0-alpha.5

- Aligned public v1 schema `$id` hosts with the canonical Mission protocol URL: `https://gomission.io/spec/trust-graduation/0.1/`.
- Kept non-core extension schemas on their existing package/docs hosts.

## 0.1.0-alpha.4

- Reconciled the v0.1 canonical action-class registry with Mission: `read.context`, `draft.compose`, `draft.response`, `tool.call.local`, `email.send.internal`, `email.send.external`, `calendar.create`, `social.post.public`, `payment.initiate`, and `proposal.submit`.
- Added legacy aliases for older class names such as `payment.spend`, `calendar.create.external`, `social.post.external`, and Mission's early underscore drafting classes.
- Added protocol-facing decision `status` values: `allowed`, `allowed_with_constraints`, `review_required`, `deferred`, `blocked`, and `human_only`, while preserving existing `allowed`, `needsApproval`, and `mode` fields.
- Added provenance-aware evidence weighting helpers and summary fields: `decisionWeight`, `provenanceWeight`, `evidenceWeight`, `weightedPositive`, and `weightedNegative`.
- Expanded v1 schemas for decision constraints, provenance-weighted evidence, canonical action classes, and v1 receipt commitments.

## 0.1.0-alpha.3

- Correct npm metadata to point at the current public GitHub repository.
- Regenerate the printable protocol PDF.

## 0.1.0-alpha.2

- Regenerated the printable protocol PDF and npm package preview after the full Mission documentation refresh.
- Re-uploaded the alpha package so the public package metadata and protocol packet stay current.

## 0.1.0-alpha.1

- Added TG-SKILL.md schema, format documentation, and first portable example skill.
- Added Hermes-class embedding note for agent runtimes that need a Trust Graduation safety layer.
- Added receipts forward-design docs, printable protocol PDF generation, and npm/GitHub publishing guide.
- Published updated protocol docs and schemas as the alpha.1 npm package.

## 0.1.0-alpha.0

- Initial JavaScript reference implementation.
- Added JSON schemas for action classes, evidence events, decisions, and approval packets.
- Added spec overview, deep dive, adoption roadmap, and minimal embed example.
- Added thin Python and Go alpha ports.
- Added TypeScript declarations.
- Added free-stage license entitlement helpers and schema for future protocol monetization without changing the autonomy decision contract.
