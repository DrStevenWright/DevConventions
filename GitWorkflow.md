# Git workflow

These rules apply to every repo that follows DevConventions. A repo adds its own rules, such as its scopes, in its own workflow file, which says that it follows this one (see [`README.md`](README.md)).

All names follow [Conventional Commits](https://www.conventionalcommits.org/).

## Types

| Type | Use for |
|---|---|
| `feat` | New behaviour or API for users of the framework or project |
| `fix` | A bug fix |
| `refactor` | A code change that adds no feature and fixes no bug (renames, moves, removing unused code) |
| `docs` | Documentation only, including CLAUDE.md files |
| `test` | Adding or changing tests only |
| `chore` | Upkeep with no change for users: tooling, config, dependency and submodule updates |
| `ci` | CI configuration |
| `perf` | A change made for performance |
| `build` | Build system changes (`.Build.cs`, `.Target.cs`, `.uplugin` dependencies) |

Pick the type from what the change means for users, not from which files it touches.

## Scopes

A scope is optional. Use one when the change sits in one area. Each repo lists its scopes in its own workflow file.

Leave the scope out for changes that span layers. When you add a plugin, add its scope to the repo's list.

## Branches

- Name branches `<type>/<short-kebab-description>`, using the same types as commits (see [Types](#types)):

  | Prefix | Example |
  |---|---|
  | `feat/` | `feat/hand-tracking-gestures` |
  | `fix/` | `fix/openxr-runtime-fallback` |
  | `refactor/` | `refactor/core-classes-and-logging` |
  | `docs/` | `docs/git-workflow` |
  | `test/` | `test/log-macros` |
  | `chore/` | `chore/update-submodule` |
  | `ci/` | `ci/build-on-pr` |
  | `perf/` | `perf/hand-mesh-tick` |
  | `build/` | `build/android-arm64-config` |

  Use the type of the PR's main change. If a branch mixes several, pick the one the PR title will use.
- Don't use the Git Flow prefixes `feature/`, `bugfix/` or `hotfix/`.
- Start a new branch from `main` for each piece of work. Don't reuse a branch after its PR has merged.
- GitHub deletes the branch when its PR merges. Delete your local copy too.

## Commits

- Write the subject as `<type>(<scope>): <imperative summary>`: `feat(core): add U<Prefix>GameInstance`, `fix: fall back when the Meta OpenXR runtime is missing`.
- Commits on a branch don't reach `main` (see [Merging](#merging)), so they can be as small as you like. Their subjects should still follow the format, because they show in the PR.
- **No AI attribution.** Leave `Co-Authored-By` lines for AI assistants out of commit messages, and leave "Generated with" lines out of PR descriptions.

### Breaking changes

While a project's major version is 0, don't mark anything as breaking: no `!` after the type and no `BREAKING CHANGE:` footer. Any 0.x change may break dependent projects. Instead, list what they must change in the PR description. The repo's own workflow file says where its version lives.

Start marking breaking changes once the version reaches 1.0.

## Pull requests

- **Title:** same format as a commit subject. With squash merges, the title becomes the commit subject on `main`, so it's the name that matters most.
- **Description:** it becomes the body of the commit on `main`, so keep it short and easy to scan. Include:
  - **Overview first:** a short bullet list of what was added, fixed or optimised, one line each. Leave out comment changes. Leave out `.md` changes too, unless the PR is docs-only, and then give only the general flavour of what changed;
  - **Details last:** after the list, add implementation detail only where it is the point of the PR (a refactor, say), or where a reviewer would otherwise be surprised;
  - **Host project updates:** for a repo that other projects include as a submodule, what those projects must change (renamed classes, config paths, macro signatures). Leave the section out if there is nothing to change;
  - **Testing:** what you built and ran (build, the repo's checks, automation tests, PIE, device), and what you didn't test.
- Open each PR against its own repo's `main`.

## Merging

- **Squash merge only.** Repos are set up on GitHub to allow only squash merges, using the PR title and description as the commit message, and to delete the head branch after merging. The one exception is merging an upstream release line into a fork, which needs a merge commit to keep the ancestry; the repo that holds the fork says so in its own rules.
- One PR becomes one commit on `main`. Branch commits disappear when the branch is deleted.

## Changing a submodule from its host

1. In the submodule, check out a new branch from `origin/main`. A submodule is often on a detached HEAD.
2. Commit there and open a PR against the submodule's `main`.
3. **After that PR merges,** update the submodule in the host to the squash commit on the submodule's `main`, on its own branch and PR. Never point a host commit at a submodule's branch commit: it disappears once the branch is deleted, and the host's pointer would then refer to a commit nobody can fetch.
4. Host changes that depend on the submodule change, such as config that uses a new class, go in the same host PR as the pointer update.
