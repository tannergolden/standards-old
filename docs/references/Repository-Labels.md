<!--
title: '🔖 REPOSITORY LABELS'
description: 'The labels every repository on this account carries, with the name, color and description of each and when to apply it, who applies which, how triage uses them, and the account''s issue types and fields. Read it when you triage an issue, label a pull request, or add or change a label, a type or a field.'
type: reference
keywords: [issue labels, issue types, issue fields, pull request labels, triage, label colors, good first issue, help wanted, semver, priority]
-->

<!-- markdownlint-disable MD041 -->

<div align="center">

# 🔖 REPOSITORY LABELS

<a name="top"></a>

**The labels, issue types and fields every repository shares, and when to use each.**

_One name, one meaning, in every repository._

</div>

---

## 💡 What It Covers

Every repository on this account carries the labels below, so a label means the same thing wherever
an issue or a pull request is filed. This reference says when to apply each one, who applies which,
and how triage and pull requests use them.

- **The prefix names the family.** `type:` is the kind of work and `status:` is where it stands;
  `priority:`, `risk:`, `size:`, `semver:` and `area:` give its urgency, risk, size, version change
  and area. Unprefixed labels are GitHub's defaults and a few more.
- **The `type:` labels cover pull requests too.** GitHub's [issue types and
  fields](#-issue-types--fields) mark issues only.
- **The tables here are the record.** Where a repository's label differs from its row, the row is
  right: fix the label.

---

## 👥 Who Applies Which

On a repository a personal account owns, only the owner, the collaborators they invite and tools
that hold write access, such as Dependabot and the account's workflows, can label an issue or a
pull request. Anyone else's issue gets its first labels from the issue form it was opened with.

| Who                                                      | Applies                                                                                                                                                                          | When                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                  |
| :------------------------------------------------------- | :------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | :------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| **An issue form**                                        | `status: needs triage`, with the form's own `type:` label                                                                                                                        | As the issue opens. GitHub skips a form's label the repository lacks                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                  |
| **Dependabot**                                           | `dependencies`, with a label for the ecosystem, such as `github_actions`                                                                                                         | On each pull request it opens, creating either label if it is missing                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                 |
| **The Type and semver labels job (Pull Request Triage)** | The `type:` a pull request's title names, one `semver:` label, and `type: accessibility`, `type: security`, `type: deprecation` and `area:` labels from the issues it closes     | As the pull request opens or changes, and daily for every open pull request and every one merged since the latest release. A new title swaps the `type:` label it set. A promotion or a back-merge takes only `type: release`, which keeps it out of the release notes                                                                                                                                                                                                                                                                                                                                                                                                                                                                |
| **The Size label job (Pull Request Triage)**             | One `size:` label, from the lines a person reads                                                                                                                                 | As the pull request opens or changes, replacing any other `size:` label. A promotion or a back-merge is not sized                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                     |
| **The Merge conflict job (Content Checks)**              | `status: conflict`                                                                                                                                                               | When a pull request's branch conflicts with its base, checked on each push to the base. It comes off once resolved                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                    |
| **The Issue Status workflow**                            | On an issue a pull request closes, the `status:` label for where that pull request stands, in place of any other, and `status: needs triage` on an issue reopened with no status | `status: needs review` while it waits for review, `status: in progress` while it is a draft or once it closes unmerged, and `status: awaiting release` once it merges. A published release that ships the change takes the label off, and so does the issue reopening. An issue reopened with no `status:` label left gets `status: needs triage`, unless an open pull request closes it. A close as not planned, as a duplicate or by hand takes every `status:` label off. Otherwise an issue a person marked `status: blocked` or `status: on hold` keeps its `status:` labels until a merged change closes it. A close a workflow makes with its own token, such as the Stale job's, starts no run, so the issue keeps its labels |
| **The Author answered job (Daily Upkeep)**               | `status: needs triage`, in place of `status: needs info` and `status: stale`, on an issue whose author has answered. A pull request loses both and takes nothing                 | Daily                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                 |
| **The Stale job (Daily Upkeep)**                         | `status: stale`, on an item waiting on its author, then closes it                                                                                                                | Daily, at the times [Repository Hygiene](../operations/Repository-Hygiene.md) sets                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                    |
| **The CI Failure workflow**                              | `ci: failure`, `type: bug`, `priority: high` and `status: ready`, on the issue it opens for a workflow failing on a long-lived branch                                            | At the first failed run. The first passing run closes the issue, unless only a re-run passes at a commit that failed                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                  |
| **The Documentation Upkeep workflow**                    | `type: documentation`, `priority: low` and `status: ready`, on the issue it opens for pages that are out of date or links that lead nowhere                                      | Once a week, on a Monday. It takes `status: ready` off as it closes the issue                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                         |
| **The person triaging**                                  | Every other label an issue carries                                                                                                                                               | At triage, and each time the issue's status changes in a way no workflow sees                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                         |
| **A pull request's author**                              | `area:` and `risk:` where they help, and `type: deprecation`, `type: security` or `type: accessibility` where neither its title nor an issue it closes shows it                  | As it opens. The reviewer adds them before merging when the author cannot. A fix made in private takes `type: security` only once it merges, as [Security & Secrets](../operations/Security-&-Secrets.md#shipping-the-fix) sets out                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                   |

The issue forms and the workflows come from the account's `.github` repository. It serves the forms
to every repository that has no issue templates of its own, and the workflows run in each repository
that calls them. Between them, the forms set `type: bug`, `type: feature`, `type: accessibility`,
`type: documentation`, `type: performance` and `type: feedback`, each with `status: needs triage`.

A run that a fork starts holds a read-only token, so it cannot label. The Type and semver labels
job and the Size label job label those pull requests in a daily run instead, and the Merge conflict
job on the next push to their base. Issue Status gives the issues such a pull request closes
their status in its daily catch-up. A run that Dependabot starts holds the write access the
calling workflow grants, so the workflows label its pull requests as they label any other.

---

## 🚦 Using The Labels

Triage labels each issue as it arrives, and each pull request is labeled before it merges. Then the
labels on any open issue say what it is, how urgent it is and where it stands.

### Triaging An Issue

1. **Find what waits**: open issues that carry `status: needs triage`, and any opened without a
   form, which carry no label at all.
2. **Close what will not be worked on**, with a comment that says why and one of `duplicate`,
   `invalid`, `wontfix` or `question`.
3. **Ask the author for what is missing**, and swap `status: needs triage` for `status: needs info`.
   The Author answered job (Daily Upkeep) swaps it back once they answer. If they stay silent, the
   issue [goes stale](#when-an-item-goes-stale), and in time it closes.
4. **Accept it**: correct its `type:` label, and its type, if the author chose the wrong form, set its
   `priority:`, and add `area:` and `size:` where they help. Its fields are optional, as
   [Who Fills In An Issue](#who-fills-in-an-issue) sets out. Then swap `status: needs triage` for
   `status: ready`.
5. **Open it to others** with `help wanted` where someone else may take it, and with
   `good first issue` where a newcomer could.
6. **Keep its `status:` true** as the work moves, until the issue closes.

An issue a workflow opens skips triage: it says what to do next, and takes its assignee, labels and
type from the workflow. An open issue past triage carries a `type:`, a `priority:` and a `status:`
label, so one without a `priority:` has not been triaged.

This diagram shows how an issue's `status:` label moves from the day it opens until it closes.

```mermaid
stateDiagram-v2
    accTitle: How an issue moves through the status labels
    accDescr: An issue opens with needs triage, and gets it again if it reopens with no status label left. Triage closes it with a reason, asks the author and sets needs info, or accepts it as ready. Needs info returns to needs triage when the author answers, or goes stale and closes. A ready issue goes in progress when work starts, may wait as blocked or on hold, then needs review once its pull request opens. When the fix merges it awaits release, and the label comes off when a release ships.
    direction LR
    state "needs triage" as triage
    state "needs info" as info
    state "stale" as stale
    state "ready" as ready
    state "in progress" as progress
    state "blocked or on hold" as waiting
    state "needs review" as review
    state "awaiting release" as release
    [*] --> triage: Opens or reopens
    triage --> [*]: Closed
    triage --> info: Asks
    info --> triage: Answered
    info --> stale: Silent
    stale --> [*]: Closed
    triage --> ready: Accepted
    ready --> progress: Started
    progress --> waiting: Waits
    waiting --> progress: Resumes
    progress --> review: Pull request
    review --> release: Merged
    release --> [*]: Released
```

### Labeling A Pull Request

A pull request carries the `type:` its title names, one `semver:` label and one `size:` label before
it merges. It also takes `type: deprecation` when it deprecates something, `type: security` when it
fixes a vulnerability, and `type: accessibility` when it removes an accessibility barrier, whatever
its title's type. It adds an `area:` for each part it touches, and a `risk:` when it could break
more than its diff shows. Workflows set the `type:` its title names, the `semver:` label and the
`size:` label, as [Who Applies Which](#-who-applies-which) sets out, and the author adds the rest.

The labels also sort it into the groups of a release's notes, which
[Releases & Versioning](../distribution/Releases-&-Versioning.md) sets out. GitHub's generated notes
can do the sorting. A pull request goes in the first row whose label it carries:

| Group In The Notes    | Labels                                                                      |
| :-------------------- | :-------------------------------------------------------------------------- |
| Left out of the notes | `type: release`, which every promotion and back-merge takes, in every group |
| Breaking changes      | `semver: major`                                                             |
| Security fixes        | `type: security`                                                            |
| Deprecations          | `type: deprecation`                                                         |
| Accessibility         | `type: accessibility`                                                       |
| Features              | `type: feature`                                                             |
| Fixes                 | `type: bug`                                                                 |
| Performance           | `type: performance`                                                         |
| Reverts               | `type: revert`                                                              |
| Documentation         | `type: documentation`                                                       |
| Dependencies          | `dependencies`                                                              |
| Maintenance           | `type: build` or `type: chore`                                              |
| Left out of the notes | `type: tests`, `type: ci`, `type: style` or `type: refactor`                |
| Other changes         | Any other                                                                   |

The labels an author adds come before the `type:` label a title sets, so they decide the group:
an accessibility fix titled `fix` goes under Accessibility. `dependencies` comes before
`type: build` for the same reason, since Dependabot's `build(deps):` pull requests carry both.

### When An Item Goes Stale

[Repository Hygiene](../operations/Repository-Hygiene.md) sets when an issue or pull request goes
stale and when it closes. The labels follow it:

- **A stale item takes `status: stale`** with the comment that warns it will close, and loses it
  once its author answers.
- **`pinned`, `status: blocked` and `status: on hold` keep an item from going stale**: each says it
  waits on purpose, or on someone else.
- **So do `priority: critical` and `priority: high`**, which mark an issue the owner means to work
  on.

---

## 📋 The Shared Labels

Each table gives a label's name, color and description exactly as GitHub holds them, to copy as they
stand, and says when to apply it.

- **One value at a time** in `priority:`, `risk:`, `semver:` and `size:`. An item takes every
  `type:` and `area:` that holds.
- **Color shows weight in `priority:`, `risk:` and `size:`**: red `#b60205` for the heaviest,
  through `#d93f0b`, `#fbca04` and `#0e8a16`, to pale green `#c2e0c6` for the lightest. One color
  means one weight in each family.
- **Everywhere else, color only tells labels apart**, and no two labels with one prefix share one.
- **The name says what a label means**, so a color never carries a meaning the name does not.

### Priority

| Label                | Color     | Description                                                                                | Apply When                                                          |
| :------------------- | :-------- | :----------------------------------------------------------------------------------------- | :------------------------------------------------------------------ |
| `priority: critical` | `#b60205` | 🚨 Urgent. Production outage, severe crash, or security breach. Must be fixed immediately. | People cannot use it, or are at risk: it goes before all other work |
| `priority: high`     | `#d93f0b` | 🛑 Blocking. Blocks a release or significant functionality. Needs attention very soon.     | It blocks a release or a main feature: next after anything critical |
| `priority: medium`   | `#fbca04` | 🟡 Normal. Standard scheduled work. Important but does not block a release.                | Planned work that matters but blocks nothing                        |
| `priority: low`      | `#0e8a16` | 🟢 Optional. Nice-to-have features or cosmetic tweaks. Pick up when time permits.          | A nice-to-have or a cosmetic fix, done when time allows             |

An incident's issue takes `priority: critical` for a SEV-1 and `priority: high` for a SEV-2, the
levels [Incident Response & Postmortems](../operations/Incident-Response-&-Postmortems.md) defines.
An [accessibility](../technical/Accessibility.md) barrier that stops someone finishing a main task
takes `priority: high` at least.

### Semantic Versioning

On pull requests only: the version change a pull request makes under
[Semantic Versioning 2.0.0](https://semver.org/spec/v2.0.0.html), which its Conventional Commits
title already shows. [Releases & Versioning](../distribution/Releases-&-Versioning.md) says how a
release's version is chosen.

| Label           | Color     | Description                                                                    | Apply When                                                                                             |
| :-------------- | :-------- | :----------------------------------------------------------------------------- | :----------------------------------------------------------------------------------------------------- |
| `semver: major` | `#b60205` | 💥 Breaking Change. Incompatible API changes. Bumps MAJOR version.             | It breaks something that depends on it: its title carries `!`, or its body a `BREAKING CHANGE:` footer |
| `semver: minor` | `#1d76db` | 🎉 New Feature. Backward-compatible functionality. Bumps MINOR version.        | It adds a feature or deprecates one, and breaks nothing: a `feat` title, or `type: deprecation`        |
| `semver: patch` | `#0e8a16` | 🩹 Bug Fix. Backward-compatible fix. Bumps PATCH version.                      | It changes what ships in any other way, such as a `fix`, `perf` or `refactor` title                    |
| `semver: none`  | `#bfdadc` | 👻 Internal. Changes to tests, CI, or docs that do not require a version bump. | It changes nothing that ships, such as a `docs`, `test` or `ci` title alone                            |

### Risk

A pull request takes one when its reviewer should know how much could break.

| Label            | Color     | Description                                                                  | Apply When                                                                        |
| :--------------- | :-------- | :--------------------------------------------------------------------------- | :-------------------------------------------------------------------------------- |
| `risk: critical` | `#b60205` | ☢️ Extremely high risk. Likely to cause outages or break core functionality. | A mistake would take down what the repository runs or ships, or its core features |
| `risk: high`     | `#d93f0b` | 🔥 High chance of side effects. Requires extensive regression testing.       | It could break things beyond its diff: test around it, not only what it touches   |
| `risk: medium`   | `#fbca04` | 🌩️ Moderate risk. Changes logic that could impact other components.          | It changes logic that other parts depend on                                       |
| `risk: low`      | `#0e8a16` | 🌤️ Minimal risk. Unlikely to cause regressions or side effects.              | A contained change that nothing else depends on                                   |
| `risk: none`     | `#c2e0c6` | 🏳️ Zero risk. Changes to documentation, comments, or formatting only.        | Only documentation, comments or formatting change                                 |

### Status & Lifecycle

A `status:` label says where an item stands: swap it when that changes, and take it off once it no
longer holds.

| Label                      | Color     | Description                                                                           | Apply When                                                                                                                                           |
| :------------------------- | :-------- | :------------------------------------------------------------------------------------ | :--------------------------------------------------------------------------------------------------------------------------------------------------- |
| `status: needs triage`     | `#f9d0c4` | 🔍 New issue waiting for a maintainer to validate and categorize it.                  | The issue form sets it as the issue opens, and the Issue Status workflow when one reopens with no `status:` label left; triage takes it off          |
| `status: ready`            | `#0e8a16` | ✅ Triaged and specified; ready for someone to pick up.                               | Triage accepted it, and it says enough for someone to start                                                                                          |
| `status: needs info`       | `#f7c6c7` | 🗣️ Waiting on the author for details; a reply un-sticks it, silence lets it go stale. | Triage needs an answer from the author: ask for it in a comment. The Author answered job (Daily Upkeep) takes it off once they answer                |
| `status: in progress`      | `#c5def5` | 🏗️ A contributor is actively working on this task.                                    | Someone has started: assign them as well                                                                                                             |
| `status: needs review`     | `#bfd4f2` | 👀 Code is written and the Pull Request is waiting for peer review.                   | On an issue whose pull request is open and waiting for review. A pull request shows its own review state                                             |
| `status: blocked`          | `#e99695` | ⛔ Work cannot proceed due to external factors or dependencies.                       | Work waits on something outside it, such as a decision or another project. When that is another issue, also mark it blocked by that issue            |
| `status: on hold`          | `#fbca04` | ⏸️ Intentionally paused; work is deferred for now.                                    | Work stops on purpose, though nothing blocks it                                                                                                      |
| `status: conflict`         | `#d93f0b` | 🔀 The pull request has merge conflicts that must be resolved.                        | Its branch conflicts with its base. The Merge conflict job (Content Checks) sets it, and takes it off once the conflict is resolved                  |
| `status: stale`            | `#fef2c0` | 🕸️ Inactive for a long period; will be closed if no further activity occurs.          | Silent too long, as [When An Item Goes Stale](#when-an-item-goes-stale) sets out                                                                     |
| `status: awaiting release` | `#5319e7` | 🚢 Merged and waiting for the next release; the fix exists but is not published yet.  | Its fix merged, which closed the issue, but no release ships it yet. The Issue Status workflow takes it off when one does, or when the issue reopens |

### Continuous Integration

| Label         | Color     | Description                                           | Apply When                                                                                                                                              |
| :------------ | :-------- | :---------------------------------------------------- | :------------------------------------------------------------------------------------------------------------------------------------------------------ |
| `ci: failure` | `#b60205` | 🚨 A core workflow is failing on a long-lived branch. | On the issue that tracks a workflow failing on a long-lived branch. The CI Failure workflow opens the issue, and closes it once the branch passes again |

### Size

Size counts a pull request's changed lines, as
[Pull Requests & Code Reviews](../distribution/Pull-Requests-&-Code-Reviews.md) does, or estimates
them for the pull request an issue needs.

| Label               | Color     | Description                                                                        | Apply When                                                          |
| :------------------ | :-------- | :--------------------------------------------------------------------------------- | :------------------------------------------------------------------ |
| `size: extra small` | `#c2e0c6` | 🐜 Tiny change. Fewer than 10 changed lines, such as a typo or a one-line fix.     | Fewer than 10 changed lines                                         |
| `size: small`       | `#0e8a16` | 🔹 Small change. 10 to 49 changed lines.                                           | 10 to 49 changed lines                                              |
| `size: medium`      | `#fbca04` | 🔶 Medium change. 50 to 199 changed lines.                                         | 50 to 199 changed lines                                             |
| `size: large`       | `#d93f0b` | 🟥 Large change. 200 or more changed lines, within what one pull request may hold. | 200 changed lines or more, up to the most one pull request may hold |
| `size: extra large` | `#b60205` | 🦕 Too large. More changed lines than one pull request may hold; split it.         | More than one pull request may hold: split it                       |

### Change Types

On a pull request, the label matches the type in its title, as each row says. On an issue, its form
sets the label and triage corrects it.

| Label                 | Color     | Description                                                                                  | Apply When                                                                                                                                                                                                             |
| :-------------------- | :-------- | :------------------------------------------------------------------------------------------- | :--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `type: security`      | `#b60205` | 🔒 Security fixes, patches, or vulnerability resolution.                                     | A `security` title, or other work that fixes a vulnerability or hardens security. An unfixed vulnerability is reported privately, as [Security & Secrets](../operations/Security-&-Secrets.md) says, never in an issue |
| `type: tests`         | `#c2e0c6` | 🧪 Adding, updating, or fixing unit/integration/E2E tests.                                   | A `test` title                                                                                                                                                                                                         |
| `type: documentation` | `#0052cc` | 📚 Improvements or additions to documentation/READMEs.                                       | The Documentation Report form, or a `docs` title                                                                                                                                                                       |
| `type: chore`         | `#bfdadc` | 🔧 Routine maintenance, dependency updates, or build scripts.                                | A `chore` title                                                                                                                                                                                                        |
| `type: refactor`      | `#c5def5` | ♻️ Code changes that improve structure or quality without changing behavior.                 | A `refactor` title                                                                                                                                                                                                     |
| `type: performance`   | `#fbca04` | ⚡ Improvements to speed, memory usage, or resource optimization.                            | The Performance Report form, or a `perf` title                                                                                                                                                                         |
| `type: discussion`    | `#d4c5f9` | 💬 Requires conversation or a decision before coding begins.                                 | An issue that needs a decision before anyone writes code                                                                                                                                                               |
| `type: release`       | `#5319e7` | 🚀 Tasks specifically related to shipping a new version or deploying.                        | A promotion or a back-merge, which the Type and semver labels job (Pull Request Triage) labels, or other work to ship a version or deploy it                                                                           |
| `type: accessibility` | `#006b75` | ♿ Fixes or features to ensure A11y compliance.                                              | The Accessibility Report form: a barrier for someone using a screen reader, a keyboard alone or other assistive technology, or the fix for one                                                                         |
| `type: bug`           | `#d73a4a` | 🐛 An unexpected problem or unintended behavior in the code.                                 | The Bug Report form, or a `fix` title                                                                                                                                                                                  |
| `type: feature`       | `#1d76db` | ✨ A request for new functionality or capability.                                            | The Feature Request form, or a `feat` title                                                                                                                                                                            |
| `type: feedback`      | `#fef2c0` | 💡 General feedback, suggestions, or impressions from users.                                 | The Feedback Report form: something that works but is harder to use than it should be                                                                                                                                  |
| `type: build`         | `#e4e669` | 🏗️ Build system, packaging, or external dependency changes.                                  | A `build` title                                                                                                                                                                                                        |
| `type: ci`            | `#bfd4f2` | ⚙️ CI configuration, workflows, or pipeline changes.                                         | A `ci` title                                                                                                                                                                                                           |
| `type: style`         | `#f9d0c4` | 🎨 Formatting and whitespace only; no change to behaviour.                                   | A `style` title                                                                                                                                                                                                        |
| `type: revert`        | `#e99695` | ⏪ Reverts an earlier change; the commit undone is named in the body.                        | A `revert` title                                                                                                                                                                                                       |
| `type: deprecation`   | `#d93f0b` | ⚠️ Still works today, scheduled for removal in a future major; the warning before the break. | It marks something for removal in a later major version, which works until then                                                                                                                                        |

### Technical Areas

An issue or a pull request takes one for each part of the repository it touches.

| Label                  | Color     | Description                                                                       | Apply When                                                        |
| :--------------------- | :-------- | :-------------------------------------------------------------------------------- | :---------------------------------------------------------------- |
| `area: infrastructure` | `#006b75` | 🧱 Core infrastructure, cloud resources, CI/CD pipelines, or hosting.             | Where it runs and how it gets there, rather than the code itself  |
| `area: dx`             | `#c5def5` | 💻 Developer Experience: Tooling, scripts, and workflows to improve productivity. | What people working on the repository use, not what its users get |
| `area: governance`     | `#5319e7` | ⚖️ Licenses, code of conduct, security policies, and contribution guidelines.     | The files that set how people take part                           |
| `area: frontend`       | `#bfdadc` | 🌐 Client-side code, web interface, or browser logic.                             | Code that runs in the browser or another client                   |
| `area: backend`        | `#008672` | ⚙️ Server-side logic, databases, or API endpoints.                                | Code that runs on a server                                        |
| `area: mobile`         | `#1d76db` | 📱 iOS or Android code, native or cross-platform.                                 | Code that runs on a phone or tablet                               |
| `area: ui/ux`          | `#fef2c0` | 🎨 Visual design, CSS styling, or user experience flows.                          | How it looks and how a flow works, whichever side the code is on  |
| `area: database`       | `#fbca04` | 🗄️ SQL queries, schema changes, or migrations.                                    | Stored data: its queries, schema and migrations                   |
| `area: api`            | `#bfd4f2` | 📡 REST or GraphQL interface definitions.                                         | The contract other code calls, rather than the code behind it     |
| `area: analytics`      | `#d4c5f9` | 📈 Tracking, data logging, or business intelligence.                              | What is measured about use, and the reports built on it           |
| `area: i18n`           | `#0052cc` | 🌍 Internationalization, translations, or localization.                           | Text and formats that change with a reader's language or region   |

### GitHub Defaults & Community

GitHub creates the labels in the first table in every repository it makes. They stay as GitHub
creates them, emoji-free, apostrophes and all, save where the list after the table says otherwise,
so never edit or delete one by hand:

- **Every repository then carries them the same way, with no upkeep**, whether or not anyone has
  touched its labels.
- **GitHub finds two of them by name**: issues labeled `good first issue` fill a repository's
  contribute page, and repository search counts issues labeled `good first issue` or `help wanted`.

Where a default means what a `type:` label means, apply the `type:` label.

| Label              | Color     | Description                                        | Apply When                                                                                                   |
| :----------------- | :-------- | :------------------------------------------------- | :----------------------------------------------------------------------------------------------------------- |
| `accessibility`    | `#c21c7a` | Barrier affecting people with disabilities         | Use `type: accessibility` instead                                                                            |
| `bug`              | `#d73a4a` | Something isn't working                            | Use `type: bug` instead                                                                                      |
| `documentation`    | `#0075ca` | Improvements or additions to documentation         | Use `type: documentation` instead                                                                            |
| `duplicate`        | `#cfd3d7` | This issue or pull request already exists          | It repeats an earlier issue or pull request: link the original, then close it, an issue as a duplicate of it |
| `enhancement`      | `#a2eeef` | New feature or request                             | Use `type: feature` instead                                                                                  |
| `good first issue` | `#7057ff` | Good for newcomers                                 | The change is agreed and small, and the issue names the files to change and how, so a newcomer can finish it |
| `help wanted`      | `#008672` | Extra attention is needed                          | The change is agreed and anyone may take it: the issue says what done looks like                             |
| `invalid`          | `#e4e669` | This doesn't seem right                            | There is nothing to act on, such as a report of something that works as it should: close it as not planned   |
| `question`         | `#d876e3` | Asks rather than reports; points to Q&A and closes | It asks rather than reports: adding it points the asker to Q&A and closes the issue                          |
| `wontfix`          | `#ffffff` | This will not be worked on                         | A sound request that will not be done: say why, then close it as not planned                                 |

Where a label here differs from GitHub's, the settings workflow sets it as the table gives it:

- **`question` says what adding it does.** GitHub's `Further information is requested` would draw
  it onto an issue that lacks details, which takes `status: needs info`. Adding `question` points
  the issue to the repository's Q&A and closes it.
- **`accessibility` takes a darker pink.** GitHub's light theme writes its name in white, which
  reads at 3.43:1 on GitHub's `#f143ab`, under the 4.5:1 text needs, and at 5.61:1 on `#c21c7a`.

The labels below are the account's own, except `dependencies`, which stays as Dependabot creates it
for the same reason. So do the labels Dependabot adds for each ecosystem, such as `github_actions`.

| Label          | Color     | Description                                                                | Apply When                                                                                               |
| :------------- | :-------- | :------------------------------------------------------------------------- | :------------------------------------------------------------------------------------------------------- |
| `dependencies` | `#0366d6` | Pull requests that update a dependency file                                | Dependabot adds it to its pull requests. Add it to any other pull request that only updates dependencies |
| `regression`   | `#b60205` | 📉 Worked in an earlier release and does not now; a fix should add a test. | Something that worked in an earlier release is broken: its fix adds a test that would have caught it     |
| `upstream`     | `#5319e7` | ⬆️ The cause is in a dependency; tracked here, fixed there.                | The cause is in a dependency: link the report there, and close this once a fixed version is in use       |
| `pinned`       | `#1d76db` | 📌 Never marked stale or closed for inactivity.                            | An issue that waits a long time on purpose, such as one that tracks long work                            |

---

## 🧬 Issue Types & Fields

A type says what kind of issue it is, and a field holds one fact about it, such as its priority.
GitHub keeps both on the account, under **Settings > Planning**, so every repository shares them,
and no settings run or pull request can change them.

**An issue's type is required, and its fields are optional**, for workflows and people alike.

| Type            | Description                                              | Color  | Fields It Shows, In Order                 |
| :-------------- | :------------------------------------------------------- | :----- | :---------------------------------------- |
| `Bug`           | An unexpected problem or behavior                        | Red    | Priority, Impact, Frequency, Effort       |
| `Feature`       | A request, idea, or new functionality                    | Blue   | Priority, Effort, Start date, Target date |
| `Task`          | A specific piece of work                                 | Yellow | Priority, Effort, Start date, Target date |
| `Accessibility` | A barrier for people who use assistive technology        | Green  | Priority, Impact, Effort                  |
| `Documentation` | Docs that are wrong, unclear, missing or out of date     | Purple | Priority, Effort                          |
| `Feedback`      | Something that works but is confusing or tiring to use   | Pink   | Priority, Impact, Frequency               |
| `Performance`   | Something slow, or heavy on memory, processor or battery | Orange | Priority, Impact, Frequency, Effort       |

An issue without a type shows Priority alone.

| Field         | Kind          | Description                                                 | Who Sees It   |
| :------------ | :------------ | :---------------------------------------------------------- | :------------ |
| `Priority`    | Single-select | How soon this needs attention                               | Everyone      |
| `Effort`      | Single-select | How much work this is likely to take                        | Everyone      |
| `Impact`      | Single-select | How much this gets in the way of the person who reported it | Everyone      |
| `Frequency`   | Single-select | How often this happens                                      | Everyone      |
| `Start date`  | Date          | When work on this is planned to start                       | Collaborators |
| `Target date` | Date          | When this is planned to be done                             | Collaborators |

Each single-select field offers these options, in this order:

| Field       | Option             | Description                                                    | Color  |
| :---------- | :----------------- | :------------------------------------------------------------- | :----- |
| `Priority`  | `Critical`         | Production is down, or data or security is at risk: fix it now | Red    |
| `Priority`  | `High`             | Blocks a release or a main function: fix it next               | Orange |
| `Priority`  | `Medium`           | Planned work that blocks nothing                               | Yellow |
| `Priority`  | `Low`              | Nice to have, when time allows                                 | Green  |
| `Effort`    | `High`             | Several pull requests, or a design first                       | Red    |
| `Effort`    | `Medium`           | One full pull request                                          | Yellow |
| `Effort`    | `Low`              | One small pull request                                         | Green  |
| `Impact`    | `Blocked`          | The task cannot be done, and nothing gets around it            | Red    |
| `Impact`    | `Has a workaround` | The usual way fails, but another way works                     | Orange |
| `Impact`    | `Slowed down`      | The task can be done, but takes longer or more effort          | Yellow |
| `Impact`    | `Minor`            | Barely gets in the way, such as a cosmetic flaw                | Gray   |
| `Frequency` | `Every time`       | It happens on every try                                        | Red    |
| `Frequency` | `Often`            | It happens on most tries                                       | Orange |
| `Frequency` | `Sometimes`        | It happens now and then                                        | Yellow |
| `Frequency` | `Once`             | It has been seen one time so far                               | Gray   |

### Who Fills In An Issue

An issue's assignee, labels, type and the pull request that closes it are required, each from the
moment the table gives. Everything else is optional, for workflows and people alike. A guess reads
as a fact later, so an empty part is better than a wrong one.

| Part                           | Required | A Workflow That Opens The Issue                                                                                 | A Person, At Triage                                        |
| :----------------------------- | :------- | :-------------------------------------------------------------------------------------------------------------- | :--------------------------------------------------------- |
| **Assignees**                  | Yes      | The repository's owner, unless an organization owns it, since the issue waits on one person                     | Whoever starts the work, once they start                   |
| **Labels**                     | Yes      | The form's `type:` label, a `priority:` label and `status: ready`                                               | As [Triaging An Issue](#triaging-an-issue) sets out        |
| **Type**                       | Yes      | The type of the form it follows                                                                                 | Corrects the form's type if the author chose the wrong one |
| **Priority**                   | No       | The option that matches the `priority:` label                                                                   | The option that matches the `priority:` label              |
| **Effort**                     | No       | Where the size of the fix is known, such as a change it wrote itself                                            | Once the cause or the scope is clear                       |
| **Impact and Frequency**       | No       | What its runs show, and it corrects a Frequency that a later run disproves                                      | What the report says                                       |
| **Start date and Target date** | No       | Left to a person                                                                                                | When the work is planned                                   |
| **Projects and Milestone**     | No       | Left to a person                                                                                                | When the work belongs to one                               |
| **Relationships**              | No       | Only an issue it knows is a parent, a part or a blocker                                                         | The same                                                   |
| **Development**                | Yes      | The pull request that fixes it, by its line `Closes: #<number>`, and the branch when it wrote the change itself | The pull request that fixes it, by the same line           |

- **The labels stay.** Types and fields mark issues alone, while pull requests, a release's notes
  and Daily Upkeep read the `type:` and `priority:` labels. Where both are set, give them the same
  answer.
- **A person's choice wins.** A workflow fills in what is empty, and changes a value only when its
  own run shows the value is wrong.
- **An issue form sets its own type**, beside its labels.
- **Change a type or a field here first**, then under Settings > Planning, then wherever the
  account's `.github` repository names it. Its forms and workflows find each one by its exact name,
  so a renamed one is left off until they match.

---

## 🔧 Adding & Changing Labels

A label lives in the repository it was made in, and a change there reaches no other. The account's
[Repository Settings Workflow][workflow] carries the shared set to every repository: it creates each
label a repository lacks, and corrects one whose name, color or description differs from its entry
in `LABELS`, the list in the workflow's script, `repository-settings.py`, that holds each row here.
It never deletes a label, so renaming and retiring one stay by hand.

- **Run the settings workflow when you set a repository up.** A repository starts with GitHub's
  defaults alone, and an issue form skips any label the repository lacks.
- **Change a shared label here first**, in a pull request, then change its entry in `LABELS`, in a
  pull request to the `.github` repository. Once that merges, run the settings workflow: it applies
  the entries, so a changed row alone changes nothing.
- **Rename a label by editing its name** in every repository that has it, before the settings
  workflow runs with its changed entry, or the workflow creates that name beside the earlier one.
  Every issue and pull request that carries it keeps it. Never delete a label to replace it:
  deleting takes it off every item that carries it.
- **Rename a label a workflow uses in step with the pins**, since a workflow knows the earlier name
  until its repository's pin moves. Release the workflows with the changed name first, then rename
  the label in each repository as its pin moves. Run the settings workflow with the changed entry
  only after the last one.
- **Retire a label** by removing its row here and its entry in `LABELS`, or the next run creates it
  again. Then delete it only where nothing carries it, so closed issues keep their history.
- **A repository may add labels of its own**, such as an `area:` for a part only it has. It never
  changes a shared label's name, color or description, and never gives a shared name another
  meaning.
- **A shared label takes the set's form**: a lowercase name, as `<family>: <value>` where a family
  fits; a color no other label with its prefix uses; and a description that starts with one emoji
  and fits GitHub's limit of 100 characters.

GitHub's command line, `gh`, copies, creates and renames labels in one line each, for a change the
workflow does not make. Add
`--repo <owner>/<repository>` to act on a repository other than the one you are in.

```bash
# Copy every label from a repository that carries the full set; labels already here are skipped
gh label clone <owner>/<source-repository>

# Create a label, or bring an existing one in line with its row
gh label create "<name>" --color "<hex>" --description "<description>" --force

# Rename a label in place
gh label edit "<name>" --name "<new-name>"
```

---

## 🔍 Finding Work By Label

Filter a repository's issues or pull requests by label in its own list, or search every repository
on this account at once by adding `user:tannergolden`. Every prefixed name holds a space, so it goes
in quotes.

- **`label:"<a>","<b>"`** finds items with either label, and two `label:` filters find items with
  both.
- **`-label:"<name>"`** leaves out items with that label, and **`no:label`** finds items with none.

These find the work triage looks for:

- `is:open is:issue label:"status: needs triage"`: issues waiting for triage.
- `is:open no:label`: items that arrived without a form.
- `is:open label:"priority: critical","priority: high"`: the most urgent work.
- `is:open is:issue label:"good first issue","help wanted"`: work open to contributors.
- `is:open label:"status: needs info"`: items waiting on their authors.
- `is:closed label:"status: awaiting release"`: fixes waiting for a release.

---

## 🔗 See Also

- [Pull Requests & Code Reviews](../distribution/Pull-Requests-&-Code-Reviews.md): how a pull
  request is titled, sized and reviewed.
- [Conventional Commits](../distribution/Conventional-Commits.md): the types a title takes, which
  its `type:` label follows.
- [Releases & Versioning](../distribution/Releases-&-Versioning.md): how a release's version is
  chosen and its notes written.
- [Repository Settings](../operations/Repository-Settings.md): the settings every repository on
  this account starts with.
- [Repository Hygiene](../operations/Repository-Hygiene.md): when an issue or pull request goes
  stale, and when it closes.
- [Security & Secrets](../operations/Security-&-Secrets.md): how a vulnerability is reported
  privately.

[workflow]: https://github.com/tannergolden/.github/blob/HEAD/docs/operations/Repository-Settings-Workflow.md

---

<div align="center">

**Sorted on arrival, found in one search.**

[↑ Back to Top](#top)

<br />

Built with ❤️ by [@tannergolden](https://github.com/tannergolden).

</div>
