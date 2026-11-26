---
name: manual-tests-check-coverage-first
description: "Before proposing manual tests for an MR, map its automated test coverage and only manually test what tests can't reach; give manual steps one at a time"
metadata:
  type: feedback
---
<!-- #ddev-generated -->

Before planning manual tests for an MR, list its automated tests (unit, kernel and functional methods and data-provider cases) and map each planned manual check against them. Manually test only what automated tests can't show: real interop, UI and form behaviour, real upgrade paths with stored data, and design gaps no test covers.

**Why:** on 2026-10-26 (openid_connect !210, in d11dev) I walked the user through claim-by-claim manual tests. They asked "why are we testing all that manually.. none of that has test coverage?" Every case was already unit-tested. Copied here for core reviews on 2026-11-26.

**How to apply:** do the coverage mapping first and state it when proposing the plan. When guiding the user through manual testing, give only the next single step, never the full list. Related: [[mr-review-comments]].
