> [!NOTE]
> **Language / Sprache:** Looking for the German version? Read **[README.de.md](README.de.md)** (Deutsche Fassung) | **[QuellPass Tool Suite](https://olwulf-commits.github.io/)**

# PlanPass — Clarify Before You Start (QuellPass Tool Suite · v1.1.3)

Many projects do not stall during execution, they stall right at the first step. A piece of information is missing, a hidden assumption breaks down in everyday use, or halfway through it turns out that two parts do not fit together. When working with AI, you often notice this only after entire drafts, texts, or files are already sitting on the table.

PlanPass steps in right before that happens. Before the AI starts writing or rebuilding, you gather together what is already on hand, what is still missing, which questions are open, and how the parts connect. That helps with project planning, websites, texts, and code just as much as with ordinary everyday decisions.

## Two Workflows for Preparation and Review

You launch PlanPass directly in chat — either with a command (`/planpass` or `/planpass-check`) or simply in plain language.

### Before You Start with `/planpass`

Most efforts begin with nothing more than an idea, a task, or scattered notes. For small, clear single-step tasks, PlanPass keeps the path deliberately short: it states the goal, the riskiest assumption, and the next step in a few lines and waits for your go-ahead.

For larger efforts with several steps or open questions, `/planpass` works through 7 clear steps in order (from gathering & clarifying goals to splitting into packages, pre-flight checking, side findings, and stopping before execution):

1. **Gather what exists & clarify goals/taboos first (Step 1):** What information, files, and sources are already available, what is still missing, and what exactly did the user ask for — and explicitly forbid? If a larger effort still lacks clear goals, sub-goals, or taboos, PlanPass clarifies them upfront with short concrete questions before moving on.
2. **Surface 3–5 hidden assumptions (Step 2):** What must be true for the plan to hold? Instead of endless checklists, PlanPass lists only the three to five critical hidden assumptions on which the effort could fail — or fewer when fewer apply.
3. **Clarify in strict order (Step 3):** First, the AI checks the existing material itself. Second, it asks you concrete questions about decisions only a human can make. Third, it runs a brief, targeted lookup via your AI platform's search feature if external facts are needed. Anything still unclear stays visible as an open risk.
4. **Build the plan in small packages, run the 4-question check, separate side findings & wait for approval (Steps 4–7):** On that clarified foundation, larger multi-part requests are automatically divided into small, sequential work packages (finish and verify one package before touching the next). PlanPass checks every item directly against your original Wish & Do-Not-Touch List (never rubber-stamping its own work), puts out-of-scope ideas into a separate side plan, starts the reply with a compact status table at the very top, and executes nothing until your explicit go-ahead.

Out-of-scope ideas do not go into the main plan; they move into a separate side plan. As a fixed workflow rule inside the skill, nothing is executed until you give an explicit go-ahead.

### On Any Draft with `/planpass-check`

When you already have a plan, text, draft, piece of code, or decision in front of you, `/planpass-check` reviews the real result item by item against a short **Wish & Do-Not-Touch List** taken straight from your original request — never merely rubber-stamping what the AI itself chose to do. If that request is missing from the chat, the skill first looks for it in the conversation and material or asks you directly.

This 4-question check answers each core question against the original with a concrete reference; anything unverified stays open:

1. Is the goal reached? This lead question comes first. What was originally wanted, what is actually there now, what is missing, or what was understood differently?
2. How does it work? Explained in simple words: how does the result work or take effect, where does the flow snag, and what happens if something goes differently than expected?
3. Does it go beyond the goal? What crept in that nobody asked for — does it help the goal, get in the way, or belong in a side plan?
4. What else is affected? Files, pages, content, people, costs, time, and workflows — what has not been accounted for yet?

The reply opens right at line 1 with a compact status table (`[STOP] NOT MET`, `[CHECK] PARTIALLY MET / OPEN`, or `[OK] MET`, without emojis or HTML) followed by four concise blocks and concrete fix suggestions without changing anything on its own. Here too, the AI checks up to five critical hidden assumptions in the same clarification order and lists important observations outside the four questions separately under Side Findings.

Closely related side findings stay right in the report so you can adopt them immediately or at the end. Out-of-scope side findings, in both workflows, go into a standalone side plan: a compact block with short context, concrete references, and clear next steps that you can drop straight into a fresh chat.

### Optional Reader `planpass-reader`

The plugin also bundles a strictly read-only reader, `planpass-reader`. It has no slash command of its own; when your AI environment supports separate subagents, simply ask in chat for that second look (for example, "have planpass-reader review this"). It checks your plan or draft against your request with no write permissions and no web access, inherits your active model by default, and also uses any specific model you ask for.

## What PlanPass Reads, Searches, and Writes

- Reading: Both workflows read only the material and files you provide; credentials, private keys, and secret folders remain off-limits.
- Optional web search: In step 3, the AI may run a brief search via your AI platform's search feature when external facts are needed — never sending confidential content.
- Optional writing: During the planning and review phase, PlanPass does not modify or delete project files on its own. The AI writes a local file during this phase only if you explicitly ask to save a side plan at a location you choose or approve applying suggested fixes after `/planpass-check`; actual execution starts only after your go-ahead.

## Four Tools for Different Stages (QuellPass Tool Suite)

PlanPass belongs to the freely available open-source **QuellPass** tool suite by Olaf Wulf ([https://olwulf-commits.github.io/](https://olwulf-commits.github.io/)), in which each tool handles a distinct stage of the workflow:

- PlanPass (this repository) clarifies work before you start and offers a fast 4-question check for any draft.
- [QuellPass](https://github.com/olwulf-commits/quellpass) takes over whenever hard facts, figures, or studies need deep, independent verification against primary sources with an evidence ledger.
- [TextPass](https://github.com/olwulf-commits/textpass) edits German texts in seven structured steps for clarity and readability and checks them for generic AI phrasing.
- [Cross-Checking](https://github.com/olwulf-commits/cross-checking) comes in when a larger deliverable such as a website, codebase, or major plan should be reviewed not just by a single reader, but independently across two or four separate review tracks.

## Platforms and Getting Started

The repository ships two ready-to-use platform editions covering the same core workflow (both with `/planpass`, `/planpass-check`, and `planpass-reader`):

- Claude Code, Cowork, and Claude apps: The complete plugin lives in `claude/plugins/planpass/` with the catalog file `.claude-plugin/marketplace.json`. Its instructions are written in English for the international directory, while the plugin automatically replies in your language. Once approved in the official Claude plugin directory, it can be added there in one click; until then, you can add this repository directly as a custom plugin source in Claude Code.
- Google Antigravity: The German edition lives in `plugins/planpass/` (for local use under `~/.gemini/config/plugins/planpass/`) and likewise replies in the language of your request.

### Use in other AI tools in 3 simple steps (Cursor, Codex, Grok & more)

This repository focuses on clean packages for **Google Antigravity** and **Claude**. Because all instructions are plain Markdown files, anyone can reuse PlanPass in other AI tools in three quick steps:

1. **Grab the plain text files:** Download this repository and open `plugins/planpass/skills/` (German) or `claude/plugins/planpass/skills/` (English) — both `/planpass` and `/planpass-check` live in plain `SKILL.md` files without external dependencies.
2. **Add them as rules or custom prompts:** Copy the chosen `SKILL.md` (and optionally `agents/planpass-reader.md` if your tool supports subagents) as project rules, custom instructions, or prompts into your AI tool (for example Cursor, OpenAI Codex, or Grok).
3. **Keep the approval stop intact and run:** Start your prompt with your goal and material and let PlanPass walk through the wish/do-not-touch list, hidden assumptions, and small packages before anything is changed.

Once PlanPass is set up, a plain sentence in chat is enough to try it out — for example: "Clarify my plan with PlanPass before we begin."

## Privacy and License

PlanPass runs without its own servers, database, or tracking. Any optional web search in step 3 uses your host AI platform exclusively. Full details are available in [PRIVACY.en.md](PRIVACY.en.md) and at [https://olwulf-commits.github.io/datenschutz.html](https://olwulf-commits.github.io/datenschutz.html). The entire repository is released under the MIT License ([LICENSE](LICENSE)).
