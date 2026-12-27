# Eric Weng

I work on agentic AI products for enterprise workflows in Taiwan. Most of my time goes into product and solution design; I also build with coding agents to test ideas myself, mainly around context, memory, and evals.

## Open-source contributions

**[Orca](https://github.com/stablyai/orca)**: an open-source app for running a fleet of coding agents and bots on desktop, mobile, and remote machines.<br>
I work on multi-agent reliability: follow-ups that reach a finished worker with its context intact, bot status that a stale question can't block, and notifications that open the right bot. I also built Traditional Chinese dictation and closed gaps across the Traditional Chinese interface. [Merged PRs](https://github.com/stablyai/orca/pulls?q=is%3Apr+author%3Aericweichun+is%3Amerged)

**[CS329Z Learning Notes](https://github.com/bohr109/cs329z-learning-notes)**: an unofficial community study wiki for Stanford's CS 329Z, on building, testing, and debugging AI agents.<br>
I write field notes that test the course ideas against real document-AI and agent-memory work: when the reference answer is what needs fixing, why approving a memory correction doesn't verify it, and how redaction can hide the data extraction depends on. [Merged PRs](https://github.com/bohr109/cs329z-learning-notes/pulls?q=is%3Apr+author%3Aericweichun+is%3Amerged)

**[usage](https://github.com/aqua5230/usage)**: a macOS and Windows app that keeps Claude Code, Codex, and other coding-agent quotas on screen.<br>
Top contributor after the maintainer. I corrected the core Codex accounting, so forked sessions and reasoning tokens are no longer counted twice, and fixed refresh, energy-use, and crash-recovery problems. [Merged PRs](https://github.com/aqua5230/usage/pulls?q=is%3Apr+author%3Aericweichun+is%3Amerged)

## My projects

**[Zine-Composer-Skill](https://github.com/ericweichun/Zine-Composer-Skill)**: an agent skill that turns a set of photos into an editorial zine built around one idea.<br>
I designed the method and how it is evaluated: only the first valid output is scored, a negative control checks that effects don't fire when they shouldn't, and a pixel-level tool restores the original subject after the image model redraws it.

**[agentic-llm-wiki](https://github.com/ericweichun/agentic-llm-wiki)**: a template for a markdown knowledge base that agents maintain and people review.<br>
I designed the operating model: sources are captured once, every query ends with a decision on what to write back, and lint catches broken links and unconfirmed pages that have gone stale.

## How I work

I build with Codex and Claude Code. I care most about whether the numbers and the claims hold up.

[LinkedIn](https://www.linkedin.com/in/ericweichun)
