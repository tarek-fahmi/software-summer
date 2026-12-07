# Repository guidance

## Choose references by task

Start each session by checking Git status and reading the task register and progress record. Identify the current task, its prerequisites, the last verified result, and the next action. Preserve existing changes, then read the relevant sections below. [Task register](docs/task-register.md) · [Progress](docs/progress.md)

| When | What to consult |
|---|---|
| Verify authorisation, review a gate, or do discovery | Use the strategy and validation criteria. Check dated evidence and founder decisions for the applicable gate and mode. For Gate D, start with the discovery checklist and use the synthetic report when reviewing the proposed buyer experiment. [Strategy](docs/spec/01-product-strategy.md) · [Risk and validation](docs/spec/06-risk-and-validation.md) · [Gate D](docs/discovery/gate-d.md) · [Mock report](docs/discovery/five-order-mock-report.md) |
| Choose or scope the next sprint | Use the roadmap for dependencies and the playbook for task boundaries, estimates and session prompts. Check the register and progress for work carried forward. [Roadmap](docs/spec/05-implementation-roadmap.md) · [Sprint playbook](docs/sprint-playbook.md) |
| Design or implement an authorised change | Use the MVP requirements as the authority for functional scope and business rules. Review the architecture for contracts and technical boundaries. Map the work to requirement and scenario IDs before editing. [MVP requirements](docs/spec/02-mvp-requirements.md) · [Technical architecture](docs/spec/04-technical-architecture.md) · [Acceptance scenarios](docs/spec/03-user-stories-and-acceptance.md) |
| Verify behaviour or close a sprint | Check the individual acceptance scenarios and prior verification evidence. Record PASS, FAIL, DEFERRED or NOT RUN with the actual evidence or reason. For a partial scenario, identify what was verified and where the remainder belongs. [Acceptance scenarios](docs/spec/03-user-stories-and-acceptance.md) · [Progress](docs/progress.md) |

Use the specification index to locate the source for a decision. Follow the applicable specifications and recorded founder decisions when interpreting the register, progress notes or sprint prompts. If sources conflict, cite the conflict and record a proposed decision before proceeding with the affected work. Preserve the supplied v0.2 baseline and link approved changes to the affected requirements and tests. [Specification index](docs/spec/README.md)

## Maintain the plan during work

- **At kickoff**, check whether the task still matches its objective, authorised scope, dependencies, and acceptance criteria. Refresh the affected register rows when the evidence shows they are stale.
- **At checkpoints**, update the register as soon as implementation findings, decisions or new evidence change the plan. Review dependent tasks and update their prerequisites, sequencing or acceptance references where affected. Append a dated audit entry for material changes with the reason, evidence and approval status. Keep proposed changes clearly marked until authorised.
- **At handoff**, reconcile the register with actual outcomes and record the next action and any blockers. Record test commands, results, remaining scenario coverage and reproducible handoff details in progress. Link evidence from the register and bring affected planning documents into sync where an approved decision changes their guidance. [Task register](docs/task-register.md) · [Progress](docs/progress.md)

Verify the current authorisation mode and required gate evidence before starting implementation or using real data. Use synthetic data until real-data work is authorised. Respect sprint boundaries and external-write restrictions. Preserve exact identifiers, use exact decimal arithmetic, and fail closed on incomplete evidence.
