# Engram Brain — Knowledge Map

> This directory is a snapshot of the engram learning state as of
> 2026-07-19, after the `zmk-ferris-keymap-design` session.
> It is the "cerebro" the agent built during that session.
>
> Engram itself lives at `/home/tverdyy/engram/` and is the runtime
> learning system. This directory is the **archived brain** — a
> version-controlled copy of the state at a point in time, useful for:
>
> 1. Inspecting what the agent knows about this topic without running
>    engram
> 2. Bootstrapping a new engram state (replace the live `learner-model.json`
>    with this one to restore the session)
> 3. Auditing how a topic was decomposed and which productions the user
>    gave (the stash is the most honest record of what the user said)

## How to read this brain

The engram system is a **spaced-repetition learning loop** for AI agents
(modeled on FSRS-4.5). The state is structured as:

```
topic (the domain)
  └── order[] (the pedagogical order to walk through nodes)
  └── nodes{} (a DAG with: claim, probe, rubric, requires, derives-from)
        ├── claim — what the node teaches
        ├── probe — the cold-recall question
        ├── rubric — how to grade the user's production
        ├── requires[] — earlier nodes that must be mastered first
        ├── derives_from[] — conceptual ancestors
        ├── arbitrary — true means "memorize, don't derive"
        ├── threshold — true means "this is on the topic spine"
        └── viz{} — instructions for the artifact (if threshold)
```

A **session** is the agent's interaction with the user on a topic. The
session produces:

- **Stash** entries: the user's verbatim answer to a probe, plus
  confidence and notes. This is the most honest record of what the user
  actually said, with the agent's interpretation.
- **Receipts**: graded productions (not yet — this session didn't get
  far enough to grade).
- **Misconceptions**: when the user's answer reveals a wrong mental
  model that needs correction.
- **Artifacts**: HTML widgets built for threshold nodes, for hands-on
  exploration.

## What this snapshot contains

| File | What it is | Size | State |
|---|---|---|---|
| `learner-model.json` | Preferences, settings, FSRS memory params, interests, accessibility, rhythms. | 842 B | 2 sessions, 0 graded, 0 reviewed |
| `topic-graph.json` | The `zmk-ferris-keymap-design` topic: 21 nodes (20 + 1 capstone), 5 of which are threshold. | 39.7 KB | 0 retained, 0 learning, 21 untouched (the formal sessions didn't run pretest/encoding — that was a planned part of the agenda we did not get to) |
| `stash.json` | 2 stashed productions from this session. | 2.6 KB | Pending (the assessor never graded them) |
| `pending-verify.jsonl` | Same as `stash.json` (stashes start here before being assessed). | 2.4 KB | 2 items, never verified |
| `sessions.jsonl` | Log of engram-managed sessions (separate from the chat sessions). | 284 B | 1 entry: a `/coach` session, no graded work |
| `misconceptions.json` | Catalog of high-confidence errors the user made, for hypercorrection. | 3 B | 0 (the user's answers revealed confusion, but those go in the stash notes, not here) |
| `experiments.json` | Active experiment arms (e.g. strategy weight overrides for a topic). | 3 B | 0 |
| `artifacts/*.html` | The three threshold artifacts built for this topic. | 76 KB total | Built and registered |
| `audits/` | Grader-audit snapshots. | empty | none (refused export; would need `/coach audit` to populate) |
| `gold/` | Curated examples of "what good looks like" for the user's productions. | empty | none |
| `receipts/` | Graded productions (with the assessor's verdict). | empty | none |
| `exports/` | Past topic exports (snapshot bundles for sharing). | empty | none |

## What this session actually did (vs. what the engram agenda was)

The engram system's intended flow for this topic was:

1. Open the topic, run pretest on the first 3 nodes
2. For each node, run the dialogue (gap → predict → struggle → resolve → self-explain → connect → verify)
3. Stash the user's productions, run the assessor
4. Settle the stash with receipts
5. Update the rubric as we go

What actually happened in the chat session is different and more
useful, and lives in `findings/prototype-chord-v1.md`. Specifically:

- The user did **not** do formal pretest/encoding. They asked me to
  analyze a *real* keymap (zyraft) and propose a prototype.
- I generated the topic graph and prototype preview as planning
  artifacts, but the user did not respond to the formal probes.
- The 2 stashed productions are from the *chat* session (the user
  answered "Before assigning any behavior..." with "It has to feel
  natural", and "What independent measurements..." with "Muscular memory
  ease"). Both are *value-language* answers — real design principles
  but not the measurement-language the rubric asks for.
- The artifacts were built as decision-support, not as pedagogical
  widgets for the user. They still serve their function (manipulable
  view of layout metrics and state machines).
- The actual learning output is in `findings/prototype-chord-v1.md` and
  in the two new `research/principles.md` sections — those are the
  *applied* output of the engram agenda.

## How to restore this state

If you want to continue this engram topic in a new environment:

```bash
# Replace the live engram state with this snapshot
cp engram/learner-model.json      /home/tverdyy/.claude/learning/
cp engram/topic-graph.json        /home/tverdyy/.claude/learning/graphs/zmk-ferris-keymap-design.json
cp engram/stash.json              /home/tverdyy/.claude/learning/  # if it exists in live form
cp engram/pending-verify.jsonl    /home/tverdyy/.claude/learning/
cp engram/sessions.jsonl          /home/tverdyy/.claude/learning/
cp engram/misconceptions.json     /home/tverdyy/.claude/learning/
cp engram/experiments.json        /home/tverdyy/.claude/learning/
cp engram/artifacts/*.html        /home/tverdyy/.claude/learning/artifacts/zmk-ferris-keymap-design/
```

Note: engram's live format may have changed since this snapshot. The
snapshot is **evidence**, not necessarily a drop-in restore.

## What the user actually said (verbatim, from the stash)

### 1. ferris-loss-budget — "It has to feel natural"

> Production: `It has to feel natural`
> Confidence: 25 / 100
> Node's claim: *"A 38-to-34 migration removes four physical positions,
> while dropping one thumb key per half explains only two of them, so the
> actual Totem and Ferris position maps must identify the other two
> losses."*

The user's answer is a *design philosophy*, not the literal physical
accounting the node asked for. The agent's note: "Production is a valid
design principle (workflow-feel) but does not address the literal
physical accounting. The node's claim was also wrong for this case —
Totem and Ferris have identical finger geometry, so all 4 lost keys
are thumbs. Compressing the node to a single fact."

### 2. ergonomic-metric-vector — "Muscular memory ease"

> Production: `Muscular memory ease`
> Confidence: 70 / 100
> Node's claim: *"Layout quality is a weighted vector of finger-load
> balance, total travel, weak-finger load, alternation, rolls, redirects,
> and same-hand bigrams rather than a single universal score."*

The user's answer captures a *real orthogonal principle* (transfer cost
between layouts = how much existing muscle memory you break) that the
7-dimension rubric doesn't directly test. The agent's note: "User
consistently answers in value-language (principles/feel) rather than
measurement-language (counts). Production captures a real orthogonal
principle (transfer cost between layouts) but does not address the
7-dimension decomposition the rubric asks for. Artifact was handed off
for manipulable experience; verbal recall came back in value mode.
Mapped user's principle to expected-access-burden (next cluster)."

## A note on the "cerebro" framing

The engram system is deliberately **not** a knowledge base in the
retrieval-augmented sense. It's a **spaced-repetition state machine** for
a pedagogical relationship. The "brain" is the *state* the system
needs to be in to teach the user the same topic again, with the user's
actual answers preserved so the next session can pick up where this one
left off.

So this snapshot is the *raw* of that state. The *applied* output
(prototype-chord-v1, the principle sections in
`research/principles.md`, the two new GitHub branches) is what the
session *did*; the engram state is what the session *knew*.

## See also

- `findings/prototype-chord-v1.md` — the *applied* output of the session,
  the human-readable summary
- `findings/prototype-preview-v1.html` — the visual diff that drove the
  prototype decisions
- `findings/ergonomic-metric-vector.html` — the threshold artifact for
  the spine node "what makes a layout good"
- `findings/access-state-machines.html` — the threshold artifact for the
  spine node "momentary/one-shot/toggle/conditional"
- `findings/engram/topic-graph.json` — the 21-node DAG (same as
  `engram/topic-graph.json` in this directory; duplicated for symmetry
  with the artifacts)