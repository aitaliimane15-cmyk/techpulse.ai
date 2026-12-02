**Target Keyword:** LLM context window management
**Secondary Keywords:** reduce LLM token usage python, summarize chat history for AI agent, truncate tool output LLM, AI agent memory compression, conversation history token limit
**Trend / Topic Angle:** Token bloat in long-running AI agents and cost control through rolling context compression
**Search Intent:** Problem-solving and implementation (developers debugging rising token costs and context overflow)
**Estimated Read Time:** 6 minutes

# How to Stop Token Bloat in Long-Running AI Agents: Rolling Context Compression in Python

Your agent works fine on turn 3. By turn 40, each request costs five times more, latency has doubled, and the model starts ignoring instructions buried under 30,000 tokens of old tool output. Most teams blame the model. The real cause is that they resend the entire conversation on every call. Naive history appending makes cost grow with every turn, and a single verbose tool result can push the important parts out of the context window. This guide shows how to keep the agent's working memory small, relevant, and cheap to send.

## Why Standard Approaches Fall Short

Most agent frameworks default to one of two strategies:

- **Append everything:** Every user message, assistant reply, and tool output is kept forever. Input tokens grow linear