# Getting Started

I recommend cloning the `gitcode-main` branch, and installing the git hooks at the same time:
```shell
git clone -b gitcode-main git@github.com:CJPLUK/cangjie_sdk.git
cd cangjie_sdk
chmod +x .githooks/* # probably not necessary
cp .githooks/* .git/hooks/
git checkout gitcode-main
```
This will run the post-checkout hook which initialises/updates the submodules as well as adding extra remotes `cjpluk-ssh` and `gitcode` to relevant submodules. The hook is also useful for saving time, network and memory when adding worktrees (personal recommendation to insulate from gitcode outages).

Build instructions in README. Including the low effort option of starting [opencode](https://opencode.ai/) inside a docker container which you can ask to build for you (or other project questions).

When working on a feature/project, create a new branch for this. Do not push to `gitcode-main`. See "feature branch" section below. And to rebase your component changes see section "Rebasing changes to components onto newer gitcode/main".

> [!CAUTION]
> When switching branches after having already executed a build, third party dependencies may be lingering around and now be out of sync.
> This is an issue which may go away over time, but
> this is why I suggest creating fresh worktrees when starting new projects or rebasing onto the upstream project (i.e. `gitcode-main` branch).

> [!WARNING]
> The `gitcode-main` branch will not build out of the box on an up-to-date MacOS (because the upstream project does not).
> Ask around team for patches.
>
> Solutions to this problem are being considered.

# Branches Overview

## `gitcode-main` branch
The intention of this branch is to stay up to date with the `main` branches of the components from gitcode (compiler, runtime,...). The submodules on the HEAD of this branch should be referencing recent compatible tags from each component `main` branch from gitcode (and 'third_party' dependencies).
There is a cronjob that keeps this up to date in early morning, and lunch time, on every weekday. At the same time, the `main` branches of the forks of the components in this github org are updated from the `main` branches of the corresponding gitcode repos.

## `framework` branch
This is the branch to work on features of the framework itself, instead of tracking versions of the submodules, including:
- build scripts (with third_party management)
- containerised configs (build/agent/...)
- AI agent configs
- quality-of-life githooks to reduce reliance on network access to gitcode
- testing (TBC)

This branch will be periodically merged into `gitcode-main` with changes that are orthogonal to the cronjob commits that `gitcode-main` receives independently.

> [!CAUTION]
> Do not update component submodules in this branch as this will hinder future merges into `gitcode-main`.
> If this is necessary, instead merge `gitcode-main` into `framework`.

## Feature branches
If adding a new branch to the main shared repo (CJPLUK/cangjie_sdk instead of fork), try keeping to the naming convention:
```
<date-or-tag-where-branched-off-gitcode/main>_<feature-name>
```
e.g.
```
v1.2.0-alpha.12_effectful-types
```

In each component that you intend to change (compiler/runtime/stdx), make sure to add a branch of the same name in that submodule.

If following the recommended "getting started instructions", this could look something like this:

```
branchname=v1.2.0-alpha.12_effectful-types
# in gitcode-main checkout
git worktree add ../effectful-types -b $branchname
cd ../effectful-types
git -C cangjie_compiler switch -c $branchname
```

# Rebasing feature branch changes to components onto newer gitcode/main

Assuming you only make commits in the submodules:
- cangjie_compiler
- cangjie_runtime
- cangjie_stdx

... and used the git hooks provided (or have each of those three checked out on a branch instead of detached HEAD), you can do the following do rebase your changes onto a more updated revision of the upstream repos:
```
git fetch origin
git switch -c <new-rebase-name> origin/gitcode-main
git submodule update --rebase cangjie_compiler cangjie_runtime cangjie_stdx
git submodule update cangjie_tools third_party/ # Just switch those submodules to be in line with gitcode-main
git add cangjie_compiler cangjie_runtime cangjie_stdx
git commit -m "Rebase component changes onto <revision/tag/date>"
```
For the choice of `<new-rebase-name>` you could follow the naming convention mentioned in section "feature branch". The commit messages on `gitcode-main` should contain the tags of the revisions used in the main submodules.
You may also consider renaming the branches in the submodules to match.