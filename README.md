# Twitch Builds a Game — Bot

A Twitch bot that turns chat into shipped game changes. Viewers suggest features and fixes; an LLM agent implements them in the [game repository](https://github.com/joram/twitch-game); VeilStream deploys a preview of each branch; chat reviews the live build; and accepted changes merge.

This repo is the **bot** — the orchestrator that connects Twitch, OpenAI, GitHub, and VeilStream. The game itself lives in [`joram/twitch-game`](https://github.com/joram/twitch-game) (web frontend + Rust/WASM).

> **Status:** Early / pre-launch. Architecture and workflow are defined; implementation is in progress.

---

## How it works

Each change follows the same loop:

```
Chat prompt → LLM implements change → GitHub branch → VeilStream preview → Review period → Poll → Accept or reject
```

1. **Prompt** — Twitch chat submits a request (feature, fix, tweak, etc.).
2. **Implement** — The bot sends context to OpenAI; the model produces a code change against `joram/twitch-game`.
3. **Branch** — The bot opens a branch on the game repo and pushes the change.
4. **Preview** — VeilStream creates a preview environment from that branch and returns a live URL.
5. **Review** — Chat gets a review window to play with the preview before any decision is final.
6. **Poll** — After the review period, a timed poll runs. Chat votes to **accept** or **reject** the change.
7. **Outcome** — Accepted branches merge (or are otherwise promoted); rejected branches are discarded and the game stays on the last accepted state.

The review period exists so voters are reacting to something they have actually tried, not just a description in chat.

---

## Architecture

```
┌─────────────┐     ┌──────────────────┐     ┌─────────────┐
│ Twitch chat │────▶│  twitch-builds-  │────▶│   OpenAI    │
│  (prompts,  │◀────│  a-game (bot)    │◀────│   (agent)   │
│   votes)    │     │     [Python]     │     └─────────────┘
└─────────────┘     └────────┬─────────┘
                             │
              ┌──────────────┼──────────────┐
              ▼              ▼              ▼
       ┌────────────┐ ┌────────────┐ ┌────────────┐
       │   GitHub   │ │ VeilStream │ │ twitch-game│
       │  branches  │ │  previews  │ │  (target)  │
       │  & merges  │ │            │ │ Web+Rust/  │
       └────────────┘ └────────────┘ │    WASM    │
                                     └────────────┘
```

| Component | Role |
| --- | --- |
| **Twitch** | Input (prompts) and governance (review-period discussion, accept/reject poll) |
| **OpenAI** | Interprets chat intent and generates code changes |
| **GitHub** | Source of truth for the game; bot pushes branches and merges accepted work |
| **VeilStream** | Builds and hosts a preview URL for each branch so chat can test before voting |
| **`twitch-game`** | The game repo the bot edits — not this repo |

---

## Review & voting

When a VeilStream preview is live:

1. The bot announces the preview URL in chat.
2. A **review period** runs — duration TBD. Chat can play the build and discuss it; no binding vote yet.
3. When the review period ends, a **timed poll** opens. Viewers vote accept or reject.
4. Poll result determines whether the branch is merged or dropped.

Exact poll duration, vote weighting, and tie-breaking are not finalized yet.

---

## External integrations

### Twitch

- Connect to the target channel's chat (IRC and/or EventSub — TBD).
- Parse prompts and poll votes.
- Post status updates: branch created, preview ready, review period start/end, poll open/closed, outcome.

### OpenAI

- Send chat prompt plus relevant game-repo context.
- Receive structured change output (files, diffs, or tool calls — implementation TBD).
- Model and prompting strategy TBD.

### GitHub

- Target repository: [`joram/twitch-game`](https://github.com/joram/twitch-game).
- Create a branch per change, commit, push.
- On accept: merge (or open PR — TBD).
- On reject: abandon the branch.

### VeilStream

- Create a preview environment from each pushed branch ([`environment_create_from_branch`](https://app.veilstream.com) / `environment_prepare` via MCP).
- Wait for deployment; surface the preview URL to chat.
- Tear down or retain stale previews — policy TBD.

---

## Related repositories

| Repo | Purpose |
| --- | --- |
| [**`joram/twitch-game`**](https://github.com/joram/twitch-game) | The game — web UI + Rust/WASM. Edited by the bot. |
| **`joram/twitch-builds-a-game`** (this repo) | The Twitch bot and orchestration layer. |

---

## Contributing

This project is aimed at developers who want to help build the bot itself — integrations, prompt plumbing, poll logic, error handling, observability.

The codebase is not scaffolded yet. If you are interested before the first commit lands, open an issue describing what you would like to work on (Twitch adapter, GitHub client, VeilStream hooks, poll state machine, etc.).

---

## Open questions

- Review period length and poll duration
- How chat submits prompts (command, keyword, queue, cooldowns)
- Merge strategy (direct to `main` vs PR)
- VeilStream project linkage and preview lifecycle
- Moderator overrides and failure recovery (LLM error, deploy failure, tie vote)

These will be resolved as the bot is implemented.
