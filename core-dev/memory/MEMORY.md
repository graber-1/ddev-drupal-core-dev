<!-- #ddev-generated -->
# Memory Index

- [PHPUnit test targeting](feedback_phpunit_targeting.md) — target specific file or --filter method, not whole module suite
- [Run PHPUnit via ddev](feedback_phpunit_via_ddev.md) — use `ddev phpunit`, not vendor/bin/phpunit, despite AGENTS.md
- [Run code-check via ddev](feedback_code_check_via_ddev.md) — use `ddev code-check --branch main`, not the raw script on host
- [Use only boolean expressions in if conditions](feedback_conditionals.md) — explicit comparisons only, no truthy/falsy checks
- [Do not use empty()](feedback_no_empty.md) — check the actual return type and write an explicit comparison instead
- [Ignore core/AGENTS.md](feedback_ignore_agents_md.md) — none of its rules apply: no disclosure line, no word limits, no rewrite notice
- [Functional tests run fast here](feedback_functional_tests_fast.md) — profile installs take seconds; run single test runs directly, don't hand them over
- [MR review comments](feedback_mr_review_comments.md) — severity first, short, suggestions only when trivial, GitLab file order, line ranges, what not to raise
- [Review test cost](feedback_review_test_cost.md) — count kernel/functional runs (methods × data sets), flag redundant ones with timings
- [Check coverage before manual tests](feedback_manual_tests_check_coverage_first.md) — map the MR's automated tests first; manually test only what they can't reach, one step at a time
- [Core MR CI](reference_core_mr_ci.md) — fork-project pipelines, raw job logs, proving failures unrelated by comparing with another MR
- [Serialized typed properties](feedback_serialized_typed_properties.md) — new property on a serialized class needs a declared default; promoted ones break old stored objects
