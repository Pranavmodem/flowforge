# Flowforge

Flowforge seals a JSON workflow into immutable tasks, computes a deterministic
dependency order, and previews task outcomes.

```sh
python3 flowforge.py examples/workflow.json --fail fetch
python3 -m unittest discover -s tests -v
```

The preview returns a SHA-256 digest of the canonical spec, a topological
order, and a status per task. A failed task blocks its descendants. Independent
tasks keep their own outcomes. Unknown dependencies and cycles are rejected.
Preview uses the sealed spec and does not execute tasks or read external state.

`fixtures/cases.jsonl` holds 337 synthetic cases. They are many variations on a few
scenarios, such as a dependency cycle or a failed task, and contain no real data. One
test loops over all of them, so the runner counts them as a single test.
Only the Python standard library is required.
