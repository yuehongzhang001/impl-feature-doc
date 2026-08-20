---
name: impl-feature-doc
description: Document how a feature is actually implemented in the CURRENT repository as a diagram-led doc plus a real-device/manual test plan. Use when the user asks to "写实现文档"/"生成图表说明当前实现"/"整理测试用例"/"document what we built" for a feature, branch, or recent change set — i.e. explaining and testing shipped code here, not researching another codebase.
---

# Current implementation → diagram doc + device test plan

Produce `doc/<feature>.md` (or a new section in the existing doc for that
feature): a diagram-led explanation a human can read in five minutes, an
exhaustive code-level map an AI can maintain from, and a numbered manual /
on-device test plan a tester can execute without reading the code.

Describe **only what the code does today**. This skill documents, it does not
design: if you find a bug or a gap while reading, list it in §D, do not fix it
and do not describe the fixed behaviour as if it shipped.

## 0. Scope the question first

Get the feature name. If ambiguous, ask **one** clarifying question, no more.
Then decide and state the **boundary** in the doc:

- which layers are covered (protocol/service, storage, provider/state, UI);
- which entry points are in scope (a screen? a background service? both?);
- what is explicitly out of scope and why (already documented elsewhere,
  unchanged by this work, owned by another feature).

If the user points at a branch, PR, or "what I just did", derive the scope from
the diff (`git log --oneline main..HEAD`, `git diff main...HEAD --stat`) and say
so — then still document the *whole* feature as it now behaves, not just the
lines that changed, unless the user asks for a change-only doc.

## 1. Where to look, in this order

1. **Existing docs** — `doc/`, `docs/`, `documents/`, `README*`, `CLAUDE.md`,
   `AGENTS.md`. Link to them; never restate them. If a doc for this feature
   already exists, extend it with a new part rather than starting a new file.
2. **The diff**, when the work is recent — it names the real entry points.
3. **The code**, entry point → outward: screen/widget → provider/state →
   repository/service → storage & wire. Follow the actual call chain; do not
   summarise a layer you did not open.
4. **Tests** — existing unit/widget tests tell you which behaviours are already
   guarded, and therefore which ones the manual plan should *not* spend time on.

Where a CodeGraph index exists (`.codegraph/`), use `codegraph explore` /
`codegraph node` before grep.

The code wins over any doc, comment, or commit message that contradicts it.
Cite `lib/path/file.dart:line` on every non-obvious claim, and verify each
citation resolves before you finish.

**No absolute path may appear anywhere in the generated doc** — not in prose,
citations, mermaid labels, code blocks, or example commands. This includes
machine-specific roots (`/Users/…`, `/home/…`, `/storage/…`, `C:\…`), `~`
expansions of them, and build or checkout directories. Absolute paths are
machine-specific: they break for every other reader and leak the local layout.
Every path is relative to the repo root (`lib/services/foo.dart:41`,
`test/foo_test.dart`); when a root itself must be named, name it ("the project
root"), do not print it.

## 2. Write the doc

Snake_case filename matching the feature. English only. Four parts, split
explicitly.

### Part A — the essence (for humans)

Hard limits: **≤ 2 pages, diagram-led, 3–6 mermaid diagrams, prose only as
glue.** No file listings, no API tables, no history. Every sentence must carry
a fact the diagram cannot.

1. **One-line summary** — what the feature does, plus the single most
   surprising thing about how it does it (the constraint a newcomer gets
   wrong).
2. **Flow diagram** — `flowchart TD`, from the user action or event that starts
   it to the visible result. Label edges with the trigger, not with "then".
3. **Key-node diagrams** — one per decision point that actually carries risk:
   `stateDiagram-v2` for lifecycles, `sequenceDiagram` for ordering between
   layers or with a server, `flowchart` for branch/retry/fallback logic.
   Under each, at most 3 bullets: what decides, what happens on each branch,
   what breaks if you get it wrong.

Style: `<b>`/`<br/>`/`<code>` inside mermaid labels; `style X fill:#e0ecff,stroke:#36c`
to mark the entry point and `fill:#fff0d0,stroke:#e90` for the one node that
matters most. Keep labels short enough to render.

### Part B — implementation map (for AI)

Exhaustive; brevity is no longer a virtue. Cover, with citations:

- **Layer map** — each file/class in the chain, one line on its job, in call
  order. Name the provider/stream that carries state between layers.
- **Data & storage** — every field persisted, where, key/uniqueness, when
  written vs cleared, what survives app restart / re-login / reinstall.
- **Wire contract**, when the feature talks to a server — request/response
  shape with a real example each direction, and which fields the app actually
  reads.
- **Sequencing & concurrency** — what is awaited, what is fire-and-forget,
  ordering constraints, debounce/timeout/retry values, pagination limits.
- **Edge cases as coded** — offline, empty, permission denied, duplicate or
  out-of-order events, races on rapid navigation, backgrounding.
- **Deliberate quirks** — every workaround for a server bug, platform
  difference, or upstream limitation, with why it exists. Highest-value lines
  in the doc; call them out explicitly.

### Part C — on-device test plan (for humans)

A tester with two devices/accounts and no source access must be able to run
this. Order cases so setup is reused; put the highest-risk ones first.

Write each case as a compact block or table row with these fields:

| field | content |
|---|---|
| **ID** | `T1`, `T2`, … stable across doc revisions |
| **Covers** | the Part A node / Part B rule it exercises |
| **Preconditions** | accounts, roles, network state, prior app state |
| **Steps** | numbered, unambiguous, one action each |
| **Expected** | observable on screen or device — never "the provider updates" |
| **Fails if** | the concrete wrong behaviour this case is hunting |

Rules:

- **Every risk node in Part A gets at least one case.** Close the doc with a
  coverage table mapping diagram node → test IDs; an uncovered node is either a
  missing case or a node that did not deserve a diagram.
- **Cover the ugly paths, not just the happy one**: kill and relaunch the app,
  background/foreground, airplane mode on and off mid-flow, second device
  acting concurrently, rapid repeat taps, rotation, re-login, fresh install.
- **Platform splits** — mark cases that differ or only apply on Android or iOS.
- **Do not restate what automated tests already cover**; instead list those
  under "already covered by `test/...`" so nobody hand-runs them.
- Keep each case executable in a couple of minutes; split anything longer.

### Part D — known gaps & open questions

Bugs spotted while reading, behaviour that could not be verified statically,
decisions that look deliberate but are unexplained. Mark anything inferred
rather than read as `**Unverified:**` — never present a guess as fact.

## 3. Finish

- Verify every mermaid block parses (balanced quotes/brackets, no stray `|`).
- Verify every cited `file:line` exists and still points at the claimed code.
- Grep the finished doc for absolute paths (`/Users/`, `/home/`, `/storage/`,
  `~/`, drive letters) and rewrite any hit as a repo-relative path.
- Report to the user: doc path, the boundary you set, how many test cases and
  what they cover, and the open questions from §D.
- Do not add the doc to git or commit unless asked.
