# Plan: Write MANUAL-TEST-PLAN.md

## Context
User wants a 50-test manual walkthrough covering every major code path in the Electron app. Tests are ordered sequentially from first launch to cleanup. Each test references actual source code failure modes discovered by exploration agents.

## Approach
Write a single file: `MANUAL-TEST-PLAN.md` at project root containing 50 tests structured as specified.

## File to Create
- `/Users/aviranchigoda/codex-command-center/MANUAL-TEST-PLAN.md`

## Verification
- File renders in GitHub markdown
- All 50 tests are sequentially executable
- Coverage spans all 10 areas specified by user
