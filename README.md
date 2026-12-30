# DevConventions

Shared coding, testing and git conventions. Each repo that follows them includes this repo as a submodule and adds only the rules that are specific to it.

| File | Covers |
|---|---|
| [`UnrealCpp.md`](UnrealCpp.md) | Unreal C++: naming, files, order, formatting, comments, reflection categories, build files, logging |
| [`UnrealAssets.md`](UnrealAssets.md) | Unreal assets: naming, and when a name carries the brand prefix |
| [`UnrealTesting.md`](UnrealTesting.md) | Unreal Automation tests: where they live, what to test, simple tests and specs |
| [`GitWorkflow.md`](GitWorkflow.md) | Commits, branches, pull requests, merging, submodules |
| [`Documentation.md`](Documentation.md) | Markdown docs and `AGENTS.md` files: what goes in each, and keeping them concise and fit for a public repo |
| [`Branding.md`](Branding.md) | The brand placeholders the other files use, and the `Branding.json` that sets them |

## Adopting it in a repo

1. Add this repo as a submodule at `Conventions/`, in the repo's root.
2. Add a `Branding.json` at the repo's root (see [`Branding.md`](Branding.md)).
3. In the repo's root `AGENTS.md`, say that the repo follows these conventions, with a short "In short" and a link to each file.
4. Put the repo's own additions in `ProjectRules/`, in the repo's root, each file opening with the DevConventions file it follows. A repo's `ProjectRules/GitWorkflow.md`, for example, starts with "Follows `Conventions/GitWorkflow.md`, and adds:", linking that file, then lists its scopes and anything else of its own.

To pick up new conventions, update the submodule pointer in a commit of its own.

## Where a new rule goes

A new convention goes here unless it names something only one repo has. When the call isn't clear, ask. The test, in order:

1. Does the rule name a class, macro, tool, scope, config path or folder that exists in only one repo? Then it goes in that repo: its `AGENTS.md` if it is local to a layer or plugin, otherwise its `ProjectRules/`.
2. Is it about the brand itself, such as a new prefixed kind of name? Then the value goes in `Branding.json` and `Branding.md`, and the rule that uses it goes here.
3. Otherwise it goes here, in the file for its language or tool.
4. Not sure? Ask, naming the candidate homes.

Make the change in this repo, on its own branch. Never make it in the working tree of a code branch in progress, so that it stays out of code PRs.

## Licence

MIT. See [LICENSE](LICENSE).
