**Target Keyword:** AI agent duplicate tool calls
**Secondary Keywords:** idempotent tool calls for LLM agents, prevent duplicate actions AI agent, retry LLM agent safely, idempotency key Python agent, agent timeout double charge fix
**Trend / Topic Angle:** AI agent reliability and workflow automation: timeouts and retries that re-run side effects
**Search Intent:** Problem-solving. Developers building tool-calling agents who see duplicate emails, invoices, or database writes after a timeout.
**Estimated Read Time:** 6 minutes

# How to Stop AI Agents From Running the Same Tool Twice (Idempotent Tool Calls in Python)

Your agent sent the invoice, the HTTP call timed out at 20 seconds, and your retry logic ran it again. The customer now has two invoices. This happens because most agent frameworks treat a timeout as "the action didn't happen," but for side-effecting tools, it often did. The fix is a per-step idempotency ledger that replays saved results instead of re-executing, so each logical tool call runs at most once no matter how many retries fire.

## Why Standard Retries Break AI Agents

Generic retry decorators (`tenacity`, `@retry`, or the SDK's built-in retries) assume a failed call is a no-op. Agent workflows break that assumption in three ways:

- **Timeouts are ambiguous.** The server may have processed the request and the response was lost. Retrying blindly creates a second side effect.
- **The model re-plans after errors.** When a tool fails, the LLM often calls it again with slightly different arguments. A hash of the arguments produces a new key, so the duplicate slips past deduplication.
- **Crashes mid-run lose state.** If the process dies after the API call but before you save the result, the next run has no record that the action already happened.

**Root cause:** the unit of idempotency is the *step* in the run (run ID + step number + tool name), not the arguments. Arguments can drift between retries, but the step identity does not.

## Step 1: Give Every Agent Run an ID and Step Counter

Create a `run_id` when a user task starts, and increment `step` on every tool call. Pass both into your tool executor.

```python
import uuid

class AgentRun:
    def __init__(self):
        self.run_id = str(uuid.uuid4())
        self.step = 0

    def next_step(self) -> int:
        self.step += 1
        return self.step

run = AgentRun()
```

## Step 2: Create a Durable Tool Ledger

Store each tool call's status and result. SQLite works for local ag