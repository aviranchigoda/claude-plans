# Optimal Prompt Strategy for Building DIAGNOSTICS-UI-SPEC

## Context

The user wants the best prompt to give Claude to implement everything in `DIAGNOSTICS-UI-SPEC.md` — 31 new files, 14 modified files, across 6 phases. A single prompt will fail due to context limits and scope. The optimal strategy is a **phased prompt series** with a master orchestration prompt.

## Recommendation

Deliver **one master prompt** that:
1. References the spec by path
2. Enforces phase-by-phase execution with verification gates
3. Constrains to existing patterns (no invention)
4. Includes "read before write" rules to prevent drift
5. Has explicit file counts per phase as completion criteria

Plus **6 phase-specific follow-up prompts** the user can paste if they prefer manual phase control.

## Deliverable

The master prompt and 6 phase prompts will be output as text in the conversation response.
