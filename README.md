# software-factory-poc

Sandbox repo for experimenting with [Fabro](https://docs.fabro.sh) workflows.

## Quick start

```bash
# Smoke test
fabro run hello --goal "Say hello from the software factory PoC"

# SDLC flow: plan → approve → implement → checks → fix loop → review → ship gate
fabro run sdlc --goal "Add a tiny hello() helper and a unit test for it"
```

Approve/revise human gates in the Fabro UI: http://127.0.0.1:32276
