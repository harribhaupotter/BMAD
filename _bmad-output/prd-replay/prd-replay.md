---
title: "Replay"
template: prd
label: "Initiative PRD"
version: 1.5.0
status: final
created: "2026-12-21"
updated: "2026-12-21"
sources:
  - ../brief-bmad-replay/brief-bmad-replay.md
---

# Replay

## Table of Contents

- [Problem and users](#problem-and-users): what Replay is, who it serves
- [OKRs](#okrs): how version one is graded
- [Scope and non-goals](#scope-and-non-goals): in, later, never
- [Invariants](#invariants): rules every epic keeps
- [Shared nouns and seams](#shared-nouns-and-seams): change, commit, stamp, log
- [Journeys](#journeys): developer records, viewer replays
- [Capabilities Matrix](#capabilities-matrix): capabilities to epics and OKRs
- [Epic map](#epic-map): E01 to E06
- [Deferred decisions and risks](#deferred-decisions-and-risks): open questions

## Problem and users
This document is for the people and coding agents who build Replay. It builds on the [Replay brief](../brief-bmad-replay/brief-bmad-replay.md) and changes its core promise: Replay no longer blocks commits; it flags each commit that has no stamp.

Finished code hides the thinking behind it. A reader cannot tell which thought led to which code, where the code drifted from the plan, or whether the developer asked for something or the AI chose it.

Replay is a new, installable, deterministic tool for BMAD projects built with Claude Code. It records a person's explanation of every change, never blocks a commit, flags every commit that has no stamp, and opens a browser view that traces code back to decisions. It uses no AI model.

- **Developers who build with AI agents** install Replay, record as they work, and want others to understand their project.
- **Viewers with a technical background** read code but may not know BMAD or the project. They explore a recorded project alone.

The author also builds Replay to learn how BMAD works.

The end goal: anyone who uses Replay can tell what a project is, how it was built and why it was built, from a visual journey instead of long READMEs and manuals.

Version one is about the viewer, who can also be the developer reviewing their own project. Replay works as a deterministic, human-judged eval: from the cited chats, log and commits, the viewer judges whether the developer is reliable and whether the work was all AI or shaped by the developer's own input, edits and features. This separates developers from vibe coders.

## OKRs
**Objective 1 — The code explains itself through its journey.** A reader understands what happened and how, without long READMEs, which can deceive.

Judge: the developer, on their own projects built after Replay v1 is ready.

| ID | Measure | Today | Passable | Good | Excellent | How measured, when read | Epics |
| --- | --- | --- | --- | --- | --- | --- | --- |
| OKR-1 | **Trace coverage:** share of lines in the final code that lead to a change, its decision and prompt (code from before recording excluded) | None | 90% | 99% | 100% | Replay counts it at the build of each replay | E02, E03, E04 |
| OKR-2 | **Clone to story:** time from `git clone` to an open dashboard | None | 10 min | 3 min | 1 min | Timed by the judge per project | E01, E03 |
| OKR-3 | **Recorded end to end:** projects that replay from the first to the last commit | 0 | 1 | 3 | 5 | Count after each project ends | All |
| OKR-4 | **Cold reader:** a person new to the project explores the replay alone, then says what it is, how it was built and why; the developer checks the answer against what happened | None | 1 of 3 right; each failed answer is recorded | 2 of 3 right | 3 of 3 right | Once per project, after the last commit | E04, E05, E06 |
| OKR-5 | **Evidence relevance:** are the changes, decisions and prompts relevant to the traced code, and do they explain it without a README? A yes or no, judged by the developer | None | Yes | Yes | Yes | The developer's own AI agent reads the trace coverage export after the last commit, and the developer decides. A "no" and its reason are saved in a `checkreplay` file that drives later changes to Replay. The agent is an evaluation tool for the Replay team only, never part of Replay (INV-2). Together with OKR-4, it shows whether Replay works on other projects | E02, E04 |

**Counter-metric:** median time to describe the changes at one commit: Passable 2 min, Good 1 min, Excellent 20 s. Keeps OKR-1 and OKR-3 honest: high coverage that makes each commit slow will stop being used.

## Scope and non-goals
**In version one**
- Installation, a requirements check and a manual
- Decision logging at commit, and flags on commits that have no stamp
- A stamp on each commit whose changes the developer described
- Developer approval before chat history is stored, and before any excerpt enters the log
- A local browser dashboard with Trace, Detective and the story overview
- BMAD projects, whose tickets supply the planned items
- Claude Code chats
- A baseline recording of the developer's intent once the codebase is settled; code before it is marked "before recording started"

**Later**
- Chats from other AI coding agents
- Projects that do not use BMAD

**Not in version one**
- A hosted website or user accounts
- Replay of a project that does not meet all three requirements

**Never**
- An integrity tester. Replay reports what happened; it does not certify history.
- A system that other systems rely on, or that fixes code. Replay is a report of the journey from the beginning to the end.

## Invariants
- **INV-1 — Deterministic:** Replay shall give the same result from the same inputs.
- **INV-2 — No AI model:** Replay shall use no AI model to record, judge or explain.
- **INV-3 — Stamp stays honest:** IF a commit was not stamped when it was made, THEN Replay shall show that commit as unstamped, even after a later explanation.
- **INV-4 — Approved content only:** Replay shall show a viewer no chat content or personal information that the developer did not approve.
- **INV-5 — Records travel with the clone:** Replay shall keep the decision log and stamps in the repository, so a plain `git clone` carries them.

## Shared nouns and seams
| Noun | What it is | Major states | Record held in |
| --- | --- | --- | --- |
| **Project** | A BMAD project built with Claude Code | Not recorded, recording, closed (last commit made) | The project's git repository |
| **Change** | One overall change to the application, in the developer's words | Described, updated by a later commit | Decision log |
| **Decision** | Who made a change: one of the four categories, with a sentence and a planned item or "No planned item" | Recorded | Decision log |
| **Range** | The code a change covers; it moves and grows as code changes | Current, superseded by a later commit | Decision log, from `git blame` |
| **Commit** | A git commit that holds one or more changes | Stamped, unstamped, explained afterwards, history changed after stamping | Git history |
| **Stamp** | Proof a commit was described when made: a commit-message line plus a log entry with the commit id | Matched, mismatched | Commit message and decision log |
| **Decision log** | All changes, decisions, ranges, stamps and approved excerpts | Grows with each commit | `.replay/` in the repository |
| **Chat excerpt** | A part of an agent chat the developer approved for the log | Proposed, approved, refused | Decision log; full chats stay local |
| **Planned item** | A BMAD ticket a change links to | Has code, has no code, edited after its code | The project's BMAD tickets |
| **Flag** | A drift or gap the viewer should see | Shown | Built at replay time, not stored |
| **Replay** | The processed story a viewer explores | Built, opened | Built locally on the viewer's machine |

```mermaid
erDiagram
  COMMIT ||--o{ CHANGE : holds
  CHANGE }o--o{ COMMIT : "spans"
  CHANGE ||--|| DECISION : has
  CHANGE ||--o{ RANGE : covers
  CHANGE }o--o| PLANNED_ITEM : "links to"
  DECISION }o--o{ CHAT_EXCERPT : cites
  COMMIT ||--o| STAMP : carries
```

**Seams**

| System | What crosses | Owner of the other side |
| --- | --- | --- |
| Git | Commits, commit messages, `git blame` output, hooks | Git (external) |
| Claude Code chat history | Session chats, read only with approval | Anthropic (external; format can change, chats can expire) |
| BMAD ticket tree | Planned items and their edit history | The project's BMAD files |
| Open-source recorder | Capture of sessions, if reused (OQ-1) | Its maintainers (external) |
| Browser | The local dashboard | The viewer |
| External AI agent | Trace coverage export, for OKR-5 only | The developer |

```mermaid
flowchart LR
  CC[Claude Code chats] -->|approved excerpts| R[Replay]
  B[BMAD tickets] -->|planned items| R
  G[Git] <-->|commits, stamps, blame| R
  R -->|.replay/ log| G
  R -->|local dashboard| W[Browser]
  R -->|trace coverage export| A[External AI agent]
```

## Journeys
**UJ-1 — Developer records a project.** A developer building a BMAD project with Claude Code wants others to understand it.
1. Gets Replay from its GitHub repository and installs it in the project.
2. Replay checks the three requirements (git history, decision log, agent chats). Recording does not start if one is missing.
3. Approves chat storage, after a one-time warning to check whether the chats will be deleted soon.
4. Turns recording on once the codebase has a settled structure, not during the first vague commits. A baseline commit records the developer's intent: what has been built so far.
5. Works as usual. At each later commit, Replay shows the related prompt. The developer describes each change: category, one sentence, and a planned item or "No planned item".
6. Replay stamps each commit whose changes the developer described. Replay never blocks a commit; a commit without a description stays unstamped and is flagged.

**UJ-2 — Viewer replays a project.** A technical viewer who does not know the project or BMAD wants the whole story.
1. Clones the recorded project and installs Replay.
2. Runs Replay in the terminal. Replay reads and processes the code, history and decision log.
3. Opens a dashboard in the browser.
4. Traces a line of code to its change, decision and related prompt, and judges the category from the prompt.
5. Sees where the project drifted from the plan, as a graph.
6. Follows the story overview: a timeline of the whole journey from idea to code.

A **change** is one overall change to the application, in the developer's words, for example: "The LLM inference endpoint was open to DoS attacks. Added a rate limiter." One commit can hold several changes, and one change can span several commits. Each change records where it starts and ends in the code, found with `git blame`.

## Capabilities Matrix
| ID | Capability | Owning Epics | OKRs Moved |
| --- | --- | --- | --- |
| CAP-1 | **Setup and requirements check** | E01 | OKR-2, OKR-3 |
| CAP-2 | **Chat consent and excerpts** | E01, E02 | OKR-5 |
| CAP-3 | **Change recording and stamps** | E02 | OKR-1, OKR-3, OKR-5 |
| CAP-4 | **Replay build** | E03 | OKR-1, OKR-2 |
| CAP-5 | **Trace** | E04 | OKR-1, OKR-4, OKR-5 |
| CAP-6 | **Drift detection** | E05 | OKR-4 |
| CAP-7 | **Story overview** | E06 | OKR-4 |

## Epic map
The developer confirmed this split and its order. **First epic: E01**, because nothing can be recorded until the requirements check and chat consent exist. The epic the developer is least sure of is E02, for dynamic ranges (OQ-4).

### E01: Install and requirements check
- Owns CAP-1 and the consent part of CAP-2. Moves OKR-2, OKR-3.
- Delivers install from the GitHub repository, the manual, the three-requirement check, and chat-storage approval with the one-time expiry warning.
- Done when: a developer installs Replay in a BMAD project and learns, in one run, whether recording can start.
- Needs nothing from another epic.

### E02: Commit recording and stamps
- Owns CAP-3 and the excerpt part of CAP-2. Moves OKR-1, OKR-3, OKR-5.
- Delivers, at each commit: the related prompt, the description of each change (category, one sentence, planned item), a stamp on described commits, and a flag on unstamped ones. Never blocks a commit.
- Done when: every commit after recording starts is stamped, flagged unstamped, or explained afterwards.
- Needs the requirements check and consent from E01.

Saved for this epic:
- Stamp: a line in the commit message plus a decision log entry in `.replay/`. The developer notes that a commit message can be changed later.
- IF a commit message no longer matches its log entry, THEN Replay flags the commit "history changed after stamping" instead of trusting it. Not a project-wide rule: Replay is not an integrity tester.
- A later log entry explains an unstamped commit. It points to that commit and shows as "explained afterwards".
- A change has a dynamic range found with `git blame`: it moves and grows as later code is added or changed, so every line leads to a change. Each commit updates earlier ranges.
- Recording starts after a good codebase is set up, because early commits are vague and the structure is not final. The first recording is a baseline commit with the developer's intent: what has been built so far. Every later commit is tracked through the log.
- A last commit enters the final change, log and chats, after which the project replays end to end.

### E03: Replay build
- Owns CAP-4. Moves OKR-1, OKR-2.
- Delivers, on a cloned project, one terminal command that reads code, git history, the decision log and approved excerpts into one replay, and opens the local dashboard.
- Done when: a viewer goes from `git clone` to an open dashboard within the OKR-2 bands.
- Needs the decision log format from E02.

### E04: Trace
- Owns CAP-5. Moves OKR-1, OKR-4, OKR-5.
- Delivers, for the viewer, any line of code to its change, decision, category and related prompt, so the viewer judges the category from the evidence.
- Done when: the viewer reaches a decision and prompt from any recorded line.
- Needs the replay from E03.

Saved for this epic:
- Code ranges are tagged with their change and commit message; this replaces generated explanations.

### E05: Detective
- Owns CAP-6. Moves OKR-4.
- Delivers a divergence graph of drift from the plan: changes marked "No planned item", planned items with no code, and planned items edited after their code.
- Done when: the viewer sees each of the three drift kinds on a recorded project.
- Needs the replay from E03.

### E06: Story overview
- Owns CAP-7. Moves OKR-4.
- Delivers a visual timeline of the whole journey from idea to code, with the share of decisions in each category, so a reader skips long READMEs.
- Done when: a cold reader (OKR-4) can tell what, how and why from the overview and its links into Trace.
- Needs the replay from E03; links into E04.

## Deferred decisions and risks
| ID | Decision | Owner | Needed by |
| --- | --- | --- | --- |
| OQ-1 | **Recorder choice:** the developer decided to reuse an existing open-source recorder; the architect picks which one | Architect | Before E02 |
| OQ-2 | **Stamp format:** the architect proposes the exact contents of the commit-message line and log entry (direction agreed, see E02) | Architect | Before E02 |
| OQ-3 | **Relevance judge:** which AI agent grades OKR-5, and the prompt it uses | Developer | Before the first project is graded |
| OQ-4 | **Diff recording and range updates:** how code diffs are recorded, and how a change's range follows code that moves, splits or is deleted. The developer is unsure of this | E02 epic owner | Before E02 |
| OQ-5 | **`checkreplay` file:** where it lives and what each entry holds | Developer | Before the first project is graded |

**Risks**

| Risk | What is being done |
| --- | --- |
| Claude Code deletes old chats, so a requirement disappears | A one-time warning before saving starts (E01) |
| Claude Code changes its chat format | The recorder reads chats through one seam; the open-source recorder chosen under OQ-1 should absorb this |
| Describing changes at each commit is slow, so the developer stops | The counter-metric on time per commit |
| Without blocking, many commits stay unstamped and the story has gaps | Unstamped commits are flagged and can be explained afterwards |
