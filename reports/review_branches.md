# Three-part review

The original PR #1 and `phase3-reliability` branch remain available as the historical submission, including prediction commit `50bf3f7`. No force push or merge is needed to review the correction.

| Review | Branch | Base | Scope |
|---|---|---|---|
| 1 | `phase3-lab-review` | `main` | Statistics edge cases, null-message handling, protected-input checks, honesty controls and CI |
| 2 | `phase3-learning-review` | `phase3-lab-review` | Ten scenarios, original predictions, scripted controls, new mentor traces and Learning findings |
| 3 | `phase3-onboarding-review` | `phase3-learning-review` | Own-agent evidence, provenance corrections, portable archives, explicit evaluation helper and final delivery report |

Each branch's `python tools/reproduce.py` validates the contents of that branch. Review in this order. The final branch includes all three. Phase 2 housekeeping is absent from all three replacement branches; it remains only in the historical submission.

All three replacement PRs are open: [#2: lab](https://github.com/Bashtawi04/Cerebrum-Agent-Reliability/pull/2), [#3: Learning](https://github.com/Bashtawi04/Cerebrum-Agent-Reliability/pull/3), and [#4: Onboarding](https://github.com/Bashtawi04/Cerebrum-Agent-Reliability/pull/4). Their PR-triggered hosted checks passed at `2cb6b55`, `319f235`, and `03d9288`, respectively. Verified 29 November 2026. Review them in that order; the later PRs depend on the earlier branches. Nothing has been merged or accepted by the mentor. PR #1 remains historical context; do not merge both submission paths.
