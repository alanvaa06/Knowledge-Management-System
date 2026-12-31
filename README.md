<div align="center">

# Knowledge Management System

**An Obsidian vault kit for LLM-powered knowledge bases — built on Andrej Karpathy's wiki framework, extended for domain experts who need their own thinking to stay sovereign.**

[![tests](https://github.com/alanvaa06/Knowledge-Management-System/actions/workflows/test.yml/badge.svg)](https://github.com/alanvaa06/Knowledge-Management-System/actions/workflows/test.yml)
[![License: MIT](https://img.shields.io/badge/license-MIT-green.svg)](LICENSE)
[![Claude Code](https://img.shields.io/badge/built%20for-Claude%20Code-d97757)](https://code.claude.com/docs)
[![Obsidian](https://img.shields.io/badge/vault-Obsidian-7c3aed?logo=obsidian&logoColor=white)](https://obsidian.md)
![Platforms](https://img.shields.io/badge/platforms-macOS%20%7C%20Linux%20%7C%20Windows-lightgrey)

[Quick start](#quick-start) · [Architecture](#architecture) · [Workflows](#workflows) · [Install](#install) · [Tests](#tests)

</div>

```mermaid
flowchart LR
    raw["raw/<br/>sources inbox"] -->|"/compile<br/>plan → your approval"| wiki["wiki/<br/>compiled knowledge"]
    wiki -->|"only when you ask"| output["output/<br/>artifacts"]
    notes["notes/<br/>your voice"] -.->|"cited and backlinked,<br/>never compiled"| wiki
    wiki --> answer(("answer<br/>in chat"))
    private["notes/private/"] -.->|"query time only"| answer
```

## Quick start

```bash
git clone https://github.com/alanvaa06/Knowledge-Management-System.git ~/tools/knowledge-management-system
cd /path/to/new-vault
bash ~/tools/knowledge-management-system/install.sh   # or install.ps1 on Windows
```

Then open the vault in Claude Code and run `/vault-init`. Full details, including PowerShell and re-runs, are under [Install](#install).

## The framework

Andrej Karpathy [described](https://gist.github.com/karpathy/442a6bf555914893e9891c11519de94f) a clean architecture for LLM-powered knowledge bases: raw sources land in one folder, an LLM compiles them into a wiki in another, and outputs flow into a third. The human curates. The LLM authors. Three folders: `raw/ → wiki/ → output/`.

That model assumes one role for the human: librarian. You bring sources in; the LLM organizes them.

## Where this departs

If you are also a domain expert — generating investment theses, drafting research arguments, codifying product strategy, developing legal positions, or shaping any work where your synthesis is the asset — you have a second role. That knowledge needs a home the LLM can reference but can't overwrite.

This kit keeps Karpathy's foundation and adds two folders:

- **`notes/`** — your handwritten, voice-preserving notes. Sacred. The LLM can cite and backlink them, but never compiles from them. Your knowledge enters the system on your terms.
- **`notes/private/`** — content that never leaks into persisted files. Invisible to compile and audit. You can pull it into any query alongside the full wiki, on demand, and the answer stays in chat unless you explicitly ask for a file.

Karpathy's model casts the human as librarian. This kit makes room for the human to also be a scholar — with strict walls so the two roles never bleed into each other.

## Architecture

Four folders, each with a single role:

| Folder | Role | LLM access |
|---|---|---|
| `raw/` | Inbox for unprocessed sources (PDFs, papers, decks, transcripts), plus research an agent saves for you under `raw/research/`. Delete a source after compiling it if you like | Read-only, except new files under `raw/research/` when you ask |
| `wiki/` | Compiled knowledge base. Flat, organized by domain, indexed by `_master-index.md` | Read + write (compile target) |
| `wiki/_log.md` | Append-only ops journal. What `compile`, `audit`, and `refresh-index` did, and when | Append one entry per run. Never rewritten |
| `notes/` | Your handwritten notes. Sacred — voice-preserving | Read + cite. Edits only via `/refine` (diff-and-confirm) |
| `notes/private/` | Private synthesis. Never persists | Read on demand during queries. Never written to wiki/output |
| `output/` | Artifacts you explicitly ask for | Write only when explicitly requested |

The directionality is one-way: `raw/ → wiki/ → output/`. `notes/` is a reference side-channel — the wiki cites and backlinks notes, never generates from them. `notes/private/` is a query-time side-channel — pulled in only when you ask, and only into the chat response.

Most rules are instructions: the operating manual (`CLAUDE.md`) and the slash commands tell Claude what it may do, and Claude follows them. `compile` refuses to write without your explicit approval of the plan. `audit` is read-only apart from its log entry; any fix it proposes goes through the same approval gate as `compile`. `refine` always shows a diff before touching `notes/`. `compile` and `audit` are instructed never to read `notes/private/`.

`raw/` is add-only, by instruction. Ask an agent to save research there (for example, "run /deep-research on X and save the findings to raw") and it creates a new `raw/research/<slug>/` folder; it never modifies, moves, or deletes what is already in `raw/`. `/compile` later treats that folder as one secondary source and cites the original URLs it gives. Earlier versions enforced a stricter rule with a Claude Code permission deny, `Edit(/raw/**)`, but it blocked every write, wanted ones included, and Claude Code permission rules cannot tell creating a file from changing one. For OS-level enforcement of any folder, enable Claude Code's [sandbox](https://code.claude.com/docs/en/sandboxing).

## What `notes/private/` unlocks

Private notes are where this architecture earns its keep. They never persist into the wiki or any output file, but they can be loaded into any query alongside the full compiled knowledge base.

That intersection — your private thinking colliding with the LLM's compiled knowledge, on demand, without contaminating either side — is the use case:

- **Stress-test an investment thesis** against the dozens of articles the wiki has compiled on a sector's market structure, regulatory environment, and competitive dynamics.
- **Pressure-test a business idea** against everything the wiki knows about adjacent markets, prior failures, and competitor moves.
- **Sanity-check a research argument** against the full corpus of papers and notes you've ingested on a topic.
- **Rehearse a strategic decision** by surfacing every relevant precedent, counter-argument, and constraint already captured in the wiki — without committing the decision itself to writing.
- **Develop a private hypothesis in the open** — keep working drafts, half-formed claims, and confidential context in `notes/private/`, and use the wiki as the sparring partner that knows your domain.

The wall stays intact. Private synthesis informs the answer; the answer stays in chat unless you ask for a file. The wiki never learns what you wrote in private, and your private notes never leak into anything you publish.

## Workflows

The kit ships with six vault-scoped slash commands and two skills, all loaded after install:

| Command / skill | What it does | What it writes |
|---|---|---|
| `/vault-init` | One-time interview that tailors `CLAUDE.md` to you | `CLAUDE.md`, `wiki/_master-index.md` |
| `/compile` | Turns pending sources in `raw/` into wiki articles, after you approve the plan | `wiki/` articles, `_master-index.md`, one `_log.md` entry |
| `/audit` · `/audit deep` | Read-only review of `wiki/`: links, duplicates, tag drift; `deep` adds contradictions, stale claims, orphans | One `_log.md` entry (fixes run as a separate approved pass) |
| `/refine <path>` | Voice-preserving editor pass on a `notes/` file | That note, only after you see the diff |
| `/refresh-index` | Rebuilds the master index from scratch | `_master-index.md`, one `_log.md` entry, after a diff |
| `/teach <topic>` | Multi-session Socratic tutor grounded in the wiki | `output/teach/<topic>/` |
| `teach-notebook` skill | One interactive HTML notebook per `/teach` topic | `output/teach/<topic>/notebook.html` |
| `vault-query` skill | Answers questions from the vault, citing every source | Nothing by default — the answer stays in chat |

<details>
<summary><b>Full behavior of each command</b></summary>

- **`/vault-init`** — one-time interview that tailors `CLAUDE.md` to you (your name, domains, tag policy, voice).
- **`/compile`** — process `raw/` into `wiki/`. A source is pending until some article lists it in its `Source` frontmatter, so compiled files can be deleted from `raw/` without being recompiled or breaking anything; `Source` stays as the provenance record. Plan-and-confirm: lists what it will write and which existing claims the new source contradicts, waits for explicit approval, then writes only the wiki articles, marks superseded claims with a `> [!warning] Superseded` callout, updates `_master-index.md`, and appends one `_log.md` entry.
- **`/audit`** — read-only review of `wiki/`. Surfaces broken wikilinks, duplicates, stale index entries, tag drift. `/audit deep` adds content-level checks: contradictions between articles, stale claims missing a superseded callout, orphans, data gaps. Reports only — never auto-fixes. The audit pass writes nothing but one `_log.md` entry; fixes you approve run as a separate gated pass and append their own entry.
- **`/refine <path>`** — voice-preserving editor pass on a `notes/` file. Fixes typos silently, flags unclear passages with `> [!question]` callouts, never paraphrases. Always shows a diff before applying.
- **`/refresh-index`** — rebuild `wiki/_master-index.md` from scratch. Shows a diff, waits for approval, then writes the index and appends one `_log.md` entry.
- **`/teach <topic>`** — multi-session Socratic tutor grounded in the wiki. New topic starts with a short mission interview and a diagnostic that places the user on a skill map (levels 0-5, tracked in `progress.md`); lessons run as one-question-at-a-time dialogue with strict, evidence-based level changes and spaced review; each session writes one lesson to `output/teach/<topic>/sessions/` (quiz answers folded under each question) and tracks progress in `progress.md`. Cites wiki articles, never touches `wiki/` or `notes/`. Ends by updating the topic's notebook.
- **`teach-notebook` skill** — turns a `/teach` topic into one interactive HTML notebook (`output/teach/<topic>/notebook.html`): a tab per session, quiz answers to reveal, an optional hands-on widget per session. A bash/PowerShell script rebuilds it from the session files every time; inside Claude it is published as an Artifact and republished to the same URL, elsewhere you open the file in a browser.
- **`vault-query` skill** — auto-fires when you ask the vault a question. Walks `_master-index.md` and wikilinks before answering, cites every source, defaults to chat output.

</details>

All commands live inside `<vault>/.claude/` after install — they exist only inside vaults that ran the kit. No global pollution, no name collisions.

## Install

Clone the kit anywhere on disk:

```bash
git clone https://github.com/alanvaa06/Knowledge-Management-System.git ~/tools/knowledge-management-system
```

Then run the bootstrap inside your target vault folder:

**POSIX (macOS/Linux/WSL/Git Bash):**
```bash
cd /path/to/new-vault
bash ~/tools/knowledge-management-system/install.sh
```

**Windows PowerShell (5.1, ships with Windows) or PowerShell 7:**
```powershell
cd C:\path\to\new-vault
powershell -ExecutionPolicy Bypass -File "$HOME\tools\knowledge-management-system\install.ps1"
```

The installer:
1. Copies `<kit>/templates/.claude/` → `<vault>/.claude/`
2. Drops a stub `CLAUDE.md` (still containing `{{placeholders}}`)
3. Caches the pristine template at `<vault>/.claude/.vault-init-template.md`
4. Drops `wiki/_master-index.md` (stub, rendered by `/vault-init`) and `wiki/_log.md`, the append-only ops journal (never overwritten on re-run)
5. Drops a vault-level `README.md`
6. Creates `raw/`, `wiki/`, `notes/`, `output/` if missing

After bootstrap, open the vault in Claude Code and run `/vault-init` — an interview fills in the `CLAUDE.md` template.

### Re-running the installer

If the target vault already has a `.claude/` or `CLAUDE.md`, the installer refuses unless you pass `--force`. With `--force`, it overwrites `.claude/`, `CLAUDE.md`, and the vault-level `README.md`, but never touches `raw/`, `notes/`, `output/`, or your wiki articles. `wiki/_log.md` is never overwritten (it is your history), and `wiki/_master-index.md` is replaced only if it still contains unrendered `{{placeholders}}`. The installer never creates or touches `.claude/settings.json`.

### Upgrading from a version with the `raw/` deny rule

Vaults installed before `raw/` became add-only have `"Edit(/raw/**)"` under `permissions.deny` in `.claude/settings.json`, and the installer never edits that file, even with `--force`. Remove that entry (or the whole file, if the rule was all it held) so agents can save research to `raw/research/`. Re-run the installer with `--force` to pick up the new `CLAUDE.md` template and commands, then `/vault-init force`.

## Tests

```bash
bash tests/render-template.test.sh
bash tests/install.test.sh
bash tests/assemble-notebook.test.sh
```

```powershell
powershell -ExecutionPolicy Bypass -File tests/render-template.test.ps1
powershell -ExecutionPolicy Bypass -File tests/install.test.ps1
powershell -ExecutionPolicy Bypass -File tests/assemble-notebook.test.ps1
```

Both renderers, and both notebook assemblers, are checked against shared fixtures, so a pass on both suites means they produce identical output. CI runs the bash suite on Ubuntu, on macOS with the stock bash 3.2, and on Windows (Git Bash), plus the PowerShell suite on Windows.

## License

MIT — see [`LICENSE`](LICENSE).
