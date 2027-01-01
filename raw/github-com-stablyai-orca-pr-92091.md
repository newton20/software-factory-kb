---
title: "feat(automations): start an automation on a message in a Microsoft Teams channel"
source: https://github.com/stablyai/orca/pull/92091
author: Jinwoo-H
date: 2026-12-29
fetched: 2027-01-01
type: github-pr
status: compiled
compiled_to: [wiki/persistent-bot-workspaces-orca.md]
compiled_date: 2027-01-01
source_method: github_api
issue_state: merged
comments_fetched: 1
---

# feat(automations): start an automation on a message in a Microsoft Teams channel

Pull request stablyai/orca#92091, opened by @Jinwoo-H on 2026-12-29 (state: merged).

## Pull request body

## Linked Issue

None.

## ELI5

"When somebody writes in this channel, do that" works with Slack. With this it works with a Microsoft Teams channel too.

## Problem

Orca Cloud can already start an automation on a message in a Teams channel, but the app had no way to write such a rule. It didn't know Teams as something that starts an automation.

## What Changed

- Two events, as in Slack: `teams.message` (a new post, or each reply in one thread with `subject=`) and `teams.mentioned` (the owner is tagged). Slack's third, reactions, doesn't exist, because Teams doesn't tell an assistant about reactions on other people's messages.
- The filters are the shared ones. `in=` takes a channel's link, id or ref, not its name. `from=` and `except=` take the names on Who can ask, or a person's id, because Orca Cloud keeps no names of people in Teams.
- A rule goes only to an Orca Cloud that lists `triggers.teams`, and nothing of it is sent once Teams is switched off for the account. A new rule is refused there in words. One that was saved before stays, can be paused, and `automations list` says that it won't fire.
- `orca automations trigger-options` names Teams only for an assistant whose Orca Cloud sends these events.
- The run is told which message it is about, as the ref `orca teams read` takes. It answers in the message's thread, as a Slack run does.
- The automation's screen and its row in the chat say "On a Microsoft Teams message in Harbor walk" (for one thread: "in a thread in Harbor walk"), with the Teams logo, in every language.
- A paired app or command line from before this change gets an automation without its Teams rules, as with the rules of Google, Lark and Telegram. The phone app doesn't read them yet either.
- A copy of an assistant for somebody else leaves these rules out and says so, as for Lark and Telegram.

## Why

The same code already handles Slack, GitHub and Linear. Teams becomes one more entry in its lists, and most of the change is those entries and the texts.

## Visual Proof

N/A for now: the row and the screen are the existing ones with a new text and logo, and nobody can see them while Teams is off.

## Testing

New tests cover: a rule goes only to a cloud that takes it, also before its first answer after a restart; Teams is not offered while it is off; a new rule is refused and a saved one stays; places, people and an unknown name; the ref in the run's prompt, and an id that isn't one of Teams; a copy leaves the rule out; an older client gets the automation without the rule, and each client of today gets it; a thread's rule names its channel. Each was seen failing with its part of the change taken out. No existing test changed. `pnpm check:changed`, `tc:node`, `tc:web`, `tc:cli` and the phone app's type checks pass on macOS. Not tried with real Teams yet.

- [ ] I manually tested these changes locally
- [x] No new test files, or each one names the costly regression it catches
- [x] Every added test fails without this change and avoids the [test anti-patterns](https://github.com/stablyai/orca/blob/main/docs/agents-md-refs/test-antipatterns.md)

## Performance

None: one more entry in lists that are read already.

## Risk

**Level:** Low. Teams is off for everyone, and the rules of every other app stay the same. An older Orca on the same profile doesn't know such a rule. A plain revert backs it out.


## Comments

Comments are their authors' own claims and have not been verified.

### @coderabbitai[bot] (2026-12-29) · https://github.com/stablyai/orca/pull/92091#issuecomment-8202176219

<!-- coderabbit-ai-generated:v1 -->

<!-- This is an auto-generated comment: summarize by coderabbit.ai -->
<!-- review_stack_entry_start -->

<a href="https://app.coderabbit.ai/change-stack/stablyai/orca/pull/92091?scope=ghh_OusAJGA4HG8ljoOV0wJvVx8NmnZIjc2DdjmxOu0xZWA&amp;cs_source=review_comment"><picture><source media="(prefers-color-scheme: dark)" srcset="https://storage.googleapis.com/coderabbit_public_assets/review-stack-buttons-v1/explain-change-dark.svg"><source media="(prefers-color-scheme: light)" srcset="https://storage.googleapis.com/coderabbit_public_assets/review-stack-buttons-v1/explain-change.svg"><img src="https://storage.googleapis.com/coderabbit_public_assets/review-stack-buttons-v1/explain-change.svg" alt="Explain Change →" height="32"></picture></a>

<!-- review_stack_entry_end -->
<!-- This is an auto-generated comment: skip review by coderabbit.ai -->

> [!IMPORTANT]
> ## Review skipped
> 
> Review was skipped as selected files did not have any reviewable changes.
> 
> 
> 
> 
> 
> <details>
> <summary><strong><picture><source media="(prefers-color-scheme: dark)" srcset="https://storage.googleapis.com/coderabbit_public_assets/review-comment-icons-v1/cog-dark.svg"><img src="https://storage.googleapis.com/coderabbit_public_assets/review-comment-icons-v1/cog.svg" width="16" height="16" align="absmiddle" alt=""></picture> Run configuration</strong></summary>
> <dl>
> <dd>
> <br>
> 
> - **Source mode**: Auto
> - **Repository**: Unavailable
> - **Branch**: Unavailable
> - **File**: No configuration file from this repository applied
> - **Commit**: Unavailable
> - **Layers**: Repository UI
> - **Review profile**: CHILL
> - **Plan**: Advanced
> - **Run ID**: `ff19a422-9f3d-4afe-a2e5-821a9fa41c7b`
> 
> </dd>
> </dl>
> </details>
> 
> <details>
> <summary><strong><picture><source media="(prefers-color-scheme: dark)" srcset="https://storage.googleapis.com/coderabbit_public_assets/review-comment-icons-v1/git-commit-horizontal-dark.svg"><img src="https://storage.googleapis.com/coderabbit_public_assets/review-comment-icons-v1/git-commit-horizontal.svg" width="16" height="16" align="absmiddle" alt=""></picture> Commits</strong></summary>
> <dl>
> <dd>
> <br>
> 
> Reviewing files that changed from the base of the PR and between 97588d81da4afec022fce556c19b40f938ae8c82 and c2a4c361aa5239cbb73b3bb43b5d28c3bf3d656e.
> 
> </dd>
> </dl>
> </details>
> 
> You can disable this status message by setting the `reviews.review_status` to `false` in the CodeRabbit configuration file.
> 
> Use the checkbox below for a quick retry:
> - [ ] <!-- {"checkboxId":"e9bb8d72-00e8-4f67-9cb2-caf3b22574fe"} --> Trigger review

<!-- end of auto-generated comment: skip review by coderabbit.ai -->

<!-- recent_review_status_start -->

No actionable comments were generated in the recent review.

<!-- recent_review_status_end -->
<strong>Merge Risk:</strong> <strong><picture><img src="https://storage.googleapis.com/coderabbit_public_assets/review-comment-icons-v1/risk-low-16.svg" width="16" height="16" align="absmiddle" alt=""></picture> Low</strong> · previous review <code>97588</code>

<!-- final_review_risk_start -->
<!-- final_review_risk_label
**Merge Risk:** **🔵 Low** · up to `97588`
-->
<!-- final_review_risk_coverage:{"sourceCommitId":"97588d81da4afec022fce556c19b40f938ae8c82","coveredCommitId":"97588d81da4afec022fce556c19b40f938ae8c82","kind":"reviewed"} -->

The Teams triggers are mergeable with owner awareness that desktop warnings and mixed-source copy notices remain incomplete.

[View Merge Risk details in Change Stack](https://app.coderabbit.ai/change-stack/stablyai/orca/pull/92091/overview?scope=ghh_OusAJGA4HG8ljoOV0wJvVx8NmnZIjc2DdjmxOu0xZWA)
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
<!-- change_assessment_commit:"97588d81da4afec022fce556c19b40f938ae8c82" -->
<!-- change_assessment_priority:{"version":1,"urgency":"p2","manual":false} -->

<!-- change_assessment_end -->
<!-- pre_merge_checks_walkthrough_start -->

<details>
<summary><strong>Pre-merge checks: <sup><picture><img src="https://storage.googleapis.com/coderabbit_public_assets/pre-merge-checks-counter-passed-14-v2.svg" width="14" height="14" align="middle" alt="Passed" title="Passed"></picture></sup> 3 · <sup><picture><img src="https://storage.googleapis.com/coderabbit_public_assets/pre-merge-checks-counter-failed-14-v2.svg" width="14" height="14" align="middle" alt="Failed" title="Failed"></picture></sup> 1</strong></summary>
<dl>
<dd>
<br>

<strong><sup><picture><img src="https://storage.googleapis.com/coderabbit_public_assets/pre-merge-checks-counter-failed-14-v2.svg" width="14" height="14" align="middle" alt="Failed" title="Failed"></picture></sup> Failed checks: 1 warning</strong>

| Check | Details |
| :- | :- |
| ![Warning](https://storage.googleapis.com/coderabbit_public_assets/pre-merge-checks-warning.svg)&nbsp;Description check | The description follows the template's main sections (Linked Issue, ELI5, Problem, What Changed, Why, Visual Proof, Testing, Performance, Risk) and is substantive. The main gap is the Linked Issue sec…<br><br>**Resolution:** Add a linked issue using `Fixes #<number>` (or confirm the author is a maintainer and attach an existing issue). Add an AI Disclosure statement if the author is not a StablyAI team member. Complete the Agent skill upstream boundary checkbox… |

<details>
<summary><strong><sup><picture><img src="https://storage.googleapis.com/coderabbit_public_assets/pre-merge-checks-counter-passed-14-v2.svg" width="14" height="14" align="middle" alt="Passed" title="Passed"></picture></sup> Passed checks: 3 passed</strong></summary>
<dl>
<dd>
<br>

| Check | Explanation |
| :- | :- |
| ![Passed](https://storage.googleapis.com/coderabbit_public_assets/pre-merge-checks-passed.svg)&nbsp;Title check | The title names the main change: adding automation triggers for messages in a Microsoft Teams channel. The changeset adds teams.message and teams.mentioned events, channel filters, runtime capability … |
| ![Passed](https://storage.googleapis.com/coderabbit_public_assets/pre-merge-checks-passed.svg)&nbsp;Linked Issues check | Details from the previous assessment are unavailable. |
| ![Passed](https://storage.googleapis.com/coderabbit_public_assets/pre-merge-checks-passed.svg)&nbsp;Out of Scope Changes check | Details from the previous assessment are unavailable. |

<details>
<summary><strong>Full details: Title check</strong></summary>
<dl>
<dd>
<br>

**Explanation**

The title names the main change: adding automation triggers for messages in a Microsoft Teams channel. The changeset adds teams.message and teams.mentioned events, channel filters, runtime capability gating, and Teams UI text, so the title is accurate and specific.

</dd>
</dl>
</details>

</dd>
</dl>
</details>

<details>
<summary><strong>Full details: Description check</strong></summary>
<dl>
<dd>
<br>

**Explanation**

The description follows the template's main sections (Linked Issue, ELI5, Problem, What Changed, Why, Visual Proof, Testing, Performance, Risk) and is substantive. The main gap is the Linked Issue section: it says "None." rather than providing a `Fixes #123` reference, and the template states that a PR with no linked issue will not be reviewed for outside contributors. The Risk section gives a level (Low) and a revert path. The Visual Proof section is marked N/A with a reason. The Performance section gives a one-line rationale. The Review, Agent skill upstream boundary, Notes, and Checklist sections are not addressed. The AI Disclosure section is absent, and the template says to fill it in unless the author is a StablyAI team member. The Testing checkboxes are partly ticked, and the manual-test box is unchecked. The description states the author did not test with real Teams.

**Resolution**

Add a linked issue using `Fixes #&lt;number&gt;` (or confirm the author is a maintainer and attach an existing issue). Add an AI Disclosure statement if the author is not a StablyAI team member. Complete the Agent skill upstream boundary checkbox. Confirm the Notes items (security, cross-platform, Remote SSH, mobile, backwards compatibility, performance) were considered, and fill in the Review and Checklist items. Clarify the Testing checkboxes, especially the unchecked manual-test box, and state which platforms were tested (the description says macOS for automated checks, and real Teams testing was not attempted).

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



Thanks for using [CodeRabbit](https://coderabbit.ai?utm_source=oss&utm_medium=github&utm_campaign=stablyai/orca&utm_content=92091)! It's free for OSS, and your support helps us grow. If you like it, consider giving us a shout-out.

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



<!-- recent_review_start -->

<h6>
<details>
<summary><strong><picture><img src="https://storage.googleapis.com/coderabbit_public_assets/review-comment-icons-v1/info.svg" width="12" height="12" align="absmiddle" alt=""></picture> Recent review info</strong></summary>
<dl>
<dd>
<br>

<!-- review_info_content -->
<details>
<summary><strong><picture><source media="(prefers-color-scheme: dark)" srcset="https://storage.googleapis.com/coderabbit_public_assets/review-comment-icons-v1/cog-dark.svg"><img src="https://storage.googleapis.com/coderabbit_public_assets/review-comment-icons-v1/cog.svg" width="16" height="16" align="absmiddle" alt=""></picture> Run configuration</strong></summary>
<dl>
<dd>
<br>

- **Source mode**: Auto
- **Repository**: Unavailable
- **Branch**: Unavailable
- **File**: No configuration file from this repository applied
- **Commit**: Unavailable
- **Layers**: Repository UI
- **Review profile**: CHILL
- **Plan**: Advanced
- **Run ID**: `c431b580-9022-43ad-b134-eaea8c94933a`

</dd>
</dl>
</details>

<details>
<summary><strong><picture><source media="(prefers-color-scheme: dark)" srcset="https://storage.googleapis.com/coderabbit_public_assets/review-comment-icons-v1/git-commit-horizontal-dark.svg"><img src="https://storage.googleapis.com/coderabbit_public_assets/review-comment-icons-v1/git-commit-horizontal.svg" width="16" height="16" align="absmiddle" alt=""></picture> Commits</strong></summary>
<dl>
<dd>
<br>

Reviewing files that changed from the base of the PR and between b293950781ef5e1b40a7e1b1a3eb96bc7f681639 and 97588d81da4afec022fce556c19b40f938ae8c82.

</dd>
</dl>
</details>

<details>
<summary><strong><picture><source media="(prefers-color-scheme: dark)" srcset="https://storage.googleapis.com/coderabbit_public_assets/review-comment-icons-v1/file-plus-corner-dark.svg"><img src="https://storage.googleapis.com/coderabbit_public_assets/review-comment-icons-v1/file-plus-corner.svg" width="16" height="16" align="absmiddle" alt=""></picture> Files selected for processing: 10</strong></summary>
<dl>
<dd>
<br>

* `src/cli/runtime/connection/websocket-transport.ts`
* `src/cli/teams/teams-rules.test.ts`
* `src/main/connector-cloud/connector-teams-rules.test.ts`
* `src/main/runtime/client/desktop-renderer-runtime-capabilities.ts`
* `src/main/runtime/rpc/automation-rules-for-client.ts`
* `src/renderer/src/components/bots/automations/bot-automation-event-places.ts`
* `src/renderer/src/components/bots/automations/bot-automation-teams-thread.test.ts`
* `src/shared/automations/automation-runtime-capabilities.ts`
* `src/shared/remote-runtime/protocol/web-runtime-client-capabilities.ts`
* `src/shared/remote-runtime/remote-runtime-client-capabilities.ts`

</dd>
</dl>
</details>

**Included review availability:** This review used your included allowance. Your plan provides up to 10 included reviews per hour; 0 remain after this review.

</dd>
</dl>
</details>
</h6>

<!-- recent_review_end -->

Inline code-review comments are not included.
