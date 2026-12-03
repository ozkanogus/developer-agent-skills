# Contributing

## Independent AI review policy for public repositories

All contributions to public repositories must receive independent review by an AI agent other than the implementing agent before publication or merge.

The reviewing agent must:

1. Record the exact reviewed commit and any reviewed uncommitted changes.
2. Confirm the final publication snapshot matches the reviewed state.
3. Review AI-generated fixes as well; small fixes may receive a focused diff review instead of repeating the entire review.
4. Block publication on unresolved mandatory privacy, secrets, security, or licensing checks.

## How to contribute

1. Fork or clone the repository locally. Do not push, publish, or create remote pull requests without explicit authorization.
2. Select a skill (`public-repo-review` or `private-repo-review`) and a mode (`quick`, `full`, `security`, `recheck`).
3. Review the proposed change against the skill's `references/review-checklist.md`.
4. Produce a review report following `references/report-template.md`.
5. Request fixes explicitly; the author applies them when requested.
6. Obtain independent second-agent review for high-risk changes (mandatory for public-repository changes under this policy).
7. Only then publish, merge, or create a remote pull request, with explicit approval.

## Finding classification

- **BLOCK**: must be resolved before release or operation.
- **SHOULD FIX**: prioritize by risk.
- **SUGGESTION**: optional.
- **NOT VERIFIED**: evidence or tools unavailable; never treated as passed.

## Verdicts

PASS, PASS WITH RECOMMENDATIONS, CHANGES REQUIRED, BLOCKED, REVIEW INCOMPLETE.

## Core principle

Review by default, fix on request, never publish without approval.