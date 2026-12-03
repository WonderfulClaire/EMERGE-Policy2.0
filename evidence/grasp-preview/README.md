# Grasp Preview — CPU verification evidence

Source PR: https://github.com/EMERGE-Policy/EMERGE-Policy2.0/pull/3

Feature commit: `eefbde04007a84e4c753e2f3e3fed0c2ec5b3f0c`

Verification commit (adds only the fork-side CI workflow): `addbc5397f93895be5d9b4df74eb1284714397fc`

## Reproducible independent run

- [GitHub Actions run 47056632281](https://github.com/WonderfulClaire/EMERGE-Policy2.0/actions/runs/47056632281) — completed successfully on 2026-12-03.
- Ubuntu runner, Python 3.11.18. Core dependencies installed from the project.
- `python -W error -m unittest discover -s tests -v` — **30 tests passed**, 0.325 seconds for the test suite.
- `python -W error tests/test_grasp_preview_workflow.py --output <new-directory>` — exported the actual scripted RobotAgent workflow.

The archived [test log](tests.txt) and [workflow trajectory](workflow.json) were extracted from the completed CI job's stdout. The [CI artifact](https://github.com/WonderfulClaire/EMERGE-Policy2.0/actions/runs/47056632281/artifacts/15695202379) contains the original logs, exact package versions, RGB-D snapshot, and generated PNG previews. Artifact ID 15695202379, SHA-256 d7550ff9c363e34ba65016ff3081f3965aef1be04412fbe8674159f568cc3620. GitHub reports artifact expiration 2027-03-03.

## Observed results

| | Initial | Corrected |
|---|---:|---:|
| Source pixel | [240, 152] | [240, 152] |
| Target optical depth (m) | 1.000000 | 0.820000 |
| Measured depth (m) | 0.820000 | 0.820000 |
| Depth residual (m) | +0.180000 | 0.000000 |
| Depth ordering | occluded | visible |

The scripted model consumed actual tool responses from RobotAgent, revised the target with locate_pixels, and finished successfully. Source RGB, depth and action files were byte-identical. This is a procedural RGB-D scene and a deterministic scripted model, not a real robot, physical grasp or a demonstration of autonomous LLM visual reasoning.

The upstream PR stays focused on the feature; this branch holds verification evidence and does not add the evidence to the upstream diff.
