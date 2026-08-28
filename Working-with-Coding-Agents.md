# Working with coding agents

CinemataCMS gives every agent the same task lifecycle and the same verification
baseline. The canonical description is
[`docs/technical/agentic-workflow.md`](https://github.com/EngageMedia-video/cinematacms/blob/main/docs/technical/agentic-workflow.md).

## How the repository instructs an agent

`AGENTS.md` is the entry point. Codex and GitHub Copilot read it directly, and
`CLAUDE.md` imports it for Claude Code. Shared skills live in `.agents/skills/`;
`.claude/skills` points at the same directory.

## What you still decide

An agent proceeds while the work stays inside the accepted scope. You decide
anything that changes public behavior, the data model, a security boundary,
delivery scope, or an external system. A request to implement code is not
permission to commit, push, open a pull request, or merge one.

## Reviewing agent-assisted work

Check the diff against the requirement and the coding standards, not against the
agent's summary. Confirm that the reported checks actually ran. Every commit
that contains agent-produced content carries an `Assisted-by:` trailer, and the
pull request carries exactly one AI declaration.

## If you keep personal skills

Several repository skills use a common name, such as `code-review` or `tdd`. If
your personal skill directory has the same name, your agent may select yours.
The repository rules still load through `AGENTS.md`. Invoke the repository file
from `.agents/skills/` when you want the repository version, and follow
`AGENTS.md` wherever the two disagree.
