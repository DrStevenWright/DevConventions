# Git workflow

These apply to every repo that follows DevConventions. A repo adds its own rules, such as its scopes, in its own workflow file, which says that it follows this one (see [`README.md`](README.md)).

All names follow [Conventional Commits](https://www.conventionalcommits.org/).

## Types

| Type | Use for |
|---|---|
| `feat` | New behaviour or API for users |
| `fix` | A bug fix |
| `refactor` | A change that adds no feature and fixes no bug (renames, moves, removing unused code) |
| `docs` | Documentation only, including `ProjectRules/`, `AGENTS.md` files and `AgentDocs/` |
| `test` | Adding or changing tests only |
| `chore` | Upkeep with no change for users: tooling, config, dependency and submodule updates |
| `ci` | CI configuration |
| `perf` | A change made for performance |
| `build` | Build system changes (`.Build.cs`, `.Target.cs`, `.uplugin` dependencies) |

Pick the type from what the change means for users, not which files it touches.

## Scopes

Optional: use one when the change sits in one area, and leave it out when it spans areas. Each repo lists its scopes in its own workflow file; a new plugin adds its scope there.

## Branches

- Name branches `<type>/<short-kebab-description>` with the commit types, such as `feat/hand-tracking-gestures` or `chore/update-submodule`. A branch that mixes types uses the one its PR title will use.
- No Git Flow prefixes (`feature/`, `bugfix/`, `hotfix/`).
- Start each piece of work on a new branch from `main`; never reuse a branch after its PR has merged.
- GitHub deletes a branch when its PR merges; delete your local copy too.

## Commits

- Subject: `<type>(<scope>): <imperative summary>`, e.g. `feat(core): add U<Prefix>GameInstance`, `fix: fall back when the Meta OpenXR runtime is missing`.
- Branch commits don't reach `main` (see [Merging](#merging)), so they can be as small as you like, but their subjects still follow the format because they show in the PR.
- **Before committing, check whether the diff makes any line in an `AGENTS.md`, `AgentDocs/` or `ProjectRules/` file wrong,** or creates a rule that belongs there. Usually neither is true, and nothing needs to change. When you add or change a rule, check that no parent file, linked file or convention says otherwise.
- **No AI attribution:** no `Co-Authored-By` lines for AI assistants in commits, and no "Generated with" lines in PR descriptions.

### Breaking changes

While a project's major version is 0, mark nothing as breaking (no `!`, no `BREAKING CHANGE:` footer): any 0.x change may break dependent projects, and the PR doesn't list what they must change. The repo's own workflow file says where its version lives. Start marking breaking changes at 1.0.

## Pull requests

- **Title:** the commit subject format. With squash merges it becomes the commit subject on `main`.
- **Description:** it becomes the commit body on `main`, so keep it short and scannable, in these sections, each under its own `##` heading:
  - **Summary:** what the PR does, in a few short, plain sentences. Use a bullet list only when it can't be said that briefly. Leave out comment and `.md` changes (a docs-only PR gives only the general flavour).
  - **Details:** what was added, fixed or optimised, one bullet each, with implementation detail only where it is the point of the PR (a refactor, say) or would otherwise surprise a reviewer.
    - A submodule update is one line linking the submodule's latest merged PR. Describe what it brings only when this PR's own changes rely on it.
  - **Host project updates:** for a released repo (version 1.0.0 or later) that other projects include as a submodule, what they must change (renamed classes, config paths, macro signatures). Omit it before 1.0.0, or if there is nothing to change.
  - **Testing:** what you built and ran (build, the repo's checks, automation tests, PIE, device), and what you didn't test.
- Open each PR against its own repo's `main`.

## Merging

- **Squash merge only.** Repos allow only squash merges on GitHub, using the PR title and description as the commit message, and delete the head branch after merging. One PR becomes one commit on `main`.
- The one exception is merging an upstream release line into a fork, which needs a merge commit to keep the ancestry; the repo holding the fork says so in its own rules.

## Changing a submodule from its host

1. In the submodule, check out a new branch from `origin/main` (a submodule is often on a detached HEAD).
2. Commit there and open a PR against the submodule's `main`.
3. **After that PR merges,** point the host's submodule at the squash commit on the submodule's `main`, on its own branch and PR. Never point a host at a submodule branch commit: it disappears with the branch, leaving a pointer nobody can fetch.
4. Host changes that depend on the submodule change, such as config using a new class, go in the same host PR as the pointer update.
