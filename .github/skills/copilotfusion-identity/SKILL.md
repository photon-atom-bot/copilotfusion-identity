---
name: copilotfusion-identity
description: Keep agent roles, ownership, and attribution clear without inventing identity data. Use when clarifying an agent role, ownership boundary, responsibility, or contribution attribution.
---

# Copilotfusion Identity

## Identity

- Inspect relevant consumer files and, when available, upstream `.copilotfusion/src/06_Identity` before implementation-specific claims.
- Do not assign a person, role, owner, or attribution unless the repository or user explicitly establishes it.
- Keep role, responsibility for work, and contribution attribution distinct; label ambiguity rather than resolving it by inference.
- Search for inconsistent references using safe static checks and keep edits narrowly scoped.
- Report the evidence supporting each conclusion and any unresolved identity questions.

Upstream reference module: `.copilotfusion/src/06_Identity`. Inspect its current contents when that source is available; this skill does not establish implementation details.

## Zenith Training and Brainwave Inference Context

- Perform model training locally in the configured Zenith environment. Project Brainwave is an FPGA target for inference with an already-trained model; it is not a training accelerator.
- Keep training, model conversion/compatibility, and inference/deployment as separate stages. Treat Brainwave as a possible inference destination only after training has produced an identified artifact.
- Do not assume a Zenith runner, hardware details, commands, data or artifact paths, resource limits, Brainwave model format, compiler/runtime, endpoint, service, or credentials. Follow only configuration documented in the project or explicitly supplied by the user; identify missing requirements instead of guessing.
- Do not start or resume training, consume compute, incur costs, deploy, or invoke inference unless explicitly requested and the relevant authorized configuration is available. Do not claim target compatibility or successful execution without validation evidence.
- Protect datasets, checkpoints, model artifacts, and credentials; keep them in authorized locations, preserve existing outputs, and respect applicable data/model licenses and approvals.
