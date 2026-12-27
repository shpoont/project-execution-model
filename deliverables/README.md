# Published Results

## Released Model

Read **[PEM v2.1.0 — Subprojects and Agent Facilitation](https://github.com/shpoont/project-execution-model/blob/v2.1.0/deliverables/project-execution-model.md)**.
The release includes the [illustrations](https://github.com/shpoont/project-execution-model/tree/v2.1.0/deliverables/assets)
and optional [agent instructions](https://github.com/shpoont/project-execution-model/blob/v2.1.0/deliverables/agent-instructions.md).
The [release notes](https://github.com/shpoont/project-execution-model/releases/tag/v2.1.0)
describe the changes and evidence limits.

For other published versions, use [GitHub releases](https://github.com/shpoont/project-execution-model/releases).
Earlier tags retain their original files and paths.

## Working Files

The [model](project-execution-model.md), [images](assets/) and
[agent instructions](agent-instructions.md) in this working tree may contain
unreleased changes. Use the tagged links above to get the published files.

The [overview's editable source](../src/diagrams/project-execution-model-overview.html)
is kept separately, with an [export guide](../src/README.md).
Project agreements, checks and delivery records are linked
from the [repository guide](../docs/README.md).

## Using PEM With AI Agents

The agent instructions are experimental. PEM works on its own. If you want
agents to guide the work across chats, use files from the same release.

1. Make the model and its illustrations available to the agent. If you copy
   them, keep `assets/` beside the model.
2. Add the contents of `agent-instructions.md` to your project's `AGENTS.md`
   or equivalent standing instructions. Keep existing project guidance.
3. Update the model link in the copied instructions. For example, if `AGENTS.md`
   is at the project root and the model is in `docs/pem/`, use
   `docs/pem/project-execution-model.md`.

Agents following these instructions read and maintain `PEM.md` at the project
root, creating it if needed. This short map points the next agent to the
current work, decisions and open questions.
