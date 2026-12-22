# Instructions for coding agents

Read [README.md](README.md) for the product case, the architecture and the wiring. This file lists
what is easy to break.

This is not an installable app. `components/` holds custom [Langflow](https://langflow.org)
components, and a person pastes each file into its own node.

## Checking your work

There are no automated tests or CI. This catches syntax errors only:

```sh
python -m py_compile components/*.py
```

Real behaviour shows up only in a running Langflow flow with API keys. If you did not run one, say so
in your summary; don't write that the change was tested.

Ask the owner before a live run: it uses paid or limited model calls.

## Design rules

- **The model speaks, the code decides.** A model scores the answers and words the replies. Attempt
  counts, the question budget, the next topic and the verdict stay in plain code. Don't move them
  into a prompt or a tool the agent may skip.
- **The controller is a graph node, not a tool,** so it runs on every turn.
- **Verdict rules R1–R5 run in order,** and the same scores must always give the same verdict.
- **Scores are for the code.** Never show them to the founder during the interview.

## Easy to miss

- Each component must work alone. Don't import one file from another. Some helpers are repeated for
  this reason; when you change one, change its copies.
- The controller and the verdict share saved state. If you rename a field or change where state is
  stored, update both.
- The controller's prompt calls the tools by name: `search_market` and `compute_verdict`. Renaming
  those methods breaks the end of the interview.
- Renaming a component's inputs or outputs breaks existing flows.
- Prompts and replies are in Russian, because the applicants speak Russian. Keep them that way.
- API keys are entered in Langflow. Never put a key, a folder ID or an exported flow with keys in
  this repository.
- The figures in the README (time, cost, model comparison) were measured. Don't change them without
  a new measurement.
