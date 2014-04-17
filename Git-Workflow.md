Our Git workflow is loosely based on [git-flow](http://nvie.com/posts/a-successful-git-branching-model), though it deviates in small and important ways. It is highly advised you read Vincent Driessen's [excellent post](http://nvie.com/posts/a-successful-git-branching-model) first, and then come back here to see how we implement it.

## The rule above all else

The `master` branch is **always** deployable. *Always.*

A deployable `master` is important on many fronts. First, it enables anyone new to a project to pull and build immediately without errors. Nothing is so annoying as not being able to build a strange project.

Second, `master` shows the current state of production and/or the shipped product. If hot-fixes need to be made, it is clear where to branch from.

Lastly, a deployable `master` is a safety net. If master is always deployable, then we can deploy without worry. Worry causes stress, and stress causes indigestion. Nobody needs that.

## `develop` is edgy

The `develop` branch should be the main branch of ongoing development. Feature branches are created from and merged back into `develop`, and `develop` represents the bleeding edge of our product.

## Features are where we live

Most-all work should be done in feature branches. When implementing a new feature, branch from `develop` and hack out the feature.

All conflict resolution should happen in your feature branch. If you branched to make a small change/fix and **you have not pushed the branch to the remote**, rebase `develop` into your feature branch, and then merge your feature branch into `develop`. Push and feel free to delete your local feature branch.

If you have pushed your branch to the remote, then merge `develop` into your branch (resolving conflicts), and then merge your branch into `develop`. Push and feel free to delete both the local and remote feature branch.

## We live to ship

Once `develop` is ready for a release, do a merge into `master` (`git checkout master; git merge --no-ff develop`). Notice that `--no-ff` flag? That makes sure the merge won't be a fast-forward, so it will create a fresh commit. Why do we want that? So we can tag it! Tag that commit as the new version (`git tag -a vX.X.X -m 'Version X.X.X'`). Then merge `master` back into `develop` so that `develop` has the version commit.

Speaking of versions, we use [semantic versioning](http://semver.org/). That breaks down to `MAJOR.MINOR.PATCH`. In general, `MAJOR` is a whole version number - it is used for massive changes and/or milestones. It is allowed to break backwards compatibility. `MINOR` is used for new features. It should not break any backwards compatibility. `PATCH` is for small changes and fixes, and should not break any backwards compatibility. We should be in a pre-release (`0.x.x`) until we launch.

## Fix it like it's hot

We never ship mistakes.

...but when we do, it's best to fix them fast. Since `develop` may include unfinished features, hot-fixes should be branched from the current release - which is `master` (because `master` is always deployable!).

To make a hot-fix, branch off of `master`, make the fix, then do a **non-fast-forward** merge into `master`. Tag it, then merge `master` back into `develop` (because we'll want `develop` to have the fix too). Feel free to delete the hot-fix branch.

## What's in a name?

There are no hard-and-fast rules on branch naming, especially for feature branches. If a branch is a fix, it is probably best to prepend "fix-" to it. If a branch is a release, it is generally encouraged for the branch to follow this format: "release-X.X.X".

In general, branch names should be descriptive. And funny. And perhaps contain some sort of pun.

## Commit like you mean it

While we're at it, let's talk about Git commit messages. Adhering to a common format will make it much easier to peruse our logs. Here are a few good rules:

- Commit messages should be written in the present (imperative) tense: "Fix bug..." instead of "Fixed bug..." or "Fixes bug...".
- The first line (or subject line) should be a short summary of the commit (preferably 50 characters or less) with the first word capitalized.
- If the summary line needs elaboration, you can, after a blank line, write a description. The description should be in paragraph form, with proper capitalization and punctuation.
- Commit messages should wrap at 72 columns so logs in our terminals look pretty.

If you want to read some more about proper Git commit message writing, take a look at Tim Pope's [post](http://tbaggery.com/2008/04/19/a-note-about-git-commit-messages.html). If you want to enable syntax highlighting in vim to help stay within the character limits, check out how to do that in our [Git Tips](https://github.com/blkbxcg/blkbxcg/wiki/Git-Tips#colors).

## A word on rebasing

When rebasing, keep in mind that it is a **destructive** action. Meaning - be careful! Rebasing is really useful for cleaning up commit histories, but you don't want to rewrite history on anything that has been shared with someone else.

Here are a couple of rules to keep you safe when rebasing:

- Never rebase anything that has been pushed to the remote. Is the branch you're on *only* local? Then it is good to rebase. Otherwise, **no rebasing**.
- Rebase shared branches in local branches. `develop` is a shared branch. `my-awesome-feature` is a local branch. Now I'm ready to merge `my-awesome-feature` into develop - but I want to make sure any changes that have happened in `develop` are merged into my feature branch first:

```bash
git checkout my-awesome-feature
git rebase develop
git checkout develop
git merge my-awesome-feature
```