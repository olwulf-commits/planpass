# Changelog

## 1.1.1 — 2026-12-31

- **Small verifiable work packages, Wish & Do-Not-Touch List & no self-confirmation (`plugins/planpass` & `claude/plugins/planpass`, `1.1.1`):**
  - Added mandatory user **Wish & Do-Not-Touch List** (goals/sub-goals + explicit prohibitions/untouched areas from the user's original words) and active reminder to clarify missing goals/sub-goals before starting.
  - Added automatic splitting of large multi-part requests into small, sequential, individually verifiable work packages (finish-before-next) instead of pushing everything through at once or pushing the splitting back onto the user.
  - Strengthened Step 5, `/planpass-check`, and `planpass-reader` against rubber-stamping own work: every check must verify the real outcome item by item against the user's Wish & Do-Not-Touch List (any missing wish or touched taboo fails the goal check).
- **QuellPass branding, unified `https://quellpass.eu` URL, expanded keywords & 3-step reuse guide:** Unified homepage and overview links to `https://quellpass.eu`, added **QuellPass** tool-suite branding and 27 bilingual Claude keywords, kept original approved plugin icons byte-for-byte unchanged (`988,855` bytes), and added a plain 3-step reuse guide (EN & DE) for Cursor, Codex, Grok, and other AI tools.

## 1.1.0 — 2026-12-31

- **Antigravity plugin (`plugins/planpass`, `1.1.0`)**: Replaced legacy tool name `view_file` with `read_file` in `planpass-reader.md`, removed private external-tool references (`QuellPass`/`qp/*`) from `planpass` and `planpass-check` for full portability, and aligned side-plan storage wording across all skills. Verified in a blind cross-plugin test in Antigravity (9/9 seeded defects detected plus real hidden codebase findings).
- **Claude plugin (`claude/plugins/planpass`, `1.1.0`)**: Applied matching portability and side-plan wording updates to both Claude skills and verified `/planpass-check` live on `claude.ai` (goal check, 4 core questions with anchors, hidden assumptions, clean side findings, and approval gate before edits).

## 1.0.2 — 2026-12-31

- Completed a full 7-step TextPass revision (including separate question agent, structural pass, and fresh-reader comprehension check) and Humanizer-DE check on `README.de.md`, then translated `README.md` directly from the finalized German edition.
- Explicitly documented optional web search and optional local side-plan file writing in `plugin.json`, `.claude-plugin/marketplace.json`, `claude/plugins/planpass/README.md`, and both top-level READMEs.
- Expanded bilingual search keywords (German & English) and added `.gitignore` plus `plugins/planpass/README.md`.

## 1.0.1 — 2026-12-30

- Gaps found by the four-question check now have a consequence: the plan is corrected first, then only the affected questions are repeated once.
- Added a short path for small, clear tasks and narrowed the `planpass` trigger description accordingly.
- Both skills now carry the rules on credential files, confidential content in web searches, and treating reviewed content as material, not only the reader agent.
- `planpass-check` looks for the original request first and asks for it if it is missing.
- `planpass-reader` receives the original request, draft, and exact files, and its findings are verified before use.
- Aligned the English and German editions (reply language, publishing rule, side plan storage) and replaced a personal workflow note in the German edition with a general rule.
- Softened absolute wording about TextPass and the reader in the README files.

## 1.0.0 — 2026-12-30

- First public release of PlanPass for Claude (`Claude Code`, `Cowork`, `Claude apps`) and Google Antigravity.
- Added `/planpass` skill: gather available material and sources, uncover 3-5 critical hidden assumptions, clarify in fixed order (material, user, short web/source search, open risks), build a plain-language plan, and run the 4-question pre-flight check with side findings and standalone side plans.
- Added `/planpass-check` skill: lightweight 4-question check against the original for plans, texts, code, and everyday tasks, plus 3-5 critical hidden assumptions and side findings.
- Added optional read-only `planpass-reader` agent (`model: inherit`) and matching minimalist family icon.
- Added bilingual documentation (`README.md`, `README.de.md`) and privacy notices (`PRIVACY.md`, `PRIVACY.en.md`).
