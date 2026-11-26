---
name: core-mr-ci
description: "Checking CI on core issue-fork MRs: pipelines live in the fork project, where raw job logs are, discussions need auth, how to show failures are unrelated"
metadata:
  type: reference
---
<!-- #ddev-generated -->

- MR metadata is anonymous: `https://git.drupalcode.org/api/v4/projects/project%2Fdrupal/merge_requests/<iid>` gives `sha`, `source_project_id` and `detailed_merge_status`, and `.../merge_requests/<iid>/pipelines` lists its pipelines.
- An issue-fork MR's pipelines and jobs live in the fork project. Query `projects/<source_project_id>/pipelines/<id>/jobs?scope[]=failed` and `.../bridges`. The `project%2Fdrupal` path returns 404 for them.
- Job logs: the API `/trace` returns 401 anonymously, but `https://git.drupalcode.org/issue/drupal-<nid>/-/jobs/<id>/raw` works. Strip the timestamp prefixes and ANSI codes before grepping.
- MR `/discussions` also returns 401 anonymously, so unresolved threads can't be listed without auth.
- The PHPUnit Unit jobs on the next PHP version (`[8.6-ubuntu]` in 2026-11) are `allow_failure` and fail on unrelated MRs too. Scheduled main pipelines don't run them. To show failures are unrelated, compare the failing classes (the `exit code 1` and `exit code 2` lines in the log) with the same job in an unrelated recent MR.
- The DB-matrix child pipelines are manual. The default MR pipeline still runs the Kernel, Functional, FunctionalJavascript and Nightwatch jobs.

**Why:** worked out on 2026-11-26 while checking "random" failures on #3015152 (MR !5053). All 23 failing PHP 8.6 classes also failed on the unrelated MR !15723.

**How to apply:** check this way before telling the user CI failures are unrelated. Related: [[mr-review-comments]].
