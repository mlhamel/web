+++
title = "Turning my dotfiles into an opencode toolkit"
date = 2026-10-22
description = "How my dotfiles repo stopped being just shell config and became a portable opencode toolkit: one versioned home for agent rules, commands, skills, and plugins — and the layering principle that keeps every session's context lean."
[taxonomies]
tags = ["ai", "opencode", "dotfiles", "tooling"]
[extra]
toc = true
+++

For about a decade, my dotfiles were exactly what you'd expect: a Rakefile that reinstalls Homebrew packages on a new Mac, a fish config from 2016, a list of atom packages nobody remembers installing. Configuration files, sitting quietly in a repository, waiting to be cloned.

Then AI coding agents happened, and the most valuable configuration I own stopped being my shell. It's the rules my agent follows, the skills it can load mid-conversation, the slash commands it answers to, the plugins that nudge it — and me — when we get sloppy. That configuration deserves everything my aliases always had: versioning, portability, and review.

The git log reads like a diary of my setup: fish configuration in 2016, a Rakefile for restoring installed packages in 2017, a dependencies bump in 2022. A decade of quietly keeping the machine reproducible.

So in October 2026 I did something slightly unusual to the repo: I merged in a second, completely unrelated git history. The old Homebrew-based dotfiles and a brand-new [opencode](https://opencode.ai/) toolkit now coexist in the same repository — separate directories, no shared files. It's the kind of thing you're told not to do with git, which is exactly why it felt right: the two histories had nothing to say to each other, but they belong to the same person and the same job — making a fresh machine feel like home.

That merge is the moment my dotfiles stopped configuring tools and started configuring collaborators.

The whole thing boils down to one sentence, which I keep in the README as a demo talking point: **everything I need to work with AI agents lives in one versioned repo — rules, commands, skills. Portable in ten seconds.** Here's what's inside, and more importantly, the principle that holds it together.

## The layering principle

The constraint that shaped every decision in this repo: **agent configuration is not like editor configuration, because the agent reads it.** Every always-loaded file burns context tokens in every single session. A rule you need once a week doesn't deserve a seat in every conversation — but the agent also can't follow rules it never sees.

So the toolkit is organized as three layers, each with different loading semantics:

| Layer       | Loaded        | Purpose                                          |
| ----------- | ------------- | ------------------------------------------------ |
| `AGENTS.md` | every session | lean rules + one-line index of commands/skills   |
| `skills/`   | on demand     | the deep knowledge; agent reads it when relevant |
| `commands/` | when typed    | thin triggers: "load skill X, then do Y"         |

- **`AGENTS.md`** is the constitution. It's loaded in every session and kept lean on purpose: working style, commit discipline, and a compact index of what else exists in the toolkit.
- **`skills/`** holds the deep docs — the bless/new playbooks, a per-language scaffolding reference, the token-efficiency playbook, even a maintenance playbook for the dotfiles repo itself. They're loaded on demand via the skill tool, so they cost zero tokens until the moment they're relevant.
- **`commands/`** are typed in the TUI and stay tiny — five to ten lines. All the maintainable knowledge lives in `SKILL.md` files.

The pattern, compressed to two words: **commands trigger, skills document.**

There's a subtle second problem the layering solves: discoverability. An agent can't ask to load a skill it doesn't know exists. So `AGENTS.md` carries a compact index — one line per command or skill, just enough vocabulary to know what to ask for — while the skills themselves stay out of context until they're relevant. A table of contents that is free until needed.

The layout that falls out of it:

```text
opencode/
├── README.md                  # Human-facing docs (you are here)
├── AGENTS.md                  # Agent rules. Loaded in EVERY session. Keep lean.
├── agent_sssm_instructions.md # SSSM discipline: STATE.md logbook, selective reads, atomic actions, visible progress. Loaded in EVERY session.
├── opencode.json              # Global permissions (relaxed posture)
├── agents/                    # Custom agents
│   ├── ask.md                 #   read-only Q&A primary agent
│   ├── build-flash.md         #   fast-build primary agent (glm-5.3-flash:cloud)
│   ├── build-local.md         #   primary agent on the local Qwen3 4B
│   ├── diagrams.md            #   Mermaid diagram maintainer
│   └── review.md              #   cross-model code reviewer
├── commands/                  # Thin triggers, typed in the TUI
│   ├── bless.md               #   /bless  → bootstrap any cloned repo
│   ├── new.md                 #   /new    → scaffold a fresh project
│   ├── grill-me.md            #   /grill-me → stress-test an idea
│   ├── diagrams.md            #   /diagrams → update architecture diagrams
│   ├── director-*.md          #   /director-* → state workflow
│   └── session-handoff.md     #   /session-handoff → Obsidian checkpoint
├── bin/                       # CLI utilities (on-demand, not in every session)
│   └── oc-tokens              #   token-efficiency report
├── skills/                    # Deep docs, loaded ON DEMAND via the skill tool
│   ├── workflow/SKILL.md      #   bless/new playbooks
│   ├── scaffolding/SKILL.md   #   per-language scaffolder reference
│   ├── grill-me/SKILL.md      #   opt-in, stateless interview entry point
│   ├── grilling/SKILL.md      #   round-based interview workflow
│   ├── token-optimization/SKILL.md #   token-efficiency playbook
│   └── dotfiles/SKILL.md      #   maintenance playbook for this repo
├── plugins/                   # JS plugins
│   ├── director.js            #   director state
│   ├── session-logger.js
│   ├── review-enforcer.js
│   └── session-nudger.js
├── install.sh                 # Deploy: symlink into ~/.config/opencode
├── setup-director.sh          # Optional: Director binary + opencode wiring
└── setup-ollama.sh            # Optional: ollama gateway + pinned models
```

The test I apply to every new personal rule: does this need to be in every session's context? If no, it goes in a skill. Most things don't, which is why `AGENTS.md` fits on one screen and the skills directory is where the real weight sits.

Since it's the one file the agent reads every session, it's worth showing what makes the cut. The working-style rules are short and checkable: plan first, then build; never commit unless I explicitly ask; run the tests and the linter before claiming anything is done; no comments in code unless asked. Every rule is phrased as something the agent can verify about its own behavior — a rule the agent can't check is a rule it will happily hallucinate following.

## Thin triggers: the repo bootstraps itself

My favorite property of this layout: commands are so cheap that the toolkit can bootstrap its own users.

`/bless` — point it at any repository and it analyzes the unknown codebase, codifies its conventions in a generated `AGENTS.md`, and proposes a project-level `opencode.json` with safe permissions, applying after my approval. That's how unfamiliar projects get onboarded.

`/new` — scaffolds a fresh project from scratch using official tooling only: `uv init`, `cargo new`, `npm create`, `go mod init`. Never hand-rolled scaffolding. Tests get written, and then the finished project gets blessed too, so even a brand-new repo starts with the agent and me on the same page.

Here's `/bless` in its entirety, the whole command:

```text
---
description: Bootstrap the current repo for agent-driven development
---

Load the `workflow` skill, then bless this repository following its bless
playbook: analyze the repo, propose AGENTS.md and a project opencode.json,
apply after my approval.
```

Five lines, frontmatter included. Everything that makes `/bless` smart lives in `skills/workflow/SKILL.md`, which cost nothing until the moment I typed the command.

The demo script I keep in the README tells the story in three moves: clone this repo and deploy in ten seconds; clone any random repo into `/tmp`, run `/bless`, and watch it codify an unknown codebase's conventions; start a scratch project with `/new` and get idiomatic scaffolding that blesses itself. Three commands, zero configuration, and any machine is ready to work.

And `/grill-me` — stress-test an idea through a stateless interview before committing to it. Questions arrive in rounds, each with a recommended answer; the interview writes no files and starts nothing. It's adapted from [Matt Pocock's grill-me skill](https://github.com/mattpocock/skills), and it has quietly become the way anything non-trivial starts around here. This very blog post, for instance: the angle, the title, the structure, the tags, and even the word count were settled in a grill-me interview before a single sentence got written.

One design choice worth naming: **relaxed global, strict per-project.** My global `opencode.json` keeps a relaxed permission posture — my repos, my machine. `/bless` generates strict per-project configs (`edit: ask`) for anything unfamiliar. Friction where it earns its keep, none where it doesn't.

## Keeping the agent honest: cross-model review

The custom agents are a small cast. `ask` is a read-only Q&A primary agent — `edit` and `bash` both denied — for the times I want an explanation instead of a change; it's a Tab press away. `diagrams` keeps the Mermaid architecture diagrams under `docs/diagrams/` in sync with the code, canonical node IDs and a render check included. But the one that earns its keep daily is `review`.

The premise: a reviewer with a genuinely independent perspective catches blind spots the author shares. Two models from the same family make the same mistakes for the same reasons. So the reviewer subagent is pinned to a different model family than the one that wrote the code:

```yaml
mode: subagent
model: ollama/kimi-k2.7-code:cloud
temperature: 0.1
steps: 10
permission:
  edit: deny
  bash:
    "*": deny
    "git diff*": allow
    "git log*": allow
    "git show*": allow
```

While the build agent runs `glm-5.3:cloud`, review runs `kimi-k2.7-code:cloud` — different family, different biases. The reviewer is also budget-constrained: one `git diff` up front, at most five tool calls, then write the review. The budget isn't stinginess; a reviewer that can gather context forever will spiral instead of committing to an opinion — ask me how I know. Findings come severity-tagged — `[critical]` `[major]` `[minor]` `[nit]` — and it ends with a verdict: APPROVE, REQUEST CHANGES, or COMMENT.

But the weak link was never the reviewer. It was me, remembering to ask. So the toolkit also ships `review-enforcer.js`, a plugin that closes the loop:

- Sessions that make substantive edits are tracked as "dirty".
- A user message arriving while dirty gets an injected nudge: run `@review` on the outstanding changes first.
- End of turn while dirty gets an injected gate: report the reviewer's verdict, or explicitly state why review is waived, before claiming the work done.

The design word is **injection**. Not blocking, not permission-denying — injected text. A misfire costs a paragraph of context instead of wedging a session. Opt out with `REVIEW_ENFORCER=0` and it's gone.

The rule in `AGENTS.md` reads: after substantive edits, run `@review` and report its verdict — or say why review is waived. The review-enforcer plugin will remind you; don't make it. That last clause is doing a lot of work. The rule sets the standard, the plugin enforces it, and the phrasing tells the agent that getting nudged is its own failure.

Then the humbling part. In October 2026 I found the review gate had silently stopped working. An opencode upgrade had renamed `client.prompt.add` to `session.prompt` in the plugin SDK, and every verdict-gate call was throwing straight into the plugin's error swallow. Nothing crashed. Nothing warned. The rule was still in `AGENTS.md`; the enforcement just wasn't there anymore.

What caught it was a smoke test: run the plugin A/B against a live `opencode serve`, compare injections. Baseline showed none; after the fix, the gate fired again. Lesson I now apply to everything in `plugins/`: **enforcement tools need their own verification.** Trust nothing that fails silently.

Then opencode v2 shipped, days after this post went up, and ran the same play across the entire plugin layer: the plugin directory became `plugins/`, part injection became prompt hooks, `session.idle` became `session.execution.*` events, and `ctx.event.subscribe` became a server-wide stream — every per-location instance now verifies the session's location, or every injection fires twice. Four plugins ported in one sitting, and the failure mode never changes: nothing crashes, enforcement just quietly evaporates. Turns out the lesson wasn't about one bad upgrade. It's the cost structure of an enforcement layer — every API underneath it is a promise someone else is allowed to break.

## Measuring the burn: token efficiency as a loop

opencode records per-session token accounting in a SQLite database (`~/.local/share/opencode/opencode.db`). The toolkit ships `oc-tokens`, a report generator over that DB: top sessions by input tokens with a per-session cache-read/input ratio, an automatic zero-cache burn flag (cache-read 0 on inputs of 100k tokens or more), spiral detection (sessions above a message-count threshold), per-agent/model efficiency, and health baselines. Read-only, safe to run while opencode is live.

It runs on a cadence — weekly, or after any model or agent change — with flags to narrow the window: `--days 7` for the last week, `--spiral` to tune the loop-detection bar. The report's whole job is to make outliers obvious: which sessions ate the tokens, which agents and models are actually efficient, and what a healthy session even looks like on this setup.

Run it and the findings jump out. Session sprawl: the top four sessions carried roughly **89% of all input tokens**, running 200–1000+ messages against a healthy average of about eight. The worst offenders were review loops where a gemma4 reviewer talked itself in circles — 877 and 839 messages in a single session. The per-agent and per-model sections are how I knew where to look: the reviewer's sessions dwarfed everything else in the report while the rest of the work sat near the healthy baseline.

That report turned token efficiency from a vibe into a loop: **measure → find the outlier → fix → re-measure.**

The fixes that came out of it were concrete. Steps caps to stop spirals. A tighter review prompt. A model swap — that's when review moved to Kimi. Routing cheap calls to a lighter model — the v2 config key is `agents.title.model` — and tool-output caps so a single search can't dump a whole dataset into context:

```json
{
  "model": "ollama/glm-5.3:cloud",
  "agents": {
    "title": {
      "model": "ollama/glm-5.2:cloud"
    }
  },
  "tool_output": {
    "max_lines": 400,
    "max_bytes": 20480
  }
}
```

Plus ingestion boundaries: search respects `.gitignore`/`.ignore` semantics, so ignored junk — `node_modules`, build dirs — never lands in context in the first place.

There's a routing story underneath the numbers, too. Every model call goes through a local ollama gateway — the cloud models my agents actually run, plus a local escape hatch for offline days: `qwen3:4b`, a few gigabytes of RAM, with a dedicated `build-local` primary agent pinned to it. The routing table in `opencode.json` decides who runs what, and one config change re-points everything.

The most behavioral fix was `session-nudger.js`, a plugin that turns the playbook's session discipline into an enforced rule. At end of turn, a top-level session that crossed a new 25-turn band gets a one-shot nudge: checkpoint via `/session-handoff`, then start a fresh session. The v2 plugin API lost the per-message signals, so the plugin counts turns in memory from execution events — one turn is roughly two messages, which makes 25 turns the old 50-message bar by another name. The nudge reply is capped at two sentences, so the nudge turn only adds one short assistant reply on top of the usual context re-send.

Which brings up an honest tradeoff: each nudge is a full turn, so on very long sessions the plugin re-sends the context once to warn you about context re-sends. The README calls it "immediacy over economy, deliberately." I like that the toolkit keeps its own tradeoffs written down where I can reread them.

And the auditor itself got audited. When opencode v2 switched its database schema in late October, the v1 `session` and `message` tables froze mid-switch — and because oc-tokens opened the DB with `immutable=1` in the name of read-only safety, it silently skipped the write-ahead log as well. The weekly audit had been reading a museum: every v2 session invisible, the numbers a photograph of the day before the upgrade. The port reads the v2 `session_v2`/`session_message` tables, opens `mode=ro` WAL-aware with an immutable fallback, and reconciles the frozen v1 tables through a per-session max view — restoring 146 sessions and 174.5M input tokens, including a stale trial row that had quietly erased 3.22M of them and five never-migrated @review sessions that would have vanished outright. Read-only, it turns out, was never the same thing as reading something true.

The loop is still running, and it turned on the tokens themselves. In November I capped every model's context window at 65,536 tokens, with auto-compaction firing at 49,152 and a 16,384-token recent tail kept — a deliberate budget that pairs with the session discipline: keep the live window short, carry session state in a `STATE.md` logbook instead. Verification stays the move: under the earlier regimes the compaction trigger's median landed within 21 tokens of where it was designed, and the new 49k trigger waits on the same multi-day re-measure.

## Ten seconds to a working machine

The deploy story is two commands:

```bash
git clone https://github.com/mlhamel/dotfiles.git ~/dotfiles
~/dotfiles/setup.sh
```

`setup.sh` chains the whole thing: install the opencode binary if missing, symlink the config into `~/.config/opencode`, wire Director, install apt packages on Debian/Ubuntu, bring up the ollama gateway and pull every model the routing table names. Each step has a `SKIP_*` env var, and each one is idempotent — run it twice, nothing breaks.

Even the config deploy is polite: `install.sh` symlinks the directory into place, and if a real `~/.config/opencode` already lives there it gets backed up first instead of clobbered. opencode v2 drops machine-local state next to the config too — `cli.json`, and a `service.json` that holds the service password — so both are gitignored: the repo stays portable, and the password stays off GitHub. The README keeps a prerequisites table for everything that isn't self-contained — which commands need the mermaid CLI, which need the Director binary, which need the Obsidian vault — and, crucially, what happens when each one is missing.

One detail I'm quietly proud of: `setup-ollama.sh` takes its model list from `providers.ollama.models` in `opencode.json` — the same list that drives model routing. The routing table is the single source of truth, so the pulled set of models can't drift from the configured set.

And the cardinal rule for every plugin: **a broken hook must never break a session.** Director state and Obsidian session logging are machine-local conveniences with their own prerequisites; without them, the commands fail harmlessly and the plugins no-op. When the vault is there, `/session-handoff` checkpoints the conversation into an Obsidian session note — the vault gets the narrative, the changelog gets the facts, and a fresh session starts clean instead of dragging a scrollback problem behind it. The portable core — rules, commands, skills, `/bless`, `/new`, `@ask`, `@review` — works on any fresh machine. Features appear when their prerequisites do; nothing ever wedges.

Even removal is done politely: the Warp notification plugin only shipped the V1 plugin API, which opencode v2 refuses to load — a warning on every startup — so it's gone for now, with a removal note in the README to re-add the `plugins` array entry once Warp publishes a V2-compatible release.

## Design decisions

- **Split docs.** The README is maintenance and rationale for me; `AGENTS.md` and skills are behavior for the agent. One doc for both audiences bloats agent context — and human patience.
- **Relaxed global, strict per-project.** My own repos stay friction-free; unfamiliar ones get blessed with `edit: ask`.
- **Official scaffolders only.** Never hand-roll what `uv init`, `cargo new`, `npm create`, or `go mod init` already provide.
- **Enforcement by injection, not blocking.** Misfires cost a paragraph, not a session.
- **Verify the verifiers.** The review gate needed a smoke test; the token audit needed its own audit. Trust nothing that fails silently.

The extension path is deliberately boring: a new workflow is a thin command (under ten lines) plus a section in a skill; a new personal rule goes into `AGENTS.md` only if every session needs it — otherwise, it's a skill.

And the repo maintains itself the way it tells other repos to be maintained: a `dotfiles` skill holds the playbook for its own changes, prek runs markdownlint, shellcheck, and prettier in CI on every push, and every notable change lands in a dated changelog with its commit hash. The toolkit eats its own cooking.

My dotfiles used to describe how I like my terminal. Now they describe how I like to work — and something reads that description at the start of every session, checks it against what it's about to do, and occasionally gets told to slow down by a plugin until a different model family signs off on the work.

Clone it, fork it, steal the layering: [github.com/mlhamel/dotfiles](https://github.com/mlhamel/dotfiles).

## References

- [mlhamel/dotfiles — the opencode toolkit](https://github.com/mlhamel/dotfiles)
- [opencode](https://opencode.ai/)
- [Matt Pocock's skills (source of grill-me)](https://github.com/mattpocock/skills)
- [ollama](https://ollama.com/)
