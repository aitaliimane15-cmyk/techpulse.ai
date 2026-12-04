**Target Keyword:** openai batch api python
**Secondary Keywords:** reduce llm api cost python, batch llm requests jsonl, openai batch api 50% cheaper, bulk llm processing python
**Trend / Topic Angle:** API cost optimization. Routing non-urgent LLM workloads to asynchronous batch processing instead of paying for real-time calls.
**Search Intent:** Informational with implementation intent. Developers want to cut LLM spend on bulk jobs and need working code.
**Estimated Read Time:** 6 minutes

# How to Cut LLM API Costs by ~50% with the OpenAI Batch API in Python

Your nightly job is summarizing 40,000 support tickets. You fire off 40,000 real-time `chat.completions` calls, hit 429s, add retry logic, and still pay full price for work that didn't need an answer in seconds. Most bulk LLM workloads, including evals, tagging, enrichment, and backfills, don't need a real-time response. Paying real-time prices and rate-limit headaches for them is pure waste. The OpenAI Batch API processes the same requests asynchronously within a completion window at a lower price, and it skips most of the concurrency problems that come with synchronous loops.

## Why Real-Time Loops Waste Money on Bulk Work

Looping over items with synchronous calls causes three problems:

- **Full price per token:** Batch pricing is roughly 50% lower for the same model.
- **Rate-limit churn:** Thousands of parallel requests trigger 429s, which means retry code, backoff, and wasted time.
- **Fragile runs:** One crashed process can leave half your results missing and force you to restart from scratch.

The root cause is architectural. You're using a latency-optimized channel for throughput work. Batch jobs fix this by accepting the whole workload in one file and returning results when they finish.

## When to Use Batch vs. Real-Time

| Workload | Use Batch? | Reason |
|---|---|---|
| User chat, live copilots | No | Needs a fast response |
| Nightly tagging or enrichment | Yes | Async is fine, and the savings add up |
| Dataset labeling and evals | Yes | Large volume, no interactivity |
| Backfills and reindexing summaries | Yes | One-time bulk job |
| Agent tool loops | No | Each step depends on the previous output |

## Step-by-Step Fix

### Step 1: Build a JSONL input file

Each line is one independent request. The `custom_id` is how you match results back to inputs, so make it deterministic and unique.

```python
import json

def build_batch_file(items, model="gpt-4o-mini", path="batch_input.jsonl"):
    with open(path, "w", encoding="utf-8") as f:
        for i, text in enumerate(items):
            line = {
                "custom_id": f"ticket-{i}",
                "method": "POST",
                "url": "/v1/chat/completions",
                "body": {
                    "model": model,
                    "messages": [
                        {"role": "system", "content": "Summarize the ticket in one sentence."},
                        {"role": "user", "content": text},
                    ],
                    "max_tokens": 120,
                },
            }
            f.write(json.dumps(line) + "\n")
    return path
```

> Use a stable ID derived from your data (such as a database primary key), not the loop index, when you can. It makes retries and joins much safer.

### Step 2: Upload the file and create the batch

```python
from openai import OpenAI

client = Open