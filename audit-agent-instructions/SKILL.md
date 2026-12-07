---
name: audit-agent-instructions
description: Audit repository instructions for coding agents, replace enforceable prose with code or automated checks, and use blinded ablation runs to decide which guidance to keep. Use for repo-wide audits of AGENTS.md, skills, Cursor rules, and agent-facing architecture or spec docs.
---

# Audit agent instructions

Adapted from [Lauren Tan (@poteto)](https://x.com/poteto/status/2128595523787431957).

## Inventory and enforce

List every in-scope file with its path and byte size. Include nested instructions, hidden rule directories, and local docs referenced by agent instructions. Classify each substantive claim and record the evidence for the proposed disposition.

- **Restates code or types.** Identify the source of truth and remove the duplicate guidance.
- **Mechanically enforceable.** Encode the rule in a typed API, compiler check, lint, or test. Wire it into the existing checks and verify that it rejects a representative violation before deleting the prose.
- **Requires judgment.** Keep it as a candidate for the ablation. Make it concise and scope it to where the decision arises.

Preserve a snapshot of the full audit corpus before pruning. Fix links to removed content, preserve any independent human-facing purpose of mixed-use docs, and use the same post-enforcement code and checks in every evaluation condition.

## Pre-register the ablation

Pick one or two representative real tasks with objective rubrics, build or test criteria, and stress probes. Before running, record the task prompts, scoring scale, aggregation, and prune rule outside the runners' workspaces. For example, keep a larger instruction set only if its median score exceeds the smaller set's by at least 2 points on a 10-point rubric. Favor the smaller set on ties and define how to score failed builds and handle invalid runs in advance.

Create three clean commits from the shared baseline that differ only in the agent-facing text under test.

| Condition | Text available |
| --- | --- |
| A | Full instruction and skill snapshot |
| B | Domain-only guidance |
| C | Minimal root instructions with zero skills or extra agent-facing docs |

Run three fresh, isolated replicates per task and condition. Hold task prompts, model and settings, tools, permissions, and budgets fixed. Keep runner context and workspaces separate, and verify that runners cannot read other conditions or earlier runs. Audit the transcripts and effective context separately for injected instructions, opened files, and leaks. Apply the pre-registered handling to contaminated runs and report any gaps in what you can observe.

## Grade and prune

Assign neutral IDs and strip condition labels, commit identifiers, branch names, and runner notes from grading packages. Give a separate judge model only the rubric, anonymized diffs, and built artifacts. Run automated probes against each result and combine the grades and probe outcomes using the pre-registered rubric. Reveal conditions after scoring.

Report scores by task, condition, and replicate, the aggregate comparisons, and any invalid runs. Include the before and after byte counts, which docs or skills were never opened, and which were injected despite never being opened. Describe where extra text helped or hurt using observed scoring and probe failures. Attribute results to the tested bundles and use a narrower ablation if an individual retention decision depends on it.

Delete guidance that fails the pre-registered rule and shrink root instructions to judgment that earned its place. Turn recurring failures into tests or lints. If runner isolation, transcript evidence, or independent grading is unavailable, report the specific gap and leave ablation-dependent deletions pending.
