# Release specification for kinesium

**Change -> develop -> release commit -> release pull request -> approval -> checks and review -> main -> tag and publication**

This specification holds for every project of the organisation. It names no tool and no way of working. A project declares its own values in section 7.

## 1. Roles
- A **contributor** writes changes. A **reviewer** judges a release. A contributor and a reviewer can each be a person or an AI agent.
- A **maintainer** is a person who decides on the releases of a project. An agent is never a maintainer.

## 2. Branches
- `develop` holds the daily work and is the default branch. A change merges there by pull request when the project's CI passes.
- `main` holds only what was released. A change reaches it only through a release pull request.

## 3. Release
- A release is one commit, the **release commit**, with one number. It holds all changes since the release before it.
- The number is `major.minor.patch`. Repairs and small improvements raise the patch, and a new feature raises the minor. A maintainer decides on a new major.
- The number is set on `develop`. The branch `release/<number>` starts at that commit and never moves, so work on `develop` continues.

## 4. Proposal and approval
- A **release pull request** goes from `release/<number>` to `main`. It is the proposal: it lists the changes and says why they are released now. Anyone with write access can open one.
- A maintainer approves the proposal, and the pull request says who did. Nothing is released without this approval, and no timer or merge starts a release.
- One approval is enough for the whole release when both results below are good.

## 5. Checks and review
- After the approval, the release commit gets two results: `release/checks` and `release/review`. Each is good or bad.
- **Checks** are the full checks that the project declares, on each platform that it ships for. The run writes the result itself.
- **Review** covers all changes since the last release as a whole. The reviewer did not write them. A fault that harms users, their data or a declared rule of the project is bad. A smaller fault becomes an issue and does not stop the release.
- A result belongs to one commit. Another commit needs new checks in full, and a review of what is new in it.
- GitHub blocks the merge into `main` until both results are good. This also holds for administrators.

## 6. Publication
- The merge into `main` starts the publication. Nothing else does, and a tag made by hand has no effect.
- The pipeline proves that `main` has the same files as the release commit. It then makes the tag `v<number>`, builds the files from it and publishes them together.
- A published release never changes. A fault in it is repaired by a new release.

**When a result is bad:** the release pull request is closed. The repair goes to `develop`, and a new release pull request starts again at section 4. A number that was not published can be used again.

**When a repair is urgent:** the release branch can start from `main` with the repair alone, and the repair also goes to `develop`. If the checks or the review cannot run in time, a maintainer sets the results by hand, with the word "urgent" and the reason. The next review starts with that change.

## 7. What each project declares
On one page in its repository: its maintainers, where its number stands, the command and the platforms of its full checks, the files that it publishes, and its own rules for the review.
