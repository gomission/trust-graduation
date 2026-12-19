# Approval and receipt recovery across turns

This reference implements the disconnect test proposed in
[browser-use discussion #5024](https://github.com/browser-use/browser-use/discussions/5024#discussioncomment-18623032).
It composes the existing `createProviderGate` with persisted workflow state.
It is an executable single-host example, not a completed browser-use integration
or a guarantee of exactly-once delivery by an external service.

## Run the walkthrough

Requirements: Node.js 18+ and a local POSIX filesystem (macOS or Linux;
use WSL on Windows). No account, API key, model, or external service is needed.
The package downloads on first use:

```bash
npx -y @trust-graduation/core@0.2.0-beta.7 turn-demo --output ./recovery-proof
```

Or run from source, with Git and no dependency installation:

```bash
git clone https://github.com/gomission/trust-graduation.git trust-graduation-recovery
cd trust-graduation-recovery
npm run demo:turns -- --output ./recovery-proof
```

If you already have this checkout, run only the last command. The
output directory must not exist; choose a new name for another run. Omit
`--output` to get a fresh temporary directory automatically. The directory and
all evidence remain on disk after the program exits.

Expect these four results, usually within a few seconds on a local machine:

```text
1. Request + approval survive SIGKILL -> completed; replay keeps provider calls at 1.
2. Provider accepts, worker dies before receipt -> recovered receipt verified; provider calls stay at 1.
3. Denial survives restart -> denied, failed[] contains human_denied; provider calls: 0.
4. Worker dies before provider acceptance -> outcome_unknown; no blind retry; provider calls: 0.
```

The final `TURN_RECOVERY_RESULT` line contains `"ok":true` only after all four
scenarios have been checked. `outcome_unknown` in scenario four is the expected
result: the host cannot conclude the external outcome from its execution claim
alone. The demo observes zero fixture-provider calls but does not teach the
workflow to interpret missing evidence as permission to retry.

For machine-readable output only:

```bash
node src/cli.js turn-demo --json
```

### Inspect the evidence

```bash
cat recovery-proof/result.json
ls recovery-proof/reconciled/host/receipts/message-1/
ls recovery-proof/reconciled/provider/calls/
ls recovery-proof/denied/host/requests/message-1/
```

Each scenario (`resumed`, `reconciled`, `denied`, `unknown`) has its own host
journal and provider directory. The highest numbered JSON revision in a journal
directory is its current record. In `reconciled`, compare the receipt's
`providerResultHash` with the provider result under `provider/requests/`;
there is exactly one file under `provider/calls/` even after replay. In `denied`,
the latest request revision contains `failed[]` with `human_denied`.

`result.json` is an index of verified observations, not a replacement for those
separate records. Do not use its `ok` flag to authorize any real action.

The walkthrough uses a fixed clock and a public synthetic approval signing key
for reproducibility. It does not authenticate a real human. Keep these fixtures
out of production; integrate your own authenticated decision channel and
provider lookup using the contract below.

## Run the full interruption matrix

From this source checkout, with Node.js 18+ on a local POSIX filesystem:

```bash
npm run test:turns
```

From a project with beta.7 installed, use
`npm run test:turns --prefix node_modules/@trust-graduation/core`.

Two cases kill the worker after the synthetic provider records its effect,
then kill the recovery worker immediately before or after receipt persistence.
During a lookup outage the outcome stays unknown and the grant stays spent.
Once matching evidence returns, recovery completes with one provider call.
These are test checkpoints, not simulations of torn writes or disk failure.

The tests start a new Node process for each request, human-decision fixture,
and resume. At selected checkpoints the parent sends `SIGKILL` and waits for
the child and its IPC connection to close before starting the next process.
The pending request and the human decision therefore cannot survive only in a
live socket, promise, or in-memory object.

The provider is a separate on-disk synthetic message ledger. No email, purchase,
browser account, credentials, or paid service is used. The fixed test signing
key authenticates only fixture decisions and must never be used in production.

## Contract

`examples/turn-boundary/workflow.mjs` exposes `createTurnWorkflow`:

- `request({ requestId, policyId, action })` persists the exact action and returns
  `pending_approval` immediately. End the agent turn here. Keep `requestId`
  stable across transport retries; changed arguments or policy under the same
  identifier are rejected. Separate occurrences need separate IDs even when
  payload and time match. See [adapter identity checks](turn-workflow-conformance.md#execution-identity).
  Policy ID is included in the action's hashed constraints.
- `decide({ requestId, decision })` is called by the separate trusted approval
  host. The callback authenticates a decision bound to the request ID, policy,
  and action hash. An approval also carries an exact-action grant. A denial is
  persisted in `failed[]`. Repeated identical decisions are idempotent; an
  already-committed decision cannot be replaced.
- `resume(requestId)` reloads state in a new turn. An atomic persisted execution
  claim and the gate's atomic grant consumption precede provider I/O. A second
  consumer cannot call the provider again.
- `reconcile(requestId)` reads provider-owned evidence and a separately persisted
  receipt. Completion requires agreement on the action, grant, and result hash.
  Reconciliation may write a recovery receipt when the provider accepted the
  action but the original receipt was lost. It then reads that artifact back.
- `inspect(requestId)` exposes the current state and the durable `failed[]`
  history, including approval failures, denials, and unknown execution outcomes.

The injected `authenticateDecision` and `lookupProviderEvidence` functions are
trust boundaries. The latter must query application/provider-owned state for
the exact action, not ask the agent whether it succeeded. Its returned envelope
contains `actionHash`, `inputHash`, and `result`; the result hash must match the
persisted receipt. The reference provider returns the same result object that
its independent lookup exposes.

## What the tests establish

| Interruption or error | Required behavior |
| --- | --- |
| Death after pending request, before response delivery | Same request is recovered with the same binding; zero provider calls |
| Death after approval decision, before resume | New process resumes the persisted decision |
| Concurrent resumes and later replay | One provider call for the request |
| Death after provider acceptance, before receipt | Lookup recovers confirmation; no resend |
| Death after receipt write, before completion | Receipt is read and verified; no resend |
| Death before provider accepts | Explicit unknown outcome; reconciliation required; no blind retry |
| Human denial | Durable `failed[]` entry; zero provider calls |
| Forged approval, expiry, or grant-store failure | Persisted failure; zero provider calls |
| Agent/tool reports success without provider evidence | Unknown outcome, never completed |
| Receipt store fails or claims a write without saving it | Never completed until durable readback succeeds |
| Stored receipt disagrees with provider evidence | Verification failure; no resend |
| Arguments or policy change under an existing request ID | Conflict; no new request or effect |
| Stale lookup returns after a newer verified result | Cannot overwrite the newer completion |
| Original provider response fails after concurrent reconciliation | Cannot downgrade the verified completion or its confirmed receipt |
| Retry of a persisted decision after grant expiry | Same decision history; execution still fails on expiry |

## Persistence and limits

`file-store.mjs` is a reference for a private directory owned by one trusted
application on one machine. Requests, decisions, execution claims, and failure
history are immutable numbered revisions. Each revision is written and flushed
to a temporary file, then atomically published with a non-overwriting hard link.
Competing writers attempt the same next revision; one wins. A dead writer can
leave an ignored temporary file, not a visible partial record or a lock that
another executor must guess is stale. Grant consumption uses the same
non-overwriting publication mechanism. Receipts are separate files.

For the same action and grant, a confirmed receipt is monotonic: a late
unknown-outcome write cannot downgrade it. State failures also check the
execution revision so a delayed provider error cannot undo a newer completion.
Implement both rules when replacing the file store.

This example assumes a trusted local directory and a POSIX filesystem with
atomic hard links; it does not cover network filesystems, disk loss, malicious
filesystem writers, distributed consensus, production identity or revocation,
or retention/cleanup. Use a transactional database or equivalent durable store
for a distributed host, with atomic claim/consume semantics shared by all executors.

A crash between claiming execution and contacting the provider is inherently
ambiguous after restart. The example exposes `outcome_unknown` and
`reconciliationRequired: true`; it does not silently drop the request or assume
that a missing provider record proves the effect cannot appear later. A real
integration needs a provider-specific reconciliation policy or idempotency key
before any retry. The test proves at most one invocation through this workflow,
not global exactly-once effects. Separate request IDs are separate operations.

Nothing here registers an agent-callable approval tool or changes the public
MCP wrapper into an executor. The next integration step is to supply the actual
runtime's turn handling, trusted human-decision channel, and one provider's
confirmation lookup, then run the same interruption matrix there.
