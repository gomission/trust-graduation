# Run interruption checks against a workflow adapter

The provider runner checks authorization at one call boundary. The turn runner
checks recovery across separate processes. Both use synthetic providers and
test authority; neither certifies a deployment or authenticates a real human.

From this checkout, on Node.js 18+ and a local POSIX filesystem:

```bash
node src/cli.js conformance-turns ./examples/turn-workflow-adapter.mjs --json
```

With beta.7 installed locally, run the same five-case check from your project root.
The beta.6 runner checks four cases.

```bash
npx trust-graduation conformance-turns ./node_modules/@trust-graduation/core/examples/turn-workflow-adapter.mjs --json
```

To test your own adapter from this checkout, choose a new output directory:

```bash
node src/cli.js conformance-turns ./adapter.mjs --output ./adapter-proof
```

The adapter exports `createWorkflow(dependencies)`. Each request, decision and
resume loads it in a fresh process. The factory may be asynchronous and returns
`request`, `decide`, `resume`, `reconcile`, and `inspect`, following the
[reference workflow contract](turn-boundary-recovery.md#contract).

Dependencies are `store`, `now`, `authenticateDecision`, `provider`, and
`lookupProviderEvidence`. Use the injected authority and provider seams. The
store and persisted records currently follow the reference schema (request ID,
revision, binding, decision, status, failed history, separate receipt). An
existing runtime needs a mapping to that schema; this is not a drop-in tester
for arbitrary frameworks. Keep application credentials out of the test.

The runner checks five cases against durable host records and the synthetic provider ledger.

| Case | Required result |
| --- | --- |
| Kill after pending request and after approval | Restart completes; replay causes one provider call total |
| Kill after provider commit, before receipt | Lookup recovers a matching receipt; one provider call total |
| Kill after denial | Denial persists in `failed[]`; zero provider calls |
| Kill after claiming execution, before provider I/O | Unknown outcome remains visible; zero automatic resends |
| Two independent requests at the same instant | Two approvals, two distinct receipts and exactly two calls after replay |

## Execution identity

Suppose an operator runs the same schedule twice in one millisecond.
The payload, schedule ID and clock can all match. Give each intended run
a distinct occurrence ID. A queue redelivery must carry the original ID.
Generating a new ID inside the consumer on every delivery would turn a retry
into a new request.

For one effect per occurrence, store the ID and immutable payload together
in a durable outbox before dispatch. Here the application supplies
`outbox.insert` and persists the returned envelope. Use a stable upstream
operation key to deduplicate retries of the enqueue itself.

```js
import { randomUUID } from "node:crypto";

// Call once per new intent, before publishing the stored envelope.
async function enqueue(outbox, policyId, action) {
  const envelope = { requestId: randomUUID(), policyId, action };
  await outbox.insert(envelope);
  return envelope;
}

// Every delivery reloads the same envelope, including after a restart.
function deliver(workflow, envelope) {
  return workflow.request(envelope);
}
```

For multiple effects within one run, persist a separate request ID per
logical effect. Scope mappings to the trusted workspace and principal.
For Mission Calendar, pass this ID as `request_key`. A request ID locates a
record. Only an authenticated decision bound to that record authorizes work.

The `execution-identity` case injects a fixed clock and two distinct IDs
with identical input and policy. Each step runs in a new process.

1. Store A and B separately, with distinct nonces and action hashes. Approve A.
2. Reject changes to A’s input or policy with `request_id_conflict`. An
   identical retry returns A’s existing binding and decision.
3. Present A’s signed decision to B. Record `decision_binding_mismatch`
   in B’s failure history. Resuming B leaves it pending with no receipt
   and no provider calls. A retains its approval.
4. Resume A, approve B independently and resume B. Each completed request
   must return its own receipt ID on redelivery. Replaying both preserves
   both receipts and the total of two provider calls.

The runner supplies distinct IDs. Test your producer separately by freezing
its clock, creating two intents and redelivering the first envelope. Expect
IDs A, B, A. A consumer cannot recover intent lost upstream if the producer
sends the same ID and payload for two different actions.

## Reading the report

The adapter report is version 2. Check for `execution-identity` by ID
before claiming this coverage. Version 1 reports and the four-case
`turn-demo` do not establish it. This changes the conformance report only.
The wire protocol and provider gate are unchanged.

Success emits `TURN_CONFORMANCE_RESULT` and retains `result.json`, host records,
provider records and receipts. Failure exits nonzero and leaves partial
evidence without a success report. Existing output directories are rejected.
The package's tests include an adapter that invents completion; it fails.

The runner can count only its injected provider. It cannot detect unrelated
I/O performed by arbitrary adapter code. A passing fixture also cannot establish
your production storage durability, identity, revocation or provider lookup.
The narrower authorization matrix remains a separate command:

```bash
npx trust-graduation conformance ./provider-adapter.mjs --json
```

For a complete transport example, see [MCP recovery](../examples/mcp-recovery/README.md).
