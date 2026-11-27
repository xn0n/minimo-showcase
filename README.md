# Minimo

Minimo is an early-stage Telegram Mini App for running AI tasks inside a conversation.

## Progress

| Milestone | Evidence |
| --- | --- |
| Test alpha | The test environment recorded 23 completed AI tasks across two accounts on 24 November 2026. |
| LLM tool calls | The assistant can request file search and document generation. The application validates the tool request and checks its permission scope. |
| Evaluation design | A suite of 40 prepared cases defines expected outcomes and criteria for human review. A full-suite run is pending. [Synthetic example and grading rubric](docs/evaluation.md) |

## How a task runs

1. The user submits a request in the Telegram Mini App.
2. The model can request file search or document generation through a structured tool call.
3. The application validates and dispatches an allowed request, then returns the result to the model.
4. The model uses the result to respond to the user.
