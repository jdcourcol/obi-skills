---
name: ion-channel-api
description: Guide for building ion channel models from recordings and running ion channel model simulations via the obi-one and EntityCore REST APIs. Covers depolarization-activated channels (Hodgkin-Huxley, e.g. Kv) and hyperpolarization-activated channels (HCN). Use when the user wants to fit ion channel models from electrophysiology traces, simulate ion channel models, or manage ion channel entities.
license: Apache-2.0
---

# Ion Channel Building & Simulation: End-to-End API Flow

> **Generic skills this one builds on — follow them, don't re-derive:**
> - [[obi-sandbox-auth]] — how to obtain, exchange, and refresh OBI credentials, and the offline-access consent flow before long-running fits/simulations. Never construct auth calls ad hoc; the "Authentication" section below assumes a token obtained that way.
> - [[chat-obi-sandbox-bridge]] — (Claude Chat / Claude Desktop) run heavy work on the OBI sandbox, and get result files (traces, fit plots, `.mod` files) back to the user from there.
> - [[obi-logbook]] — **mandatory.** Keep a scientific logbook for every fitting or simulation session. See the Logbook section below.
> - [[obi-links]] — every entity id, sandbox file, and launched campaign handed to the user goes out as a hyperlink, never as a bare UUID or path. See the Linking section below.

## Overview

There are two distinct workflows for ion channels:

1. **Ion Channel Fitting** — Build an ion channel model (`.mod` file) from electrophysiology recordings
2. **Ion Channel Model Simulation** — Simulate one or more existing ion channel models with custom stimuli/recordings

Both use the same endpoint patterns as other obi-one campaign workflows.

## Authentication (all requests)

Every request requires:

- `Authorization: Bearer <keycloak_token>` — OIDC token from Keycloak (realm: SBO)
- `virtual-lab-id: <uuid>` — HTTP header, from `$OBI_VLAB_ID` in the sandbox
- `project-id: <uuid>` — HTTP header, from `$OBI_PROJECT_ID` in the sandbox

Read both from the environment, never from memory: a tool call can be redirected to another project, and the environment follows while remembered ids do not. See [[virtual-lab-manager-api]].

Base URLs:

- Staging: `https://staging.cell-a.openbraininstitute.org`
- Production: `https://cell-a.openbraininstitute.org`

---

## Part 1: Ion Channel Fitting (Building a Model)

### Concept

Takes electrophysiology recordings (NWB files stored as `ion-channel-recording` entities) and fits Hodgkin-Huxley-style equations to produce an ion channel model (`.mod` file registered as `ion-channel-model` entity).

### Entity Model

Fitting uses the generic task-config entities, like skeletonization:

```
IonChannelRecording(s) (input, all at the same temperature)
    │
    ▼
IonChannelFittingScanConfig (obi-one form)
    │
    ├── ion_channel_modeling__campaign (task-config)  ← parent, stores grid-scan parameters
    │
    ├── ion_channel_modeling__config (task-config)    ← child, one per grid coordinate, LAUNCHABLE
    │       └── task_config_generator_id → campaign ID
    │
    └── ion_channel_modeling__config_generation (task-activity)  ← links campaign → configs
    │
    ▼ (run each config)
ion_channel_modeling__execution (task-activity) → IonChannelModel (output) — .mod file + figures
```

### Pre-requisite: Finding Ion Channel Recordings

```
GET /api/entitycore/ion-channel-recording?ion_channel__name=Kv1.1&authorized_public=true
```

Use `authorized_project_id=<project-id>` for the project's own recordings, `authorized_public=true` for public ones, and narrow with `ion_channel__name` or `temperature`.

Each recording has metadata including `ion_channel`, `temperature`, `ljp` (liquid junction potential), `brain_region`, and `subject`. `ion_channel.name` decides which model type fits it (see Model Types).

### Step 1: Generate the Fitting Campaign

**Endpoint:** `POST /api/obi-one/generated/ion-channel-fitting-scan-config-generate-grid`

**Request body:**

```json
{
  "type": "IonChannelFittingScanConfig",
  "info": {
    "type": "Info",
    "campaign_name": "My Ion Channel Fitting",
    "campaign_description": "Fitting Kv channel from patch-clamp data"
  },
  "initialize": {
    "type": "IonChannelFittingScanConfig.Initialize",
    "recordings": [
      {"type": "IonChannelRecordingFromID", "id_str": "<ion-channel-recording-uuid>"},
      {"type": "IonChannelRecordingFromID", "id_str": "<another-recording-uuid>"}
    ],
    "model_properties": {
      "type": "IonChannelModelProperties",
      "ion_channel_name": "Kv1_custom"
    }
  },
  "model_type": {
    "type": "HodgkinHuxleyIonChannelModel",
    "minf_eq": "sig_fit_minf",
    "mtau_eq": "sig_fit_mtau",
    "hinf_eq": "sig_fit_hinf",
    "htau_eq": "sig_fit_htau",
    "m_power": 1,
    "h_power": 1
  }
}
```

For an HCN channel, only `model_type` changes:

```json
"model_type": {
  "type": "HyperpolarizationActivatedIonChannelModel",
  "minf_eq": "sig_fit_minf",
  "mtau_eq": "bell_fit_mtau",
  "m_power": 1,
  "reversal_potential": -30.0
}
```

### Recordings

`recordings` holds 1 to 3 recordings, and all of them are fitted together into one model, not one model each.

### Model Properties

`initialize.model_properties` sets what the fitted model is registered with. It is optional, and so is each field: an unset field comes from the recordings.

| Field | Type | Unset: taken from the recordings |
|-------|------|----------------------------------|
| `ion_channel_name` | string | The recordings' ion channel, as a NEURON name: `Kv6.2` gives `Kv6_2` |
| `temperature` | float (°C) | The recordings' temperature |
| `species` | `{"type": "SpeciesFromID", "id_str": ...}` | The recordings' species |
| `strain` | `{"type": "StrainFromID", "id_str": ...}` | The strain of the recordings of that species, if any |
| `brain_region` | `{"type": "BrainRegionFromID", "id_str": ...}` | The deepest region containing all the recordings' regions |

When the recordings differ in ion channel, temperature, species or strain, generation fails with a 422 that names the property ("The recordings differ in temperature (...), so set the model's temperature"), before anything is registered. Set that property to fit them together. A strain must be a strain of the species.

The model's subject is the recordings' own subject when they share one with the model's species and strain. Otherwise it is a `Generic <species>[/<strain>]` subject, registered in the project if there is none yet.

### Ion Channel Name Constraints

- Must start with a letter or underscore
- Can only contain letters, numbers, and underscores
- Used as the SUFFIX in the generated `.mod` file

### Model Types

`model_type` is one of two models, chosen by the channel of the recordings:

| `type` | For | Gates | Current in the `.mod` file |
|--------|-----|-------|---------------------------|
| `HodgkinHuxleyIonChannelModel` | Channels opened by depolarization, like Kv | m and h | Potassium: `USEION k READ ek WRITE ik` |
| `HyperpolarizationActivatedIonChannelModel` | HCN1, HCN2, HCN3, HCN4 | m only (no inactivation) | `NONSPECIFIC_CURRENT ihcn`, with `ehcn` set to `reversal_potential` |

The model must match the recordings, by the name of their `ion_channel`. Generation fails with a 422 when HCN recordings are given the Hodgkin-Huxley model, when other recordings are given the HCN model, or when HCN and other recordings are mixed.

### Available Equations

| Field | Hodgkin-Huxley | HCN | Description |
|-------|----------------|-----|-------------|
| `minf_eq` | `sig_fit_minf` | `sig_fit_minf` (decreasing with voltage) | Steady state of m |
| `mtau_eq` | `sig_fit_mtau` (default), `thermo_fit_mtau`, `thermo_fit_mtau_v2`, `bell_fit_mtau` | `bell_fit_mtau` (default), `thermo_fit_mtau` | Time constant of m |
| `hinf_eq` | `sig_fit_hinf` | — | Steady state of h |
| `htau_eq` | `sig_fit_htau` | — | Time constant of h |

For HCN, the recordings only give the time constant below the half-activation voltage, so only the equations that can peak there are offered.

### Gate Exponents and Reversal Potential

| Field | Model | Type | Default | Constraints | Description |
|-------|-------|------|---------|-------------|-------------|
| `m_power` | both | int or list of int | 1 | 1–4 | Exponent p in g = ḡ · mᵖ · hᵍ |
| `h_power` | Hodgkin-Huxley | int or list of int | 1 | 0–4 | Exponent q in g = ḡ · mᵖ · hᵍ |
| `reversal_potential` | HCN | float or list of float | -30.0 | mV | Reversal potential of the HCN current |

The HCN reversal potential cannot be measured from the activation protocol, where the current is inward at every step, so it is set; -30 mV is typical in physiological solutions.

A list sweeps the value: `"m_power": [1, 2], "h_power": [0, 1]` gives 2×2 = 4 configs, one fit each, and `"reversal_potential": [-35.0, -30.0, -25.0]` gives 3. The models of a sweep are all registered under the campaign name with the same SUFFIX, so record which config produced which model.

### What HCN Recordings Need

The HCN fit uses only the Activation protocol of the recordings: long hyperpolarizing steps from a depolarized holding voltage. A fit fails, at run time rather than at generation, when:

- A repetition has fewer than 2 steps at or above -50 mV, where the channel is closed; they are used to estimate the leak.
- Fewer than 3 steps have a reliable activation time constant: the current must visibly activate during the step, with a time constant shorter than the step. Longer or more hyperpolarized steps are needed.
- The file has no Activation protocol with a stimulus command ("No usable activation traces").

> **Availability:** as of 2026-12-09, production has no HCN1–4 ion channel recordings (`ion_channel__name__ilike=%hcn%` returns 0), although the HCN1–4 ion channel entities exist. An HCN fit needs recordings uploaded first; check before planning one.

### Response

Returns the **campaign ID** (the `ion_channel_modeling__campaign` task-config):

```
"<campaign-uuid>"
```

The campaign is not launchable; run its child configs.

### Step 2: Find the Configs to Run

```
GET /api/entitycore/task-config?task_config_type=ion_channel_modeling__config&task_config_generator_id=<campaign-id>
```

Children are named `Ion channel modeling 0`, `Ion channel modeling 1`, … — not after the campaign — so find them by `task_config_generator_id`, not by name.

### Step 3: Estimate, then Run Each Config

The fit runs on the obi-one launch system, one request per child config. This is the path the platform's build workflow uses.

Estimate first with the same body on `POST /api/obi-one/declared/task/estimate` (a fit was estimated at 6 credits on production). Show the user the estimated cost and get their go-ahead before launching (see [[parameter-scan]]).

**Endpoint:** `POST /api/obi-one/declared/task/launch`

**Request body:**

```json
{
  "task_type": "ion_channel_fitting",
  "config_id": "<child-config-uuid>"
}
```

**Response:**

```json
{
  "task_type": "ion_channel_fitting",
  "config_id": "<child-config-uuid>",
  "activity_id": "<task-activity-uuid>",
  "job_id": "<job-uuid>"
}
```

Each request reserves the credits for one fit. `activity_id` is the `ion_channel_modeling__execution` task-activity of the fit.

If launch returns **500 `"Failed to submit task job"`**, no job was created: there is no `job_id`, so the Step 4 logs do not exist, and the execution task-activity is left in `error`. See [[parameter-scan]], section "When /task/launch returns 500" (`#when-tasklaunch-returns-500`).

### Step 4: Monitor

```
GET /api/entitycore/task-activity/<activity-id>
```

`status` goes `pending` → `running` → `done` or `error`. When it is `done`, `generated` holds the `IonChannelModel`. The job status and logs are also available:

```
GET /api/obi-one/declared/task/<job-id>
GET /api/obi-one/declared/task/<job-id>/stream
```

When a fit fails, the reason is in the job logs, as `Ion channel modeling failed: <reason>`.

### Output: IonChannelModel Entity

After fitting, the result is registered as an `ion-channel-model` entity in EntityCore with:
- `.mod` file (NEURON mechanism)
- Thumbnail (PNG)
- Figures (PDF) — traces, stimuli, steady state, time constant plots
- Figure summary JSON
- Metadata: `nmodl_suffix`, `conductance_name`, `neuron_block`, `temperature_celsius`, `brain_region`, `subject`

The model's `name` is the campaign name, `nmodl_suffix` is the resolved `ion_channel_name`, and `conductance_name` is `g<ion_channel_name>bar`. `temperature_celsius`, `brain_region` and `subject` are the resolved model properties. For an HCN model, `neuron_block` has a `nonspecific` current (`ihcn`) and no `useion`.

Query the output:
```
GET /api/entitycore/ion-channel-model?authorized_project_id=<project-id>
```

(or `authorized_public=true` for public models).

---

## Part 2: Ion Channel Model Simulation

### Concept

Simulate one or more existing ion channel models with customizable stimuli, recordings, and temperature. Produces SONATA-format simulation results.

### Entity Model

```
IonChannelModel(s) (input)
    │
    ▼
IonChannelModelSimulationScanConfig (obi-one form)
    │
    ├── SimulationCampaign (EntityCore)
    ├── Simulation(s) (EntityCore, one per coordinate)
    └── SimulationCampaignGeneration (activity)
    │
    ▼ (launch each simulation)
    │
SimulationExecution (activity) → Job (launch-system)
    │
    ▼
Simulation results (SONATA output files)
```

### Pre-requisite: Finding Ion Channel Models

```
GET /api/entitycore/ion-channel-model?authorized_project_id=<project-id>
GET /api/entitycore/ion-channel-model?authorized_public=true
```

The first lists the project's own models, the second public ones. Important fields: `id`, `nmodl_suffix`, `conductance_name`, `max_permeability_name`.

### Step 1: Generate the Simulation Campaign

**Endpoint:** `POST /api/obi-one/generated/ion-channel-model-simulation-scan-config-generate-grid`

**Request body:**

```json
{
  "type": "IonChannelModelSimulationScanConfig",
  "info": {
    "type": "Info",
    "campaign_name": "Ion Channel Simulation",
    "campaign_description": "Simulating Kv1 model"
  },
  "initialize": {
    "type": "IonChannelModelSimulationScanConfig.Initialize",
    "simulation_length": 1000.0,
    "v_init": -80.0,
    "temperature": 34.0
  },
  "ion_channel_models": {
    "my_channel": {
      "type": "IonChannelModelWithConductance",
      "ion_channel_model": {
        "type": "IonChannelModelFromID",
        "id_str": "<ion-channel-model-uuid>"
      },
      "conductance": 0.001
    }
  },
  "stimuli": {
    "vclamp": {
      "type": "SEClampSomaticStimulus",
      "neuron_set": null,
      "level1_duration": 250.0, "level1_voltage": -80.0,
      "level2_duration": 500.0, "level2_voltage": [-60.0, -40.0, -20.0, 0.0, 20.0, 40.0],
      "level3_duration": 250.0, "level3_voltage": -80.0
    }
  },
  "recordings": {
    "current": {
      "type": "IonChannelVariableRecording",
      "neuron_set": null,
      "dt": 0.1,
      "variable": {
        "type": "IonChannelVariableForRecording",
        "ion_channel_id": "<ion-channel-model-uuid>",
        "variable_name": "ik_Kv1_1"
      }
    }
  },
  "timestamps": {}
}
```

- `initialize` takes `simulation_length` (ms, default 1000), `v_init` (mV, default -80), `temperature` (°C) and `random_seed`; it rejects unknown fields, so `duration` is a 422.
- **`conductance` is not applied (platform bug, 2026-12-09).** The simulation uses the `.mod` file's default conductance whatever value is requested (for Kv1.1, 1e-5 instead of the requested 1e-3 S/cm²). See Known Issues.
- **Stimuli.** For channel characterization use voltage clamp. `SEClampSomaticStimulus` is a three-level clamp (`level{1,2,3}_duration` in ms, `level{1,2,3}_voltage` in mV) and takes no timestamps. A list on a level (above, `level2_voltage`) is a sweep: one simulation per value, as for an activation I–V. `MultiLevelSEClampSomaticStimulus` takes `duration_voltage`: a list of `{"type":"DurationVoltageCombination","duration":…,"voltage":…}` played back to back from t = 0. The current-clamp somatic stimuli (`ConstantCurrentClampSomaticStimulus`, …) are also accepted.
- **Recordings.** `IonChannelVariableRecording` records one variable of a model: `variable_name` is a NEURON range variable, `<name>_<nmodl_suffix>` — the channel current is `i<ion>_<suffix>` (`ik_Kv1_1`, `ina_NaTg`; `ihcn_<suffix>` for an HCN model), the conductance `<conductance_name>_<nmodl_suffix>`, both fields of the IonChannelModel entity (e.g. `gKv1_1bar_Kv1_1_0001`). `SomaVoltageRecording` records the membrane voltage (`dt`, ms).

### Ion Channel Model Reference Types

| Type | Use when |
|------|----------|
| `IonChannelModelWithConductance` | Model has a `conductance_name` (most common) |
| `IonChannelModelWithMaxPermeability` | Model has a `max_permeability_name` (e.g., calcium channels) |
| `IonChannelModelWithoutConductance` | Model has neither (auxiliary mechanisms) |

### Parameter Sweep

Any numeric field can be a list to create a grid:

```json
"conductance": [0.0001, 0.001, 0.01],
"temperature": [22.0, 34.0, 37.0]
```

This creates 3×3 = 9 simulations. Until the conductance bug (Known Issues) is fixed, a `conductance` sweep gives identical traces.

### Response

Returns the **campaign ID** (SimulationCampaign):

```
"<campaign-uuid>"
```

### Step 2: Find Simulations to Launch

The simulation generation creates `Simulation` entities linked to the campaign:

```
GET /api/entitycore/simulation?simulation_campaign_id=<campaign-id>
```

### Step 3: Launch Simulations

**Endpoint:** `POST /api/obi-one/declared/task/launch`

**Request body:**

```json
{
  "task_type": "ion_channel_model_simulation_execution",
  "config_id": "<simulation-uuid>"
}
```

Note: The `task_type` for ion channel simulation execution is `ion_channel_model_simulation_execution` (legacy entity path using `Simulation` entity directly, not `task-config`). Run `POST /api/obi-one/declared/task/estimate` with the same body first (about 1 credit per simulation). Show the user the estimated cost and get their go-ahead before launching (see [[parameter-scan]]). A 500 `"Failed to submit task job"` here is the same launch failure as in Part 1 — see [[parameter-scan]], section "When /task/launch returns 500" (`#when-tasklaunch-returns-500`).

### Step 4: Monitor

```
GET /api/obi-one/declared/task/<job-id>
GET /api/obi-one/declared/task/<job-id>/stream
```

### Output

One SONATA report per recording, `<recording-name>.h5` (above, `current.h5`), plus `spikes.h5`:

- `/report/All/data` — the recorded variable over time
- `/report/All/mapping/time` — `[start, stop, dt]`

Read the reports with `libsonata.ElementReportReader`. Under voltage clamp, `spikes.h5` only marks the clamp steps that cross the spike threshold.

As a sanity check, Kv1.1 under an SEClamp staircase gives an outward `ik` that grows with depolarization and is slightly inward at -80 mV (EK ≈ -77 mV).

---

## Known Issues

- **Requested `conductance` is not applied in ion channel model simulations** (platform bug, present in obi-one main and entitysdk main/0.22.2 on 2026-12-09). obi-one's staging passes `{<conductance_name>: value}`, but entitysdk's `create_hoc_file` only reads the key `"conductance"`, so the `.mod` default is used (for Kv1.1, 1e-5 instead of the requested 1e-3 S/cm²). A conductance sweep gives identical traces.

---

## EntityCore Entity Types Reference

| Entity Type | API Route | Description |
|-------------|-----------|-------------|
| `ion-channel-recording` | `/api/entitycore/ion-channel-recording` | Input electrophysiology traces (NWB) |
| `ion-channel-model` | `/api/entitycore/ion-channel-model` | Built model (.mod + metadata) |
| `task-config` | `/api/entitycore/task-config` | Fitting campaign (`ion_channel_modeling__campaign`) and configs (`ion_channel_modeling__config`) |
| `task-activity` | `/api/entitycore/task-activity` | Fitting config generation and fit executions |
| `ion-channel-modeling-campaign` | `/api/entitycore/ion-channel-modeling-campaign` | Legacy fitting campaign, from before the task-config entities |
| `simulation-campaign` | `/api/entitycore/simulation-campaign` | Simulation campaign |
| `simulation` | `/api/entitycore/simulation` | Individual simulation |

## Key Differences from Generic Task-Config Flow (e.g., Skeletonization)

| Aspect | Ion Channel Fitting | Ion Channel Simulation | Skeletonization |
|--------|--------------------|-----------------------|-----------------|
| Entity types | Generic (task-config) | Legacy (Simulation) | Generic (task-config) |
| Campaign entity | `task-config` (type: `ion_channel_modeling__campaign`) | `SimulationCampaign` | `task-config` (type: `skeletonization__campaign`) |
| Child config | `task-config` (type: `ion_channel_modeling__config`) | `Simulation` | `task-config` (type: `skeletonization__config`) |
| Launch via | `/declared/task/launch` with `ion_channel_fitting` | `/declared/task/launch` with `ion_channel_model_simulation_execution` | `/declared/task/launch` with `morphology_skeletonization` |
| Config ID for launch | task-config child ID | Simulation entity ID | task-config child ID |

## Ion Channel Model Fields (EntityCore)

| Field | Type | Description |
|-------|------|-------------|
| `nmodl_suffix` | string | NEURON mechanism suffix (e.g., "Kv1_custom") |
| `conductance_name` | string or null | Name of conductance RANGE variable (e.g., "gKv1_custombar") |
| `max_permeability_name` | string or null | Name of max permeability variable |
| `temperature_celsius` | float | Temperature at which model was fitted |
| `is_ljp_corrected` | bool | Whether liquid junction potential was corrected |
| `is_temperature_dependent` | bool | Whether model includes temperature dependence |
| `is_stochastic` | bool | Whether model is stochastic |
| `neuron_block` | object | NEURON block metadata (RANGE vars, useion, etc.) |
| `brain_region` | object | Brain region the recording came from |
| `subject` | object | Subject metadata |

---

## Working directory

All files this workflow produces go under the conversation's topic directory on the persistent volume, per the convention in [[obi-logbook]] — one directory per scientific topic (`nav1.6-fitting`, `kv4.2-inactivation`), created before any work starts, reused if it already exists:

```
/home/jovyan/<topic>/
├── logbook.md
├── recordings/         ← NWB traces pulled from EntityCore
├── models/             ← fitted .mod files
├── results/            ← simulated traces, per condition
├── plots/              ← fit quality, I-V and activation curves
└── code/
```

`logbook.md`, `results/`, `plots/`, and `code/` are fixed by [[obi-logbook]]; `recordings/` and `models/` are this workflow's inputs and outputs.

## Logbook

Every fitting or ion-channel-simulation session is logged per [[obi-logbook]] — read it for the location, format, and content rules.

Record, as the session goes:

**For fitting (Part 1):**
- **Objective** — which channel, in which cell type / brain region / species, and what the model is for.
- **Recordings used** — which ion-channel recordings, the experimental protocol behind them (voltage steps, holding potential, temperature, solutions if known), and why these recordings suit the channel being fitted.
- **Model form** — the model type, equations and gate exponents chosen, and the **biophysical justification**: which gating processes (activation, inactivation) are being represented and why that form is appropriate for this channel. For HCN, the reversal potential used and why.
- **Model properties** — any property set rather than taken from the recordings (temperature, species, strain, brain region), and why.
- **Fit outcome** — the fitted kinetic parameters with units, the resulting voltage-dependence (V½, slope, time constants), and how well the model reproduces the recorded traces. Include the fit-quality figures.
- **Caveats** — temperature the fit is valid at, voltage range covered by the data, any gating process deliberately not modelled.

**For simulation (Part 2):**
- **Objective and models** — which ion channel models are being compared or characterised, and what question the simulation answers.
- **Protocol** — stimulus waveform, voltage range, durations, temperature, what is recorded.
- **Parameter sweep** — what is varied, over what range, and the biophysical reason.
- **Results** — current amplitudes, activation/inactivation curves, time constants (with units), plus the figures and what each shows.
- **Interpretation** — what the simulated behaviour means for the channel's role in cell excitability.

Do **not** log endpoints, campaign/config ID relationships, launch calls, polling, or auth — see the "What never goes in" list in [[obi-logbook]].

## Linking

**Link everything.** Per [[obi-links]], every entity, file, and campaign mentioned in a reply goes out as a hyperlink — a bare UUID or a bare path is a defect, not a style choice. `{domain}` is `staging.openbraininstitute.org` on staging, `www.openbraininstitute.org` on production, and must match the environment the calls ran against.

- **Entities** — `https://{domain}/app/entity/{id}`. Link the ion channel recordings used as fitting input, the `IonChannelModel` produced by the fit, the models fed into a simulation, and the campaign entities themselves.
- **Sandbox files** — traces, `.mod` files, fit-quality and I-V/activation plots: take the `download_url` from `{obi}:get-sandbox-download-url` and swap `/files/` for `/lab/tree/`, keeping the rest of the path (`home/jovyan` included). Link the `plots/` directory when there are several figures.
- **Launched campaigns** — `https://{domain}/app/virtual-lab/{vlab_id}/{project_id}/workflows?tactivity=build&ttype=ion_channel_build_campaign` for a fitting campaign (Part 1), and `…?tactivity=simulate&ttype=ion_channel_model_simulation` for a simulation campaign (Part 2). Send both query parameters — `ttype` alone leaves the page on the default Build tab.
