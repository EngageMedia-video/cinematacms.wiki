# CinemataCMS engineering wiki

This wiki is a map. Every rule lives in the repository, and each page here links
to the file that owns it. When a page and the repository disagree, the
repository is correct.

## Start here

| You want to | Read |
|---|---|
| Set up a local environment | [`docs/setup/Developer-Onboarding.md`](https://github.com/EngageMedia-video/cinematacms/blob/main/docs/setup/Developer-Onboarding.md) |
| Open your first pull request | [`CONTRIBUTING.md`](https://github.com/EngageMedia-video/cinematacms/blob/main/CONTRIBUTING.md) |
| Write code that passes review | [`CODING_STANDARDS.md`](https://github.com/EngageMedia-video/cinematacms/blob/main/CODING_STANDARDS.md) |
| Work with a coding agent | [`docs/technical/agentic-workflow.md`](https://github.com/EngageMedia-video/cinematacms/blob/main/docs/technical/agentic-workflow.md) |
| Declare AI assistance and understand merge controls | [`docs/technical/engineering-standards-proposal.md`](https://github.com/EngageMedia-video/cinematacms/blob/main/docs/technical/engineering-standards-proposal.md) |
| Change frontend entry points or builds | [`docs/technical/FRONTEND_WORKFLOW.md`](https://github.com/EngageMedia-video/cinematacms/blob/main/docs/technical/FRONTEND_WORKFLOW.md) |
| Pick a color for a modern component | [`docs/modern-track-color-system.md`](https://github.com/EngageMedia-video/cinematacms/blob/main/docs/modern-track-color-system.md) |

The full documentation index is [`docs/index.md`](https://github.com/EngageMedia-video/cinematacms/blob/main/docs/index.md).

## Set up a contributor environment

- [macOS setup, manual](Setup-macOS-Manual)
- [macOS setup, Docker](Setup-macOS-Docker)
- [Makefile and uv usage](Makefile-and-uv-Usage)

The developer onboarding guide stays in the repository at
[`docs/setup/Developer-Onboarding.md`](https://github.com/EngageMedia-video/cinematacms/blob/main/docs/setup/Developer-Onboarding.md),
because it tracks the Makefile, the dependency files, and the service layout,
and coding agents read it from a checkout.

Server installation and site administration stay in the repository as well:
[Ubuntu 22.04 installation](https://github.com/EngageMedia-video/cinematacms/blob/main/docs/setup/ubuntu-22.04-setup.md),
[post-installation guide](https://github.com/EngageMedia-video/cinematacms/blob/main/docs/setup/Post-installation-guide.md),
and [creating a superuser](https://github.com/EngageMedia-video/cinematacms/blob/main/docs/setup/creating_superuser.md).
They describe operating a deployment, not contributing to it.

## Pages

- [Contributor Quickstart](Contributor-Quickstart)
- [Working with Coding Agents](Working-with-Coding-Agents)
- The contributor setup pages listed above

## What belongs in this wiki

Put orientation, navigation, and answers to recurring questions here. Put a
rule, a command, or a standard in the repository file that owns it, then link
to it. A rule copied into the wiki becomes a second source that nobody updates.
