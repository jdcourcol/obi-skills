---
name: single-cell-simulation-api
description: Guide for building ME (morpho-electric) models and running single-neuron simulations via the OBI REST APIs. Covers ME model creation (morphology + e-model compatibility check + the memodel_build task), e-feature extraction, and single-neuron simulation campaigns launched through obi-one. Also covers running an ME model directly with bluecellulab in the sandbox.
license: Apache-2.0
---

# Single Cell / ME Model Building & Simulation

> **Generic skills this one builds on — follow them, don't re-derive:**
> - [[obi-sandbox-auth]] — how to obtain, exchange, and refresh OBI credentials, and the offline-access consent flow.
> - [[chat-obi-sandbox-bridge]] — (Claude Chat / Claude Desktop) run bluecellulab and other heavy work on the OBI sandbox, and get result files (voltage traces, plots) back to the user from there.
> - [[obi-logbook]] — **mandatory.** Keep a scientific logbook for every model-building or simulation session. See the Logbook section below.
> - [[obi-links]] — every entity id, sandbox file, and launched campaign handed to the user goes out as a hyperlink, never as a bare UUID or path. See the Linking section below.

## Overview

This skill covers the **synapse-free** single neuron (ME model). To simulate an ME-model **with synapses** (a synaptome), use [[synaptome-simulation-api]] — it takes a synaptome Circuit as input and launches with a different task type. Don't reuse the task types below for a synaptome run.

Single-cell workflows in OBI:

1. **ME Model Building** — Combine a morphology + e-model to create a single-neuron model (ME model)
2. **E-Feature Extraction** — Extract electrophysiological features from experimental traces
3. **ME Model Simulation (campaign)** — Generate and launch single-neuron simulations, including parameter sweeps
4. **Sandbox Simulation (bluecellulab)** — Direct simulation in the Python sandbox

## Authentication (all requests)

- `Authorization: Bearer <keycloak_token>` — Keycloak (realm: SBO)
- `virtual-lab-id: <uuid>` — HTTP header, from `$OBI_VLAB_ID` in the sandbox
- `project-id: <uuid>` — HTTP header, from `$OBI_PROJECT_ID` in the sandbox

Read both from the environment, never from memory: a tool call can be redirected to another project, and the environment follows while remembered ids do not. See [[virtual-lab-manager-api]].

Base URLs:
- Staging: `https://staging.cell-a.openbraininstitute.org`
- Production: `https://cell-a.openbraininstitute.org`

---

## Part 1: ME Model Building

### Concept

An ME model (single-neuron model) = **morphology** (cell shape) + **e-model** (electrical behaviour). The e-model must have an **e-type compatible with the morphology**. The platform enforces this via a compatibility check.

### Step 1: Find a Morphology

```
GET /api/entitycore/cell-morphology?authorized_public=true          # public morphologies
GET /api/entitycore/cell-morphology?authorized_project_id=<project-id>   # this project's private ones
```

Add `search=<text>` to narrow by name.

Key fields: `id`, `name`, `brain_region`, `subject` (contains `species`, `strain`).

### Step 2: Find Compatible E-Models

E-models have an `etypes` field (list of electrical types like "cAC", "cNAC", "bNAC", etc.). The e-model must be compatible with the morphology's geometry.

```
GET /api/entitycore/emodel?authorized_public=true        # or authorized_project_id=<project-id>
```

Key fields: `id`, `name`, `brain_region`, `species`, `etypes`, `exemplar_morphology`.

**Compatibility guidance for the user:**
- The e-model's **species** should match the morphology's species
- The e-model's **brain region** should be compatible (same or parent region)
- The e-model's **e-type** determines the electrical behaviour class — select one appropriate for the target neuron type (e.g., `cAC` for continuous accommodating, `bNAC` for burst non-accommodating)
- Some e-models are blacklisted and cannot be combined with any morphology (legacy models with known issues)

### Step 3: Check Compatibility

Before creating the ME model, verify the morphology + e-model pair is viable:

**Endpoint:** `POST /api/small-scale-simulator/single-neuron/compatibility/run`

**Request body:**
```json
{
  "morphology_id": "<cell-morphology-uuid>",
  "emodel_id": "<emodel-uuid>"
}
```

**Response:**
```json
{
  "message": "...",
  "data": {
    "status": "compatible",
    "compatible": true,
    "morphology_id": "<uuid>",
    "emodel_id": "<uuid>",
    "error": null,
    "details": null
  }
}
```

`status` is one of `compatible`, `incompatible`, `check_failed`; `compatible` is a legacy boolean kept for older clients. On `incompatible`, `error` and `details` explain why (e.g., section type mismatch, missing mechanisms). **Do not proceed** unless `status` is `compatible` — advise the user to select a different e-model. `check_failed` means the check itself errored, not that the pair is incompatible: retry once before giving up.

### Step 4: Build the ME Model

ME models are built by obi-one's `memodel_build` task, launched like every other task (see [[parameter-scan]]): generate → child config → estimate → launch. This is the same route as the web app's **Build** activity.

**Generate:** `POST /api/obi-one/generated/me-model-build-scan-config-generate-grid`

```json
{
  "type": "MEModelBuildScanConfig",
  "info": {
    "type": "Info",
    "campaign_name": "My L5 TPC Model",
    "campaign_description": "L5 thick-tufted pyramidal cell model"
  },
  "initialize": {
    "type": "MEModelBuildScanConfig.Initialize",
    "morphology": {"type": "CellMorphologyFromID", "id_str": "<cell-morphology-uuid>"},
    "emodel": {"type": "EModelFromID", "id_str": "<emodel-uuid>"}
  }
}
```

The campaign name and description become the ME model's name and description; species, strain and brain region are taken from the morphology. Returns the campaign id.

**Find the child config, estimate, launch:**

```
GET /api/entitycore/task-config?task_config_type=memodel_build__config&task_config_generator_id=<campaign-id>
```

```json
POST /api/obi-one/declared/task/estimate
POST /api/obi-one/declared/task/launch
{
  "task_type": "memodel_build",
  "config_id": "<child-config-uuid>"
}
```

Same body for both. Show the user the estimated cost and get their go-ahead before launching (see [[parameter-scan]]). The run appears on the workflows activity page (`tactivity=build&ttype=memodel_build_campaign`). If launch returns 500 "Failed to submit task job", see [[parameter-scan]] → "When /task/launch returns 500" (`#when-tasklaunch-returns-500`).

When the job is done, the ME model is registered in the project under the campaign name (`GET /api/entitycore/memodel?authorized_project_id=<project-id>&search=<campaign-name>`). Its **calibration result** (holding current, threshold current, input resistance) arrives about 30–40 s after the ME model is registered; `GET /api/entitycore/memodel/{id}` shows it under `calibration_result`, and `validation_status` stays `created` until validation finishes. Wait for the calibration before choosing stimulus amplitudes — the threshold current is the natural unit for them.

### E-Type Reference

Common electrical types:

| E-Type | Description |
|--------|-------------|
| `cAC` | Continuous accommodating |
| `cNAC` | Continuous non-accommodating |
| `bNAC` | Burst non-accommodating |
| `bAC` | Burst accommodating |
| `cSTUT` | Continuous stuttering |
| `bSTUT` | Burst stuttering |
| `dNAC` | Delayed non-accommodating |
| `dSTUT` | Delayed stuttering |

---

## Part 2: E-Feature Extraction (EModel Building Step 1)

### Concept

Extracts electrophysiological features from experimental recordings using BluePyEModel. Produces feature/protocol configurations for the optimisation stage. [[emodel-building]] is the full reference for this stage and the optimisation that follows; this part is a summary.

### Pre-requisite

```
GET /api/entitycore/electrical-cell-recording?authorized_public=true    # or authorized_project_id=<project-id>
```

### Endpoint

`POST /api/obi-one/generated/e-model-e-feature-extraction-scan-config-generate-grid`

### Request Body

```json
{
  "type": "EModelEFeatureExtractionScanConfig",
  "info": {
    "type": "Info",
    "campaign_name": "EFeature Extraction",
    "campaign_description": "Extract features from patch-clamp recordings"
  },
  "initialize": {
    "type": "ExtractionInitialize",
    "electrical_cell_recording": [
      {
        "type": "ElectricalCellRecordingFromID",
        "id_str": "<electrical-cell-recording-uuid>"
      }
    ]
  },
  "efeatures_by_protocol": { ... },
  "settings": { ... }
}
```

### Entity Flow

Uses generic task-config entities:
- Campaign: `task-config` (type: `efeature_extraction__campaign`)
- Child config: `task-config` (type: `efeature_extraction__config`)

### Find child configs and launch

```
GET /api/entitycore/task-config?task_config_type=efeature_extraction__config&task_config_generator_id=<campaign-id>
```

```json
POST /api/obi-one/declared/task/launch
{
  "task_type": "efeature_extraction",
  "config_id": "<child-config-uuid>"
}
```

Estimate first with the same body on `/declared/task/estimate`. Show the user the estimated cost and get their go-ahead before launching (see [[parameter-scan]]). If launch returns 500 "Failed to submit task job", see [[parameter-scan]] → "When /task/launch returns 500".

---

## Part 3: ME Model Simulation (Campaign-Based)

### Concept

Generate simulation campaigns for parameter sweeps. Creates SimulationCampaign + Simulation entities.

### Step 1: Generate Campaign

**Endpoint:** `POST /api/obi-one/generated/me-model-simulation-scan-config-generate-grid`

**Request body:**

```json
{
  "type": "MEModelSimulationScanConfig",
  "info": {
    "type": "Info",
    "campaign_name": "Single Neuron Simulation",
    "campaign_description": "Step current injection on L5_TPC"
  },
  "initialize": {
    "type": "MEModelSimulationScanConfig.Initialize",
    "circuit": {
      "type": "MEModelFromID",
      "id_str": "<memodel-uuid>"
    },
    "simulation_length": 1000.0,
    "v_init": -80.0,
    "random_seed": 1,
    "extracellular_calcium_concentration": 1.1
  },
  "timestamps": {
    "t0": {"type": "SingleTimestamp", "start_time": 100.0}
  },
  "stimuli": {
    "step_current": {
      "type": "ConstantCurrentClampSomaticStimulus",
      "timestamps": {"type": "TimestampsReference", "block_dict_name": "timestamps", "block_name": "t0"},
      "duration": 300.0,
      "amplitude": 0.5,
      "neuron_set": null
    }
  },
  "recordings": {
    "soma_voltage": {"type": "SomaVoltageRecording", "neuron_set": null, "dt": 0.1}
  },
  "morphology_locations": {},
  "neuronal_manipulations": {}
}
```

This is a 0.5 nA step from 100 to 400 ms with the soma voltage recorded every 0.1 ms (verified on production, 2026-12-08). `amplitude` is in nA and `duration` in ms; a list in either becomes a scan dimension (see [[parameter-scan]]). `neuron_set: null` means the single cell. Pick amplitudes relative to the ME model's calibrated threshold current (Part 1, Step 4).

**Stimulus types** (`stimuli`, 14): `ConstantCurrentClampSomaticStimulus`, `RelativeConstantCurrentClampSomaticStimulus`, `LinearCurrentClampSomaticStimulus`, `RelativeLinearCurrentClampSomaticStimulus`, `MultiPulseCurrentClampSomaticStimulus`, `HyperpolarizingCurrentClampSomaticStimulus`, `SubthresholdCurrentClampSomaticStimulus`, `SinusoidalCurrentClampSomaticStimulus`, `NormallyDistributedCurrentClampSomaticStimulus`, `RelativeNormallyDistributedCurrentClampSomaticStimulus`, `OrnsteinUhlenbeckCurrentSomaticStimulus`, `RelativeOrnsteinUhlenbeckCurrentSomaticStimulus`, `OrnsteinUhlenbeckConductanceSomaticStimulus`, `RelativeOrnsteinUhlenbeckConductanceSomaticStimulus`. The `Relative…` variants take `percentage_of_threshold_current` instead of `amplitude`.

**Recording types** (`recordings`): `SomaVoltageRecording`, `TimeWindowSomaVoltageRecording`, `MorphologyLocationVoltageRecording`, `TimeWindowMorphologyLocationVoltageRecording`. **Timestamp types**: `SingleTimestamp`, `RegularTimestamps`.

Every stimulus must reference a `timestamps` block by `TimestampsReference`; the schema in `/api/obi-one/openapi.json` gives each type's remaining fields.

### Initialize Fields

| Field | Type | Default | Description |
|-------|------|---------|-------------|
| `circuit` | `MEModelFromID` or list | required | ME model(s) to simulate |
| `simulation_length` | float or list | 1000.0 | Duration in ms — **min 1.0, max 12000.0** |
| `v_init` | float or list | -80.0 | Initial membrane potential (mV) |
| `random_seed` | int or list | 1 | Random seed |
| `extracellular_calcium_concentration` | float or list | 1.1 | Ca²⁺ (mM) |

### Step 2: Find Simulations

```
GET /api/entitycore/simulation?simulation_campaign_id=<campaign-id>
```

### Step 3: Estimate and launch

```json
POST /api/obi-one/declared/task/estimate
POST /api/obi-one/declared/task/launch
{
  "task_type": "single_neuron_simulation_execution",
  "config_id": "<simulation-uuid>"
}
```

Same body for both; one single-cell simulation was estimated at 1 credit. The run appears on the workflows activity page (see Linking). If launch returns 500 "Failed to submit task job", see [[parameter-scan]] → "When /task/launch returns 500" (`#when-tasklaunch-returns-500`).

---

## Part 4: Sandbox Simulation with bluecellulab

Simulate the ME model directly in the Python sandbox with bluecellulab when you need something the scan config cannot express (custom protocols, access to NEURON sections). Nothing is registered and there is no activity: results stay in the sandbox. This is not the route for a failed launch; for that, see [[parameter-scan]] → "When /task/launch returns 500".

### Step 1: Stage the ME model (verified on production, 2026-12-08)

```python
import os, subprocess
from pathlib import Path
from entitysdk.client import Client
from entitysdk.common import ProjectContext
from entitysdk.models import MEModel
from entitysdk.staging.memodel import stage_sonata_from_memodel

me_dir = Path("/home/jovyan/<topic>/me-model")   # not /tmp — see "Working directory"
me_dir.mkdir(parents=True, exist_ok=True)

# Client() with no arguments raises TypeError: token_manager is required.
client = Client(
    api_url="https://cell-a.openbraininstitute.org/api/entitycore",  # staging: https://staging.cell-a.openbraininstitute.org/api/entitycore
    project_context=ProjectContext(
        virtual_lab_id=os.environ["OBI_VLAB_ID"], project_id=os.environ["OBI_PROJECT_ID"]
    ),
    token_manager=os.environ["OBI_ACCESS_TOKEN"],
)
memodel = client.get_entity(entity_id="<memodel-uuid>", entity_type=MEModel)
stage_sonata_from_memodel(client=client, memodel=memodel, output_dir=me_dir)

# The mechanisms arrive as uncompiled .mod files: compile them once, together with
# bluecellulab's helper MODs. It prints the path of the compiled libnrnmech.
subprocess.run(["bluecellulab", "compile-mods",
                "--input-dir", str(me_dir / "mechanisms"),
                "--output-dir", str(me_dir),
                "--with-internal-mods"], check=True)
```

Staging writes only a SONATA **circuit**: `circuit_config.json`, `node_sets.json`, `All/nodes.h5` (population `All`), `hocs/<emodel>.hoc`, `morphologies/{swc,asc,h5}/` and `mechanisms/*.mod`. There is **no simulation config**, so `CircuitSimulation` cannot load it as is; build the cell from the hoc template and morphology instead (Step 2).

### Step 2: Simulate

Run the script as its own background process with `me-model/` as working directory, so NEURON picks up the compiled mechanisms and the run is not cut off by the ~30 s tool-call limit. Start it from execute-python with `Popen` (a plain `nohup … &` from execute-shell is killed when the call returns; see [[virtual-lab-manager-api]]):

```python
import subprocess
topic = "/home/jovyan/<topic>"
log = f"{topic}/results/<run>/run.log"   # create results/<run>/ first
subprocess.Popen(["python", f"{topic}/code/run_bcl.py"], cwd=f"{topic}/me-model",
                 stdout=open(log, "w"), stderr=subprocess.STDOUT, start_new_session=True)
```

```python
# /home/jovyan/<topic>/code/run_bcl.py
from pathlib import Path
import h5py
import numpy as np
from bluecellulab import Cell, EmodelProperties, Simulation
from bluecellulab.simulation.neuron_globals import NeuronGlobals

me = Path("/home/jovyan/<topic>/me-model")
out = Path("/home/jovyan/<topic>/results/<run>")

hoc = next((me / "hocs").glob("*.hoc"))
morph = next((me / "morphologies/asc").glob("*.asc"))

# Staged templates are "v6": init(gid, morphology_dir, morphology_name), which needs
# the calibrated currents. Read them from the staged SONATA nodes file.
with h5py.File(me / "All/nodes.h5") as f:
    dp = f["nodes/All/0/dynamics_params"]
    props = EmodelProperties(threshold_current=float(dp["threshold_current"][0]),
                             holding_current=float(dp["holding_current"][0]))
cell = Cell(str(hoc), str(morph), template_format="v6", emodel_properties=props)

# bluecellulab starts at -65 mV and Simulation.run takes no v_init: set it here.
NeuronGlobals.get_instance().v_init = -80.0

cell.add_step(start_time=200.0, stop_time=800.0, level=2 * props.threshold_current)   # nA

sim = Simulation()
sim.add_cell(cell)
sim.run(1000.0, cvode=False, dt=0.025)   # cvode defaults to True; pass False for a fixed step

t, v = cell.get_time(), cell.get_soma_voltage()
np.savez(out / "soma_v.npz", t=t, v=v)
print("spikes:", int(np.sum(np.diff((v > -20).astype(int)) == 1)))
```

`Cell(str(hoc), str(morph))` alone fails with `hoc_execerror: init not enough arguments`, and `template_format="v6"` without `emodel_properties` fails with "EmodelProperties must be provided for v6 template". Set the step relative to the threshold current: a fixed amplitude such as 0.2 nA can be below threshold and give no spikes.

The ME model's calibrated holding current (Part 1, Step 4) is not applied automatically: if it is non-zero, add it as a step covering the whole run.

Run end to end on production on 2026-12-09 (bluecellulab 2.6.114, NEURON 9.0.2). With `v_init` set, results match the platform (Part 3) within ~1 ms spike timing. For reference, C060110A5 + EM__sscxrat__cADpyr_L5TPC__0 at 0.5 nA gave rest −77 mV, first spike ~25 ms after step onset and ISIs ~42/98/139 ms, in both Part 3 and Part 4.

### Key bluecellulab API

| Method | Description |
|--------|-------------|
| `Cell(template_path, morphology_path, cell_id=None, record_dt=None, template_format="v5", emodel_properties=None)` | Construct a cell from a **hoc template + morphology file**. It takes neither a circuit config nor a `node_id`. |
| `CircuitSimulation(simulation_config, …)` | Loads a SONATA **simulation** config. Staging produces none, so it does not apply to a staged ME model. |
| `cell.add_step(start_time, stop_time, level, section=None, segx=0.5)` | Current clamp step (nA) |
| `cell.add_ramp(start_time, stop_time, start_level, stop_level, section=None, segx=0.5)` | Ramp injection |
| `cell.add_voltage_recording(section=None, segx=0.5, dt=None)` | Record voltage at another location |
| `sim.run(tstop, cvode=True, dt=0.025, …)` | Run simulation |
| `cell.get_time()` / `cell.get_soma_voltage()` | Time and soma voltage arrays (soma is always recorded) |
| `cell.get_voltage_recording(section=None, segx=0.5)` | Trace from `add_voltage_recording` |

---

## When to Use What

| Use case | API/Tool | Notes |
|----------|----------|-------|
| Build an ME model | obi-one generate-grid + task/launch (`memodel_build`) | Check compatibility first (Part 1) |
| Simulate an ME model, single run or sweep | obi-one generate-grid + task/launch (`single_neuron_simulation_execution`) | Part 3 |
| Launch returns 500 | — | [[parameter-scan]] → "When /task/launch returns 500" |
| Custom protocol, NEURON-level access | bluecellulab in sandbox | Part 4; nothing registered |
| E-feature extraction | obi-one generate-grid + task/launch | For building new e-models |

---

## ME Model Building Workflow Summary

```
1. User selects a morphology (cell-morphology entity)
   GET /api/entitycore/cell-morphology?authorized_public=true   (or authorized_project_id=...)

2. User browses e-models (filter by compatible species/region/etype)
   GET /api/entitycore/emodel?authorized_public=true   (or authorized_project_id=...)

3. Check compatibility
   POST /api/small-scale-simulator/single-neuron/compatibility/run
   → { data: { status: compatible | incompatible | check_failed, error, details } }

4. If compatible → build the ME model
   POST /api/obi-one/generated/me-model-build-scan-config-generate-grid → campaign id
   GET  /api/entitycore/task-config?task_config_type=memodel_build__config&task_config_generator_id=<campaign-id>
   POST /api/obi-one/declared/task/estimate, then /task/launch  (task_type: memodel_build)
   → ME model registered under the campaign name; calibration attaches ~30–40 s later

5. Simulate the new ME model
   - Campaign: obi-one generate-grid → estimate → task/launch (see Part 3)
   - Sandbox: bluecellulab (see Part 4)
```

## Advising Users on E-Model Selection

When helping a user choose an e-model for their morphology:

1. **Match species** — The e-model's species must match the morphology's subject species
2. **Match brain region** — Same region or a compatible parent/child region
3. **Consider e-type** — The electrical behaviour type should match the expected physiology:
   - Pyramidal cells → typically `cAC` (continuous accommodating)
   - Interneurons → varies: `bNAC`, `cNAC`, `cSTUT`, etc.
   - If unsure, suggest running the compatibility check with a few candidates
4. **Always run the compatibility check** — Even if species/region match, the morphology geometry may be incompatible with the e-model's mechanism placement (e.g., missing apical dendrite for a model that expects one)
5. **Blacklisted e-models** — Some legacy e-models are known to be incompatible with all morphologies. If the compatibility check fails repeatedly, suggest trying a different e-type family.

---

## EntityCore Types Reference

| Entity | API Route | Description |
|--------|-----------|-------------|
| `memodel` | `/api/entitycore/memodel` | Combined morphology + electrical model |
| `emodel` | `/api/entitycore/emodel` | Electrical model (HOC + params + mechanisms) |
| `cell-morphology` | `/api/entitycore/cell-morphology` | Neuron morphology |
| `simulation-campaign` | `/api/entitycore/simulation-campaign` | Campaign entity |
| `simulation` | `/api/entitycore/simulation` | Individual simulation |
| `electrical-cell-recording` | `/api/entitycore/electrical-cell-recording` | Experimental ephys traces |

---

## Working directory

All files this workflow produces go under the conversation's topic directory on the persistent volume, per the convention in [[obi-logbook]] — one directory per scientific topic (`l5-pyramidal-me-model`, `ca1-int-rheobase`), created before any work starts, reused if it already exists:

```
/home/jovyan/<topic>/
├── logbook.md
├── morphologies/       ← downloaded morphologies
├── emodels/            ← e-models, hoc/mod files
├── me-model/           ← the assembled ME model, staged as SONATA for bluecellulab
├── results/            ← voltage traces, spike times; one subdir per condition
├── plots/
└── code/
```

`logbook.md`, `results/`, `plots/`, and `code/` are fixed by [[obi-logbook]]; the rest are this workflow's inputs. When running bluecellulab in the sandbox (Part 4), stage the circuit under `me-model/` rather than `/tmp` — `/tmp` is ephemeral overlay storage and will not survive.

## Logbook

Every ME-model-building, e-feature-extraction, or single-cell simulation session is logged per [[obi-logbook]] — read it for the location, format, and content rules.

Record, as the session goes:

- **Objective** — the scientific question this single cell is meant to answer.
- **Morphology chosen** — name, cell type (m-type), brain region, species/strain, reconstruction provenance, and why this morphology over the alternatives.
- **E-model chosen** — name, e-type, what firing behaviour it reproduces, and the reason it was paired with this morphology. If the compatibility check drove the choice, record the *biological* reason the e-type suits the m-type, not the check itself.
- **E-features** (when extracting) — which experimental traces were used, which features were extracted, and their values with units and spread across cells.
- **Simulation protocol** — stimulus type and amplitude, injection site, holding potential, duration, temperature, recorded variables and locations, number of repetitions.
- **Parameter sweeps** — what varies, over what range, and the physiological reason for that range.
- **Results** — firing rate, spike count, threshold current (rheobase), latency, adaptation, voltage amplitudes — all with units — plus figures and what each shows.
- **Interpretation and caveats** — what the cell's behaviour means for the objective; limits of the model (single cell in isolation, no network input, parameter fitted at a different temperature, etc.).
- **Provenance table** — morphology, e-model, ME-model, campaign and simulation IDs.

If work ran through bluecellulab in the sandbox rather than the campaign path (Part 4), that is a plumbing detail: the logbook records the same science either way, and the choice only appears as a caveat if it changed the simulation itself (e.g. a different solver setting or timestep).

Do **not** log endpoints, launch/polling mechanics, auth-manager issues, or the choice of route itself — see the "What never goes in" list in [[obi-logbook]].

## Linking

**Link everything.** Per [[obi-links]], every entity, file, and campaign mentioned in a reply goes out as a hyperlink — a bare UUID or a bare path is a defect, not a style choice. `{domain}` is `staging.openbraininstitute.org` on staging, `www.openbraininstitute.org` on production, and must match the environment the calls ran against.

- **Entities** — `https://{domain}/app/entity/{id}`. Link the morphology and e-model chosen, the ME model created, the electrical recordings used for e-feature extraction, and the campaigns and simulations produced. Link the ids in the provenance table too.
- **Sandbox files** — voltage traces, plots, and staged models: take the `download_url` from `{obi}:get-sandbox-download-url` and swap `/files/` for `/lab/tree/`, keeping the rest of the path (`home/jovyan` included). This applies to bluecellulab output from Part 4 exactly as it does to campaign results.
- **Launched jobs** — `https://{domain}/app/virtual-lab/{vlab_id}/{project_id}/workflows?tactivity={activity}&ttype={type}`, always with both parameters:
  - ME model build campaign → `tactivity=build&ttype=memodel_build_campaign`
  - ME model simulation campaign (`MEModelSimulationScanConfig`) → `tactivity=simulate&ttype=me_model_circuit_simulation` (runs from before the scan-config editor list under the legacy `single_neuron_simulation`)

  (Synaptome build and synaptome simulation links live in [[build-synaptome]] and [[synaptome-simulation-api]].)

  Sandbox bluecellulab runs (Part 4) are not campaigns and have no activity page — link the entities and the output files instead.
