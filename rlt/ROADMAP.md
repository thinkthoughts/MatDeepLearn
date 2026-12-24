# RLT-MAT-001 — AI-independent materials science

**Status: PROPOSED / not yet executed.** Registered 2026-12-23. Independent research roadmap in the thinkthoughts fork; no upstream endorsement or claimed verification result.

## Objective

Separate AI-assisted proposal generation, written property/physical contracts, executable evaluation, independently checked relationships, and empirical evidence. Independence means an accepted record can be replayed and assessed without access to the originating generative AI service. It does not mean eliminating learned atomistic models, proving their physical accuracy from code, or bypassing provider safeguards.

## Coordinated scope and initial source pins

| Track | Repository | Initial fork main commit |
| --- | --- | --- |
| A: physical and numerical contracts | [MatterTune roadmap](https://github.com/thinkthoughts/MatterTune/blob/rlt-mat-001-roadmap/rlt/ROADMAP.md) | `fea90225656d3c83c3c5eac84b95e6f2d5eece6e` |
| B: independent proposal evaluation | [LLMatDesign roadmap](https://github.com/thinkthoughts/LLMatDesign/blob/rlt-mat-001-roadmap/rlt/ROADMAP.md) | `4532054e6037ea78beed269808b786d981bc1eca` |
| C: reproducible benchmark | [MatDeepLearn roadmap](https://github.com/thinkthoughts/MatDeepLearn/blob/rlt-mat-001-roadmap/rlt/ROADMAP.md) | `214c5cd735f1955ff26560322c43f4f2d0d3cdb6` |

These pins identify the fork baselines, not verified releases. Use separate implementation branches and preserve upstream history. Record changes explicitly. LLMatDesign documents a dependency on Fung-Lab/MatDeepLearn_dev, not the legacy MatDeepLearn repository above; resolve and pin that dependency separately. Do not treat model weights, interfaces, or properties as interchangeable.

## Shared verification protocol

1. Freeze source, dependencies, input structures, model/config/weight hashes (when permitted), random seeds, units, precision, hardware and commands. Capture original license terms separately; do not redistribute restricted model artifacts.
2. Register claim statements, applicability conditions, target property, reference implementation/oracle, finite domain, tolerances and failure/skip criteria before evaluating candidate outputs. A hash establishes identity, not scientific correctness.
3. Use both known-good and deliberately corrupted fixtures. Keep generation, numerical evaluation and independent checking separate. Report PASS, FAIL, UNSUPPORTED, TIMEOUT or BLOCKED for each registered check; never convert a missing result to PASS.
4. For accepted records, preserve raw outputs, checks, logs, manifests and exact provenance. Independent replay must execute checks, not just validate digests. Record reviewer identity and shared dependencies; label shared-implementation comparisons honestly.
5. Formalize small mathematical relationships in Lean/RLT where useful, with explicit assumptions and source correspondence. Distinguish exact theorem, floating-point check, model prediction, reference simulation and experimentally supported observation. No claim of physical truth from kernel acceptance alone.

First scope is offline CPU-sized fixtures, no new foundation-model training, no live LLM or API key required for acceptance, no large downloads unless registered and approved. Use benign ordinary benchmark materials/structures only.

## Track C — MatDeepLearn (secondary benchmark)

### C1 — Pinned numerical baseline
- The original README documents PyTorch 1.9 and PyTorch-Geometric 2.0.1 and a bundled Pt-cluster toy dataset (`data/test_data/test_data.tar.gz`). Inspect/archive-safely extract that dataset only in a disposable work directory, record hashes, target provenance, units, split IDs and counts.
- Build a pinned compatible CPU environment; isolate from MatterTune and MatDeepLearn_dev. Begin with a small bounded smoke run rather than the default 250 epochs. Pin a nonzero seed and single-process CPU configuration; record reproducibility limits and package versions. No substantial retraining is required for the initial milestone.
- Inspect `matdeeplearn/process/process.py`, `matdeeplearn/training/training.py`, `config.yml` and selected model path. Verify structure/target joins, disjoint split IDs, finite predictions, sample counts and metrics against an independent calculation from saved prediction CSVs. Validate target definitions before physical interpretation.
- Negative controls: duplicate/leaked IDs, row-order swaps, missing targets, NaN/Inf, wrong normalization or metric, and mismatched structure/label pairs. Confirm the checker rejects the corrupted artifacts; distinguish native pipeline defects from limitations of the independent checker.
- Run a small repeat under the pinned environment and report exact or tolerance-based agreement as appropriate; do not claim reproducible metrics if the random or dependency environment is not controlled. Legacy dependencies that fail to install are BLOCKED with logs, not silently replaced.

### C2 — Cross-project comparison (conditional)
Only compare with MatterTune when structures, property meaning, units, reference conventions, splits and evaluation conditions match. Compare pipeline outputs separately from algorithm/model performance. LLMatDesign requires MatDeepLearn_dev; the original repository is not a drop-in replacement.

### Acceptance
C1 requires reproducible provenance and a bounded run with independent metric recomputation and controlled negative fixtures. If the stack is unavailable, preserve the failure evidence and defer the benchmark. C2 is not a prerequisite for the first A1/B1 result.

## Publication gate

The first shareable report is a bounded, independently replayable A1/B1 result, with unsuccessful or unexecuted checks clearly disclosed. Do not open upstream issues or PRs until concrete findings have been reproduced and reviewed. Share only permitted evidence and keep unrelated research out of scope. The roadmap alone is not a result.
