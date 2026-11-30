Target Keyword: fix LLM JSON output errors python
Secondary Keywords: LLM structured output python, validate LLM JSON response pydantic, LLM returns invalid JSON, retry LLM with validation error
Trend / Topic Angle: Reliability and output validation for LLM-powered pipelines
Search Intent: Problem-solving (developer debugging a broken production pipeline, seeking a working code fix)
Estimated Read Time: 6 minutes

# How to Fix LLM JSON Output Errors in Python with Pydantic Validation and Auto-Retry

Your LLM call worked in testing, then production started crashing with `json.decoder.JSONDecodeError` or a `KeyError` on a field that was there yesterday. The model returned a friendly sentence before the JSON, wrapped the object in a markdown fence, or quietly changed `priority: 3` to `priority: "high"`. Every failure wastes tokens, adds latency, and breaks the downstream code that expected clean data. Prompt tweaks help for a week, then the next edge case appears. This guide shows how to fix LLM JSON output errors in Python with a schema-validated parser that feeds errors back to the model and retries automatically.

## Why Standard Approaches Fall Short

Most code does one of two things:

- **Calls `json.loads()` on raw text.** Any preamble, code fence, trailing comma, or truncated response crashes the parser.
- **Asks nicely in the prompt.** "Return only JSON" is a request, not a guarantee. Models follow it most of the time, which means your pipeline fails a few percent of the time at random.

### Root Causes

1. **Format drift:** The model adds prose like "Here is the result:" or wraps output in ```` ```json ```` fences.
2. **Type drift:** The schema says `int`, the model returns `"3"` or `"high"`.
3. **Truncation:** `max_tokens` is too low, so the JSON ends mid-object. The response finishes with `finish_reason == "length"`, which most code never checks.
4. **No feedback loop:** When validation fails, the error is logged and discarded. The model never learns what went wrong.

The fix addresses all four: extract the JSON