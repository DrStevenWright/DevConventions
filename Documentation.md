# Documentation

These apply to the Markdown docs in every repo that follows DevConventions: `README.md`, `Docs/`, `ProjectRules/`, `AGENTS.md` files and `AgentDocs/`. Write `README.md` and `Docs/` as you write the code, not as a later pass; when to check the other files is in [`GitWorkflow.md`](GitWorkflow.md). Use the spelling of the repo's `<Language>` (see [`Branding.md`](Branding.md)).

## Who each file is for

- **`README.md` and `Docs/` are for people:** what the project is, how to set it up and use it.
- **`ProjectRules/`, in the repo's root, is for everyone who changes the repo,** person or assistant: the repo's own additions to these conventions, such as its git scopes. Any file may link to it. Keep these rules out of `Docs/`.
- **`AGENTS.md` files are for AI assistants,** whichever one is used: the rules and context for working in the folder that holds the file and those below it. Keep them out of `Docs/`.
- **`AgentDocs/`, in the repo's root, is for AI assistants too:** longer reference that only some tasks need. Only `AGENTS.md` files and other `AgentDocs/` files link to it.
- **Nothing else sends the reader to an `AGENTS.md` or `AgentDocs/` file:** not source files, config comments, `ProjectRules/` or human-facing docs. Say there what the reader needs.
- **Rules never depend on `Docs/`.** Those pages change to suit their readers, so an `AGENTS.md`, `AgentDocs/` or `ProjectRules/` file doesn't link to them. State the rule there, or point to the source or config that shows it.
- **Add no `CLAUDE.md` or `CLAUDE.local.md`.** Claude Code reads `AGENTS.md`, but by default not when either of those is in the working folder or above it.

## Keep it concise

- **Short sentences, one point each.** No lead-in sentences, and no point made twice.
- **Keep:** every rule; the reason for it where the reason guides edge cases (a load-phase limit, why a setting lives where it does); project-facing contracts such as config paths, asset paths and key names.
- **Cut:** history and narrative (how something came to be, approaches since replaced), and inventories the code already shows (lists of classes and headers). Keep only what a reader of one file would miss.
- **Say it once.** A rule lives in one place; elsewhere, refer to it.

## What goes in an `AGENTS.md`

An assistant loads these files in every session that works in their folder, so each line has a cost.

- **Keep a line only if it passes both tests:** the assistant couldn't find it by reading the code, and would get something wrong without it. Leave out overviews of the code and descriptions of how it works.
- **Prefer a code comment where it would be seen.** Ask: would someone breaking this rule have the commented line in front of them? If so, put the rule and its reason in a comment there, not here. Keep it here if it is about code that doesn't exist yet, spans several files, or is about assets or commands.
- **Keep a rule in both places** only if breaking it is costly and easy to do from another file. Keep the reason in the comment, and only the rule here.
- **One concrete, checkable rule per bullet.** Pair each "don't" with what to do instead.
- **Aim for 8 KB a file, and 12 KB at most.** Keep a file and all its parents, the host project's included, under 32 KiB together, since some assistants stop reading there.
- **Put guidance where it loads by itself.** Where a topic has a folder of its own, give that folder an `AGENTS.md`.
- **Otherwise, move long reference to `AgentDocs/`,** and say in the `AGENTS.md` when to read it, naming the classes or assets it covers: "Read X before changing Y". Link to 10 files or fewer.
- **Keep a rule in the `AGENTS.md`** if an assistant could break it without knowing there was more to read.
- **Don't repeat** a README, a parent file or these conventions. The exception is the root file's "In short" line for each convention.
- **Use ordinary links,** not `@file` imports, which load the file every time.
- **Turn a rule into a check** where a script can test it.

## Write for a public reader

Write every doc as if the repo were public, even while it isn't.

- **No private sources:** no private repos, internal documents or plans, and no decision IDs or phase numbers from them. Keep the rule; drop where it came from.
- **No one-off measurements:** no timings or results from one machine or one day ("270 ms here", "the 18 Nov runs"). State the behaviour instead.
- **No first person:** not "my repos", "we" or "our". State the rule, or name the project.
- A private dependency, such as a vendor fork, is named only where a rule in that file depends on it.
