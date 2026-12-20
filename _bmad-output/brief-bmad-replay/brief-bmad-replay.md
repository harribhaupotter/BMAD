---
title: "Replay"
template: brief
version: 1.4.0
status: final
created: "2026-12-20"
updated: "2026-12-21"
sources:
  - https://docs.entire.com/learn/investigate-why-code-exists.md
  - https://docs.entire.com/faq.md
  - https://github.com/git-ai-project/git-ai
  - https://github.com/notactuallytreyanastasio/deciduous
  - https://github.com/codeprakhar25/agentdiff
  - https://www.npmjs.com/package/claude-replay
---

# Replay

## Executive summary
Replay is an installable tool that shows how a BMAD project went from idea to code. Developers who build with Claude Code install it in their own project. It records the decision behind every change, and anyone technical can later open the project and follow a line of code back to the thought that produced it.

Finished code hides its reasons, and AI makes this worse: it is hard to tell what the developer asked for and what the AI chose. Replay answers both questions from evidence captured during development. A commit with an unexplained change does not go through until the developer explains it.

Version one records a project, blocks unexplained commits, and opens a replay that traces decisions and points out drift from the plan.

## Problem
Finished code does not show the thinking behind it. Someone looking at a project cannot tell which thought led to which code, where the code drifted from the plan, or whether the developer explicitly asked for something or the AI chose it.

The project also has a personal purpose: the author is building it to learn how BMAD works.

## Solution
A deterministic application that people install and use on their own BMAD projects. The same inputs always give the same result: Replay does not use an AI model or agent to record, judge or explain anything.

**Record.** Replay checks that the project meets all three requirements, then records the decision behind each change. When committing, the developer:

1. Picks one of the four categories below.
2. Explains the change in a sentence.
3. Links the change to a planned item from the project's BMAD tickets, or chooses "No planned item".

Replay shows the related prompt to help. It blocks any commit that contains an unexplained change, and stamps each commit that passes. The stamps form an audit trail: a commit made after recording started that has no stamp skipped the check.

**Save chats.** Replay stores chat history only if the developer approves. Before saving starts, it warns them once to check whether their chats are due to disappear soon. Chats are a requirement, so declining means the project cannot be recorded.

**View.** A viewer opens the replay in a browser and explores it alone:

- **Trace:** go from any line of code back to the decision behind it.
- **Detective:** see where the code drifted from the plan. Replay flags changes marked "No planned item", planned items with no code, and planned items edited after their code was written.

Every decision falls into one of four categories:

| Category | Meaning |
| --- | --- |
| Developer asked | The developer explicitly requested it |
| AI suggested, developer approved | The AI proposed it and the developer accepted it as offered |
| AI suggested, developer reshaped | The AI proposed it and the developer changed or combined it |
| AI chose | The AI decided without anyone asking, and the developer explained it before the commit |

### Requirements

| Needed | To record | To view |
| --- | --- | --- |
| Code and git history | Yes | Yes |
| Decision log | Yes | Yes |
| Agent chats | Yes | No, the log holds approved excerpts |

Recording is not possible if any of the three is missing. The manual states this up front.

## What makes it different
Several tools already cover parts of this idea (checked 2026-12-20 from their own documentation):

| Tool | Already does | Not found in its documentation |
| --- | --- | --- |
| [Entire](https://docs.entire.com/learn/investigate-why-code-exists.md) | Goes from a line to the commit, prompt and session behind it | A developer-confirmed decision for every change |
| [Git AI](https://github.com/git-ai-project/git-ai) | Links AI-written lines to the agent, model and prompts | The same |
| [deciduous](https://github.com/notactuallytreyanastasio/deciduous) | Keeps a graph of decisions, imports Claude Code chats, and can block commits without recent logging | A check that each change is explained |
| [claude-replay](https://www.npmjs.com/package/claude-replay) | Turns agent chats into a shareable browser replay | Links from the chat to the project's code and commits |

Tracing a line back to a prompt is therefore not new. Replay's edge is the combination: every change is explained by a person, each decision shows who really made it, and a newcomer can understand the whole project from one guided view.

## Who it serves
- **Developers who build with AI agents** and want others to understand their project. They install Replay and record as they work.
- **Viewers with a technical background.** They can read code, but may not know BMAD or the project. They pick a recorded project and explore it without the developer beside them.

## Success criteria
- After exploring a replay alone, a viewer can say: "I understood what you built, how you built it and why you built it."
- Every change in a stamped commit has a recorded decision, and every unstamped commit made after recording started is identified.
- Replay works on a separate BMAD project. Replay's own development is not recorded.
- A viewer sees no personal information that the developer did not approve.

## Scope
**In version one**
- Installation, a requirements check and a manual
- Decision logging, and blocking commits that contain unexplained changes
- A browser view with Trace, Detective and short explanations
- Stamps on commits that pass the check
- Developer approval before chat history is stored, and before any excerpt enters the log
- BMAD projects, whose tickets supply the planned items
- Code written before Replay was installed, marked "before recording started"
- Claude Code chats

**Not in version one**
- Projects that do not use BMAD
- Chats from other AI coding agents
- A hosted website or user accounts
- Replaying a project that does not meet all three requirements

## Vision
Later versions read chats from other AI coding agents. Support for projects that do not use BMAD could follow.

## Open questions
Neither question blocks the next step.

| Question | Who decides | When |
| --- | --- | --- |
| Should Replay build its own recorder or reuse an existing open-source one? | Architect | Before the first epic |
| What does the stamp contain, where is it stored, and how does the developer explain a commit that has none? | Architect | Before the first epic |
