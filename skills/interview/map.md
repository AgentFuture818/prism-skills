# Decision Map (Multi-Session Fog)

Load only when load-bearing unknowns exceed 3 interview rounds or require external research/prototyping first.

## 1. Lock destination & orient
Carry forward **Destination** (Target Outcome, 1 line) and **Out of Scope** (1 line).
If the user is new to the domain, give a 5-line terrain overview before listing nodes.

## 2. Draw dependency graph
Render an ASCII/Mermaid DAG of sharp decisions only:
- **Frontier**: unblocked, takeable now
- **Blocked**: explicit blocker edge
- **Fog**: known unknown, too fuzzy to specify (list without pre-slicing)

Each node carries:
- **Type**: `research` (facts) | `prototype` (runnable check) | `interview` (decision) | `debate` (stress-test) | `task` (prerequisite)
- **Stakes**: 1-line reason it blocks downstream work

## 3. Persist
- **Configured tracker**: confirm with user, then create map issue + child nodes with blocking links.
- **No tracker / non-SE**: write one `decision-map.md` with sections: `Destination`, `Graph`, `Settled` (decision + link), `Fog`, `Out of Scope`.

## 4. Cadence
Stop once the map is saved. Later sessions resolve one frontier node, log its verdict in `Settled`, graduate cleared `Fog` into new nodes, and stop.
