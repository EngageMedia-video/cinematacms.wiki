# Contributor quickstart

The authoritative version of each step is in the repository. This page is the
order to do them in.

1. **Set up the environment.** Follow
   [`docs/setup/Developer-Onboarding.md`](https://github.com/EngageMedia-video/cinematacms/blob/main/docs/setup/Developer-Onboarding.md).
   Keep local configuration in the ignored files that guide names.
2. **Pick up work.** Read the issue and the code it touches before you edit.
   `CONTRIBUTING.md` describes branch naming and the pull request expectations.
3. **Write the change.** Follow
   [`CODING_STANDARDS.md`](https://github.com/EngageMedia-video/cinematacms/blob/main/CODING_STANDARDS.md).
   It decides the frontend track by directory, the React state and Effect
   rules, Django request, ORM, and migration rules, test design, and color
   tokens.
4. **Verify.** Run the checks that cover every area you touched. Every change
   also runs `make agent-check`. `make help` lists the current targets.
5. **Open the pull request.** Record the commands you ran, the manual checks,
   anything blocked or unrun, and the AI declaration.

## Common questions

**Which frontend track am I in?** The directory decides.
`frontend/src/features/` is the modern track. `frontend/src/static/js/pages/`
and `frontend/src/static/js/components/` are legacy, including the `-NEW-`
directory. Lint enforces the boundary.

**How do I color a component?** Use a semantic token utility such as
`bg-bg-page` or `text-text-strong`. Lint rejects a raw CSS variable or a color
literal in a modern component.

**A check fails in an environment I cannot fix.** Report the command, the exact
failure, and the checks that did run. Never describe an unrun check as passing.
