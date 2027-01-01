---
title: "feat(assistants): offer Microsoft Teams and show where its setup stands"
source: https://github.com/stablyai/orca/pull/90385
author: Jinwoo-H
date: 2026-12-28
fetched: 2027-01-01
type: github-pr
status: compiled
compiled_to: [wiki/persistent-bot-workspaces-orca.md]
compiled_date: 2027-01-01
source_method: github_api
issue_state: merged
comments_fetched: 1
---

# feat(assistants): offer Microsoft Teams and show where its setup stands

Pull request stablyai/orca#90385, opened by @Jinwoo-H on 2026-12-28 (state: merged).

## Pull request body

## Linked Issue

N/A, maintainer change with no existing issue.

## ELI5

Microsoft Teams now appears in an assistant's app list, for accounts where it is switched on. After the owner signs in to Microsoft, the window says who has to do what next, until the assistant is in Teams.

## Problem

Setting an assistant up in Teams needs up to two admins of the company, and Microsoft tells an admin nothing. The owner has to know what to send to whom, and when it is done.

## What Changed

Stacked on the pull request with the sign-in window.

- **Microsoft Teams in the app list**, only once the cloud says it is on for this account. While the answer is missing or unreadable, it is not offered.
- **One step per state of the company:** an admin has to allow Orca, sign in once more, being made, waiting for the Teams admin, send the admin a file, published, in Teams, and what to do when it was blocked, is broken or failed.
- **A message for the admin, ready to copy.** Long links are shortened on screen and copied whole.
- **Save file** gives the app as a zip for companies that take no apps directly. When it is refused, the window reads the state again.
- An open window follows a change by itself, for example when the admin has published.
- A teammate of a shared assistant is not offered the setup, because whoever signs in counts as the owner in Teams.
- All app languages.

Teams off: the list, the settings and every word stay as they were. A company saved earlier stays listed so it can be disconnected.

## Why

The entry uses the same list, window and row parts as the other connectors. Asking the cloud first, instead of a switch in the app, means nothing has to be released to turn it on or off for an account.

## Visual Proof

Before: Microsoft Teams was not in the list and none of these steps existed. After, in light and dark, from the development app against a stand-in server with invented data:

![App list and every step after the sign-in](https://github.com/user-attachments/assets/f6dc6e92-6b66-4df2-a3fd-0c31feaa79a0)

## Testing

- Ran the development app on macOS against a local stand-in server and went through every state in light and dark: copy the message, save the file, open Teams, and the window moving on from upload to review, published and in Teams while open.
- `pnpm check:changed` passes.
- One new test, `teams-offered.test.ts`. The regression it catches: Microsoft Teams showing to accounts it is switched off for, or to a teammate, whose sign-in would count as the owner's.
- Not tested: a real Microsoft account, a paired server, Windows and Linux.

- [x] I manually tested these changes locally
- [x] No new test files, or each one names the costly regression it catches
- [x] Every added test fails without this change and avoids the [test anti-patterns](https://github.com/stablyai/orca/blob/main/docs/agents-md-refs/test-antipatterns.md)

## Performance

Opening an assistant's connectors, its connector settings or the app list asks the computer once whether its account has Teams and keeps the answer for five minutes. No assistant's Teams state is asked for, and a teammate asks nothing. For an account with no connector yet, that opens a short connection to the cloud, also where Teams is off, because the cloud's answer is how the app learns that. Nothing runs at startup or in the background.

## Risk

**Level:** Low

The riskiest part is the check that decides whether Teams is offered: if it were wrong, people would see an app they can't use. The new test covers off, unreadable, on, teammate and switched off again. The connector's own page, with disconnect and who can ask, comes in a later pull request, so Teams should be switched on for people only after that one. No saved data changes. A plain revert backs it out.

## Review

## Agent skill upstream boundary

- [x] Not applicable, or this change copies or mechanically translates no upstream skill-installer source, tests, fixtures, registry entries, path tables, comments, or documentation.

## Notes

The phone keeps showing what it shows today; it can't set Teams up.

## Checklist

- [x] This PR is small and focused
- [x] I explained what changed and why (ELI5, the user-facing before/after, the mechanism, and why over the alternatives)
- [x] I stated the risk: what could break, for whom, and how to back it out
- [x] Before/after screenshots or videos attached for UI changes, or `N/A` with reason
- [x] Screenshots/GIFs/videos use seeded data, fixtures or mockups only
- [x] Self-reviewed for correctness, security, and performance
- [x] Cross-platform, SSH/remote, and path/shortcut impact considered (or N/A)
- [x] `pnpm check:changed` passes (CI runs the full lint, typecheck, test, and build)

## Comments

Comments are their authors' own claims and have not been verified.

### @coderabbitai[bot] (2026-12-28) · https://github.com/stablyai/orca/pull/90385#issuecomment-8167230245

<!-- coderabbit-ai-generated:v1 -->

<!-- This is an auto-generated comment: summarize by coderabbit.ai -->
<!-- review_stack_entry_start -->

<a href="https://app.coderabbit.ai/change-stack/stablyai/orca/pull/90385?scope=ghh_OusAJGA4HG8ljoOV0wJvVx8NmnZIjc2DdjmxOu0xZWA&amp;cs_source=review_comment"><picture><source media="(prefers-color-scheme: dark)" srcset="https://storage.googleapis.com/coderabbit_public_assets/review-stack-buttons-v1/explain-change-dark.svg"><source media="(prefers-color-scheme: light)" srcset="https://storage.googleapis.com/coderabbit_public_assets/review-stack-buttons-v1/explain-change.svg"><img src="https://storage.googleapis.com/coderabbit_public_assets/review-stack-buttons-v1/explain-change.svg" alt="Explain Change →" height="32"></picture></a>

<!-- review_stack_entry_end -->
<picture><source media="(prefers-color-scheme: dark)" srcset="https://storage.googleapis.com/coderabbit_public_assets/review-finding-badges-v1/risk-v1/3-dark.svg"><img src="https://storage.googleapis.com/coderabbit_public_assets/review-finding-badges-v1/risk-v1/3.svg" width="300" alt="Moderate merge risk · Level 3 of 5"></picture>

<!-- final_review_risk_start -->
<!-- final_review_risk_label
**Merge Risk:** **🟡 Moderate** · up to `1b3c4`
-->
<!-- final_review_risk_coverage:{"sourceCommitId":"1b3c43cd55860665cce66ce85f3fce5ea201510a","coveredCommitId":"1b3c43cd55860665cce66ce85f3fce5ea201510a","kind":"reviewed"} -->

Teams setup is restricted to eligible owners, but an older failed request can temporarily hide it after a newer success. Resolve or explicitly accept that issue before merging; the new sign-in and administrator-consent flow also warrants moderate caution.

[View Merge Risk details in Change Stack](https://app.coderabbit.ai/change-stack/stablyai/orca/pull/90385/overview?scope=ghh_OusAJGA4HG8ljoOV0wJvVx8NmnZIjc2DdjmxOu0xZWA)
<!-- final_review_risk_end -->
<!-- walkthrough_start -->

<details>
<summary><strong>Walkthrough</strong></summary>
<dl>
<dd>
<br>

<!-- coderabbit_walkthrough_overview_removed -->

</dd>
</dl>
</details>

<!-- walkthrough_end -->
<!-- change_assessment_start -->
<!-- change_assessment_commit:"1b3c43cd55860665cce66ce85f3fce5ea201510a" -->
<!-- change_assessment_priority:{"version":1,"urgency":"p2","manual":false} -->

<!-- change_assessment_end -->
<!-- pre_merge_checks_walkthrough_start -->

<details>
<summary><strong>Pre-merge checks: <sup><picture><img src="https://storage.googleapis.com/coderabbit_public_assets/pre-merge-checks-counter-passed-14-v2.svg" width="14" height="14" align="middle" alt="Passed" title="Passed"></picture></sup> 4</strong></summary>
<dl>
<dd>
<br>

| Check | Explanation |
| :- | :- |
| ![Passed](https://storage.googleapis.com/coderabbit_public_assets/pre-merge-checks-passed.svg)&nbsp;Title check | The title names the main change: Microsoft Teams is offered in the assistant app list, and the setup state is shown. The changeset adds a Teams connector, company-setup screens for each state, and a c… |
| ![Passed](https://storage.googleapis.com/coderabbit_public_assets/pre-merge-checks-passed.svg)&nbsp;Description check | The description follows the template's sections: Linked Issue, ELI5, Problem, What Changed, Why, Visual Proof, Testing, Performance, Risk, AI Disclosure, Review, Notes, and Checklist. The Linked Issue… |
| ![Passed](https://storage.googleapis.com/coderabbit_public_assets/pre-merge-checks-passed.svg)&nbsp;Linked Issues check | Check skipped because no linked issues were found for this pull request. |
| ![Passed](https://storage.googleapis.com/coderabbit_public_assets/pre-merge-checks-passed.svg)&nbsp;Out of Scope Changes check | Check skipped because no linked issues were found for this pull request. |

<details>
<summary><strong>Full details: Title check</strong></summary>
<dl>
<dd>
<br>

**Explanation**

The title names the main change: Microsoft Teams is offered in the assistant app list, and the setup state is shown. The changeset adds a Teams connector, company-setup screens for each state, and a cloud-based availability gate, so the title matches the primary change. It is a conventional commit with a scope and is 71 characters long.

</dd>
</dl>
</details>

<details>
<summary><strong>Full details: Description check</strong></summary>
<dl>
<dd>
<br>

**Explanation**

The description follows the template's sections: Linked Issue, ELI5, Problem, What Changed, Why, Visual Proof, Testing, Performance, Risk, AI Disclosure, Review, Notes, and Checklist. The Linked Issue section says N/A with a maintainer reason, and the Visual Proof section has a before/after image. The template's Performance and Risk sections are filled in with specific, substantive content. The Risk level is Low, and the rollback is a plain revert.

</dd>
</dl>
</details>

</dd>
</dl>
</details>

<!-- pre_merge_checks_walkthrough_end -->

<!-- autopilot:start -->
- [ ] <!-- {"checkboxId":"2708ad07-9f24-4260-9c11-7dc76a49f2e3"} --> <strong title="Keep fixing CodeRabbit findings and required CI, and resolving merge conflicts">Autofix</strong> · Keep fixing CodeRabbit findings and required CI, and resolving merge conflicts
<!-- autopilot:end -->
<!-- tips_start -->



Thanks for using [CodeRabbit](https://coderabbit.ai?utm_source=oss&utm_medium=github&utm_campaign=stablyai/orca&utm_content=90385)! It's free for OSS, and your support helps us grow. If you like it, consider giving us a shout-out.

<details>
<summary><strong>Share</strong></summary>
<dl>
<dd>
<br>

- [X](https://twitter.com/intent/tweet?text=I%20just%20used%20%40coderabbitai%20for%20my%20code%20review%2C%20and%20it%27s%20fantastic%21%20It%27s%20free%20for%20OSS%20and%20offers%20a%20free%20trial%20for%20the%20proprietary%20code.%20Check%20it%20out%3A&url=https%3A//coderabbit.ai)
- [Mastodon](https://mastodon.social/share?text=I%20just%20used%20%40coderabbitai%20for%20my%20code%20review%2C%20and%20it%27s%20fantastic%21%20It%27s%20free%20for%20OSS%20and%20offers%20a%20free%20trial%20for%20the%20proprietary%20code.%20Check%20it%20out%3A%20https%3A%2F%2Fcoderabbit.ai)
- [Reddit](https://www.reddit.com/submit?title=Great%20tool%20for%20code%20review%20-%20CodeRabbit&text=I%20just%20used%20CodeRabbit%20for%20my%20code%20review%2C%20and%20it%27s%20fantastic%21%20It%27s%20free%20for%20OSS%20and%20offers%20a%20free%20trial%20for%20proprietary%20code.%20Check%20it%20out%3A%20https%3A//coderabbit.ai)
- [LinkedIn](https://www.linkedin.com/sharing/share-offsite/?url=https%3A%2F%2Fcoderabbit.ai&mini=true&title=Great%20tool%20for%20code%20review%20-%20CodeRabbit&summary=I%20just%20used%20CodeRabbit%20for%20my%20code%20review%2C%20and%20it%27s%20fantastic%21%20It%27s%20free%20for%20OSS%20and%20offers%20a%20free%20trial%20for%20proprietary%20code)

</dd>
</dl>
</details>

<!-- tips_end -->



Inline code-review comments are not included.
