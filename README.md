# Awesome Antigravity [![Awesome](https://awesome.re/badge.svg)](https://awesome.re)

<!--lint ignore double-link-->
[![Discord](https://img.shields.io/badge/Discord-Join%20Community-5865F2?logo=discord&logoColor=white)](https://discord.gg/X3um7vxX8J)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)

> A curated list of skills, tools and resources for **Google Antigravity**, Google's agentic development platform. It comes as three programs: [Antigravity 2.0](https://antigravity.google/docs/overview/), a desktop app for running agents, the [Antigravity CLI](https://antigravity.google/docs/cli/overview/) (`agy`) for the terminal, and the [Antigravity IDE](https://antigravity.google/docs/ide/overview/), plus [extensions](https://antigravity.google/docs/ide/extensions/) for VS Code, Visual Studio, JetBrains, Zed and Xcode.

If this list saved you some searching, my book [Teach It Once](https://leanpub.com/teachitonce) shows how to take what your AI knows about you into files you own and teach it your work and your rules once. The first chapters are a free sample.

<!--lint ignore double-link-->
I also write about building with AI agents, what works and what broke, in a free newsletter: [subscribe on Substack](https://michaelzelbel.substack.com/subscribe).

Every link below was opened and checked in October 2026 ([check log](maintenance/link-check.md)). Projects that only exist to share accounts, dodge quotas or get around regional limits are left out on purpose. If something here is dead or missing, open a pull request.

A tag such as `CLI` or `IDE` at the end of an entry names the Antigravity program it works in, as stated by the project. No tag means the project does not say.

## Contents

- [Common questions](#common-questions)
- [Official](#official)
- [Skill collections](#skill-collections)
- [Single skills worth installing](#single-skills-worth-installing)
- [Spec-driven development](#spec-driven-development)
- [Memory and context](#memory-and-context)
- [Code intelligence](#code-intelligence)
- [Quota and usage monitors](#quota-and-usage-monitors)
- [Safety](#safety)
- [Running several agents](#running-several-agents)
- [Fixes and quality of life](#fixes-and-quality-of-life)
- [Known CLI problems](#known-cli-problems)
- [Guides and tips](#guides-and-tips)
- [In this repository](#in-this-repository)
- [Other lists](#other-lists)
- [Community](#community)
- [From the maintainer](#from-the-maintainer)

## Common questions

Questions people asked in the Antigravity forums in September 2026, each with the place on this page that answers it.

**How do I keep memory between conversations?** See the section Memory and context. To carry one long session into a fresh one, the handoff skill listed there writes it up as a file the next agent reads.

<!--lint ignore double-link-->
**How do I install a skill I found on GitHub?** Put it into the project you are working in: the skill's folder goes into `.agents/skills/` in that project, and all three Antigravity programs read it there. To have it in every project, copy the folder into the global folder of the program you use, listed on Google's [skills page](https://antigravity.google/docs/skills/#skills-by-surface). One trap: the "global" option of some popular installers writes to `~/.agents/skills/`, which Antigravity does not read today ([CLI issue #103](https://github.com/google-antigravity/antigravity-cli/issues/103), [installer fix #1483](https://github.com/vercel-labs/skills/pull/1483), both still open on 2026-09-30). If a skill you installed does not show up, look in which folder it landed.

<!--lint ignore double-link-->
**My workflows stop working on 1 November. What do I do?** Google retires workflows on 1 November 2026; after that, workflow folders are no longer read. Type [`/migrate-workflows`](https://antigravity.google/docs/migration/workflows-to-skills/) to turn them into skills. It looks in `.agents/workflows/` in your workspace and in `~/.gemini/config/workflows/`, and keeps your old files as `.bak`. Google changes Antigravity often; my free newsletter sends one short email when Google changes something that breaks a setup, with the fix: [subscribe on Substack](https://michaelzelbel.substack.com/subscribe).

**How do I see how much quota I have left?** In the CLI, type [`/usage`](https://antigravity.google/docs/cli/commands/usage/). For a view that stays on screen, see the section Quota and usage monitors.

**How do I fork or copy a conversation?** In the CLI, [`/fork`](https://antigravity.google/docs/cli/conversations/) clones the conversation up to the current turn into a new session. It copies the thread, not your files.

**Which rules and workflows do people use?** See the section Guides and tips.

**How do I switch between several accounts?** Tools that swap or share accounts are left out of this list on purpose.

## Official

- [Antigravity](https://antigravity.google) - Home page and [download](https://antigravity.google/download).
- [Documentation](https://antigravity.google/docs) - Start with [Skills](https://antigravity.google/docs/skills), [Rules and Workflows](https://antigravity.google/docs/rules-workflows) and [MCP](https://antigravity.google/docs/mcp).
- [Changelog](https://antigravity.google/changelog) and [blog](https://antigravity.google/blog) - What shipped and when.
- [google-antigravity on GitHub](https://github.com/google-antigravity) - Google's own open-source projects for Antigravity.
- [antigravity-cli](https://github.com/google-antigravity/antigravity-cli) - The Antigravity agent in your terminal, without the IDE.
- [antigravity-sdk-python](https://github.com/google-antigravity/antigravity-sdk-python) - Python library for building your own agents on Antigravity.
- [Agent Skills standard](https://agentskills.io) - The open `SKILL.md` format Antigravity reads. A skill written for it also runs in Claude Code, Codex, Cursor and Gemini CLI.

## Skill collections

<!--lint ignore double-link-->
Antigravity loads skills from `.agents/skills/` in your workspace, one folder with a `SKILL.md` file per skill, so most collections written for other agents work here too. The global folder differs by program: [skill locations in the docs](https://antigravity.google/docs/skills/#skills-by-surface).

- [rmyndharis/antigravity-skills](https://github.com/rmyndharis/antigravity-skills) - A curated set put together for Antigravity first.
- [addyosmani/agent-skills](https://github.com/addyosmani/agent-skills) - Engineering skills by Addy Osmani: reviews, testing, performance, shipping (`CLI`).
- [tech-leads-club/agent-skills](https://github.com/tech-leads-club/agent-skills) - A registry where every skill is validated and security-checked before it is listed.
- [sickn33/agentic-awesome-skills](https://github.com/sickn33/agentic-awesome-skills) - Over two thousand skills with a CLI and a local MCP server to search them (`CLI` `IDE`).
- [wshobson/agents](https://github.com/wshobson/agents) - Plugin marketplace that installs into Antigravity, Claude Code, Codex, Cursor and others (`CLI`).
- [google-labs-code/stitch-skills](https://github.com/google-labs-code/stitch-skills) - Google Labs skills for working with the Stitch design MCP server.
- [K-Dense-AI/scientific-agent-skills](https://github.com/K-Dense-AI/scientific-agent-skills) - 165 skills for research work: biology, chemistry, medicine, scientific databases.
- [healthvietnam/healthvietnam.com](https://github.com/healthvietnam/healthvietnam.com) - Five health-reference skills and a hosted health MCP server for Antigravity.
- [NeoLabHQ/context-engineering-kit](https://github.com/NeoLabHQ/context-engineering-kit) - Hand-written skills aimed at better agent output, with a code-review flow included (`CLI`).
- [samber/cc-skills-golang](https://github.com/samber/cc-skills-golang) - Go skills from the author of `lo`.
- [gamedev-skills/awesome-gamedev-agent-skills](https://github.com/gamedev-skills/awesome-gamedev-agent-skills) - 73 game development skills for Godot, Unity, Unreal, three.js and more, with a router that picks the right one.
- [Pranav-Nexus/antigravity-skill-porter](https://github.com/Pranav-Nexus/antigravity-skill-porter) - Converts skills written for Claude Code or Cursor into Antigravity plugins: swaps the tool names, reads `GEMINI.md` and `AGENTS.md`, adds the `plugin.json`.
- [gurodino/skill-forge](https://github.com/gurodino/skill-forge) - Converts Claude Code and Cursor skills into Antigravity plugins and checks their size (`CLI`, `IDE`).
- [sipki-tech/antigravity-meta-plugin-kit](https://github.com/sipki-tech/antigravity-meta-plugin-kit) - Toolkit for building and checking Antigravity plugins (`CLI`, `IDE`).
- [sipki-tech/antigravity-migrate-kit](https://github.com/sipki-tech/antigravity-migrate-kit) - Migrates Claude Code setups to Antigravity with a sandbox and rollback (`CLI`, `IDE`).
- [zColdWater/omniforge-skills](https://github.com/zColdWater/omniforge-skills) - 50 read-only checks to run before a launch: web and Supabase security, email DNS records, domain and trademark lookups (`CLI`).
- [Aident Loadout](https://aident.ai) - Hosted service that gives an agent 400+ ready-made skills and the apps you connect once, through an MCP server, a CLI or an [Agent Skill](https://github.com/Aident-AI/aident-skill). Closed source, pay-as-you-go.
- [Antigravity Skills](https://antigravityskills.com/skills) - Hosted directory of Antigravity skills. Closed source, needs a Google account and is paid after the first download.
- [magichourhq/skills](https://github.com/magichourhq/skills) - Skills for making video, images and audio with Magic Hour. Hosted, paid, needs a Magic Hour account.
- [gdfsdjj145/awesome-game-skill](https://github.com/gdfsdjj145/awesome-game-skill) - Game development skills for sprites, game feel, shaders and combat. Optional paid packs (`CLI`, `IDE`).
- [gdfsdjj145/starveil-comic-skill](https://github.com/gdfsdjj145/starveil-comic-skill) - Six skills for planning comic panels, turning changelogs into four-panel strips, repairing speech bubbles and translating manga pages. Optional hosted rendering CLI and MCP server, free first page (`CLI`, `IDE`).

## Single skills worth installing

- [nextlevelbuilder/ui-ux-pro-max-skill](https://github.com/nextlevelbuilder/ui-ux-pro-max-skill) - Design knowledge for building interfaces that do not look generated.
- [jangtrinh/design-os](https://github.com/jangtrinh/design-os) - Builds a local design-system store and gives Antigravity design commands. Source-available (`CLI`).
- [Nanako0129/sepia](https://github.com/Nanako0129/sepia) - Rewrites prose so it stops reading as machine-written. Has a native Antigravity plugin (`CLI`).
- [amElnagdy/delegate-skills](https://github.com/amElnagdy/delegate-skills) - Hand a task to a second coding agent, review its diff, land the commit yourself (`CLI`).
- [strip-ai-tells](https://github.com/MichaelZelbel/teach-it-once-kit/blob/main/skills/strip-ai-tells.md) - Edits prose so it stops sounding machine-written and hands back the edited text, not a report. By the maintainer of this list. A folder ready to copy into `.agents/skills/` (Antigravity, Codex) or `.claude/skills/` (Claude Code) is [in this repository](intelligence/skills/strip-ai-tells).
- [n8n vibe coding skill](https://github.com/MichaelZelbel/awesome-antigravity/blob/main/intelligence/skills/n8n-vibe-coding-skill.md) - Build n8n workflows from inside the agent. Lives in this repository.
- [klingai-dev/antigravity-plugin](https://github.com/klingai-dev/antigravity-plugin) - Kling's own plugin for making images and videos through its hosted MCP server. Needs a Kling account (`CLI`).
- [ParkerHwang/OpenSocrates](https://github.com/ParkerHwang/OpenSocrates) - Reasoning procedures for checking assumptions, comparing options and weighing evidence. Installs a rule and a skill.
- [krutytskyi/kissmypost-gemini](https://github.com/krutytskyi/kissmypost-gemini) - Reddit audience data for the agent: which subreddits fit, when to post, where your brand is mentioned. Runs on KissMyPost's hosted server and needs a free account with daily limits.
- [firecrawl/firecrawl-antigravity-plugin](https://github.com/firecrawl/firecrawl-antigravity-plugin) - Lets Antigravity search and read web pages through Firecrawl. Hosted, needs a Firecrawl account (`CLI`, `IDE`).
- [ultrafastmov/ultrafast](https://github.com/ultrafastmov/ultrafast) - Lets an agent make videos on your GPU (`CLI`).
- [jimmypeng-ai/antigravity-setup](https://github.com/jimmypeng-ai/antigravity-setup) - Read-only setup checks for Antigravity network, sign-in and installation problems.
- [FlicLabs/tellscreen-mcp](https://github.com/FlicLabs/tellscreen-mcp) - Turns a screen recording or video into a numbered change list for an agent. Closed source, hosted.
- [FlicLabs/mcpmails-mcp](https://github.com/FlicLabs/mcpmails-mcp) - Lets an agent send physical mail and manage custom-domain email. Hosted, paid.
- [henriquegpb/microkit](https://github.com/henriquegpb/microkit) - Adds a skill for finding and fixing missing interface feedback.
- [buddy/buddy-plugin](https://github.com/buddy/buddy-plugin) - Lets Antigravity deploy apps, run pipelines and read build logs. Hosted, needs a Buddy account (`CLI`).
- [LogBrewCo/observability](https://github.com/LogBrewCo/observability) - Skills that help Antigravity debug logs, add error tracking and check releases. Hosted, needs a LogBrew account (`CLI`).
- [keenableai/keenable-antigravity](https://github.com/keenableai/keenable-antigravity) - Lets Antigravity search the web and read pages through Keenable. Hosted (`CLI`, `IDE`).
- [tubeagentkit/youtube-transcript-skills](https://github.com/tubeagentkit/youtube-transcript-skills) - Lets an agent get YouTube transcripts and search channels and playlists. Hosted, paid API, needs a GetYouTubeTranscript account.
- [haryai-com/nano-banana-skill](https://github.com/haryai-com/nano-banana-skill) - Makes and edits images with Google's Nano Banana and shows the price beforehand. Hosted, paid, needs a HaryAI account (`CLI`).
- [95xp4qk8y5-code/axivault-mcp-toolkit](https://github.com/95xp4qk8y5-code/axivault-mcp-toolkit) - Disassembles EVM and EIP-7702 bytecode, scans MCP tool lists for prompt-injection poisoning, and checks package CVEs in OSV and EPSS locally, with an optional hosted x402 Web3 and DeFi MCP server (`CLI`).
- [Aono255/agy-haqi](https://github.com/Aono255/agy-haqi) - Anti-sycophancy plugin and zero-history blind-critic subagent for architecture and subjective design reviews, with persistent Spinosaurus mode and one-shot `hiss`/`spino`/`老吴`/`内个` triggers (`CLI`, `IDE`).

## Spec-driven development

- [gemini-cli-extensions/conductor](https://github.com/gemini-cli-extensions/conductor) - Specify, plan, then implement. Works in Antigravity and Claude Code (`CLI`).
- [gotalab/cc-sdd](https://github.com/gotalab/cc-sdd) - A small harness that turns an approved spec into a long autonomous run.
- [wjgoarxiv/litgravity](https://github.com/wjgoarxiv/litgravity) - Start a request with `lit` and the Antigravity CLI plans it, builds it with tests, reviews it and closes it with a handoff note (`CLI`).

## Memory and context

- [CaviraOSS/LongMemory](https://github.com/CaviraOSS/LongMemory) - Local memory store your agent keeps between sessions.
- [mksglu/context-mode](https://github.com/mksglu/context-mode) - Keeps bulky tool output out of the context window and persists session memory (`CLI` `IDE`).
- [ctxrs/ctx](https://github.com/ctxrs/ctx) - Search the agent sessions already on your machine. Git blame for agent history.
- [mattpocock/skills: handoff](https://github.com/mattpocock/skills/tree/main/skills/productivity/handoff) - A skill you call by name. It writes up a long session as one Markdown file so a fresh agent, another tool or a colleague can continue the work. Matt Pocock [explains when to use it](https://www.aihero.dev/skills-handoff).
- [cerredz/vidbyte-memory](https://github.com/cerredz/vidbyte-memory) - Turns each correction into a fact the agent loads, a test where one can be written, and a Git commit (`CLI`).
- [minyaozhu/work-plan](https://github.com/minyaozhu/work-plan) - Keeps a task plan, handoffs between chats and project memory in a local database, and warns when two chats edit the same files (`IDE`).
- [AncientiCe/palace-rs](https://github.com/AncientiCe/palace-rs) - Local memory for coding agents in one program and one SQLite file, with local embeddings and keyword plus vector search (`IDE`).
- [WiseYaroslav28/antigravity-features-v2](https://github.com/WiseYaroslav28/antigravity-features-v2) - Adds local cross-chat memory and context tools to Antigravity 2.0 (`IDE`).
- [Riho-He/antigravity-compaction-guard](https://github.com/Riho-He/antigravity-compaction-guard) - Warns before Antigravity context compaction and prepares a session handoff (`IDE`).
- [huytieu/COG-second-brain](https://github.com/huytieu/COG-second-brain) - Uses an Obsidian vault as long-term agent memory for notes and people profiles.
- [makerY666/AgentGraph](https://github.com/makerY666/AgentGraph) - Tracks dependencies and test evidence in a local task graph.
- [DomiAi2026/memory-cloud](https://github.com/DomiAi2026/memory-cloud) - Cross-Agent shared cloud memory for Google Antigravity, Claude Code, Codex, Cursor and other AI Agents, through an MCP server and the memcloud CLI.

## Code intelligence

- [colbymchenry/codegraph](https://github.com/colbymchenry/codegraph) - A local, pre-indexed graph of your code so the agent needs fewer tool calls (`IDE`).
- [Graphify-Labs/graphify](https://github.com/Graphify-Labs/graphify) - Turns a codebase with its docs, schemas and PDFs into a knowledge graph you can query.
- [zzet/gortex](https://github.com/zzet/gortex) - Code-intelligence engine over CLI, MCP and API for 257 languages and several repositories at once.
- [jaon13/code-xray](https://github.com/jaon13/code-xray) - Local symbol index, clone detector and MCP server for C#, XAML, Rust, TypeScript, JavaScript, Svelte and Python.
- [INK-Q/agy-fast](https://github.com/INK-Q/agy-fast) - Lets the agent batch searches, outline symbols, edit several files and run checks in one step, so a task takes fewer turns and tokens (`CLI` `IDE`).
- [gurodino/code-atlas](https://github.com/gurodino/code-atlas) - Shows code dependencies and the likely impact of a change in Antigravity (`CLI`, `IDE`).
- [Lacuna Research MCP](https://github.com/tiptreesystems/lacuna-research-mcp) - Searches machine-learning papers and their code repositories from Antigravity (`CLI`, `IDE`).

## Quota and usage monitors

- [jlcodes99/vscode-antigravity-cockpit](https://github.com/jlcodes99/vscode-antigravity-cockpit) - Extension with a dashboard of your Antigravity model quotas.
- [wusimpl/AntigravityQuotaWatcher](https://github.com/wusimpl/AntigravityQuotaWatcher) - Extension that watches your Antigravity model quota (`IDE`).
- [Dunphil692/antigravity-context-meter](https://github.com/Dunphil692/antigravity-context-meter) - Shows how full the context window is, as a macOS floating capsule or an IDE status bar item. Reads the local transcript, so it costs no tokens (`IDE`).
- [Javis603/token-monitor](https://github.com/Javis603/token-monitor) - Desktop widget for tokens, cost and limits across many coding tools.
- [xiufengsun/TokenTracker](https://github.com/xiufengsun/TokenTracker) - Local usage and cost tracker that never reads your prompts.
- [vinzdg/codenotch](https://github.com/vinzdg/codenotch) - macOS app that pins your usage limits to a screen edge.
- [tddworks/ClaudeBar](https://github.com/tddworks/ClaudeBar) - macOS menu bar monitor for Claude, Codex, Antigravity and Gemini.
- [jungdosa/QuotaDock](https://github.com/jungdosa/QuotaDock) - Windows desktop widget showing Antigravity quotas next to Claude Code and Codex, each with its reset time. Reads the IDE's local language server, so checking costs no quota (`IDE`).
- [wassim-azi/agy-powerline](https://github.com/wassim-azi/agy-powerline) - Status line for the Antigravity CLI with live 5-hour and 7-day quota meters, the model in use, context and Git branch (`CLI`).
- [vladsboev-web/chat_tokens](https://github.com/vladsboev-web/chat_tokens) - Side panel for Antigravity 2.0 that shows how full the context is and offers a one-click handoff prompt, plus a `/ctx` command that costs no tokens.
- [vladsboev-web/ContextRing](https://github.com/vladsboev-web/ContextRing) - macOS ring and menu bar monitor for how full the context of Antigravity 2.0 is, with 24-hour and 7-day stats. Reads local files only.
- [Staaaying/ag-vario](https://github.com/Staaaying/ag-vario) - Read-only macOS overlay for Antigravity 2.0 with tokens, context, subagents and quota for each pane, and a 30-day usage heatmap.
- [Antigravity Reset](https://antigravityreset.com/) - Hosted history of public quota-reset announcements.
- [Gemini Resets](https://gemini-resets.com/?ref=gh-awesome-antigravity) - Hosted tracker of Gemini and Antigravity quota-reset announcements.
- [GeminiReset.net](https://www.geminireset.net/) - Hosted ledger of public Antigravity Gemini quota-reset announcements, each linked to its original post, with a free keyless JSON API, RSS feed and iCal calendar.
- [NileDD/antigravity-resets](https://github.com/NileDD/antigravity-resets) - Tracks public Antigravity quota-reset announcements and sends alerts.
- [sb1733831438-maker/gravity-hud](https://github.com/sb1733831438-maker/gravity-hud) - Shows agent activity, context and quota in the Antigravity CLI status line (`CLI`).
- [qiudai0627/agy-usage](https://github.com/qiudai0627/agy-usage) - Shows Antigravity quota use and reset times in local dashboards and status lines (`CLI` `IDE`).
- [QufuLabs/qufu-antigravity-monitor](https://github.com/QufuLabs/qufu-antigravity-monitor) - Shows Antigravity quota use and reset times in a local desktop panel (`IDE`).
- [Bileneret/context-lens](https://github.com/Bileneret/context-lens) - Shows Antigravity context use and prompt-cache rates in a local panel (`IDE`).
- [xzha0637-design/token-tracker](https://github.com/xzha0637-design/token-tracker) - Shows Antigravity token and context use in a local panel (`CLI` `IDE`).
- [GabrielCabrera/agy-hud](https://github.com/GabrielCabrera/agy-hud) - Shows Antigravity activity, context and quota in the CLI status line (`CLI`).
- [wycocoyu/agy-context-dashboard](https://github.com/wycocoyu/agy-context-dashboard) - Local dashboard for Antigravity context, token use and quotas (`CLI`, `IDE`).
- [AI Usage Menu](https://github.com/navbuildz/ai-usage-menu) - macOS menu-bar monitor for Antigravity session and weekly quotas (`CLI`).
- [GeminiReset](https://geminireset.com/history/) - Tracks public Antigravity quota-reset announcements.
- [souhhcong/antigravity-context-intelligence](https://github.com/souhhcong/antigravity-context-intelligence) - Shows Antigravity context, cache, quota and cost in local views (`CLI`, `IDE`).
- [Antigravity Resets](https://antigravityresets.com/en/antigravity-reset-history/) - Tracks Antigravity quota-reset notices and confirmed resets with a local-time calculator. Hosted, closed source.
- [ostrakon-app/antigravity-plugin](https://github.com/ostrakon-app/antigravity-plugin) - Hooks that send Antigravity session, tool, token and cost events to an Ostrakon server you host, for usage stats over time. Sends nothing until you set its URL and API key.
- [antigravity-resets.com](https://antigravity-resets.com/) - Tracks public Antigravity quota-reset announcements, with reset history, browser, Telegram and email alerts, a free JSON API and an MCP server. Open source.
- [yehancha/antigravity-limit-notifier](https://github.com/yehancha/antigravity-limit-notifier) - Checks `agy usage --json` on an OS-native schedule (`launchd`, `systemd --user`, Task Scheduler) against an even-usage safe floor and sends desktop notifications with projected blocked-by and safe-to-resume times (`CLI`).

## Safety

- [kenryu42/cc-safety-net](https://github.com/kenryu42/cc-safety-net) - Blocks destructive Git and file commands before the agent runs them. Supports Antigravity CLI.
- [google/mantis](https://github.com/google/mantis) - Google's toolkit for agents that find, reproduce and patch vulnerabilities.
- [q18270781127-ai/agy-guard](https://github.com/q18270781127-ai/agy-guard) - Blocks destructive Antigravity actions and keeps local restore points (`CLI` `IDE`).
- [CQR-Cybersecurity-LLC/insomnia-mcp](https://github.com/CQR-Cybersecurity-LLC/insomnia-mcp) - Security scanning tools for Antigravity.
- [0xheycat/prodseal](https://github.com/0xheycat/prodseal) - Checks an Antigravity project for production risks and supplies a hardening skill (`CLI`, `IDE`).
- [SimplibotAI/mario-plugin](https://github.com/SimplibotAI/mario-plugin) - Tells the agent about breaches and flaws in the services and packages a project uses. Hosted, needs a Mario Radar account (`CLI`).

## Running several agents

- [awslabs/cli-agent-orchestrator](https://github.com/awslabs/cli-agent-orchestrator) - Coordinates several coding CLIs in separate tmux sessions (`CLI`).
- [codeaholicguy/ai-devkit](https://github.com/codeaholicguy/ai-devkit) - One control plane for the coding agents on your machine.
- [Observal/Observal](https://github.com/Observal/Observal) - Self-hosted registry to share skills, MCP servers and agents inside a team (`CLI`).
- [WFD Faro](https://btcwfd.github.io/wfd-faro-site/) - Windows desktop panel for many projects at once: Git health, kanban, scripts. Closed source, free tier. The live view of your Antigravity subagents is part of the paid plan.
- [todd866/antigravity-mission-control](https://github.com/todd866/antigravity-mission-control) - Dashboard inside Antigravity that shows the state of each project's agents, with AI briefings and next steps, across several Macs.
- [maxipavlovic/agent-eye](https://github.com/maxipavlovic/agent-eye) - Local index of your Antigravity CLI sessions next to Claude Code, Codex and OpenCode ones: search, resume, live status and what each session left running (`CLI`).
- [Muzaqil555/gemini-pro-mcp](https://github.com/Muzaqil555/gemini-pro-mcp) - MCP server that lets Claude Code, Codex and other tools ask Gemini, review files and run research through the Antigravity CLI you are signed in to (`CLI`).
- [Tesseract](https://tesseract.dev) - Desktop app for macOS, Windows and Linux that runs the Antigravity CLI and 13 other coding agent frameworks in one window, a different one in each conversation. Closed source, free (`CLI`).
- [jaon13/agent-plugins](https://github.com/jaon13/agent-plugins) - Antigravity plugins that lock modules so parallel sessions do not edit the same code, with .NET and Rust build rules and a side panel.
- [TardisBooo/antigravity-codex-orchestrator](https://github.com/TardisBooo/antigravity-codex-orchestrator) - Codex Direct Relay: hand a coding task from Antigravity to the Codex CLI, read-only by default, and get a summary of the changes back (`CLI`).
- [zjshen14/agy-hq](https://github.com/zjshen14/agy-hq) - Runs a personal agent workspace with Antigravity and isolated local memory.
- [arturious/tmux-agy-hatch](https://github.com/arturious/tmux-agy-hatch) - Runs Antigravity CLI sessions in tmux windows and shows which need attention (`CLI`).
- [gerdr-dev/gerdr](https://github.com/gerdr-dev/gerdr) - Runs Antigravity CLI and other coding agents together in one interface (`CLI`).
- [sipki-tech/antigravity-research-kit](https://github.com/sipki-tech/antigravity-research-kit) - Runs a research team with parallel scouts and a citation check in Antigravity (`CLI`, `IDE`).
- [furkanyesildag/headagent](https://github.com/furkanyesildag/headagent) - Runs Antigravity alongside other coding agents in one team (`CLI`).
- [ambernova/AgentMeshMessenger](https://github.com/ambernova/AgentMeshMessenger) - Local-first SQLite WAL message bus connecting Antigravity, Claude Code, Codex and Cursor across separate repositories, with an MCP App inbox, workflow analytics, active push sidecar, lifecycle hooks and human approval gates (`CLI`).
- [phnx-labs/rush-mcp](https://github.com/phnx-labs/rush-mcp) - Sends tasks to parallel cloud agents and returns their work. Hosted, pay-as-you-go, needs a Rush account (`CLI`).
- [drishya-dev/drishya](https://github.com/drishya-dev/drishya) - Follows and replays Antigravity and other coding agent sessions in a local app. Read-only for Antigravity.
- [YanisYK/foxswarm](https://github.com/YanisYK/foxswarm) - Runs parallel specialist agents and monitors their work in Antigravity.
- [yerass11/chill](https://github.com/yerass11/chill) - Queues iOS and Android builds from parallel agents so they run one at a time.
- [z5396120-maker/edgedock](https://github.com/z5396120-maker/edgedock) - macOS screen-edge rail that shows Antigravity, Claude Code and Codex sessions side by side: which are working, done or waiting for you, with quotas and reset times.
- [shinpr/antigravity-workflows](https://github.com/shinpr/antigravity-workflows) - Have agents implement and review a change without turning every review suggestion into code you have to maintain (`CLI`).
- [Plex AI](https://github.com/pnetcloud/plex-ai) - Configures specialist subagents, model profiles, and task handoffs for use in Antigravity (`CLI`).

## Fixes and quality of life

- [FutureisinPast/antigravity-conversation-fix](https://github.com/FutureisinPast/antigravity-conversation-fix) - Repairs missing and out-of-order conversation history (`IDE`).
- [PeonPing/peon-ping](https://github.com/PeonPing/peon-ping) - A Warcraft peon tells you when the agent is done, so you can stop watching the terminal.
- [tycefaus181-tech/clipboard-file-paste](https://github.com/tycefaus181-tech/clipboard-file-paste) - On Windows, copy files or folders in File Explorer and paste them into the Antigravity chat as `@file` references (`IDE`).
- [jiangnanquan/agy-meme](https://github.com/jiangnanquan/agy-meme) - Reaction stickers in the Antigravity 2.0 chat, with a picker in the input box.
- [jiangnanquan/agy-desktop-exo](https://github.com/jiangnanquan/agy-desktop-exo) - Patches Antigravity 2.0 for a wider chat layout, Office and EPUB previews in the sidebar, and a Simplified Chinese interface.
- [Wlaeg/antigravity-pet](https://github.com/Wlaeg/antigravity-pet) - Pixel pet on your Windows or Mac desktop that shows what the agent is doing. Click it to jump to that conversation (`IDE`).
- [Arnav8452/atom](https://github.com/Arnav8452/atom) - Adds a pixel mascot that shows Antigravity activity and quota status (`CLI` `IDE`).
- [lukeinx/agy-remote-wecom](https://github.com/lukeinx/agy-remote-wecom) - Control Antigravity CLI sessions on your Mac from WeCom on your phone: resume sessions, send files, approve tool calls. Chinese interface (`CLI`).
- [yuanwansi/antigravity-zh-cn](https://github.com/yuanwansi/antigravity-zh-cn) - Translates the Antigravity 2.0 interface into Simplified Chinese by patching the app, and restores the original from a backup.
- [GHSaiMo/antigravity-mobile](https://github.com/GHSaiMo/antigravity-mobile) - Multigravity: watch and approve your Antigravity sessions from an iPhone, an Android phone or a browser, through a small gateway on your computer (`CLI` `IDE`).
- [loginov-kirill/antigravity-remote](https://github.com/loginov-kirill/antigravity-remote) - Watch Antigravity sessions and approve tool calls from Apple devices through a local Mac bridge (`IDE`).
- [RickyL-2000/local-html-preview](https://github.com/RickyL-2000/local-html-preview) - Previews local HTML files and their assets in the Antigravity side panel (`IDE`).
- [isdou/antigravity-isdou-theme](https://github.com/isdou/antigravity-isdou-theme) - Adds themes, Chinese localization and a quota display to Antigravity 2.0 (`IDE`).
- [pzpupu/agy-run](https://github.com/pzpupu/agy-run) - Adds a side-panel task launcher to Antigravity projects (`IDE`).
- [chenshi723/hachineo](https://github.com/chenshi723/hachineo) - Runs the Antigravity CLI on Android phones and tablets (`CLI`).
- [Vort3x-k/agy-stickers](https://github.com/Vort3x-k/agy-stickers) - Adds meme and GIF conversations to Antigravity chat.
- [shitou2226/antigravity-sync](https://github.com/shitou2226/antigravity-sync) - Matches Simplified Chinese resources to Antigravity on Windows and updates selected plugins.
- [dellanio/antigravity-spacetime](https://github.com/dellanio/antigravity-spacetime) - Adds animated space-themed wallpapers to Antigravity Home and Chat.
- [anbs01/antigravity-chat-share-image](https://github.com/anbs01/antigravity-chat-share-image) - Exports local Antigravity conversations into 750px Retina dark/light image cards with syntax highlighting and 4,000px smart multi-card slicing, 100% offline (`IDE`).
- [ME262SSER/agy-lucid-studio](https://github.com/ME262SSER/agy-lucid-studio) - Full-canvas live video and image wallpapers, SVG Liquid Glass refraction, context/speed/quota dock, and 4-view token and cost monitor for Antigravity 2.x Desktop without modifying `app.asar` (`IDE`).
- [dellanio/antigravity-jellyfish-blue](https://github.com/dellanio/antigravity-jellyfish-blue) - Adds animated deep-sea jellyfish wallpapers and a dark blue palette to Antigravity Home and Chat.
- [dingjiai/agent-onboard](https://github.com/dingjiai/agent-onboard) - One-command installer and configurator for Antigravity CLI (also Codex and Claude Code) on Windows, macOS, and Linux, without WSL or admin rights; bring your own API key (`CLI`).

## Known CLI problems

Compiled on 2026-09-21 from the most discussed threads on Google's own [issue tracker for the CLI](https://github.com/google-antigravity/antigravity-cli/issues), which had 662 open issues that day. Nothing here was tested or reproduced by this list. Each line gives the error as reported, its status, and the thread. Google's [troubleshooting page](https://antigravity.google/docs/cli/troubleshooting/) covers four other things: the shell PATH, keyring permissions, clipboard forwarding and the self-updater.

<!--lint ignore double-link-->
- [#44 "Agent execution terminated due to error"](https://github.com/google-antigravity/antigravity-cli/issues/44) - Open since 2026-05-20. The reporter says it happens every time and that signing in again does not help.
- [#415 "1.0.9 update breaks authentication"](https://github.com/google-antigravity/antigravity-cli/issues/415) - After the update the CLI stops at "Eligibility check failed". Closed on 2026-09-18 as obsolete. The maintainer asks for a new issue if it still happens on 1.2.6.
- [#76 `agy --print` drops its output when not run in a terminal](https://github.com/google-antigravity/antigravity-cli/issues/76) - Hits pipes, subprocesses and redirects. Closed. A maintainer names 1.0.15 for the Windows part and 1.1.1 for silent server errors and hangs in scripts.
- [#34 "Illegal instruction" during install](https://github.com/google-antigravity/antigravity-cli/issues/34) - Closed on 2026-06-24. Users on a Raspberry Pi 4 report it fixed in 1.0.10.
- [#105 "Subagents Not Registering"](https://github.com/google-antigravity/antigravity-cli/issues/105) - Closed on 2026-07-28. No fixed version is named in the thread. Users share workarounds there.
- [#103 "User skills aren't picked up from ~/.agents/skills"](https://github.com/google-antigravity/antigravity-cli/issues/103) - Open since 2026-05-21. The docs name `~/.gemini/antigravity-cli/skills/` as the CLI's global skills folder.

## Guides and tips

- [ykdojo/antigravity-cli-tips](https://github.com/ykdojo/antigravity-cli-tips) - Practical tips for the Antigravity CLI (`agy`) by YK Sugi of CS Dojo: aliases, a custom status line, an agent-run development cycle.
- [The unofficial Antigravity guide](https://github.com/MichaelZelbel/awesome-antigravity/blob/main/ANTIGRAVITY_GUIDE.md) - Setup, core concepts and working habits. Lives in this repository.
- [Antigravity CLI with a custom Gemini endpoint](https://ethan-cur.github.io/claude-code-custom-base-url/antigravity/) - Guide to use a custom Gemini endpoint with the Antigravity CLI. Needs a paid third-party API account (`CLI`).
- [Google Account and Antigravity appeals](https://promptblueprints.tech/news-article/google-account-banned-gemini-neon/) - Distinguishes Antigravity suspensions from disabled Google Accounts and links to the review process for each.

### Where skills, rules, plugins and MCP settings go


- [Summary: Where does Antigravity look for configurations?](https://atamel.dev/posts/2026/08-21_where_agy_configuration_summary/) - Mete Atamel's one-page map of the folders for skills, MCP servers, rules, workflows, hooks, sidecars, agents and plugins in Antigravity 2.0, the CLI and the IDE.
- [Where does Antigravity look for Agent Skills?](https://atamel.dev/posts/2026/07-01_where_agy_agent_skills/) - His experiments on which skill folders each of the three products reads, with a recommendation on where to install skills.
- [Where does Antigravity look for Rules and Workflows?](https://atamel.dev/posts/2026/07-13_where_agy_rules_workflows/) - The workspace and global folders for rules and workflows, and how far each of the three products supports them.
- [Where does Antigravity look for Plugins?](https://atamel.dev/posts/2026/08-18_where_agy_plugins/) - How a plugin packages agents, skills, MCP servers, rules and hooks, where plugins are stored, and a sample plugin to copy.
- [kwrkb/agy-plugins](https://github.com/kwrkb/agy-plugins) - MCP plugins for the Antigravity CLI: GitHub, GitLab, ast-grep, gopls and more, plus a kit for writing your own.

### Setting up MCP servers

- [Where does Antigravity look for MCP Servers?](https://atamel.dev/posts/2026/07-10_where_agy_mcp_servers/) - The two config file locations, and the cache that keeps a removed server showing up.
- [Configuring MCP Servers and Skills for Antigravity CLI and IDE](https://dev.to/gde/configuring-mcp-servers-and-skills-for-antigravity-cli-and-ide-2bh0) - Dazbo (Darren Lester) on sharing one MCP and skills setup between the CLI and the IDE.
- [Google Workspace MCP servers in Antigravity](https://codelabs.developers.google.com/google-workspace-mcp-antigravity) - Google codelab that connects Gmail, Drive, Docs, Sheets, Calendar and Chat to Antigravity 2.0, the IDE or the CLI. Needs a Google Cloud project in the Workspace Developer Preview Program.

### Writing a skill

- [Authoring Google Antigravity Skills](https://codelabs.developers.google.com/getting-started-with-antigravity-skills) - Google codelab that explains the skill format and builds several skills, from a Git formatter to tool code scaffolding.

### Windows and WSL

- [Resolving WSL friction with Antigravity 2.0 and the IDE](https://dev.to/gde/resolving-wsl-friction-with-google-antigravity-the-agy-20-and-agy-ide-edition-59im) - Dazbo's fixes for two WSL problems: interactive commands that cannot be run or approved, and a broken browser agent.

## In this repository

- [Prompts](https://github.com/MichaelZelbel/awesome-antigravity/tree/main/intelligence/prompts) - Mission briefs for coding agents, a bug investigation brief, a code review assistant, a test-first policy.
- [Workflows](https://github.com/MichaelZelbel/awesome-antigravity/tree/main/intelligence/workflows) - Reusable Antigravity workflows, starting with validation. Google retires workflows on 1 November 2026, see the common questions above.
- [Gravilo](https://github.com/MichaelZelbel/awesome-antigravity/tree/main/bots/Gravilo) - The Discord bot that answers questions in our community, built with n8n and Supabase. Full source and deployment notes.

## Other lists

- [ZhangYu-zjut/awesome-Antigravity](https://github.com/ZhangYu-zjut/awesome-Antigravity) - A guide-style list with a focus on tuning agents and rate limits.
- [ComposioHQ/awesome-claude-skills](https://github.com/ComposioHQ/awesome-claude-skills) - Written for Claude, but most of these skills load in Antigravity unchanged.
- [biTQ-m/awesome-antigravity-plugins](https://github.com/biTQ-m/awesome-antigravity-plugins) - English and Chinese directory of Antigravity plugins and extensions.
- [Misyuk-T/awesome-antigravity-usecases](https://github.com/Misyuk-T/awesome-antigravity-usecases) - Real-world Antigravity workflows with runnable sample folders and copy-paste prompts.

## Community

<!--lint ignore double-link-->
The [Antigravity Community Discord](https://discord.gg/X3um7vxX8J) is where we trade prompts, skills and fixes. Gravilo, the bot from this repository, answers there too.

## From the maintainer

I'm Michael Zelbel. Apart from this list I build a personal AI that runs on my own machines: it remembers what I tell it, does the small repeated jobs on its own and messages me first when something needs me. It is called Godspeed Mission Control, and the whole thing is free and open: [godspeed-mission-control](https://github.com/MichaelZelbel/godspeed-mission-control).

If you run an AI agent on your own server (Hermes, OpenClaw or Paperclip), my free DevOps kits add a second agent that watches the server and the first agent and repairs what breaks: [Hermes](https://ko-fi.com/s/29efd32495), [OpenClaw](https://ko-fi.com/s/8752f1ccc7), [Paperclip](https://ko-fi.com/s/bd74ce8ee4). Free to take.

I write about what I build and what broke on [Substack](https://michaelzelbel.substack.com).

## Contributing

The rules for new entries are in [contributing.md](contributing.md), and the pull request form shows them as a short checklist.
