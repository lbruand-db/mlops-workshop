# SPEC — MLOps on Databricks: Presentation + Demo

**Audience:** the customer (data science / ML platform / engineering stakeholders)
**Goal:** Explain the Databricks MLOps story (concepts + architecture) and prove it with a working end-to-end demo.
**Duration target:** 60 min (≈20 min slides, ≈30 min live demo, ≈10 min Q&A).
**Language:** French (deck, talk track, and speaker notes in French; demo notebooks stay as-is from dbdemos).

---

## 1. Objectives

By the end of the session the audience should:

1. Understand **what MLOps is** and why it matters (repeatability, governance, speed to production).
2. Know how Databricks implements MLOps with **MLflow + Unity Catalog + Databricks Asset Bundles (DABs) + CI/CD**.
3. Have seen a **deploy-as-code lifecycle live**: an MLOps Stacks bundle in source control that deploys the whole pipeline (training → validation → registry → batch/serving → monitoring) as jobs, promoted dev → staging → prod via CI/CD.
4. Understand the path to **production-grade, code-first MLOps** via **MLOps Stacks**.

### Key message
> On Databricks you **deploy code, not just models**. The same platform governs data, features, models, and their promotion across dev → staging → prod, with lineage and monitoring built in.

---

## 2. Reference material

- **MLOps end-to-end demo (dbdemos):** https://notebooks.databricks.com/demos/mlops-end2end/index.html
  Install with `dbdemos.install('mlops-end2end')`.
- **MLOps Stacks (docs):** https://docs.databricks.com/aws/en/machine-learning/mlops/mlops-stacks

---

## 3. Presentation outline (slides)

*Slide budget ≈20 min total — keep each part tight; the demo is where the value lands.*

### Part A — Why MLOps (~4 min)
- The "last mile" problem: models that never reach or survive production.
- MLOps = DevOps discipline applied to the ML lifecycle (data, features, models, code).
- Pain points: reproducibility, environment drift, manual promotion, no governance/lineage, silent model decay.

### Part B — The Databricks MLOps architecture (~7 min)
- **Lakehouse foundation:** one platform for data + ML, no data movement.
- **Unity Catalog (UC):** central governance for data **and** models (`catalog.schema.model`), lineage, access control, model aliases (`@champion`, `@challenger`).
- **MLflow:** experiment tracking, model packaging, Model Registry in UC, evaluation.
- **Deployment surfaces:** batch/streaming inference (Jobs), real-time **Model Serving** endpoints.
- **Lakehouse Monitoring:** data + inference profiling and **drift detection**.
- **Deploy-code philosophy:** promote *code* through environments; models are rebuilt/retrained reproducibly.

### Part C — Operationalizing with DABs + MLOps Stacks (~7 min)
- **Databricks Asset Bundles (DABs):** the whole project (notebooks, jobs, pipelines, serving) defined as YAML in source control.
- **MLOps Stacks** = an opinionated, ready-made template combining:
  - **ML code** — standardized notebooks (training, batch inference, validation).
  - **ML resources as code** — jobs/pipelines/experiments/models defined as bundles.
  - **CI/CD automation** — GitHub Actions or Azure DevOps.
- **Environments:** `dev` (iterate + PR) → `staging` (automated unit + integration tests) → `prod` (scheduled release).
- Bootstrap: `databricks bundle init mlops-stacks`.

### Part D — Live demo intro (2 min)
- Frame the demo as **deploy-as-code, not deploy-a-model**: we ship a repo/bundle; the platform builds, validates, and promotes the model for us.
- Set up the churn use case and what we'll watch happen end to end.

---

## 4. Live demo

### 4.1 Use case
**Customer churn prediction** (the dbdemos `mlops-end2end` C360 dataset). Business framing: predict which customers are at risk of churning so retention actions can be prioritized. Binary classification.

### 4.2 Approach: deploy-as-code, not deploy-a-model
The demo centres on an **MLOps Stacks bundle** kept in a Git repo. We don't hand-run notebooks to push a model to production — we **deploy the bundle**, and Databricks Jobs run the training → validation → registration → inference pipeline for us. Promotion across environments is a `bundle deploy` (or a merge that triggers CI/CD), never a manual click.
- The churn ML code (training, validation, batch inference notebooks) is the *payload* inside the bundle. We can seed it from `dbdemos.install('mlops-end2end')` and drop the notebooks into the stack's `training/` and `deployment/` folders, or use the stack's own templates.

### 4.3 Setup (do before the session)
- Databricks workspace with **Unity Catalog** enabled and a catalog/schema we can write to.
- Databricks CLI installed and authenticated (`databricks auth login`); Git repo ready (GitHub or Azure DevOps to match the customer's cloud).
- Serverless or a small ML cluster (DBR ML runtime); Model Serving enabled (for the real-time stage).
- Scaffold the stack ahead of time and commit it:
  ```bash
  databricks bundle init mlops-stacks
  # answer prompts: project name, cloud, CI/CD provider (GitHub Actions / Azure DevOps),
  # UC catalog/schema, environments (dev / staging / prod)
  ```
- (Optional) `dbdemos.install('mlops-end2end')` in the workspace to borrow the churn notebooks as the ML code.
- Decide track: **Quickstart** (train → validate → batch) for a tight demo, **Advanced** (adds serving + monitoring) for the full story.

### 4.4 Demo flow — stages to show

| # | Stage | What to show | Databricks capability |
|---|-------|--------------|------------------------|
| 1 | **The bundle in source control** | Walk the repo: `databricks.yml`, ML code (`training/`, `validation/`, `deployment/`), resources (jobs/experiments/models as YAML), and the CI/CD workflow files | MLOps Stacks + Databricks Asset Bundles |
| 2 | **Validate & deploy to `dev`** | `databricks bundle validate` then `databricks bundle deploy -t dev`; show the Jobs/experiment/model it created in the workspace — nothing was clicked into existence | DABs, Jobs |
| 3 | **Run the pipeline job** | Trigger the training job; it trains (LightGBM; Advanced: Optuna), logs to MLflow, and **registers** the model in UC as `catalog.schema.churn_model` with alias `@challenger` — all from code | MLflow tracking, Model Registry in UC |
| 4 | **Automated validation / champion-challenger** | The validation task compares `@challenger` vs `@champion` and promotes (alias swap) on pass — a pipeline step, not a human decision | MLflow evaluate, UC aliases |
| 5 | **Batch inference job** | The inference job scores with `@champion` and writes predictions to a UC table | Jobs / batch scoring |
| 6 | **Promote via CI/CD** | Open a PR → CI runs tests and `deploy -t staging`; merge/release → `deploy -t prod`. Same code, three environments, zero manual model handling | GitHub Actions / Azure DevOps |
| 7 | **Real-time serving** *(Advanced)* | The bundle deploys a Model Serving endpoint for `@champion`; query it live | Model Serving |
| 8 | **Monitoring & drift** *(Advanced)* | Bundle-defined Lakehouse Monitoring (`InferenceLog`) on the inference table; open the **auto-generated AI/BI dashboard** and read drift + quality + volume | Lakehouse Monitoring |

### 4.5 Monitoring — "piloting the model" (keep it simple)
Use **Lakehouse Monitoring** with an **`InferenceLog`** monitor on the batch-inference output table. Declared in the bundle, so `bundle deploy` provisions it — no manual clicks. It computes, over time windows:
- **Feature drift** — distribution shift vs a baseline / prior window (KS, chi-square, TV distance).
- **Prediction drift** — how the model's output distribution moves.
- **Model quality** — accuracy / precision / recall / F1 — **once ground-truth labels arrive** (in churn they lag, so frame drift as the *early* signal and quality as *later* confirmation).

The feature **auto-generates an AI/BI dashboard** — that *is* the model-piloting cockpit. We show it as-is (no custom build). Demo beats:
1. Open the dashboard: volume + drift + quality panels.
2. Point at one drifting feature + the prediction-drift panel → "this is the retrain trigger."
3. Close the loop: retraining = re-run the pipeline job → new `@challenger` → auto-validation → promote. Piloting → action, all as code.

### 4.6 The one-liner to land
> We never "deployed a model." We deployed **code**. The bundle is the single source of truth, and the same `bundle deploy` (gated by CI/CD) carries dev → staging → prod — reproducible, reviewable, and governed.

---

## 5. Deliverables

- [ ] Slide deck covering Parts A–D (Databricks-branded).
- [ ] **MLOps Stacks bundle in a Git repo** (the core artefact): scaffolded via `databricks bundle init mlops-stacks`, churn ML code wired in, `deploy -t dev` verified, CI/CD workflows configured.
- [ ] Target workspace prepared: UC catalog/schema, CLI auth, Model Serving enabled; pipeline pre-run once to warm caches / create the endpoint.
- [ ] Talk track / speaker notes with timings.
- [ ] Q&A backup slides (security/governance, cost, integration with existing CI/CD).

---

## 6. Open questions (confirm with stakeholders)

1. **Cloud:** AWS, Azure, or GCP? (Adjust CI/CD example: GitHub Actions vs Azure DevOps; docs links.)
2. **Audience level:** data scientists, ML engineers, platform/leadership — tune depth of the DABs/CI-CD section.
3. **Demo track:** With a ~30 min demo budget, the **Quickstart flow is the recommended fit** — bundle walkthrough → `deploy -t dev` → run pipeline (train → validate → register → batch) → PR/CI promotion. Serving + monitoring (stages 7–8) need ~10 min more; if we want them in 60 min total, pre-deploy them and *show the results* rather than run live.
4. **Use case:** stick with the generic churn dataset, or reframe the narrative to a customer-relevant scenario (e.g. parcel/logistics, subscriber churn)?
5. ~~**Language:** deck + talk track in French or English?~~ → **Decided: French.** (dbdemos notebooks remain in English — call this out or narrate over them in French.)
6. Show real-time **Model Serving** live (needs endpoint warm-up) or screenshots only?

---

## 7. Timeline / next steps

1. Confirm the open questions above.
2. Provision workspace + install demo; smoke-test the full run.
3. Build the deck.
4. Dry-run the demo end to end (watch for endpoint spin-up time and monitoring lag).
5. Prepare fallbacks (screenshots/recording) in case of live-demo hiccups.
