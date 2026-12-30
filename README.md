> [!NOTE]
> **Language / Sprache:** Looking for the German version? Read **[README.de.md](README.de.md)** (Deutsche Fassung).

# PlanPass — Clarify Before You Start

Many projects do not stall during execution, they stall right at the start. A piece of information is missing, a hidden assumption breaks down in practice, or halfway through it turns out that two parts do not fit together. When working with AI, you often notice this only after entire drafts, texts, or files have already been written.

PlanPass steps in right before that happens. Before anything gets built or rewritten, you and the AI gather what is already there, what is missing, which questions need answers, and how the parts connect. It works for texts, websites, and code just as well as for everyday decisions. Small, clear tasks stay small: goal, riskiest assumption, next step.

## Two Tools in One Package

The plugin bundles two lightweight workflows you can trigger directly in chat — either by command (`/planpass` or `/planpass-check`) or simply in plain language.

### Before You Start with `/planpass`

Usually you begin with an idea, a task, or scattered notes. PlanPass organizes the effort in four clear steps before any real work begins:

1. Gather what exists: What information, files, and sources are already on hand, what is missing, and what practical options exist?
2. Surface critical hidden assumptions: What must be true for the plan to succeed? Instead of endless checklists, PlanPass lists only the 3 to 5 hidden assumptions on which the whole effort could actually fail, or fewer if there are fewer.
3. Clarify in strict order: First, the AI checks the existing material itself. Second, it asks you concrete questions that only a person can decide. Third, it runs a brief, targeted lookup on the web or in sources — using your host AI platform's built-in search (if no web search is available, the point stays visibly open). Anything still unresolved stays marked as an open risk rather than being smoothed over.
4. Build and pre-check the plan: Only on that clarified foundation does the plain-language plan take shape. PlanPass then checks its own draft against the four core questions below and corrects gaps before showing you the result. As a built-in workflow rule, nothing is executed or changed until you give an explicit go-ahead.

### On Any Draft with `/planpass-check`

When you already have a plan, text, draft, piece of code, or decision in front of you, `/planpass-check` compares the result directly against your original request and names the exact passage or location for every answer:

1. Is the goal reached? What was originally wanted, what is actually there now, what is missing, or what was understood differently?
2. How does it work? Explained in simple words: how does the result work or take effect, where does it snag, and what happens if something goes differently than expected?
3. Does it go beyond the goal? What crept in that nobody asked for — does it help, get in the way, or belong in a side plan?
4. What else is affected? Files, pages, content, people, costs, time, and workflows — what has not been accounted for yet?

This quick check also tests the 3 to 5 critical hidden assumptions in the same clarification order and lists important observations outside the four questions under Side Findings. Out-of-scope ideas do not clutter the main plan; they go into a self-contained Side Plan block (short context, concrete references, and clear next steps) that you can drop straight into a fresh chat or save in your local planning folder.

Optionally, the package includes a strictly read-only `planpass-reader` agent. When your AI host supports separate subagents and you want an extra pair of eyes on a plan or draft, it reviews the material without write access. By default it inherits your active model and always respects a specific model choice you request.

## Part of an Open Tool Family

All four open-source tools by Olaf Wulf cover a distinct stage of the workflow:

- PlanPass (this repository) clarifies work before you start and offers a fast 4-question check for any draft.
- [QuellPass](https://github.com/olwulf-commits/quellpass) steps in whenever hard facts, figures, or studies need deep, independent verification against primary sources with an evidence ledger.
- [TextPass](https://github.com/olwulf-commits/textpass) edits German texts in seven structured steps for clarity and rhythm and checks them for generic AI phrasing.
- [Cross-Checking](https://github.com/olwulf-commits/cross-checking) takes over when a larger deliverable (such as a website, codebase, or major plan) needs independent multi-track review with two or four parallel tracks.

## Platforms and Getting Started

The repository ships two packages covering the same core workflow — both containing `/planpass`, `/planpass-check`, and the optional read-only `planpass-reader`:

- For Claude Code, Cowork, and the Claude apps, the ready-to-use plugin lives in `claude/plugins/planpass/` together with `.claude-plugin/marketplace.json`. The instructions are written in English and automatically reply in the user's language (German or English). An official Claude directory listing will only be claimed after confirmed approval.
- For Google Antigravity, the German edition lives in `plugins/planpass/` (mirrored to `~/.gemini/config/plugins/planpass/`).

The skill files can also be loaded directly in other AI tools. To try it out, start with a plain sentence such as: "Clarify my plan with PlanPass before we begin."

## Privacy and License

PlanPass operates no servers, databases, or tracking; any optional web search in step 3 runs strictly through your host AI platform. Full details are available in [PRIVACY.en.md](PRIVACY.en.md) and on [olwulf-commits.github.io](https://olwulf-commits.github.io/). This repository is released under the MIT License ([LICENSE](LICENSE)).
