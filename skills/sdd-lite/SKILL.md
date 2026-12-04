---
name: sdd-lite
description: Document-first prototyping at speed. Ask once, write the five sdd documents in a thin form (brainstorming, spec, domain, ADR, plan), build only the main flow, and run it for real. Edge cases are not asked; they go on a list. Use it only when the user names sdd-lite. For work that is settled and must be built properly, use sdd.
---

# sdd-lite

The goal is a prototype that runs soon, so that the user can judge the direction by using it. It is not the finished product: when the direction is settled, `sdd` builds that. This file is the whole skill.

## Always

- **Main flow only.** The main flow is the smallest flow a user can run from start to end once. Build nothing outside it: no error handling, no options, no settings, no second way to do the same thing.
- **Do not ask about edge cases.** Wrong or empty input, failures, limits, two things at the same time, exact formats: choose the simplest behaviour and write one line under "Not decided" in the brainstorming document.
- **Two things are not edge cases.** Do not overwrite or delete data the user already has, and do not write secrets into files.
- **Ask once.** If the request does not say what the user wants and why, ask that first and nothing else. Then ask one question: a table of the decisions that shape the skeleton, one row each with your recommendation; the user says which rows to change. The rows: the main flow to build first; how it is run (a command, a screen, a script); what it is built with; where its data lives; a fact only the user knows (equipment, network, the site). Leave out a row the request already answers, and add no row for an edge case. The answer is the approval: after it, stop only where the rules below say.
- **Decide and go on.** When something comes up that the documents do not settle, decide it, add its line under "Not decided", and continue. Ask only for a fact you cannot find out yourself.
- **Run it for real.** Before you say it works, run the main flow the way the user will, and show the command and its output. A build that succeeds is not a run. Say what you could not run (no equipment, no network) and give the user the exact command.
- **Stop and ask** before these only: pushing; deleting or overwriting a file you did not create; sending information outside; changing anything outside the project folder. Commit only when the user asks, and stage files by path.
- **Not here:** a journal, requirement IDs, RFC 2119 keywords, approval rounds, tests before code, defect injection, review. They belong to `sdd`. Write a test only when the user asks for one.

## Steps

1. On existing code, read what the main flow touches; do not map the rest. Then ask (above).
2. Write the five documents below.
3. Build the plan's tasks in order, without stopping between them.
4. Run the main flow and report.

## Documents

Write all five right after the answer, in this order. Keep each to what the main flow needs; ten lines can be enough. They use sdd's places and names so that `sdd` can take them over. Write them in the language the user writes in, or in the language of the documents the project already has. The first line under each title is `- Status: Draft (sdd-lite)` (Korean: `- 상태: 초안 (sdd-lite)`).

| Document | Place | Holds |
|---|---|---|
| Brainstorming | `docs/brainstorming/NN-<name>.md` | The purpose: what the user wants and why. Settled: a table of topic, decision, who decided (the user or the AI). Not decided (Korean: 미정): one line for each case you did not ask about, as "case → what the prototype does now". |
| Spec | `docs/spec/NN-<name>.md` | The main flow as numbered steps the user takes, and one real example: input → output. Nothing about how it is built. |
| Domain | `docs/domain/NN-<name>.md` | The words: term, name in code, meaning. The shape of the data that is kept. |
| ADR | `docs/adr/NNNN-<decision>.md` | The skeleton: the parts, what each one receives and passes on, what it is built with, one line of why. One ADR for the skeleton; write another only for a second decision of that weight. |
| Plan | `docs/plan/NN-<name>.md` | At most five tasks in build order. Each says how to see it run: the command and what must appear. |

NN is the number of the flow: `01` for the first, then the next free number. ADR numbers run through the project.

## After the first run

- **A change** ("make it do X instead"): change the document line first, then the code, in the same step, and run again. A case the user now decides moves from "Not decided" to "Settled".
- **The next flow**: ask once again, only the rows that differ, then the same steps with the next number.
- **Settled** ("this is it, build it properly"): do not start. Report the "Not decided" list, what was never run and what is faked. The candidate for the next step is an `sdd` kickoff of this flow; that list becomes its open topics, and `sdd` rewrites these Draft documents.

## In a project that follows sdd

A project follows `sdd` when it has `docs/journal/` or its rules file says so. There a prototype is not an sdd step: the project's rules for steps (tests before code, a journal entry) do not apply to it, and it stays out of sdd's branches.

- Add one row to the question: where to work. Recommend a new branch `proto/<name>`, and name the worktree folder outside the project that you will use if the branch cannot be switched.
- Never merge that branch into an sdd branch. Change no approved document and no journal.
- If the documents of this flow already exist, read them and write none, and build their main flow only. The report is then the only record: under Assumed, list what you decided beyond the documents, what the user asked to change, and what you left out.

## Report

End a step with these four lines. A line the harness requires goes before them.

- **Runs now.** What the user can do with it; the command and its output, quoted; what you could not run, with the exact command.
- **Assumed.** The lines this step added under "Not decided".
- **Documents.** The paths written or changed.
- **Next.** One candidate. Do not start it.
