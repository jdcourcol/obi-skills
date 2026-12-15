---
name: circuit-extraction
description: Guide for extracting a sub-circuit from a larger SONATA circuit via the obi-one and EntityCore REST APIs. A neuron set defines which cells to keep; the extracted circuit carries all morphologies, hoc files, and mod files needed to simulate it standalone, and is registered as a new Circuit derived from the parent. Use when the user wants to extract a microcircuit, cut out a sub-population, or produce a smaller simulatable circuit from a big one.
license: Apache-2.0
---

# Circuit Extraction: End-to-End API Flow

> **Generic skills this one builds on — follow them, don't re-derive:**
> - [[obi-sandbox-auth]] — obtain, exchange, and refresh OBI credentials, and the offline-access consent flow before long-running jobs. The "Authentication" section assumes a token obtained that way.
> - [[chat-obi-sandbox-bridge]] — (Claude Chat / Claude Desktop) run heavy work on the OBI sandbox and get result files back to the user.
> - [[obi-logbook]] — **mandatory.** Keep a scientific logbook for every extraction session.
> - [[obi-links]] — every entity id, sandbox file, and launched campaign goes out as a hyperlink.
> - [[obi-circuit-simulation]] — what a SONATA circuit is and where the extracted circuit goes next (simulation). Read it alongside this one.
> - [[parameter-scan]] — the shared scan → estimate → launch mechanics and the campaign-vs-config distinction.

## Overview

Circuit extraction produces a **sub-circuit** of an existing SONATA circuit, defined by a *neuron set* (which cells to keep). The output circuit contains all the morphologies, hoc files, and mod files required to simulate the extracted circuit on its own, and is registered as a new **Circuit** derived from the parent (with a `derivation` link back to it).

This is a launch-system-backed task following the standard scan → estimate → launch pattern:

1. **Generate the campaign** → `POST` to obi-one → creates task-config entities in EntityCore
2. **Find the child config ID** → `GET` EntityCore
3. **Estimate cost and check the neuron count** → `POST` to obi-one with the child config ID
4. **Launch** → `POST` to obi-one with the child config ID → registers the sub-circuit

> In the web app this is the **Extract** activity ("Circuit extraction"); it is feature-flagged.

## Entity Model

```
Circuit (parent)   ← input, from EntityCore
    │
    ▼
circuit_extraction__campaign (task-config)      ← parent, grid-scan parameters
    │
    ├── circuit_extraction__config (task-config) ← child, one per grid coordinate, LAUNCHABLE
    │       └── task_config_generator_id → campaign ID
    │
    └── task-activity (circuit_extraction__config_generation)

on launch → task-activity (circuit_extraction__execution)
         → Circuit (sub-circuit; derivation → parent, root_circuit_id → topmost ancestor)   ← output
```

## Authentication (all requests)

- `Authorization: Bearer <keycloak_token>` — Keycloak (realm: SBO)
- `virtual-lab-id: <uuid>` — HTTP header, from `$OBI_VLAB_ID`
- `project-id: <uuid>` — HTTP header, from `$OBI_PROJECT_ID`

Read from the environment, never from memory. See [[virtual-lab-manager-api]].

Base URLs: `https://staging.cell-a.openbraininstitute.org` (staging) / `https://cell-a.openbraininstitute.org` (production).

## Pre-requisite: Find the Parent Circuit

```
GET /api/entitycore/circuit?authorized_public=true&scale=<scale>        ← public circuits
GET /api/entitycore/circuit?authorized_project_id=<project-id>          ← this project's circuits
```

Pick a circuit that has morphologies and electrical cell models (`has_morphologies`, `has_electrical_cell_models`) if the extracted circuit is to be biophysically simulated.

> **Do not extract from these legacy circuits.** Two circuits are legacy builds that will most likely fail extraction. The legacy IDs below are **stable across all environments** (staging and production). Match by ID, not by name.
>
> | Name | Legacy ID (exclude) |
> |------|---------------------|
> | `nbS1-O1` | `96203ca0-8fbf-4e3a-9c9e-b23309020109` |
> | `nbS1-HEX0` | `8956d530-f9b0-4b6c-a660-f3cd7074ac55` |
>
> A newer, working build of the *same* circuit exists under a **different ID that varies by environment** — so there is no fixed replacement ID to hard-code; resolve it at runtime by name. When choosing or listing a parent circuit:
>
> - Filter these two IDs out of the candidates.
> - If the user asks for `nbS1-O1` or `nbS1-HEX0`, select the circuit with that name whose ID is **not** the legacy one above (the newer build).
> - If the only circuit matching the name is the legacy one (no replacement found in this environment), do not proceed — flag it to the user.

## Step 1: Generate the Campaign

**Endpoint:** `POST /api/obi-one/generated/circuit-extraction-scan-config-generate-grid`

**Request body** (`CircuitExtractionScanConfig`):

```json
{
  "type": "CircuitExtractionScanConfig",
  "info": {
    "type": "Info",
    "campaign_name": "L4 microcircuit",
    "campaign_description": "Extract layer-4 excitatory sub-circuit"
  },
  "initialize": {
    "type": "CircuitExtractionScanConfig.Initialize",
    "circuit": { "type": "CircuitFromID", "id_str": "<parent-circuit-uuid>" },
    "neuron_set": {
      "type": "BiophysicalNeuronSetReference",
      "block_dict_name": "neuron_sets",
      "block_name": "l4_exc"
    }
  },
  "neuron_sets": {
    "l4_exc": {
      "type": "BiophysicalPopulationIDNeuronSet",
      "population": "<biophysical node population>",
      "neuron_ids": { "type": "NamedTuple", "name": "l4_exc", "elements": [512, 957, 1036, 1785] }
    }
  }
}
```

The **neuron set** is what defines the extraction, and it only takes effect when **`initialize.neuron_set` references it**. `BiophysicalPopulationIDNeuronSet` ids are 0-based node ids within that population; other neuron-set types select by property, node-set name, etc.

> **An unreferenced neuron set silently extracts the whole parent.** If `initialize.neuron_set` is missing, the `neuron_sets` block is ignored and the config falls back to `AllBiophysicalNeurons` (or `AllPointNeurons` for point-neuron circuits). Validation still passes and generate still returns 200. On prod this turned an intended 8-neuron extraction into the full 4,902-neuron parent (50 credits instead of 5). Always run the count check in Step 3 before launching.

### Choosing which neurons to keep

For a connected pair or a small set with internal connections, look at the parent's edges first (stage the parent per [[obi-circuit-simulation]]), e.g. with `bluepysnap`:

```python
import bluepysnap
c = bluepysnap.Circuit(circuit_config_path)
edges = c.edges["<biophysical pop>__<biophysical pop>__chemical"]   # check c.edges.population_names
df = edges.get(None, properties=["@source_node", "@target_node"])   # None = all edges
pairs = df.groupby(["@source_node", "@target_node"]).size()        # synapses per directed connection
print(pairs.sort_values(ascending=False).head())                   # pick a pre→post with several synapses
```

For a **5–20-cell set**: start from a reciprocal pair with many synapses, repeatedly add the neighbour with the most connections to the cells already in the set, and count the internal connections before generating. (On prod this gave 8 cells with 29 internal connections / 392 synapses.)

```python
import pandas as pd
links = pairs.reset_index(name="n")                                # pre, post, synapses
src, tgt = "@source_node", "@target_node"
# 1. reciprocal pair with the most synapses
recip = links.merge(links, left_on=[src, tgt], right_on=[tgt, src], suffixes=("", "_back"))
recip = recip[recip[src] < recip[tgt]]
best = recip.loc[(recip["n"] + recip["n_back"]).idxmax()]
cells = {int(best[src]), int(best[tgt])}
# 2. grow: add the neighbour with the most connections to/from the set
while len(cells) < 8:
    into = links[links[tgt].isin(cells) & ~links[src].isin(cells)][src]
    out = links[links[src].isin(cells) & ~links[tgt].isin(cells)][tgt]
    cells.add(int(pd.concat([into, out]).value_counts().index[0]))
# 3. check internal connectivity before generating
internal = links[links[src].isin(cells) & links[tgt].isin(cells)]
print(sorted(cells), len(internal), "connections,", internal["n"].sum(), "synapses")
```

### Response

`200 OK` with the **campaign ID** as a plain string. Pass lists to sweep (e.g. several neuron sets) — see [[parameter-scan]].

## Step 2: Find the Child Config ID

```
GET /api/entitycore/task-config?task_config_type=circuit_extraction__config&task_config_generator_id=<campaign-id>
```

## Step 3: Estimate Cost and Check the Neuron Count

`POST /api/obi-one/declared/task/estimate` with `{ "task_type": "circuit_extraction", "config_id": "<child-config-uuid>" }` → `{ cost, parameters: { count, ... } }`. Show the user the estimated cost and get their go-ahead before launching (see [[parameter-scan]]).

**Before launching, check that `parameters.count` equals the number of neurons you meant to keep.** If it equals the parent's neuron count, `initialize.neuron_set` is missing or wrong (see the warning in Step 1) — fix the config and regenerate; do not launch.

## Step 4: Launch the Job

`POST /api/obi-one/declared/task/launch` with `{ "task_type": "circuit_extraction", "config_id": "<child-config-uuid>" }` → `{ task_type, config_id, activity_id, job_id }`.

If launch returns 500 `"Failed to submit task job"`, see [[parameter-scan]], section "When /task/launch returns 500" (`#when-tasklaunch-returns-500`).
## Step 5: Monitor and Collect

- **Poll:** `GET /api/obi-one/declared/task/<job-id>`
- **Stream:** `GET /api/obi-one/declared/task/<job-id>/stream`

On success a new **Circuit** is registered. It links back to the parent via a `derivation` (`root_circuit_id` points to the topmost ancestor, which equals the parent only if the parent is itself a root), and reports its own `number_neurons`, `number_synapses`, `number_connections`, and `scale` (`pair` for 2 neurons, `small` for ≤ 20).

**Node ids are renumbered.** The sub-circuit's node ids start again at 0, so the parent's id 5 may become 1. The mapping is written to `id_mapping.json` in the extracted circuit, per population, as aligned `new_id` / `parent_id` / `original_id` lists; use it whenever you target specific cells afterwards (e.g. a pre/post pair in [[obi-circuit-simulation]]).

## Field Reference

### CircuitExtractionScanConfig.Initialize

| Field | Type | Required | Default | Description |
|-------|------|----------|---------|-------------|
| `circuit` | `CircuitFromID` | ✓ | — | Parent SONATA circuit to extract from |
| `neuron_set` | `BiophysicalNeuronSetReference` (or another `*NeuronSetReference`) | | all biophysical / all point neurons | Reference to the `neuron_sets` block that defines which cells to keep. **Required in practice** — see the warning in Step 1. |
| `do_virtual` | bool | | `true` | Also keep the virtual (input) populations that target the kept cells, with their connectivity. |
| `create_external` | bool | | `true` | Turn non-virtual parent cells outside the set that target the kept cells into a new virtual `external` population. |

With both defaults on, even a 2-neuron extraction carries hundreds of virtual input nodes and thousands of input synapses. Set them to `false` for an isolated sub-circuit.

### neuron_sets

Dictionary of neuron-set blocks. Each defines a criterion for which cells to keep (by node-set name, property query, id list, or a combined set). A block only takes effect when `initialize.neuron_set` references it.

## Critical: Campaign ID ≠ Launchable Config ID

The generate endpoint returns the campaign ID; estimate/launch need the child config ID from Step 2. See [[parameter-scan]].

---

## Working directory

```
/home/jovyan/<topic>/
├── logbook.md
├── results/            ← extracted sub-circuit(s); one subdir per neuron set / parameter setting
├── plots/              ← population / connectivity summaries of the sub-circuit
└── code/
```

## Logbook

Every extraction session is logged per [[obi-logbook]].

Record, as the session goes:

- **Objective** — what the sub-circuit is for and why this parent circuit.
- **Parent circuit** — its provenance: source model, brain region, build category, scale, neuron and synapse counts.
- **Selection criterion** — the neuron set in scientific terms: which cell types / layers / region the extraction keeps, and the reasoning. This is the heart of the record.
- **Result** — the extracted circuit's neuron/synapse/connection counts and scale, and how it relates biologically to the parent.
- **Caveats** — boundary effects (afferents from cut cells become virtual/severed), altered connectivity statistics, any population that was dropped.

Do **not** log endpoints, campaign-vs-config mechanics, cost estimates, job polling, or auth — see [[obi-logbook]].

## Linking

**Link everything.** Per [[obi-links]], `{domain}` matches the environment the calls ran against (`staging.openbraininstitute.org` / `www.openbraininstitute.org`).

- **Entities** — `https://{domain}/app/entity/{id}`. Link the parent circuit and the extracted sub-circuit; link id cells in the provenance table (parent in → sub-circuit out).
- **Sandbox files** — connectivity/population plots: `download_url` from `{obi}:get-sandbox-download-url` with `/files/` → `/lab/tree/`.
- **Launched campaigns** — extraction lives under the **Extract** activity: `https://{domain}/app/virtual-lab/{vlab_id}/{project_id}/workflows?tactivity=extract&ttype=circuit_extraction_campaign`.
