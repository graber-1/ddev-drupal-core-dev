---
name: mr-review-comments
description: "Inline review comments for core MRs: severity first, short, suggestion blocks only for trivial fixes, GitLab Changes-tab file order, line ranges, what not to raise"
metadata:
  type: feedback
---
<!-- #ddev-generated -->

When the user wants review comments to post on a core MR (git.drupalcode.org):

- Give one paste-ready Markdown block per comment, headed with the file and the line or range (e.g. L126–L131; GitLab supports multi-line comments). Start each comment with a severity: **Major** blocks the MR or needs a change record, **Minor** should be fixed in the MR, **Nit** is optional.
- Keep each comment short and explain the problem. Add a GitLab `suggestion:-N+M` block only when the fix is trivial. The offsets count from the line the comment is anchored on, which is the last line of a range. Otherwise give no solution.
- Order the files as GitLab's Changes tab does: folders before files at each level, in case-sensitive byte order. `https://git.drupalcode.org/api/v4/projects/project%2Fdrupal/merge_requests/<iid>/diffs?per_page=100` returns that order anonymously. Within a file, sort comments by line.
- Number lines against the head SHA the comments will be posted on. If the user is about to push a fix first, number against the fixed files and say so.
- Issue-level items (issue summary, change record, follow-ups) belong in a drupal.org issue comment, not inline. Core issues are still on drupal.org, so use its HTML rules there. Inline MR comments are Markdown.

**What not to raise:**
- Code-quality findings that the MR's CI doesn't report, e.g. a sniff only a stricter local run flags. Stricter local linting is fine for checking my own suggestions.
- Very unlikely BC concerns, and return types on `create()` factory methods.

**Why:** the user approved this format for openid_connect reviews in d11dev on 2026-11-13 and asked on 2026-11-26 to copy it here for core reviews (first used on #3015152, MR !5053).

**How to apply:** also weigh test cost ([[review-test-cost]]), map coverage before manual testing ([[manual-tests-check-coverage-first]]), and check CI failures before calling them unrelated ([[core-mr-ci]]).
