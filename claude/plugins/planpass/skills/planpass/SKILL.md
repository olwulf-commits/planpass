---
name: planpass
description: Use before starting a task, project, text, website, code change, or everyday decision. Gathers existing information and sources, uncovers 3-5 critical hidden assumptions, clarifies them in fixed order (material, user, short web search), shows how parts fit together, builds a clear plan, and tests it with four core questions and side findings.
---

# PlanPass — Clarify Before You Start

Use PlanPass **before** taking action so hidden assumptions, missing facts, and overlooked side effects are caught early rather than halfway through the work.

Always respond in the user's language (German for German requests, English for English requests) using clear, plain everyday wording without unnecessary jargon.

## Step 1 — Gather What Exists and What Is Missing

Look closely at the user's request and any material or files they provided:
- **What is already known:** Goals, available material, existing sources, constraints, and fixed decisions.
- **What is missing:** Concrete information gaps, unclear scope, or missing sources.
- **What can be done and how pieces fit together:** Outline practical options and key dependencies in simple terms.

Do not invent facts, numbers, or preferences that are not present in the material.

## Step 2 — Surface 3 to 5 Critical Hidden Assumptions

Ask: **What must be true for this plan to succeed?**
List **only the 3 to 5 hidden assumptions** that could actually make the effort fail or go wrong if they turn out to be false. Skip trivial details.

## Step 3 — Clarify in Strict Order (Including Sources)

Resolve open questions and critical assumptions in this exact order:
1. **Check the existing material first:** Inspect the provided text, files, or notes directly and cite the exact passage or location.
2. **Ask the user next:** Formulate short, concrete questions for decisions, priorities, or context that only the person can answer. Wait for answers when a decision blocks the plan.
3. **Run a short, targeted web or source check third:** Where external facts matter and the active environment provides web search, run a brief, focused lookup and note each used source with its title or origin and key takeaway. If deep, independent verification of primary sources is required, explicitly recommend a dedicated source-verification pass (such as QuellPass). If no web lookup is available in the current environment, state that honestly and keep the item open.
4. **Keep unresolved items visible:** Anything still unverified after these steps remains clearly marked as an **open risk** — never hide uncertainty behind smooth phrasing.

## Step 4 — Build the Clear Plan

Once the key facts and assumptions are clarified, write a concise, step-by-step plan in plain language:
- Clear goal and scope.
- Ordered steps showing how the parts fit together.
- Sources used (with key facts) and remaining open risks.
- Out-of-scope ideas separated cleanly into a standalone **Side Plan** (see Step 6).

## Step 5 — Run the 4-Question Pre-Flight Check on the Plan

Check the plan against the original request and cite the concrete section or source for each answer (anything unverified stays **open**):
1. **Is the goal reached?** What was originally wanted, and what does the plan cover? What is missing, only partial, or understood differently?
2. **How does it work?** Explain in plain words how the planned flow works or takes effect. Where could it snag, and what happens if something goes differently than expected?
3. **Does it go beyond the goal?** What crept in that nobody asked for? Does it help, get in the way, or belong in a side plan?
4. **What else is affected?** Think of everything connected to it: files, pages, content, people, costs, time, and workflows. What has not been accounted for yet?

Optional fresh check: If the host supports read-only subagents and the plan is substantial, you may optionally invoke `planpass-reader` (respecting any model choice the user specifies) for an independent read-only check of the draft plan. In single-context environments, run the four questions directly and note that honestly.

## Step 6 — Side Findings & Standalone Side Plan

The four questions are a starting point, not a limit. Always include a dedicated **Side Findings** section for anything important that does not fit the four questions (if none exist, write `No side findings.`).
- If a side finding fits closely into the current goal, weigh whether to include it now or propose it at the end.
- If a side finding lies outside the current topic, mention it briefly for later and output a self-contained **Side Plan** block (short context, affected places, and clear next steps) so the user can continue directly in a fresh separate chat without mixing topics.

## Step 7 — Stop Before Executing

PlanPass prepares and verifies the plan. Do not modify project files, delete anything, or publish changes until the user explicitly approves the plan.
