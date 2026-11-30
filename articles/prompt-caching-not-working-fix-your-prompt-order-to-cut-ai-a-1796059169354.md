**Target Keyword:** prompt caching
**Secondary Keywords:** reduce LLM API costs, cache_control example, Anthropic prompt caching Python, cache hit rate, AI agent token optimization
**Trend / Topic Angle:** API cost and token optimization for AI agents
**Search Intent:** Informational with implementation intent (developers and creators who want lower LLM bills without switching models)
**Estimated Read Time:** 5 minutes

# Prompt Caching Not Working? Fix Your Prompt Order to Cut AI Agent API Costs

Your AI agent sends the same 4,000-token system prompt and tool list on every call, yet your bill shows full price every time. Prompt caching can cut the cost of that repeated prefix sharply, but only if the prefix is byte-for-byte identical across requests. One timestamp, one user ID, or one unsorted JSON dump at the top of the prompt makes the cache miss on every call. This guide shows how to restructure prompts so caching actually fires, and how to measure your cache hit rate.

## Why Standard Approaches Fall Short

Most developers enable caching by adding a flag and assume the savings follow. They don't, for three reasons:

1. **Caching is prefix-based.** The provider caches everything up to a breakpoint, in order: tools, then system, then messages. Any change earlier in the sequence invalidates everything after it.
2. **Dynamic data gets injected early.** Current time, user names, session IDs, and retrieved documents often land in the system prompt, which sits above the stable instructions.
3. **Serialization is unstable.** Tool definitions loaded from a dict or database may come back in a different order, and `json.dumps` without `sort_keys=True` can reorder keys across runs.

Each miss means you pay the full input price, plus a cache write premium, without any read benefit.

## Root Cause

Caching rewards repetition at the start of the prompt. Your agent is probably doing one of these:

- Putting `datetime.now()` or user metadata in the system prompt
- Rebuilding the tool list in a non-deterministic order
- Placing the cache breakpoint after content that changes every turn

The fix is to separate **static** content (cache it) from **dynamic** content (send it last, uncached).

## Step-by-Step Fix

### Step 1: Find the Anti-Pattern

This is the code that breaks the cache:

```python
from datetime import datetime

# BAD: timestamp and user ID change every request, so the prefix never matches
system = f"Current time: {datetime.now().isoformat()}\nUser: {user.id}\n{POLICIES}"
```

### Step 2: Move Dynamic Data to the End of the Prompt

Keep the system prompt constant. Pass per-request context in the user turn:

```python
import anthropic

client = anthropic.Anthropic()

STATIC_SYSTEM = """You are a support agent for Acme Cloud.
<policies>
... full policy text, tool usage rules, output format ...
</policies>"""

def build_user_turn(user_msg: str, user_id: str) -> dict:
    now = datetime.now().isoformat()
    return {
        "role": "user",
        "content": f"[context: time={now}, user_id={user_id}]\n{user_msg}",
    }