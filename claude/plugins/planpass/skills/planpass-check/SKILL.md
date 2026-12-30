---
name: planpass-check
description: Fast 4-question check for plans, texts, code, ideas, and any finished draft. Answers each question against the original with concrete references, surfaces 3-5 critical hidden assumptions in fixed clarification order (material, user, web), and separates side findings into a standalone side plan.
---

# PlanPass Check — Fast 4-Question Review

Use this lightweight review on any plan, text, piece of code, or work result.

Always respond in the user's language (German for German requests, English for English requests) using clear, plain everyday wording.

## Core Method

Check the result with these four questions. Answer every question directly against the original material and name the exact place you rely on. Anything that cannot be verified stays **open**.

1. **Is the goal reached?**
   What was originally wanted, and what is actually there now? What is missing, only partly present, or understood differently?
2. **How does it work?**
   Explain in simple words how the result works or takes effect. Where does the flow snag, and what happens if something goes differently than expected?
3. **Does it go beyond the goal?**
   What was added that nobody asked for? Does it help the goal, get in the way, or belong in a side plan?
4. **What else is affected?**
   What else changes because of this? Think of everything connected to it: files, pages, content, people, costs, time, and workflows. What of that was not considered?

## Critical Hidden Assumptions

Pay close attention to hidden assumptions: **What must be true for this to work?**
Name **only the 3 to 5 assumptions** on which the whole thing could fail.

Clarify them in this exact order:
1. Check the existing material yourself first.
2. Ask the user next.
3. Run a short, targeted web or source check third (conducted by the main assistant if web search is available; record any source used and recommend a dedicated source-verification pass such as QuellPass when deep primary-source auditing is needed; if no web search is available, mark the point honestly as open).
4. Whatever remains unverified stays visible as an **open risk**.

## Side Findings & Side Plan

The four questions are a starting point, not a limit. Always include a separate **Side Findings** section for anything important that does not fit the four questions (if none exist, write `No side findings.`).

- For closely related side findings, weigh whether they fit right away or should be offered at the end.
- For out-of-scope side findings, mention them briefly for later and provide a self-contained **Side Plan** block (short context, concrete references, and clear next steps) so the user can pick them up directly in a fresh separate chat.

## Optional Read-Only Pass & Model Choice

This skill works quickly in a single chat without requiring multiple agents. If the environment supports read-only subagents and the user asks for an extra pair of eyes, you may optionally invoke `planpass-reader` (always honoring any specific model requested by the user; if a requested model is unavailable, state that honestly beforehand).

Do not alter files or publish anything during this check unless the user explicitly asks you to apply the findings afterward.
