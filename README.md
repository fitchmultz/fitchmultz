# Mitch Fultz

I build open-source tools for working with AI coding agents day to day—coordinating multiple sessions, keeping long tasks moving without losing context, automating browsers and macOS apps, and connecting external tools and models.

Most of these packages extend [Pi](https://github.com/earendil-works/pi), a coding agent that runs in your terminal. They work with official Pi out of the box; I also maintain my own fork, [**Fitch Pi**](https://github.com/fitchmultz/pi), for runtime features like resumable sessions and background commands.

## Start here

If you want to see how the pieces fit together, start with [**Fitch Kit**](https://github.com/fitchmultz/pi-fitch-kit). It bundles my everyday Pi session tools, prompt shortcuts, and a guided setup for the rest of the packages below.

## Multi-agent workflows and long tasks

- [**Subagents & Intercom**](https://github.com/fitchmultz/pi-subagents) — delegate work to child Pi sessions, watch them run live, and message active sessions across machines or across Pi, Claude Code, Codex, and Antigravity.
- [**Posthorse**](https://github.com/fitchmultz/pi-posthorse) — keep long tasks moving across context windows using saved task notes, recent messages, and searchable history instead of auto-generated summaries.
- [**Codex Goal**](https://github.com/fitchmultz/pi-codex-goal) — give Pi a persistent goal so it keeps working across turns until it finishes, needs input, or hits a token limit.

## Tools, browsing, and desktop automation

- [**Apply Edits**](https://github.com/fitchmultz/pi-apply-edits) — patch, replace, and write text files with previews, preserved formatting, and per-file results.
- [**MCP Adapter**](https://github.com/fitchmultz/pi-mcp-adapter) — connect Pi to external MCP servers and load only the tool definitions a task actually needs.
- [**Browser Native**](https://github.com/fitchmultz/pi-agent-browser-native) — automate a real browser from Pi, reuse signed-in browser profiles, and search the web with Exa or Brave.
- [**macuse**](https://github.com/fitchmultz/macuse) — inspect and control native macOS apps, menus, notifications, and displays in the background without moving your mouse cursor (works with Pi, MCP clients, Antigravity, or the CLI).
- [**Agent Skills**](https://github.com/fitchmultz/pi-agent-skills) — 18 reusable Pi skills for code review, debugging, UI testing, technical diagrams, pull requests, and handoffs.

## Extra models and second opinions

- [**Cursor SDK**](https://github.com/fitchmultz/pi-cursor-sdk) — run Cursor agents inside Pi, locally or in Cursor Cloud, while keeping access to your Pi sessions and tools.
- [**Oracle**](https://github.com/fitchmultz/pi-oracle) — bundle project files and send questions to ChatGPT or Grok in the background so you can keep working while they think.
- [**Z.AI MCP**](https://github.com/fitchmultz/pi-zai-mcp) — search the web, read web pages and public GitHub repositories, and analyze images or video in Pi using Z.AI.

## Beyond Pi extensions

- [**Fitch Pi**](https://github.com/fitchmultz/pi) — my fork of Pi with resumable working sessions, detached background commands, extra model integrations, and Android/Termux builds.
- [**Gr8r Studio**](https://github.com/fitchmultz/gr8r-studio) — a self-hosted project tracker for humans and coding agents, with shared tasks, project docs, GitHub pull request sync, a CLI, and a Pi extension.
- [**Termux Fold**](https://github.com/fitchmultz/termux-app) — an Android terminal fork for Galaxy Z Fold devices with split panes, custom keyboard controls, file staging, and an offline developer tool bundle.

*Exploring these repos with a coding agent? Each project includes an `AGENTS.md` file with an architecture map, invariants, and verification commands.*

## Links

[FitchHub](https://fitchhub.com) · [Contact](https://fitchhub.com/contact) · [LinkedIn](https://www.linkedin.com/in/mitchelfultz) · [X](https://x.com/fitchmultz)
