# Going into the Aether

This is the GitHub home of AetherOS, [Chris Atwood](https://github.com/csatwood)'s personal system for working with AI agents.

AetherOS is not a product or a framework. It is the setup one person uses every day: shared instructions, reusable skills and small tools that let coding agents such as Claude Code, Codex and Kiro follow the same rules.

## What it is used for

- **Shared instructions and skills.** One reviewed set for planning, coding, debugging, research and writing.
- **Daily and weekly routines.** Scheduled agents prepare a morning brief, an evening wrap and a weekly review.
- **Guardrails.** Checks on which account an agent uses, hooks that help keep secrets out of output, and human approval before a change merges.
- **Tools and automation.** Small services and scripts that fill a specific gap.

The core of AetherOS is private because it is tied to personal machines and data. Tools that can stand on their own are public.

## Public repositories

| Repository | What it is | Good to know |
| --- | --- | --- |
| [rss-bridges](https://github.com/Going-into-the-Aether/rss-bridges) | Cloudflare Workers that build full-article RSS feeds for sites whose own feeds are incomplete or unreliable. | It serves live feeds for [Tidings.org](https://feeds.atwood.fyi/tidings) and [The Christadelphian](https://feeds.atwood.fyi/the-christadelphian). You can subscribe in any RSS reader. |
| [kiro-session-tools](https://github.com/Going-into-the-Aether/kiro-session-tools) | Python tools for Kiro CLI that label, find and resume sessions from a terminal picker. They can also re-index sessions after a project folder moves. | Verified with Kiro CLI 2.25.0, not yet with 3.x. MIT license. This is a personal project, not an official Kiro tool. |
| [.github](https://github.com/Going-into-the-Aether/.github) | The source of this page. | It holds no software. |

Each repository's README covers setup, limits and current status. To report a problem, open an issue in that repository.

> "What has been is what will be, and what has been done is what will be done, and there is nothing new under the sun." - Ecclesiastes 1:9 (ESV)
