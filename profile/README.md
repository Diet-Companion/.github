# Diet-Companion

One person runs a product with a team of AI agents covering the analyst, architect, developer, test engineer and reviewer roles. **The human designed the agents, their guardrails and the evaluation method, and makes every decision and merge; the agents wrote the code.** That covers the product, its tests, the agent harness and the eval pipeline. Most of the product's requirements, designs, code and tests come from the staff agents below. The harness, workflows and eval tooling, and the commits that applied the agents' early drafts, came from Claude Code sessions that orchestrate them. An agent gains autonomy only when evals show it has earned it.

- **[staff](https://github.com/Diet-Companion/staff):** the agents, packaged as Claude Code plugins, with the harness that validates their output and the evaluation pipeline. See **[EVALS.md](https://github.com/Diet-Companion/staff/blob/main/EVALS.md)** for the method and results.
- **[diet-companion](https://github.com/Diet-Companion/diet-companion):** the product the agents build, a nutrition planner: plan the day's meals, log them against daily targets, and plan the week's shopping. Its requirements, architecture decisions, code and tests are drafted by the agents and accepted by the human.

**Results so far:** the Developer agent was promoted to opening pull requests after passing its hidden promotion set twice in a row. On its 20-task eval set with hidden acceptance tests it built 100% of acceptance criteria and caught 75% of planted spec defects instead of coding around them, at about $0.40 per task. 40 of its pull requests are merged into the product. Full results in [EVALS.md](https://github.com/Diet-Companion/staff/blob/main/EVALS.md).

## How work flows

```mermaid
flowchart LR
  H([Human operator]) -->|intake ticket| BA[Analyst]
  BA -->|draft requirements| H
  H -->|design ticket| AR[Architect]
  AR -->|ADRs, interface spec| H
  H -->|build ticket| DEV[Developer]
  DEV -->|PR with code and unit tests| CK{{Scripted checks:<br/>schema, contract, code diff,<br/>citations, ready gate}}
  H -->|test ticket| QA[Test engineer]
  QA -->|API tests| CK
  RV[Reviewer] -.->|findings on requirements and PRs| H
  CK --> H
  H -->|merge, then approve deploy| P[(Production)]
```

Every agent run is a GitHub Actions workflow. The agent reads with read-only tools and returns JSON. The harness validates it before anything is posted or a PR is opened, so nothing merges without a human.

## How agents are evaluated and promoted

```mermaid
flowchart LR
  S[Seeding agent] -->|tasks with planted<br/>defects and held-out tests| G[(Golden set<br/>70% visible / 30% hidden)]
  S --> PR[(Promotion set<br/>never rotates)]
  G --> E[Eval runner:<br/>agent × task × runs]
  PR --> E
  E -->|scored by script| AG[Aggregates only:<br/>recall, precision,<br/>invented-fact rate, cost]
  AG -->|vs baseline| REG{Regression?}
  AG -->|2 consecutive passes<br/>+ 20 human verdicts| ST[Stage 1 advisory → Stage 2 proposing]
```

Task sets live in a private repo. The person who tunes the prompts never sees what the agents are graded on, and only aggregate results are published.

## About

Built and run by **Heorhii Kurtanidze** ([LinkedIn](https://www.linkedin.com/in/georgekurtanidze/)): the delivery strategy, the agent team and its evaluation method, and every product decision and merge.
