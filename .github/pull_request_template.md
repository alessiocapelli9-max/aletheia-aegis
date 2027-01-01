## What and why

<!-- What does this change, and which issue does it address? Use "Refs #N" or "Closes #N". -->

## How it was verified

<!-- List the commands you ran and their results. -->

- [ ] `npm run build`
- [ ] `npm test`
- [ ] `npm run test:fp` (benign false positives stay at 0)
- [ ] `npm run eval` (bundled eval stays at 100%, 0 false positives)
- [ ] Other relevant checks: `test:judge`, `test:leak`, `eval:redteam`, `eval:heldout`

## Checklist

- [ ] New detector behavior comes with positive eval cases **and** benign near-miss controls.
- [ ] No detector change is tuned to a held-out case (`eval/heldout/`). See the rule in `eval/heldout/README.md`.
- [ ] No real personal data, real credentials, or real crisis conversations in code, tests or eval data.
- [ ] Docs (README, CHANGELOG) are updated if behavior or figures changed.
- [ ] For latency-sensitive changes: `npm run benchmark` results are within the README table ranges.
