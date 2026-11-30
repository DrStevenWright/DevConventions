# Documentation

These apply to the Markdown docs in every repo that follows DevConventions: `README.md`, `CLAUDE.md` files and `Docs/`. Write them as you write the code, not as a later pass.

## Keep it concise

`CLAUDE.md` files are loaded into an AI assistant's context in every session that works in their folder, so their length has a cost, and short, direct rules are followed more reliably than long paragraphs.

- **Short sentences, one point each.** No lead-in sentences, and no point made twice.
- **Keep:** every rule; the reason for it where the reason guides edge cases (a load-phase limit, why a setting lives where it does); project-facing contracts such as config paths, asset paths and key names.
- **Cut:** history and narrative (how something came to be, approaches since replaced), and inventories the code already shows (lists of classes and headers). Keep only what a reader of one file would miss.
- **Say it once.** A rule lives in one place; elsewhere, refer to it. A child `CLAUDE.md` adds only what is specific to its folder.

## Write for a public reader

Write every doc as if the repo were public, even while it isn't.

- **No private sources:** no private repos, internal documents or plans, and no decision IDs or phase numbers from them. Keep the rule; drop where it came from.
- **No one-off measurements:** no timings or results from one machine or one day ("270 ms here", "the 18 Nov runs"). State the behaviour instead.
- **No first person:** not "my repos", "we" or "our". State the rule, or name the project.
- A private dependency, such as a vendor fork, is named only where a rule in that file depends on it.
