<!--
title: '🚢 RELEASES & VERSIONING'
description: 'How every repository on this account counts, tags, describes, ships and rolls back a release. Read it before you cut a release, write release notes or deprecate anything others depend on.'
type: standard
keywords: [semver, semantic versioning, calver, version count, release candidate, changelog, release notes, git tag, signing key, rollback, deprecation]
-->

<!-- markdownlint-disable MD041 -->

<div align="center">

# 🚢 RELEASES & VERSIONING

<a name="top"></a>

**How a change becomes a numbered, signed and documented release, and how one is undone.**

_A published version names the same thing forever._

</div>

---

## 💡 What It Covers

Every repository on this account whose work others install, run, call or deploy releases it this
way. That covers a package, a GitHub Action, a command-line tool, an application and a service.

A release is one version of the code on `Release`, named by a signed tag. It is published as a
GitHub release, with its notes and everything built from it. This standard sets the version number,
the tag, the notes, what a release ships, deprecation and rollback. How a change reaches `Release`
is set in [Branching Strategy & Workflow](Branching-Strategy-&-Workflow.md), and how it is built
and deployed in [Continuous Integration & Delivery](Continuous-Integration-&-Delivery.md).

A person decides what is released and when, by merging a promotion or a hotfix. The workflows do the
rest: they count the version, write the notes, sign the tag and publish.

---

## 🔢 Version Numbers

Anything others depend on follows [Semantic Versioning 2.0.0](https://semver.org/spec/v2.0.0.html)
(SemVer): a library, a package, a GitHub Action, a command-line tool or an API. Its version is
`MAJOR.MINOR.PATCH`, and its README says it follows SemVer, so users know what each number promises.

- **Declare the public API** in the code or the documentation: the functions, commands, options,
  inputs, outputs, file formats and settings others rely on. What it leaves out may change in any
  release.
- **A change is breaking when a user must change to keep working.** Removing or renaming part of
  the public API breaks it, and so does changing what it accepts, returns or does by default. A
  check that finds more, from a newer tool or a longer default list, is a MINOR all the same, since
  each user meets the new findings on the pull request that moves its pin, before it merges.
- **Each number only grows**, compared as a number, so `1.10.0` follows `1.9.0`. A version is never
  reused.
- **Every build records its version and commit**, so a downloaded file or a running service can say
  what it is.

The changes since the previous release set the next version, and their
[Conventional Commits](Conventional-Commits.md) say which is which:

| Change since the previous release                                                        | Bump       | Example                                         |
| :--------------------------------------------------------------------------------------- | :--------- | :---------------------------------------------- |
| A breaking change: `!` after the type or scope, or a `BREAKING CHANGE:` footer, any type | MAJOR      | `feat(api)!: ✨ require a token on every route` |
| A feature (`feat`), or anything in the public API marked deprecated                      | MINOR      | `feat(search): ✨ add date filters`             |
| Any other change to what ships, such as `fix`, `perf` or `refactor`                      | PATCH      | `fix(auth): 🐛 refresh expired tokens`          |
| Nothing that ships, such as `docs`, `test` or `ci` alone                                 | No release | `ci(build): ⚙️ cache the toolchain`             |

A dependency update counts as what it changes for your users: a fix is a PATCH, a feature a MINOR
and a break a MAJOR. A `docs` or `ci` change to a file that ships, such as a reusable workflow or a
script it runs, is a PATCH at least.

### The Count

The version is counted, never chosen. Each pull request carries its bump as a `semver:` label, which
a workflow sets from its title and from what its files ship, as
[Repository Labels](../references/Repository-Labels.md#semantic-versioning) describes. The count
starts at the last full release and takes the pull requests merged since, in the order they merged:

- **Each PATCH and each MINOR moves its number by one**, and a MINOR takes PATCH back to `0`. So two
  features and then three fixes take `1.4.0` to `1.6.3`.
- **The first MAJOR makes it the next `X.0.0`**, once for all the release holds.
- **Each pull request counts once**, whichever branch it merged into first. A commit no pull request
  merged counts by its own title and files.
- **Promotions, back-merges and the first commit count for nothing**, since the changes they carry
  have labels of their own.

So a version can skip numbers no release had. That is as it should be: the number says how much
changed, not how often a release went out.

To change a version, correct the label that is wrong, before the release. A label the repository's
administrator sets by hand wins over the workflow's.

### What Counts As Shipped

Everything a pull request changes counts, unless the repository says it ships nothing. Each
repository says so once, in `.github/versioning.yml`:

| Key             | Lists                                                                                          |
| :-------------- | :--------------------------------------------------------------------------------------------- |
| `not-shipped`   | The files that only support the work, such as tests, or documentation where that is no product |
| `offers`        | The files others rely on by name: one added is a feature, and one removed or renamed a break   |
| `version-files` | The files that hold the version itself, so that changing only the version counts for nothing   |
| `start-from`    | The version to count from, where the last tag follows another scheme                           |

A folder nobody listed is released, never missed. A repository that ships documentation leaves
`docs/` off the first list.

### Initial Development

Major version zero is for initial development, and anything in it may change at any time. The labels
mean the same there as later: a feature is a MINOR and a fix a PATCH. A break is only a MINOR until
`1.0.0`, since nothing is promised yet.

**The first release holds the repository's foundation**: enough of what the project is for that
someone could use it. Whoever owns the repository decides when that is so, by opening the first
promotion into `Preview`. The count then gives its number, starting from `0.0.0` with the first pull
request. A repository that took forty pull requests to get there may well start at `0.30.2`.

Release `1.0.0` once anyone runs it in production or builds on its public API.

### Who Picks A Major

A MAJOR is a decision, `1.0.0` included, so no workflow makes one:

- **The owner sets `semver: major`** by hand. A workflow may only suggest it, where a change removes
  or renames something users rely on.
- **From `1.0.0` on, such a change cannot merge** until it breaks nothing, its description says why
  it breaks nobody, or the owner sets the label.
- **The owner approves it once more** before the first candidate of a MAJOR is tagged, in the
  `major-release` environment. A repository whose plan has no required reviewers has that tag signed
  by the owner instead.

Prefer the change that breaks nothing, such as a new option beside the old one. A MAJOR should be
rare.

### Pre-Releases

Each promotion into `Preview` publishes a candidate, as a pre-release on GitHub. Its tag carries the
version it would be released as, and a count: `1.4.0-rc.1`, then `1.4.0-rc.2`. It sorts before
`1.4.0` and promises no compatibility.

- **A candidate's number is taken.** Where more changes join, the count moves on, and the next
  candidate is one of the higher version, such as `1.5.0-rc.1`. It never goes below an earlier
  one's.
- **A later candidate replaces one that waits.** The earlier one stays published, is never released
  in full, and its notes name the one that took its place.
- **A release ships its candidate**, the code and the files alike.
- **A candidate can be passed over.** Closing its release issue skips the full release, as
  [The Release Issue](#the-release-issue) sets out.

From `1.0.0` on, a candidate for a MINOR or MAJOR of anything others depend on soaks for seven days
where real users run it, with no new problem, before its release. A problem means a fix and a new
candidate, which starts the time again. The owner may waive the wait for a candidate that is
thoroughly tested, with a line in the promotion's description that starts with `Soak waived:` and
gives the reason. A count of candidates says nothing about readiness; a real run over a stated time
does.

### Calendar Versions

An application or service that nothing depends on by version may use Calendar Versioning (CalVer)
instead. Its version is `YYYY.M.MICRO`: the year and month of the release, then a count that starts
at `0` each month, such as `2026.12.0`, then `2026.12.1`. Leave the month unpadded, so the version
stays valid SemVer and sorts like one.

CalVer says nothing about breaking changes, so anything with a public API stays on SemVer. The API a
service offers keeps its own version, as [API Design &
Versioning](../technical/API-Design-&-Versioning.md) sets out. A repository chooses its scheme at
its first release and keeps it. The shared workflows count SemVer alone, so a repository on CalVer
tags and publishes its releases by hand.

---

## 📌 Tags

Each release is one annotated, signed tag, named `v` and the version: `v1.4.0`. The `v` belongs to
the tag's name; the version is `1.4.0`, which is what manifests and registries carry.

- **Annotated and signed.** The release workflow signs it with the account's
  [release key](../operations/Security-&-Secrets.md#the-release-key), and publishes nothing until
  GitHub shows the tag as Verified. Annotated tags are Git's tags for releases, and `git describe`
  skips lightweight ones by default.
- **On the commit the merge left.** That is the merge commit of a promotion, or the squash commit of
  a hotfix. A candidate's tag goes on `Preview`, and a full release's on `Release`.
- **After the checks and the build.** A build that fails then leaves no tag, and uses up no version.
- **Nothing but the version.** No branch name, date or commit hash goes in a tag: the release
  records them.
- **The build writes the version in.** The release workflow counts the version first and hands it to
  the repository's build, such as `1.4.0`, for a candidate too: its files ship as the release's, so
  they never say `-rc.N`. No pull request has to set it. Where a file in the repository must hold
  the version, list it under `version-files`.
- **Protected.** A tag ruleset on `v*.*.*` blocks updating and deleting every version tag
  ([Branch Protection](../operations/Branch-Protection.md)). Only a repository admin may bypass it:
  to delete a tag that never had a release, or a release published by mistake with its tag, and
  release that version again
  ([Branch Protection](../operations/Branch-Protection.md#the-release-tags-ruleset)).

### Signing A Tag By Hand

A person signs the tag where the workflow cannot: in a repository that holds no release key, such as
one whose releases other machines install and run, and for a MAJOR no reviewer can be asked about.
The release run stops there and says which commit to tag. Sign it, push that one tag, then run the
job again: it verifies the tag and carries on. Never push with `--tags`, which pushes every tag in
your clone:

```bash
git switch Release
git pull --ff-only
git tag -s v<version> -m "Release <version>"
git push origin tag v<version>
```

`git tag -v v<version>` checks the signature. For a candidate, switch to `Preview` instead, and give
the tag its `-rc.N`.

> [!CAUTION]
> A released version's tag never moves, and is never deleted or reused. Git never changes a tag
> someone has already fetched, so two people would hold different code under one version. A wrong
> release is answered with the next version. A tag on the wrong commit that never had a release is
> the exception: delete it through the ruleset's bypass, and tag that version again on the right
> one.

A repository that publishes a GitHub Action may also keep a major tag, such as `v2`, tied to no
release. It moves to each release in its line, as GitHub's guide for actions describes. Move it with
`git tag -f -s v2 -m "Move v2 to v<version>"` on the release's commit, then push it alone with
`git push --force origin tag v2`. It is the only tag that moves, and `v*.*.*` leaves it free.

---

## 📝 Release Notes & Changelog

Every release has notes, written for the people who install it: what changed for them, never a dump
of the commit log.

The notes are drawn from the pull requests merged since the previous release. Each topic pull
request is squash-merged, so its title becomes one Conventional Commit, and the line a reader sees:
write it for them, as [Pull Requests & Code Reviews](Pull-Requests-&-Code-Reviews.md) sets out.
Promotions land by merge commit, so every one of those commits reaches `Release` between two tags.

The changes are grouped by kind, most urgent first:

1. **What the reader must act on:** **major changes**, each with the steps to move, then
   **security fixes**, each linked to its security advisory
   ([Security & Secrets](../operations/Security-&-Secrets.md)), then **deprecations**, each with its
   replacement and the MAJOR that removes it.
2. **What changed for them:** **accessibility** fixes, then **features**, **fixes**,
   **performance** and **reverts**.
3. **What supports the work:** **documentation**, then **dependency updates**, then
   **maintenance** (`build` and `chore`), then anything else a user can see.

An empty group is left out, and so are changes no user can see: tests, CI, formatting and
refactoring. So are promotions, whose pull requests are listed already.

The release workflow writes the notes, in the form GitHub gives its own: each change with its author
and its pull request, sorted by label into the groups `.github/release.yml` lists
([Repository Labels](../references/Repository-Labels.md)). It lists every change since the last full
release, since GitHub's own would start at the last candidate, and leave out what that one held.

So the pull request is where the notes are written. A change its users must act on says in its
description what they do. The owner may add a summary on top, in the draft or later: what changed
for the reader, whether to upgrade, and anything they must do.

The releases page is the changelog: one entry for every version, each with its date. A repository
whose package is installed from a registry may also keep `CHANGELOG.md`, generated from the same
commits in the [Keep a Changelog](https://keepachangelog.com/en/1.1.0/) form. A release page stays
on GitHub, while the file goes wherever the code goes. Notes stay open to correction: when one
missed a breaking change, add it.

---

## 🚀 Cutting A Release

Release often, in small batches: the fewer changes a release carries, the cheaper it is to roll
back.

1. **Take the offer.** Once enough waits on `Development`, [the release issue](#the-release-issue)
   links a promotion into `Preview`, with its title and description filled in. A note on the pull
   request gives the version it leads to, and each change with what it counts as.
2. **Promote** `Development` into `Preview`. The merge publishes the candidate, with nothing left to
   do by hand. Where the repository deploys, the candidate is deployed there too.
3. **Validate** the candidate on `Preview`, as
   [Validate The Candidate](Continuous-Integration-&-Delivery.md#validate-the-candidate) sets out.
4. **Promote** `Preview` into `Release` by pull request, with the checklist below in its
   description. Its check passes only where the latest commit on `Preview` is a published candidate
   that holds every hotfix, so the merge leaves exactly what was tried.
5. **Watch** the release where it runs, ready to roll it back.

Each merge starts one release run, and the runs wait in line, since each version is counted from the
tags before it. A run works in this order:

1. **Count** the version and open a draft release with the notes.
2. **Build**, for a candidate or a hotfix: the repository's own job adds its files, SBOMs and
   attestations to the draft. A full release takes its candidate's files instead, never a second
   build.
3. **Wait** until every workflow the merge started has passed.
4. **Sign the tag**, push it, and confirm that GitHub shows it as Verified.
5. **Publish** the draft: a candidate as a pre-release, and a full release as the latest one.
6. **Deploy** a full release, where the repository has something to deploy.
7. **Announce** a full release in Discussions, where that is on, and clear the status label of each
   issue it ships. A candidate is announced nowhere: it is there to be tried.

A step that fails stops the run before anything later happens. Run the job again once its cause is
gone, and it carries on where it stopped.

The following shows who does what in a release, from the offer to the deploy:

```mermaid
sequenceDiagram
    accTitle: Who does what in a release
    accDescr: The release issue offers a promotion, and the owner merges Development into Preview. The release run counts the version, builds the candidate, signs its tag and publishes a pre-release, and the issue then offers the next step. Once the candidate is validated on Preview, the owner merges Preview into Release. The release run gives the full release its candidate's files, signs the tag, publishes and deploys, and closes the issue.
    actor Owner
    participant GitHub
    participant Run as Release run
    GitHub->>Owner: The release issue offers a promotion
    Owner->>GitHub: Promote Development into Preview
    GitHub->>Run: Merge on Preview
    Run->>Run: Count, draft, build and wait for the checks
    Run->>GitHub: Signed tag and pre-release
    GitHub->>Owner: The issue offers the full release
    Owner->>Owner: Validate the candidate on Preview
    Owner->>GitHub: Promote Preview into Release
    GitHub->>Run: Merge on Release
    Run->>Run: Count, and take the candidate's files
    Run->>GitHub: Signed tag and full release
    Run->>Run: Deploy the same files to production
    Run->>GitHub: Close the release issue
```

The checklist, to copy into the promotion pull request:

- [ ] Every check is green on `Preview`, and the candidate works where it will run.
- [ ] The version in the note matches the changes since the previous release.
- [ ] Every breaking change and deprecation says what its users do about it.
- [ ] The previous release can be deployed again, and works with any data this one changes.
- [ ] Someone who can roll back will watch the release after it ships.

### The Release Issue

One issue follows each release from the first promotion to the last. It names the next step, with a
link that opens the pull request filled in, and a workflow keeps it up to date and closes it once
the release is out. Nobody has to remember that a release waits, and nothing is merged for them:

- **It offers a promotion on Mondays**, once five changes that ship wait, or one has waited four
  weeks. A security fix is offered at once.
- **It offers nothing before the first promotion** into `Preview` was opened, which is the owner's
  decision alone.
- **It names what holds a release up**: a hotfix not merged back, or a run that failed.
- **Closing it by hand sets the step aside**, with no reason needed. While a candidate waits, that
  skips its full release: it stays a pre-release, and its changes go into the next candidate.
  Reopening the issue undoes that. Only an administrator's close counts.

### Hotfixes

A hotfix follows [Hotfixes](Branching-Strategy-&-Workflow.md#-hotfixes) in Branching Strategy &
Workflow. Merging it into `Release` publishes it, like a promotion, as the next free PATCH: with
`v1.0.0` and `v1.0.1-rc.1` released, the hotfix is `v1.0.2`. It has no candidate, so CI builds its
files once, for the hotfix itself.

A candidate that lacks the hotfix can no longer be released. Once the hotfix is merged back into
`Development`, the release issue offers the promotion that takes its place.

### When A Release Fails

A run that fails before the tag has published nothing and used up no version. Run it again where the
cause has passed. Where the code itself is at fault, fix it: a candidate's fix goes through
`Development` and a new promotion, and a release's is a hotfix, which then carries what the failed
release held.

### The Draft A Build Fills

A build adds its files to the draft the release run opened, with `gh release upload`, and
`--clobber`, so a run started again replaces them. It never makes a draft of its own, since the
release run publishes only the one it opened.

---

## 📦 What A Release Ships

A published release carries:

- **The signed tag and the notes**, with the source archives GitHub adds to every release.
- **The assets**, built once by CI and named with their version: the candidate `Preview` validated,
  or a hotfix's build. A repository that builds nothing ships its source alone.
- **A checksum for each asset.** GitHub computes every asset's SHA-256 digest at upload and shows
  it beside the asset. An asset also offered for download elsewhere ships with a checksums file,
  such as `SHA256SUMS`.
- **A software bill of materials (SBOM)** for each compiled asset and container image, listing each
  component in it, in SPDX or CycloneDX.
- **Artifact attestations** in a public repository: signed provenance of each asset and SBOM,
  checked with `gh attestation verify`.
- **The license**, where the repository has one. GitHub's source archives hold it, and every
  archive you build includes it.

Keep release immutability off in every repository
([Repository Settings](../operations/Repository-Settings.md)). It would lock each published
release's tag and assets, but GitHub never lets an immutable release's tag name be used again, even
once the release and its tag are deleted, so a release published by mistake would keep its version
for good. The tag ruleset keeps every version tag in place instead, and the artifact attestations
above prove where each asset came from.

> [!IMPORTANT]
> Build every release as a draft, attach every asset, and only then publish it, so nobody downloads
> a release that is still missing a file.

The README says how to verify a release's assets with `gh attestation verify`.

A package goes to its registry from CI, as part of the same release. Publish by trusted publishing
wherever the registry offers it, as [Security & Secrets](../operations/Security-&-Secrets.md) sets
out. A publish that fails fails the release, and never passes quietly.

---

## 🛟 Support

Only the newest release gets fixes. No older release line is supported, since
[Branching Strategy & Workflow](Branching-Strategy-&-Workflow.md) gives none a branch: a hotfix is
cut only from `Release`. A fix ships as the next PATCH or MINOR, and a new MAJOR ends fixes for the
one before. A user moves forward to get a fix, which is why every break is a MAJOR and every
deprecation gives notice.

---

## ⏳ Deprecation

Nothing in a public API disappears without warning. To retire part of it:

1. **Ship the replacement first**, or in the same release.
2. **Mark the old part deprecated in a MINOR release**, as SemVer requires: its pull request takes
   the `type: deprecation` label. The notes and the documentation name its replacement and the MAJOR
   that removes it. Where the language or tool allows, using it shows a warning: a reusable
   workflow's input starts its description with `Deprecated:` and warns any caller that sets it.
3. **Keep both for at least one MINOR release and 90 days**, whichever is longer, and longer for
   anything widely used, so users move in their own time.
4. **Remove it only in a MAJOR release**, listed under breaking changes with the steps to move.

A repository on CalVer has no MAJOR to wait for: its README states a notice period, and removal
waits for it. How an API tells its callers about a deprecation is set in
[API Design & Versioning](../technical/API-Design-&-Versioning.md).

---

## 🧯 Rolling Back

**Roll back first, and find the cause second.** When a release breaks something, or seems to,
deploy the previous release again, from its own assets rather than a rebuild, then investigate. A
hurried fix on top of a broken release takes you further from a state you know works.

Roll forward with a [hotfix](#hotfixes) only when going back would do more harm, such as when the
release changed data the previous version cannot read. A package others install has no deploy to
undo: its way back is the next version, with the broken one marked.

Every release keeps its way back:

- **The previous release stays deployable.** Never delete a release, a package version or an image
  you may need to go back to.
- **A data change ships in steps**, each of which the release before it can run with, as
  [Database Changes & Migrations](Database-Changes-&-Migrations.md) sets out.
- **Rollbacks are rehearsed.** If none has happened for a while, roll back a healthy release on
  purpose, and fix what gets in the way.

Then:

1. **Fix the cause**: revert the pull request that caused it, or fix it, and release the next
   version.
2. **Mark the broken version**: start its title and notes with `Do not use`, the reason and the
   version that fixes it, and check that the latest release is the fix. Where it has a discussion in
   Announcements, start that title and text the same way, since nothing edits the post for you.
   Never delete or re-tag the release. Yank or deprecate it in its package registry, so installers
   skip it or warn about it. A `CHANGELOG.md` marks it `[YANKED]`, and the README or the releases
   page lists it as a known bad release.
3. **Undo a misnumbered break.** When a MINOR or PATCH broke something, release a version that
   restores compatibility once you see it, and save the break for the next MAJOR.

An outage a release causes is an incident:
[Incident Response & Postmortems](../operations/Incident-Response-&-Postmortems.md) sets out who
leads it, who is told and how it is reviewed.

---

## 🔗 See Also

- [Branching Strategy & Workflow](Branching-Strategy-&-Workflow.md): the branches, and how a change
  is promoted to `Release`.
- [Conventional Commits](Conventional-Commits.md): the commit types a version and its notes are
  read from.
- [Pull Requests & Code Reviews](Pull-Requests-&-Code-Reviews.md): the titles that become the
  notes.
- [Continuous Integration & Delivery](Continuous-Integration-&-Delivery.md): the pipeline that
  builds, attests and deploys a release.
- [Database Changes & Migrations](Database-Changes-&-Migrations.md): how a data change ships in
  steps, and how it rolls back.
- [Incident Response & Postmortems](../operations/Incident-Response-&-Postmortems.md): what happens
  when a release causes an incident.
- [API Design & Versioning](../technical/API-Design-&-Versioning.md): an API's own versions, and how
  it signals a deprecation.
- [Dependency Management](../operations/Dependency-Management.md): how this account chooses and
  updates the versions it depends on.
- [Branch Protection](../operations/Branch-Protection.md): the rulesets that guard `Release` and the
  version tags.
- [Repository Settings](../operations/Repository-Settings.md): where release immutability is kept
  off.

---

<div align="center">

**Number it, sign it, ship it, and keep the way back open.**

[↑ Back to Top](#top)

<br />

Built with ❤️ by [@tannergolden](https://github.com/tannergolden).

</div>
