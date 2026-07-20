# Personal OS

A personal AI operating system built on **Claude Code**: ten on-demand and scheduled
automations that share one Notion workspace, one Obsidian-style vault, and one brand
system. Each automation is a small, specialized agent; together they cover the weekly
operating loop of a knowledge worker, from the morning inbox to competitive research to
the Friday exec deck.

> **Demo data notice.** This repository is a portfolio build. The vault is populated with a
> synthetic sample persona and generic contact names, not real personal data. Notion
> database IDs are inert without workspace authentication. Raw source documents are kept
> out of the repo (`.gitignore`).

## What it is

The system treats a Markdown **vault** as a persistent, compounding wiki (the Karpathy
wiki pattern) and **Notion** as the structured, browsable mirror. Every automation reads
context from the vault, does its job through MCP tools (Notion, Gmail, Calendar, Chrome)
and sub-agents, writes deliverables to `outputs/`, and files what it learned back into the
vault so the whole system gets smarter over time.

A single "soul" file defines the agent's voice and priorities, and every automation speaks
in that voice.

## Architecture

```mermaid
flowchart TD
    subgraph Sources["Inputs (MCP + files)"]
        GM[Gmail]:::io
        CAL[Calendar]:::io
        CHR[Chrome]:::io
        WEB[Web search]:::io
        INB[inbox/ drops]:::io
    end

    subgraph Core["Orchestrator (Claude Code)"]
        SOUL[soul.md voice + priorities]:::core
        VAULT[(Vault wiki<br/>Markdown)]:::core
        NOTION[(Notion<br/>9 databases)]:::core
    end

    subgraph Autos["10 Automations"]
        A1[01 Sprint Tracker]
        A2[02 Morning Brief]
        A3[03 Market Pulse]
        A4[04 Research Team]
        A5[05 Personal CRM]
        A6[06 Meeting Intel]
        A7[07 Email Triage]
        A8[08 Expense Wrangler]
        A9[09 Content Machine]
        A10[10 Weekly Exec Report]
    end

    Sources --> Autos
    SOUL --> Autos
    Autos <--> VAULT
    Autos <--> NOTION
    A3 --> A4
    A5 <--> A6
    Autos --> A10
    A10 --> OUT[Branded deck + Notion summary]:::io

    classDef io fill:#F4F5F9,stroke:#CFD3DE,color:#1A1A2E;
    classDef core fill:#0C1651,stroke:#0C1651,color:#FFFFFF;
```

## The ten automations

| # | Command | What it does | Notion DB |
|---|---------|--------------|-----------|
| 01 | `/sprint-tracker` | Reads the Progress board, writes a standup, logs velocity | Progress Tracker |
| 02 | `/morning-brief` | Daily digest: email + calendar + Notion, filtered by priorities | Daily Briefs |
| 03 | `/market-pulse` | Daily competitive intel: scrape pricing/product, web-search news, tag Action/FYI | Market Scans |
| 04 | `/research-team` | Adaptive multi-agent research: designs a team per question, reuses `patterns/`, ships a branded deck | Research Runs |
| 05 | `/personal-crm` | Contact memory + Monday follow-up sweep, drafts emails as Gmail drafts | Personal CRM |
| 06 | `/meeting-intel` | Pre-meeting dossiers + post-meeting processing (Whisper for audio) | Meeting Notes |
| 07 | `/email-triage` | Classifies unread mail, drafts replies; privacy rule keeps raw email out of the vault | Email Triage |
| 08 | `/expense-wrangler` | Receipts + bank imports into a branded monthly Excel with **all-real formulas** | Expenses |
| 09 | `/content-machine`, `/content-plan` | 3-agent pipeline (Researcher → Writer → Editor) → platform-native content in-voice | Content Library |
| 10 | `/weekly-exec-report` | Capstone: aggregates all nine into a branded 7-slide Friday deck | (reads all) |

## How it works

- **Vault as memory.** One topic per page, `[[wiki links]]`, YAML frontmatter. An `index.md`
  is read first; a `log.md` is append-only. Automations update it like memory.
- **Notion as the structured mirror.** Nine databases under one parent page, each with
  purpose-built views (boards, calendars, filtered tables).
- **Multi-agent where it pays.** The Research Team and Content Machine fan out to sub-agents
  with an approval gate before spending tokens, then reconcile findings. Reusable research
  architectures are saved to `patterns/` so the next similar question is faster.
- **Branded deliverables.** Decks via `python-pptx`, spreadsheets via `openpyxl` with real
  Excel formulas (SUMIFS / QoQ), PDFs via `reportlab`, all on one navy + terracotta palette
  with a logo on every artifact.
- **Safety by design.** Email is only ever drafted, never sent. No bank credentials are
  entered anywhere (CSV/PDF import instead). Raw email bodies never touch the vault. Every
  automation degrades gracefully when a data source is empty instead of erroring.

## Tech stack

- **Claude Code** (agent runtime, slash commands, sub-agents, hooks)
- **MCP tools:** Notion, Gmail, Google Calendar, Claude-in-Chrome, web search
- **Python:** `python-pptx`, `openpyxl`, `reportlab`, `matplotlib`, Whisper (audio)
- **Vault:** Obsidian-compatible Markdown

## Repository layout

```
CLAUDE.md                  # orchestrator: identity, protocols, routing table
soul.md                    # agent voice + priorities
.claude/commands/          # one slash command per automation
work/NN-name/CLAUDE.md     # per-automation spec (design + implementation notes)
vault/                     # the compounding wiki (me, business, people, projects, research)
outputs/                   # branded deliverables (decks, Excel, one-pagers)
scheduler/schedule.md      # cron schedule definitions
brand/                     # brand config, templates, logo
```

## Sample deliverables

- `outputs/research-team/2026-07-20/` — two branded research decks (humanoid robotics; listed
  football clubs) produced by the multi-agent pipeline, each with a positioning chart.
- `outputs/reports/expenses-2026-07.xlsx` — the 4-sheet expense workbook, every total a live
  formula.
- `outputs/reports/weekly-exec-2026-07-21.pptx` — the capstone 7-slide weekly deck.

---

Built with Claude Code as a demonstration of agentic system design: many small agents, one
shared memory, one voice.
