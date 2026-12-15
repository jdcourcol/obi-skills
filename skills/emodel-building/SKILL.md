---
name: emodel-building
description: Guide for building electrical (e-)models via the obi-one and EntityCore REST APIs — a two-stage workflow of e-feature extraction from electrophysiology recordings followed by BluePyEModel optimization against those features. Optimization registers an EModel, an MEModel pairing it with the exemplar morphology, and the MEModel's calibration and validation results. Use when the user wants to fit an e-model to experimental traces, extract e-features for optimization targets, or run an emodel optimization campaign.
license: Apache-2.0
---

# E-Model Building: Feature Extraction + Optimization

> **Generic skills this one builds on — follow them, don't re-derive:**
> - [[obi-sandbox-auth]] — authenticating against OBI from the sandbox. The "Authentication" section assumes a token obtained that way. In particular, **e-model optimization requires the offline-access consent flow before launch**: obi-one always runs it on cluster resources. E-feature extraction does not need it.
> - [[chat-obi-sandbox-bridge]] — (Claude Chat / Claude Desktop) run heavy work on the OBI sandbox and get result files back to the user.
> - [[obi-logbook]] — **mandatory.** Keep a scientific logbook for every e-model building session.
> - [[obi-links]] — every entity id, sandbox file, and launched campaign goes out as a hyperlink.
> - [[parameter-scan]] — the shared scan → estimate → launch mechanics, the campaign-vs-config distinction, and what to do when `/task/launch` fails. Used by both stages.
> - [[ephys-efeature-extraction]] — the *analysis* counterpart: computing ephys metrics on a single trace without building an e-model. This skill is about extraction as the **target-defining stage of optimization**, which is a different, launchable task.

## Overview

Building an e-model is a **two-stage** workflow, each stage a launch-system-backed obi-one task:

1. **E-feature extraction** (`task_type: efeature_extraction`) — BluePyEModel/BluePyEFe extract, per protocol and step amplitude, the e-features that become the **optimization targets**. The output is a **TaskResult** ("EFeature Extraction Result — `<campaign name>`") holding `extracted_features.json` and figures, linked to the input recordings.
2. **E-model optimization** (`task_type: emodel_optimization`) — BluePyEModel/NEURON fit ion-channel parameters so the model reproduces the extracted features. Its input target is the stage-1 TaskResult. On success it registers an EModel, an MEModel, a calibration result and validation results (see Step 5).

Both stages use the standard scan → estimate → launch pattern (see [[parameter-scan]]).

> **Optimization is an optional obi-one capability.** It requires the `bluepyemodel` extra. If the deployment was built without it, the optimization endpoint and task are not registered — extraction still works. Check that `/generated/e-model-optimization-scan-config-generate-grid` is in obi-one's `/openapi.json` before relying on it (it is on production as of 2026-12).

## Entity Model

```
ElectricalCellRecording(s)   ← input traces, from EntityCore
    │
    ▼   Stage 1: e-feature extraction  (Extract activity)
efeature_extraction__campaign / __config (task-config)   → LAUNCHABLE
    │   task_type = efeature_extraction
    ▼
TaskResult "EFeature Extraction Result — <campaign>"   (extracted_features.json, figures/)
    │
    │   + exemplar morphology + ion channel models
    ▼   Stage 2: optimization  (Optimize activity)
emodel_optimization__campaign / __config (task-config)   → LAUNCHABLE
    │   task_type = emodel_optimization
    ▼
EModel (model.hoc, emodel_optimization_output.json)
  └─ ValidationResult × ~12 (e-feature validation, figures)
TaskResult "EModel Optimization Result — <emodel>"
MEModel  ─┬─ MEModelCalibrationResult (holding, threshold, Rin)
          └─ ValidationResult × ~9
ETypeClassification
```

## Authentication (all requests)

- `Authorization: Bearer <keycloak_token>` — Keycloak (realm: SBO)
- `virtual-lab-id: <uuid>` / `project-id: <uuid>` — HTTP headers from `$OBI_VLAB_ID` / `$OBI_PROJECT_ID`

Read from the environment, never from memory. See [[virtual-lab-manager-api]].

Base URLs: `https://staging.cell-a.openbraininstitute.org` / `https://cell-a.openbraininstitute.org`.

---

## Stage 1 — E-feature Extraction

### Pre-requisite: Find the Recordings and their protocols

```
GET /api/entitycore/electrical-cell-recording?authorized_project_id=<project-id>   # the project's own
GET /api/entitycore/electrical-cell-recording?authorized_public=true               # public data
```

Most public recordings with an e-type label are simulated: on 2026-12-09 the first 700 listed were all `recording_origin: in_silico`. For experimental targets add `&recording_origin=in_vitro&etype__pref_label=<etype>`.

Each `electrical-cell-recording` carries `ljp` (liquid junction potential, mV), `recording_location`, `recording_type`, and its stimuli.

Then ask obi-one which protocols and step amplitudes the chosen recordings actually contain. Only those can go into the extraction body:

```
GET /api/obi-one/declared/mapped-electrical-cell-recording-properties?recording_ids=<id1>&recording_ids=<id2>
```

Its `AmplitudesByProtocol` property fills `extraction_amplitudes` below. Many recordings only contain `genericstep`; requesting a protocol that isn't present fails. `AmplitudesByProtocol` is the union over all chosen recordings, so an amplitude may be matched by a single sweep. Such a feature gets the default std (0.01) and its score saturates (250): prefer amplitudes covered by several sweeps.

### Step 1: Generate the Campaign

**Endpoint:** `POST /api/obi-one/generated/e-model-e-feature-extraction-scan-config-generate-grid`

Body is an `EModelEFeatureExtractionScanConfig` (required: `info`, `initialize`). Verified on production 2026-12 (feature list trimmed):

```json
{
  "type": "EModelEFeatureExtractionScanConfig",
  "info": {"type": "Info", "campaign_name": "L5 bAC extraction", "campaign_description": "..."},
  "initialize": {
    "type": "ExtractionInitialize",
    "electrical_cell_recording": [
      {"type": "ElectricalCellRecordingFromID", "id_str": "<recording-uuid-1>"},
      {"type": "ElectricalCellRecordingFromID", "id_str": "<recording-uuid-2>"}
    ]
  },
  "efeatures_by_protocol": {
    "type": "ProtocolAndFeatureSelection",
    "selection": {
      "type": "SelectEFeaturesByProtocol",
      "extra_features_by_protocol": {},
      "protocols": [{
        "type": "GenericStepProtocol",
        "stim_start": 0.0, "stim_end": 0.0,
        "extraction_amplitudes": [[-0.2, false], [0.0, false], [0.1, false], [0.2, false], [0.3, true]],
        "features": [
          {"type": "VoltageBaseFeature"},
          {"type": "MeanFrequencyFeature"},
          {"type": "APAmplitudeFeature"},
          {"type": "AHPDepthFeature"},
          {"type": "InvTimeToFirstSpikeFeature"}
        ]
      }]
    }
  },
  "settings": {"type": "Settings", "spike_detection_threshold": -20.0, "trace_resampling_timestep": 0.025}
}
```

- **`extraction_amplitudes`** — `[amplitude_nA, is_validation]` pairs. `true` holds that amplitude out of optimization and uses it for e-feature validation; with all `false` the optimization logs "No validation protocols held out". A held-out amplitude must also be named in Stage 2's `optimization_settings.validation_protocols`, otherwise optimization crashes with `ValueError: Could not find protocol named <protocol>`.
- **Protocol types** — besides `GenericStepProtocol`: `IDRestProtocol`, `IDThreshProtocol`, `IVProtocol`, `APWaveformProtocol`, `FirePatternProtocol`, `SpontaneousProtocol`, `SAHPProtocol`, `IDHyperpolProtocol`, and more. List them from obi-one's `/openapi.json` (`SelectEFeaturesByProtocol.protocols`).
- **Feature types** — each feature is its own schema (`VoltageBaseFeature`, `SpikecountFeature`, `ISICVFeature`, `AdaptationIndexFeature`, …). A `stim_start`/`stim_end` of `0.0` means auto-detect: on the protocol, from the NWB; on a feature, the protocol's detected timing.

Returns the **campaign ID** (a bare JSON string).

### Step 2–4: Find child, estimate, launch

```
GET /api/entitycore/task-config?task_config_type=efeature_extraction__config&task_config_generator_id=<campaign-id>
POST /api/obi-one/declared/task/estimate   { "task_type": "efeature_extraction", "config_id": "<child-config-uuid>" }
POST /api/obi-one/declared/task/launch     { "task_type": "efeature_extraction", "config_id": "<child-config-uuid>" }
```

Observed on production 2026-12: about 5 credits for one child config; always check the estimate. If launch returns 500 "Failed to submit task job", see [[parameter-scan]], "When /task/launch returns 500".

### Step 5: Find the extraction result

On success the job registers a TaskResult named "EFeature Extraction Result — `<campaign name>`". Its assets are `extracted_features.json` (each feature's `protocol_name` such as `Step_0.2`, `mean`, `original_std`, `sample_size`) and `figures/`. It is linked to the input recordings by derivation. **This TaskResult's id is the optimization target** in Stage 2.

```
GET /api/entitycore/task-result?authorized_project_id=<project-id>&order_by=-creation_date
GET /api/entitycore/task-result/{id}/assets/{asset_id}/download     # read extracted_features.json
```

Sanity-check the features before optimizing: monotonic f–I (`mean_frequency` rising with amplitude), plausible `voltage_base` (−60 to −80 mV), `sample_size` > 1 where possible.

---

## Stage 2 — E-model Optimization

> Requires the `bluepyemodel` extra (see Overview). Skip this stage if the endpoint is absent.

### Inputs

- **Target** — the Stage 1 TaskResult id.
- **Exemplar morphology** — a `cell-morphology` id, e.g. `GET /api/entitycore/cell-morphology?authorized_public=true&mtype__pref_label=<mtype>&subject__species__name=Rattus norvegicus`.
- **E-type** — an `etype` annotation id (`GET /api/entitycore/etype`).
- **Ion channel models** — `ion-channel-model` ids, e.g. `GET /api/entitycore/ion-channel-model?nmodl_suffix=NaTg`. To list each model's variables:

  ```
  GET /api/obi-one/declared/mapped-ion-channel-properties/emodel-optimization-variables?ion_channel_ids=<id1>&ion_channel_ids=<id2>
  ```

  It lists RANGE variables with units but no bounds, and includes currents and state variables (e.g. `ina_NaTg`, `gNaTg_NaTg`). Optimize the `g…bar_<suffix>` densities (S/cm²) and choose their bounds yourself.

### Step 1: Generate the Campaign

**Endpoint:** `POST /api/obi-one/generated/e-model-optimization-scan-config-generate-grid`

Body is an `EModelOptimizationScanConfig` (required: `info`, `initialize`, `target_efeatures`, `morphology`, `emodel_optimisation_parameters`). Verified on production 2026-12 (one mechanism per region shown):

```json
{
  "type": "EModelOptimizationScanConfig",
  "info": {"type": "Info", "campaign_name": "L5 bAC optimisation", "campaign_description": "..."},
  "initialize": {
    "type": "OptimizationInitialize",
    "emodel": "L5_bAC_v1",
    "etype": {"type": "ETypeClassFromID", "id_str": "<etype-uuid>"}
  },
  "target_efeatures": {
    "type": "TargetEFeaturesInput",
    "task_result": {"type": "TaskResultFromID", "id_str": "<stage-1-task-result-uuid>"}
  },
  "morphology": {
    "type": "CellMorphologyInput",
    "cell_morphology": {"type": "CellMorphologyFromID", "id_str": "<morphology-uuid>"}
  },
  "emodel_optimisation_parameters": {
    "type": "EModelOptimisationParameters",
    "mechanisms": {
      "type": "MechanismsBySectionList",
      "ion_channel_models": [
        {"type": "IonChannelModelFromID", "id_str": "<NaTg-uuid>"},
        {"type": "IonChannelModelFromID", "id_str": "<HCN-uuid>"}
      ],
      "mechanism_regions": {
        "somatic": [{
          "type": "MechanismRegionSelection",
          "ion_channel_model": {"type": "IonChannelModelFromID", "id_str": "<NaTg-uuid>"},
          "parameters": {"gNaTgbar_NaTg": {"type": "ParameterSelection", "distribution": "uniform",
            "value": {"type": "OptimizationValue", "mode": "bounds", "bounds": [0.0, 0.4], "value": null}}}
        }],
        "somaxon": [{
          "type": "MechanismRegionSelection",
          "ion_channel_model": {"type": "IonChannelModelFromID", "id_str": "<HCN-uuid>"},
          "parameters": {"gHCN3bar_HCN3_0063": {"type": "ParameterSelection", "distribution": "Exp 0",
            "value": {"type": "OptimizationValue", "mode": "bounds", "bounds": [1e-05, 5e-05], "value": null}}}
        }]
      }
    },
    "global_parameters": {
      "v_init":  {"type": "GlobalParameterSelection", "ion_channel_model": null, "value": {"type": "OptimizationValue", "mode": "fixed", "value": -80.0, "bounds": null}},
      "celsius": {"type": "GlobalParameterSelection", "ion_channel_model": null, "value": {"type": "OptimizationValue", "mode": "fixed", "value": 34.0, "bounds": null}}
    },
    "base_parameters": {
      "all": {
        "Ra":    {"type": "ParameterSelection", "distribution": "uniform", "value": {"type": "OptimizationValue", "mode": "fixed", "value": 100.0, "bounds": null}},
        "g_pas": {"type": "ParameterSelection", "distribution": "uniform", "value": {"type": "OptimizationValue", "mode": "bounds", "bounds": [1e-05, 6e-05], "value": null}},
        "e_pas": {"type": "ParameterSelection", "distribution": "uniform", "value": {"type": "OptimizationValue", "mode": "bounds", "bounds": [-95.0, -60.0], "value": null}}
      },
      "somatic": {"cm": {"type": "ParameterSelection", "distribution": "uniform", "value": {"type": "OptimizationValue", "mode": "fixed", "value": 1.0, "bounds": null}}}
    }
  },
  "distance_dependent_distributions": {
    "Exp 0": {"type": "ExponentialDistanceDependentDistribution",
              "function": "(-0.8696 + 2.087*math.exp(({distance})*0.0031))*{value}", "soma_ref_location": 0.5}
  },
  "morphology_settings": {"type": "MorphologySettings", "axon_modifier": "replace_axon_with_taper"},
  "optimization_settings": {"type": "OptimizationSettings", "optimiser": "SO-CMA", "max_ngen": 20, "offspring_size": 5, "seed": 1,
                            "validation_protocols": ["Step_0.3"]},
  "optimization_params": {"type": "OptimizationParams"}
}
```

- **Section lists** — `mechanism_regions` and `base_parameters` keys are section lists: `somatic`, `axonal`, `apical`, `basal`, `myelinated`, and the aliases `all`/`allact` (all four), `alldend` (apical+basal), `somadend`/`allnoaxon` (dendrites+soma), and `somaxon` (soma+axon).
- **`OptimizationValue`** — `mode: "fixed"` needs `value`; `mode: "bounds"` needs a strictly increasing `[low, high]` pair. The unused field stays `null`.
- **`distribution`** — `"uniform"`, or the name of an entry in `distance_dependent_distributions` (such as `"Exp 0"` above) for distance-dependent densities.
- **`axon_modifier`** — one of `replace_axon_with_taper` (default), `replace_axon_legacy`, `replace_axon_olfactory_bulb`, `bluepyopt_replace_axon`, `none`.
- **`optimization_settings`** — `optimiser` is one of `SO-CMA` (default), `MO-CMA`, `IBEA`. `max_ngen` is at most **50** (default 20); `offspring_size` is at most **20** (default 5; CMA needs at least 2). `seed`, `max_ngen` and `offspring_size` accept lists, and each value becomes a scan coordinate (see [[parameter-scan]]). Sweeping `seed` is the usual way to run replicas. `validation_protocols` (default empty) lists the protocols used only for validation and excluded from optimization: give one entry per amplitude held out in Stage 1, named as in `extracted_features.json`'s `protocol_name` (e.g. `IDrest_0.203`; `Step_0.3` for the `[0.3, true]` above). Plotting and calibration settings (`plot_*`, `max_threshold_voltage`, `validation_threshold`, …) have defaults.
- **`optimization_params`** — algorithm-specific (`sigma` for CMA; `eta`, `mutpb`, `cxpb` for IBEA). An empty block uses the defaults.

Returns the **campaign ID**.

### Step 2–4: Find child, estimate, launch

```
GET /api/entitycore/task-config?task_config_type=emodel_optimization__config&task_config_generator_id=<campaign-id>
POST /api/obi-one/declared/task/estimate   { "task_type": "emodel_optimization", "config_id": "<child-config-uuid>" }
POST /api/obi-one/declared/task/launch     { "task_type": "emodel_optimization", "config_id": "<child-config-uuid>" }
```

Observed on production 2026-12: about 20 credits for one child config (2 generations × 2 offspring), and about 4–5 min wall time.

Before launching, in this order:

1. **Estimate and ask.** Show the user the estimated cost and get their go-ahead, as for any launch.
2. **Offline-access consent.** Optimization always runs on cluster resources, so follow [[obi-sandbox-auth]], Trigger 3: show the consent link, wait for the user to confirm they completed it, check `/v1/offline-token-id`, and launch with a token minted from that offline id. Without consent, launch returns 500 "Failed to submit task job" even when other launches work.

If launch still returns 500 "Failed to submit task job" after consent, follow [[parameter-scan]], section "When /task/launch returns 500" (`#when-tasklaunch-returns-500`).

### Step 5: Monitor and Collect

- **Poll:** `GET /api/obi-one/declared/task/<job-id>`
- **Stream:** `GET /api/obi-one/declared/task/<job-id>/stream`

On success the job registers:

| Entity | What to read |
|---|---|
| **EModel** | `seed`, `iteration`, `exemplar_morphology`, `ion_channel_models`, etype; assets `model.hoc` and `emodel_optimization_output.json` |
| **ValidationResult** × ~12, on the EModel | "E-feature score validation", "E-feature validation: `<protocol>`", and figure entries |
| **TaskResult** "EModel Optimization Result — `<emodel>`" | optimization figures and outputs |
| **MEModel** | nested `morphology.id` and `emodel.id` (there are no `*_id` fields), `validation_status`, and the embedded `calibration_result` |
| **MEModelCalibrationResult** | `holding_current`, `threshold_current` (nA), `rin` (MΩ) |
| **ValidationResult** × ~9, on the MEModel | `passed` for: FI curve, IV curve, input resistance, hyperpolarization, AIS spiking, back-propagating AP, depolarization block, spiking, plus a thumbnail |
| **ETypeClassification** | the e-type annotation |

Each is registered once per run (no duplicates).

```
GET /api/entitycore/emodel/{id}
GET /api/entitycore/memodel/{id}
GET /api/entitycore/validation-result?validated_entity_id=<emodel-id>
GET /api/entitycore/validation-result?validated_entity_id=<memodel-id>
```

> **Known issues (production, 2026-12):**
> - **`EModel.score` is always registered as `0.0`.** obi-one's `parse_final_json` looks up `final.json` by the e-model name, but BluePyEModel keys it `<emodel>__<seed>`, as a dict. Read the real fitness (sum of feature scores; lower is better) from the EModel's `emodel_optimization_output.json` asset, field `fitness` (e.g. 777.98 in a run on 2026-12-09 whose EModel showed `score: 0.0`). Per-feature scores are under `score`. `iteration` is likewise registered as `"0"`.
> - **`MEModel.validation_status` stays `created`** after the validation results are registered (seen again on 2026-12-09). Read the ValidationResults directly rather than relying on the status.
> - **Saving the validation results can fail with 422.** One run on 2026-11-27 errored at `POST /entitycore/validation-result` after a successful optimization; this was not seen on 2026-12-09. If a job errors at that point, check whether the EModel and MEModel were registered before rerunning.

Review the fitness, the per-feature scores and the failed validations before using the model. A short run (a few generations) is expected to fail some validations (typically FI curve and AIS spiking).

## Critical: Campaign ID ≠ Launchable Config ID (both stages)

Each generate endpoint returns the campaign ID; estimate/launch need the child config ID. See [[parameter-scan]].

---

## Working directory

```
/home/jovyan/<topic>/
├── logbook.md
├── recordings/         ← ephys traces pulled from EntityCore
├── features/           ← extracted e-features (optimization targets)
├── results/            ← optimized e-models; one subdir per seed / parameter setting
├── plots/              ← feature fits, traces, convergence
└── code/
```

## Logbook

Every e-model building session is logged per [[obi-logbook]].

Record, as the session goes:

- **Objective** — the cell type (e-type) being modelled and what the e-model is for.
- **Experimental data** — which recordings, from which cells/protocols, species and brain region, LJP correction, and why those traces.
- **Extracted features** — which e-features per protocol became targets, and any that were excluded and why. Report values with units.
- **Optimization setup** — the exemplar morphology, the mechanisms and free parameters (with bounds and the biophysical reasoning), and how many seeds.
- **Outcome** — the resulting e-model(s): fitness, which features are well/poorly fit, calibration (holding, threshold, Rin), which validations passed, and the chosen model with justification.
- **Provenance table** — recording IDs in → extraction TaskResult → EModel/MEModel IDs out.
- **Caveats** — features that could not be matched, over-fitting risks, morphology–electrophysiology mismatch.

Do **not** log endpoints, campaign-vs-config mechanics, cost estimates, job polling, or auth — see [[obi-logbook]].

## Linking

**Link everything.** Per [[obi-links]], `{domain}` matches the environment the calls ran against.

- **Entities** — `https://{domain}/app/entity/{id}`. Link the input recordings, the extraction TaskResult, and the output EModel and MEModel; link id cells in the provenance table.
- **Sandbox files** — feature plots, trace fits, convergence figures: `download_url` from `{obi}:get-sandbox-download-url` with `/files/` → `/lab/tree/`.
- **Launched campaigns** — e-feature extraction is the **Extract** activity: `...workflows?tactivity=extract&ttype=efeature_extraction_campaign`. E-model optimization is the **Optimize** activity: `...workflows?tactivity=optimize&ttype=emodel_optimization_campaign`. Base: `https://{domain}/app/virtual-lab/{vlab_id}/{project_id}/workflows`.
