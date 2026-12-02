---
name: parallel-round-campaign
description: Use when one optimization campaign splits a model tree into disjoint lanes, then jointly accepts or retains the base. Reject a lane direction that names code absent from its glob, re-dispatch a lane that does not edit, and count every closed outer round toward a fixed budget.
metadata:
  inferrsi: |
    {
      "schema_version": 1,
      "profile": "local-skill-v1",
      "kind": "skill",
      "discovery_role": "playbook",
      "status": "candidate",
      "origin": [
        "first-party"
      ],
      "consumption_mode": "packaged",
      "tags": [
        "optimization",
        "campaign",
        "parallel-round",
        "experiment-design"
      ],
      "empirical_validation": "not_run",
      "searchspace_not_applicable": "The procedure governs how a declared lane campaign is assigned and counted. It does not choose a hardware resource layer.",
      "applicability": {
        "scope": "A fixed number of outer rounds over disjoint lanes, with a joint close that may promote or retain the incumbent.",
        "input_contract": "The outer-round budget, one glob per lane, the incumbent tree, and a direction for each lane.",
        "produced_artifact": "One closed record per outer round, each lane either edited inside its glob or re-dispatched, and a joint verdict that promotes a successor or retains the incumbent.",
        "refusal_point": "Refuse a direction whose named file or symbol is not inside that lane's glob. Do not open an extra outer round to replace a round that retained the base or a lane that did not edit."
      },
      "provenance_readsets": []
    }
---

# Run a fixed number of disjoint outer rounds

The outer budget is fixed before the first round. A campaign that asks for five
rounds starts and closes five rounds. Each closed round counts once. Promoting
a successor and retaining the incumbent are both completed rounds.

## Check the direction before dispatch

A lane direction must name a file and a symbol that can be opened inside that
lane's glob. Search the incumbent tree. If the name is not there, reject the
plan and write another direction from a file that is there. Do not send the
lane agent after a function, type, or path the tree does not contain.

## A lane that does not edit is unfinished

The lane must change one source file inside its glob. A hypothesis note alone
is not an edit. If the work tree still matches the incumbent, dispatch that
same lane again inside this outer round, with a direction that names code
present in the glob. Do not submit an unchanged tree for measurement, and do
not spend the next outer round to replace this lane.

## Close, then stop at the budget

Submit only a tree that differs inside its glob. A change that fails to start,
measures slower, or falls outside the glob is a finished negative result.
Close stacks only the lanes that passed their own measurement. A joint result
that is not strictly faster retains the incumbent. Write the round record
either way. When the number of closed rounds reaches the budget, stop.
---
