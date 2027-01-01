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
