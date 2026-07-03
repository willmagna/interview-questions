# Interview Questions — Interview Prep Notes

This folder (formerly named `Stacks`) holds tech-interview prep material (Senior Full-Stack role) organized one file per stack (`javascript.md`, `nodejs.md`, `react.md`, `python.md`, ...). Files here are read by the user before/during interview prep, so completeness and scannability matter more than brevity.

`javascript.md` and `nodejs.md` were originally a single `javascript_node.md` file, split apart because JS-the-language and Node-the-runtime are different enough topics to study separately. When adding new JS/Node content, put pure language features (closures, `this`, prototypes, promises, classes, TypeScript, etc.) in `javascript.md`, and runtime/platform-specific content (event loop internals, streams, `fs`, `worker_threads`, Express/backend concerns) in `nodejs.md`. Each file cross-references the other in its intro line for anything that got assigned to the "wrong" side of a genuinely blurry line (e.g. CommonJS/ESM modules went to `javascript.md` since ESM is a language standard, while `Callbacks` went to `nodejs.md` since its examples center on `util.promisify` and Node's error-first convention).

## Format (required for every concept file)

Each concept is a numbered Q&A pair:

```
### N. Question text?

Answer paragraph(s). Use `code` for identifiers, **bold** sparingly for key terms.

```js
// code example if it clarifies the answer
```
```

- Question is an `###` heading (not bold text) — headings are visible in outline/TOC views and in a Markdown preview's minimap; bold text isn't.
- Leave a blank line between the `###` question and the answer — required for correct rendering.
- Group related questions under a `##` section header (e.g. `## Closures`, `## Promises & Async/Await`), separated by `---`.
- Number continuously across the whole file (don't restart per section). If you insert new questions, append at the end of the relevant section and continue the number sequence rather than renumbering everything.
- Every file starts with an **Index** section right after the title, linking to every `##` section using standard Markdown anchors: `[Label](#slug)`. Do **not** use Obsidian `[[#Heading]]` wikilinks — they only render as clickable inside the Obsidian app itself, not in VS Code preview or GitHub.
  - Slug rule (GitHub-style): lowercase, strip punctuation (`.`, `,`, `/`, `(`, `)`, `"`, `` ` ``, em dash), keep letters/digits/spaces/hyphens, then replace spaces with hyphens. `&` is stripped without being replaced by a hyphen, so it leaves a double hyphen (e.g. `Classes & OOP` → `#classes--oop`).

## Content policy — when asked to add Q&As from an external list (ChatGPT, etc.)

**Include everything, even if it overlaps conceptually with an existing question.** Do not silently drop items because "this is basically the same as #12" — a slightly redundant question costs the user nothing to skim past, but a missing one can cost them in the actual interview. If you genuinely find an exact duplicate (same question, same wording), skip only that one and say so; when in doubt, include it.

Past mistake to not repeat: an earlier pass filtered a 70-question pasted list down to ~40 by skipping anything conceptually adjacent to existing content. The user correctly called this out as lazy — the source of truth for interview prep should be exhaustive, not deduplicated for its own sake.

## Github repositories section

Every file has a `## Github repositories` section right after the Index (before the first content section), listing curated links to well-known public interview-question repos for that stack. Format: a `###` sub-heading per language/stack name, then a bare bullet list of URLs (no descriptions needed — the repo names are self-explanatory).

**Never invent or guess these URLs.** Verify each one actually exists (via `WebSearch`/`WebFetch`, or `gh api repos/<owner>/<repo>` via Bash) before adding it — a plausible-looking but fabricated GitHub URL is worse than no link at all. When picking repos, favor the same tier of source the user already uses: high-star, actively maintained, well-known authors/orgs (e.g. `sudheerj`, `greatfrontend`, `Devinterview-io`, `learning-zone`) over obscure one-off repos.

## File status

All files below fully follow the Q&A/`###`/Index format above, and all have a `Github repositories` section — use any of them as a structural template.

- `javascript.md` — split out of the original `javascript_node.md`. Retains its original question numbers (with gaps, e.g. `77–101, 119–137, 150–151`) rather than being renumbered — only the "Must-Know Questions Checklist" was renumbered (1–9) since checklist items aren't cross-referenced anywhere.
- `nodejs.md` — the other half of that split. Same deal: original question numbers preserved, checklist renumbered (1–11 as of the added `Streams` deep-dive section). Streams already had light coverage scattered across `Node.js Specifics` (Q50–51) and `Node.js Fundamentals` (Q140, 145, 152) — a dedicated `## Streams` section (Q181–198) was added *alongside* those rather than replacing them, going deeper (custom Readable/Writable/Transform streams, `pipeline()` vs chained `.pipe()` error handling, object mode, async iteration). This mirrors the existing pattern where `Multi-Threading in Node.js` and `Working with Files in Node.js` coexist as deep-dive sections alongside lighter earlier mentions of the same topics — prefer adding a focused new section over hunting down and merging/deleting every prior scattered mention.
- `react.md` — 101 numbered questions + an 18-item checklist.
- `python.md` — 105 numbered questions + a 15-item checklist.
- `system_design.md` — 103 numbered questions (architecture/trade-offs, not language syntax) + a 14-item checklist.

The original combined `javascript_node.md` was moved to the vault's `.trash` folder (not hard-deleted) when the split happened — recoverable from there if anything was lost in the split, though all content was carried over question-for-question.

If a new stack file is added later (e.g. `sql.md`, `system_design.md`), build it in this same format from the start rather than writing loose notes first and converting later — the conversion pass is pure overhead.

## Style notes

- Code examples should be runnable/realistic, not pseudocode, and should show actual output via inline `// comments` when the output isn't obvious.
- Prefer showing *why* something behaves a certain way (the trap, the gotcha) over just stating the rule — these are interview questions, and interviewers probe the reasoning.
- Don't add meta-commentary, changelogs, or "recently added" notes inside the content files themselves — that belongs in conversation, not in the study material.
