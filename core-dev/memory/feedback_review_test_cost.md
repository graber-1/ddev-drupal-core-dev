---
name: review-test-cost
description: "In MR reviews, weigh what the tests cost to run, not only what they cover: count kernel/functional runs, flag redundant cases with numbers"
metadata:
  type: feedback
---
<!-- #ddev-generated -->

Judge the cost of an MR's tests as well as their coverage. Count the test runs (methods × data sets). Each kernel or functional run pays a full bootstrap or install, while extra assertions inside a run are nearly free. Flag cases that re-test unchanged code, repeat base-class logic once per plugin, or duplicate existing tests. Suggest folding them into fewer methods, ideally in an existing class that already has the helpers, since each new class is also an extra run-tests.sh process.

**Why:** on 2026-11-23 (openid_connect #3627114, in d11dev) the user found 28 new kernel runs far too heavy for a small change: "Tests performance is important too as someone pays for all the infrastructure." One method with 14 assertions covered the same behaviour. Copied here for core reviews on 2026-11-26.

**How to apply:** measure per-test times with `ddev phpunit <file> --log-junit <container path>` and read the file back with `ddev exec cat`. Per-class CI times are in the phpunit job log, in lines like `30.732s Drupal\Tests\...` ([[core-mr-ci]] explains how to get the logs). Raise bloat as a finding, with the numbers. Related: [[mr-review-comments]].
