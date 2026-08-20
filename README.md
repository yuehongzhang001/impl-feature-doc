# impl-feature-doc

A [Claude Code](https://claude.com/claude-code) skill for documenting how a
feature is implemented in the **current** repository, and for deriving the
manual / on-device test plan that verifies it.

Companion to `legacy-feature-doc` (which researches another codebase before a
port); this one describes shipped code here, using the same principles: a
diagram-led essence a human reads in five minutes, an exhaustive code map an AI
can maintain from, then numbered test cases a tester can run without source
access, plus a coverage table tying each case back to a diagram node.

## Install

```bash
git clone <this repo> ~/.claude/skills/impl-feature-doc   # user-wide
# or .claude/skills/impl-feature-doc for a single project
```

Invoke with `/impl-feature-doc <feature>`, or just ask — it triggers on
"写实现文档" / "生成图表说明当前实现" / "整理测试用例" / "document what we built".

## Assumptions

- Output goes to `doc/<feature>.md` in the current project (edit `SKILL.md` if
  your docs live elsewhere).
- Otherwise repo-agnostic: no hardcoded project paths, and the generated doc
  never contains absolute paths — every citation is repo-relative.
