# Published Results

The Project Execution Model is the result published by this project.

## Released Model

Read **[PEM v2.0.0 — Published Deliverables and Project Structure](https://github.com/shpoont/project-execution-model/blob/v2.0.0/deliverables/project-execution-model.md)**.
Its [release notes](https://github.com/shpoont/project-execution-model/releases/tag/v2.0.0)
describe the changes and evidence limits. The model's illustrations are included
beside it in the [versioned assets](https://github.com/shpoont/project-execution-model/tree/v2.0.0/deliverables/assets).

For other published versions, use [GitHub releases](https://github.com/shpoont/project-execution-model/releases).
Earlier tags retain their original files and paths.

## Working Files

The [model in this working tree](project-execution-model.md) and its
[images](assets/) are the maintained files. They may contain unreleased changes;
use the tagged link above when you need the published result. Markdown and PNGs
are delivered directly rather than copied into a second package.

The [overview's editable source](../src/diagrams/project-execution-model-overview.html)
is kept separately, with an [export guide](../src/README.md).
Project agreements, checks and delivery records are linked
from the [repository guide](../docs/README.md).

## Using PEM With AI Agents

The [agent instructions](agent-instructions.md) are optional and experimental.
They are available in this working tree and are not part of v2.0.0.

1. Make the [model](project-execution-model.md) and its [illustrations](assets/)
   available to the agent. If you copy them, keep `assets/` beside the model.
2. Add the contents of `agent-instructions.md` to your project's `AGENTS.md`
   or equivalent standing instructions. Keep existing project guidance.
3. Update the model link in the copied instructions. For example, if `AGENTS.md`
   is at the project root and the model is in `docs/pem/`, use
   `docs/pem/project-execution-model.md`.

Agents following these instructions read and maintain `PEM.md` at the project
root, creating it if needed. This short map points the next agent to the
current work, decisions and open questions.
