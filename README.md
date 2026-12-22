# Awesome Vibe Coding CLI

```bash   
  /\        _   _  _  ._ _   _   \  / o |_   _  
 /--\ \/\/ (/_ _> (_) | | | (/_   \/  | |_) (/_ 
  _                     _    ___                
 /   _   _| o ._   _   /  |   |                 
 \_ (_) (_| | | | (_|  \_ |_ _|_                
                   _|                           
```

> [!TIP]
> We are tracking all the tools that are compatible with [Remote-Code](https://remote-code.com/).


## Summary Table
| Tool | Compatible<br>Providers | Sample<br>Results |
|---|---|---|
| [Claude Code](https://github.com/anthropics/claude-code) | Anthropic | ![Claude Code](sample-landing-page/claude-code.png) Cost: $0.15 |
| [OpenAI Codex](https://github.com/openai/codex) | Many (OpenAI, OpenRouter, Gemini, Ollama, etc.) | ![OpenAI Codex](sample-landing-page/openai-codex.png) Cost: Unknown |
| [AmpCode](https://ampcode.com/) | Proprietary | ![AmpCode](sample-landing-page/ampcode.png) Cost: $0.27 |
| [Aider](https://github.com/Aider-AI/aider) | Many (OpenAI, Anthropic, DeepSeek, etc.) | ![Aider](sample-landing-page/aider.png) Cost: $0.02 |
| [Codebuff](https://www.codebuff.com) | Proprietary | ![Codebuff](sample-landing-page/codebuff.png) Cost: $1.11 |

The sample results above were generated from the following prompt:
> Read MARKETING.md and then make the best designed landing page for this product. Particularly focus on what's shown above the fold. Use this as an opportunity to showcase your design skills.

## Actively Maintained Tools
### Single Agent Tools
* **Claude Code**
    - https://github.com/anthropics/claude-code

* **OpenAI Codex**
    - https://github.com/openai/codex

* **Aider**
    - https://github.com/Aider-AI/aider
    - 33k stars on GitHub
    - Python-based

* **AmpCode**
    - https://ampcode.com/

* **Codebuff**
    - https://www.codebuff.com

* **Plandex**
    - https://github.com/plandex-ai/plandex
    - 13k stars on GitHub

* **OpenHands** (formerly OpenDevin)
    - https://github.com/All-Hands-AI/OpenHands
    - 37k stars on GitHub
    - AI-driven software development agent that can modify code, run commands, browse the web, and call APIs
    - Solves over 50% of real GitHub issues in software engineering benchmarks
    - Requires state-of-the-art LLMs (works best with Claude Sonnet 4)
    - Docker-based installation

* **Open Codex**
    - https://github.com/ymichael/open-codex
    - fork of OpenAI Codex that works with more LLMs

* **OpenCode**
    - https://github.com/sst/opencode
    - 6.7k+ stars on GitHub
    - AI coding agent built for the terminal
    - 100% open source and not coupled to any provider
    - Works with various LLM providers (Anthropic recommended, also supports OpenAI)

* **opencode-rust**
    - https://github.com/vakandi/opencode-rust
    - 36 stars on GitHub
    - Rust, MIT licensed, 21 crates and 571 tests
    - The open source AI coding agent, in Rust. CLI, TUI and HTTP server for local AI agents, no Docker required
    - Command is `opr`; install with `npm install -g opencode-rust` or `brew install vakandi/tap/opencode-rust`
    - Docs: https://vakandi.github.io/opencode-rust/

* **Raid**
    - https://github.com/ai-christianson/RA.Aid
    - "It is a standalone coding agent built on LangGraph's agent-based task execution framework. The tool provides an intelligent assistant that can help with research, planning, and implementation of multi-step development tasks. RA.Aid can optionally integrate with aider."

* **mu**
    - https://github.com/qybaihe/mu
    - Coding agent built on pi; a small judge model answers routine decisions at more than 30 decision points (which chunks of long tool output enter the context, whether a command the rules flagged was asked for, whether "done" was verified), each of which can be active, shadow (logged only) or off
    - Works with any OpenAI- or Anthropic-compatible endpoint, or a ChatGPT, Claude, Grok or Google subscription sign-in
    - CLI (`npm i -g mu-agent`) and a desktop app for macOS, Windows and Linux; MIT (desktop app Apache-2.0, from AionUi)

### Multi Agent Tools
* **Claude Squad**
    - https://github.com/smtg-ai/claude-squad
    - Claude Squad is a terminal app that manages multiple Claude Code, Codex (and other local agents including Aider) in separate workspaces, allowing you to work on multiple tasks simultaneously.

- [YYLO](https://github.com/yylo-dev/yylo) - Command-line orchestrator for coding agents with typed task, validation, merge, and release-readiness boundaries in isolated task worktrees
- [Ordewell](https://github.com/ordewell/ordewell) - Terminal CLI and TUI that turns one goal into an ordered, editable plan of coding agent tasks, then runs each task as its own session on the harness you pick per task with its own model and mode, accepting a task only when its completion marker appears in that runner output
- [Orbi](https://github.com/orbi-build/orbi) - Open-source agent that takes a labeled GitHub issue to a reviewed, merged pull request and a tagged release; also runs ops tickets

* **agent-manager**
    - https://github.com/YoanWai/agent-manager
    - agent-manager is a terminal UI that runs coding-agent CLIs such as Claude Code, Codex, OpenCode, Gemini CLI, Grok Build and Pi side by side, each in its own persistent tmux session, launching your own installed CLI unmodified so logins, subscriptions, config files and MCP servers carry over.
    - Live status for every session in one list, prompts sent into a session without attaching, optional per-session Git worktrees, and a full-file diff review whose line comments go back to the agent as one prompt
    - Apache-2.0, Go, runs on macOS and Linux, and on Windows inside WSL2

* **VibeDesk**
    - https://github.com/fxd-gif/vibedesk
    - VibeDesk is a Windows desktop app that runs several Claude Code CLI sessions side by side in real terminals, launching your own installed `claude` so your plan, settings and MCP servers carry over.
    - Live status for every session (working, waiting for you, done), permission prompts as cards you can answer on the PC or from a paired phone, optional per-session Git worktrees (Merge Studio, beta), a Git window, live preview and per-project memory as Markdown notes exposed to Claude over MCP
    - MIT, TypeScript (Electron), Windows 10/11

### Other Tools
* **Vibe Compiler (vibec)**
    - https://github.com/Strawberry-Computer/vibe-compiler
    - vibec is a unique compiler that processes markdown-based prompt stacks to generate code, tests, and documentation. It can compile itself through a bootstrap process, evolving its own implementation (bin/vibec.js) across numbered stages. The tool supports both static (.md) and dynamic (.js) plugins, maintains staged outputs in output/stacks/ for Git history, and aggregates the latest runtime version in output/current/ using a "Last-Wins" merge strategy.

* **AIChat**
    - https://github.com/sigoden/aichat
    - 6k stars, Rust-based

* **Cloi**
    - https://github.com/cloi-ai/cloi
    - AI CLI debugger

* **Sillage**
    - https://github.com/MarlBurroW/sillage
    - Self-hosted, mobile-first web UI that drives the native Claude Code and Codex CLIs on your own machine (replaces the terminal, not the agent)
    - Sessions that outlive the client, full-text search over every conversation, an IDE panel (file explorer, editor, diffs, terminal), a board the agents read through its own MCP server, and an installable PWA with push
    - MIT, TypeScript, single Docker container

* **subagent-tuner**
    - https://github.com/Kruhlikau/subagent-tuner
    - Mod for the Claude Code CLI that sets the model and reasoning effort of each subagent: asks first, recommends by task kind, or applies a saved default over the agent's request
    - MIT, TypeScript, no network calls

* **Session Panel for Claude Code**
    - https://github.com/bkaluza/vscode-claude-panel
    - VS Code extension with a sidebar panel for the Claude Code CLI sessions you run in terminals: live status (working, idle, needs you), running subagents and context usage for each session
    - Opens or resumes sessions in named, coloured terminals (optionally in a split editor group), switches between them with Cmd+1-9, and reopens them after a restart
    - MIT, JavaScript

* **agent-doctrine**
    - https://github.com/sisig-ai/agent-doctrine
    - Instructions, role prompts and skills that one sync installs into Claude Code, Codex, OpenCode, Cursor, Amp and others: a lead agent plans, delegates to implementer and reviewer subagents, and returns a tested PR
    - MIT, TypeScript (bun)

* **Ponder**
    - https://github.com/Quinnod345/ponder
    - Zero-dependency cognitive verification CLI (`npx @quinnod345/ponder`, `pip install ponder-cli`) and agent skill for Claude Code, Cursor, Codex and OpenClaw that enforces an 8-stage deliberation protocol across 4 adversarial lenses (`skeptic`, `builder`, `dreamer`, `empath`)
    - Records an append-only session ledger in `.ponder/sessions/` and requires 100% unit coverage and bounded novelty and churn before `ponder verify` exits 0
    - MIT, JavaScript (Node.js)

* **Open Walnut**
    - https://github.com/EvanZhang008/open-walnut
    - Self-hosted web console for Claude Code on your laptop and remote dev boxes: a daemon on each machine owns the `claude` processes, so sessions keep running when SSH drops (no tmux), and one browser page (phone too) shows every session and which ones wait for you, with a per-session diff
    - Also runs Codex, OpenCode and Goose on the local machine over ACP
    - MIT, TypeScript, macOS and Linux

* **pro-launch**
    - https://github.com/jack-reson8/pro-launch
    - Claude Code skill for taking a product from zero to one with phase gates: references, naming and trademark checks, style frames, a UI build loop, launch and shipping
    - MIT, Markdown and Python scripts

* **Trodden**
    - https://github.com/pzzaworks/trodden
    - Reads the session logs of Claude Code, Codex, OpenCode and 14 more agents, finds the files they looked for and never found, and writes signs to the real ones
    - MIT, Rust

* **Byheart**
    - https://github.com/pzzaworks/byheart
    - Tells code an agent looked up from code it wrote from memory, and checks the remembered imports against the installed packages, as a report or a hook
    - MIT, Rust

* **Unsaid**
    - https://github.com/pzzaworks/unsaid
    - Gives one prompt to several coding agent CLIs, or to one of them several times, and lists the decisions the prompt left open
    - MIT, Rust

## Unmaintained Tools

* **Codai**
    - https://github.com/meysamhadeli/codai
    - Written in Go
    - Requires an embedding API

* **MyCoder**
    - https://github.com/drivecore/mycoder

* **AIAssist** 
    - https://github.com/mehdihadeli/AIAssist
    - dotnet based, requires some dotnet installation

* **GPT Engineer**
    - https://github.com/AntonOsika/gpt-engineer
    - OSS precursor to Loveable

* **Smol AI**
    - https://github.com/smol-ai/developer
- [Ivy Tendril](https://github.com/Ivy-Interactive/Ivy-Tendril) - Open-source developer tool with an amazing desktop & web UI that handles parallel Git worktrees, programmatic verifications, and agent review loops
