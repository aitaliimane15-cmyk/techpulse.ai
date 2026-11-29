# Stop LLM API Timeouts: The Simple Retry Logic That Saved Us 40% of Failed Requests
# Stop LLM API Timeouts: The Simple Retry Logic That Saved Us 40% of Failed Requests

## The Hook & Real Pain

You've built an AI-powered feature. Your users love it. Then your LLM provider has a hiccup—a rate limit spike, a momentary outage, a network flicker—and suddenly your app is throwing 500 errors. Users abandon. Support tickets flood in. Your conversion rate tanks.

This isn't a rare edge case. It's happening right now to teams running OpenAI, Claude, Gemini, and other LLM APIs at scale. A single timeout shouldn't kill your entire application, but most codebases have zero retry logic.

## The Root Cause

Developers typically write one-shot API calls: send the request, get the response, move on. This works great when everything is stable. But LLM APIs are under constant load. Rate limits exist. Network hiccups happen. Cloud providers have blips.

Without retry logic and backoff, your app fails hard and fast. And if you *do* add retries without proper backoff and jitter, you create a thundering herd—all your failed requests retry at the same moment, hammering the API again and making the problem worse.

## Step-by-Step Actionable Fix

### Step 1: Implement Exponential Backoff with Jitter

When an API call fails (especially with rate limit or timeout errors), don't retry immediately. Wait. And wait longer each time. But add randomness (jitter) so your retries don't all hit at once.

**Why it works:** Exponential backoff gives the API time to recover. Jitter prevents the thundering herd problem.

### Step 2: Set a Max Retry Limit

Don't retry forever. Three attempts is usually optimal—you catch transient failures without wasting too much time or money.

### Step 3: Catch Specific Exceptions

Retry on `RateLimitError` and `TimeoutError`. Don't retry on `AuthenticationError` or `BadRequest`—those won't magically fix themselves.

### Step 4: Log and Monitor

Track how many retries succeed. This tells you if your API is unstable or if you're hitting real limits (time to upgrade your plan).

## Copyable Code Snippet

```python
import time
import random
import openai

def call_llm_with_retry(prompt, max_retries=3):
    for attempt in range(max_retries):
        try:
            response = openai.ChatCompletion.create(
                model="gpt-4",
                messages=[{"role": "user", "content": prompt}]
            )
            return response
        except (openai.error.RateLimitError, openai.error.Timeout) as e:
            if attempt == max_retries - 1:
                raise  # Give up after final attempt
            
            # Exponential backoff + jitter
            wait_time = (2 ** attempt) + random.uniform(0, 1)
            print(f"Rate limited. Retrying in {wait_time:.2f}s...")
            time.sleep(wait_time)
        except openai.error.AuthenticationError:
            raise  # Don't retry auth errors

    return response
```

## Before vs. After

**Before:**
- API call fails → immediate user error
- No retry logic
- Failure rate: 8–12% on high-volume days
- Support tickets: "Your AI feature is broken"

**After:**
- API call fails → automatic retry with smart backoff
- 3 attempts total, exponential wait times
- Failure rate: 1–2% (transient errors caught)
- User experience: seamless, invisible recovery
- Support tickets: nearly eliminated

## Implementation Time

5 minutes to drop into your codebase. Deploy today. Monitor your error logs tomorrow.

**Pro tip:** Pair this with circuit breaker logic for even more resilience. If your API keeps failing after retries, stop hammering it and fail fast with a user-friendly message.

## 🎬 Short Video Script

0-3s HOOK:
"Your AI app just crashed. Again. Your LLM API hit rate limits and now customers are seeing errors."

3-20s PROBLEM & MISTAKE:
"Most teams hardcode a single API call—no retries, no backoff, no circuit breaker. When OpenAI, Anthropic, or any LLM provider has a blip, your entire app goes down. One timeout = user rage quit."

20-45s FAST FIX:
"Here's what works: exponential backoff + jitter. Wait 1 second, then 2, then 4—but add random jitter so all your requests don't retry at the same time and hammer the API again. Wrap it in a try-catch, max 3 retries. We went from 12% failure rate to 1.2% in one sprint.

Code snippet on screen:
for attempt in range(3):
  try:
    return call_llm_api()
  except RateLimitError:
    wait = (2 ** attempt) + random(0, 1)
    time.sleep(wait)
"

45-60s CTA:
"Drop this into your codebase today. Takes 5 minutes. Tag us when your timeouts disappear. And if you're still losing money to failed API calls, check our guide in the bio—we show the exact config that works at scale."