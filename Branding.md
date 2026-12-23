# Branding

The conventions never name a brand. They use placeholders, and each repo sets the values in a `Branding.json` at its root. To move code to a new brand, change that file and rename what it names; the conventions stay the same.

A brand belongs to a repo, not to a person: a game built on a framework under another brand uses its own values in its own code, while the framework keeps its own.

## Values

| Placeholder | `Branding.json` key | Meaning |
|---|---|---|
| `<Brand>` | `brand` | The display name: prose, plugin `FriendlyName` and `Category`, settings pages, the reflection category root, `ClassGroup` |
| `<Prefix>` | `prefix` | The identifier prefix: plugins, modules, reflected types, the namespace, log categories, repos, and the root of dotted names such as automation tests and console variables |
| `<MacroPrefix>` | `macroPrefix` | The macro prefix, including its trailing underscore |
| `<Copyright>` | `copyright` | The copyright line that starts every code file, without the comment marker |
| `<Language>` | `language` | The language and spelling of code, comments, display text and docs, as a tag such as `en-GB` or `en-US` |

## Example

A repo branded DRS has this `Branding.json`:

```json
{
	"brand": "DRS",
	"prefix": "Drs",
	"macroPrefix": "DRS_",
	"copyright": "Copyright (c) 2026 Steven Wright. Licensed under the MIT License.",
	"language": "en-GB"
}
```

So, in that repo:

| Rule | Becomes |
|---|---|
| `A<Prefix>Pawn`, `<Prefix>::Input`, `Log<Prefix>Input` | `ADrsPawn`, `Drs::Input`, `LogDrsInput` |
| `<MacroPrefix>LOG` | `DRS_LOG` |
| `Category = "<Brand>\|Input"`, `ClassGroup = (<Brand>)` | `Category = "DRS\|Input"`, `ClassGroup = (DRS)` |
| `<Prefix>.<Plugin>.<Area>` | `Drs.Base.Version` |
| `// <Copyright>` | `// Copyright (c) 2026 Steven Wright. Licensed under the MIT License.` |
| `<Language>` spelling | `HandColour`, not `HandColor` |
