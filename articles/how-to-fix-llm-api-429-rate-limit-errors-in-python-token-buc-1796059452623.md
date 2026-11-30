**Target Keyword:** LLM API rate limit 429 fix
**Secondary Keywords:** exponential backoff with jitter python, retry-after header llm api, token bucket rate limiter python, batch llm requests without 429 errors, async llm api concurrency limit
**Trend / Topic Angle:** Reliability and API cost/throughput for production AI pipelines. Prevents retry storms and wasted spend during batch jobs and agent loops.
**Search Intent:** Problem-solving / troubleshooting (developer searching an error message and needing a working fix)
**Estimated Read Time:** 6 minutes

# How to Fix LLM API 429 Rate Limit Errors in Python: Token Bucket, Retry-After, and Jitter

Your batch job runs for 4 minutes, then every request starts failing with `429 Too Many Requests`. You add a `try/except` with `time.sleep(1)`, and the job still crashes or burns through your budget. The fix is not more retries. You need to control how fast you send requests, respect what the provider tells you, and spread retries out so they don't all hit the API at the same moment. This guide gives you a copy-paste setup for async Python that handles LLM API rate limits reliably.

### Why Naive Retries Make 429 Errors Worse

Most 429 fixes online stop at "wrap it in a retry loop." That breaks down for three reasons:

- **Providers limit on two axes.** Requests per minute (RPM) and tokens per minute (TPM) are enforced separately. You can hit TPM with only a few dozen requests if the prompts are large.
- **Fixed sleeps synchron