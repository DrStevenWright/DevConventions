# Unreal testing

These rules apply to every Unreal Engine project that follows DevConventions. Names in angle brackets, such as `<Prefix>`, are brand values; see [`Branding.md`](Branding.md).

## Where tests live

- Tests are UE Automation tests, inside `#if WITH_DEV_AUTOMATION_TESTS`, with the flags `EditorContext | ProductFilter`.
- They are named `<Prefix>.<Plugin>.<Area>`, and specs add `<Describe>.<It>` to that.
- Each plugin keeps its tests in a `DeveloperTool` module whose name ends in `Tests`, inside the plugin.
- A spec goes in its own file, named after what it tests (`<Prefix>VoteSystem.spec.cpp`). Simple tests for one module can share a file.
- Tests mirror the folders of the module they test.

A full test name runs one test, and a prefix runs a group. In the editor: Tools > Session Frontend > Automation, filter on `<Prefix>`.

## What to test

Test decisions, not wiring. A test pays for itself when code makes a choice that a reader could get wrong, or that a later change could quietly break:

- **Logic and small state machines:** vote systems, config parsing, runtime selection, the controller monitor.
- **Contracts the signature doesn't show:** "a tie goes to the first vote cast", "a mask query is false for `None`", "a failed conversion assigns the default hand". If a rule lives only in a doc comment or a CLAUDE.md, a test keeps it true.
- **Rules that span files:** a version header matching every `.uplugin`'s `VersionName` (`<Prefix>.Base.Version`), or `FConfigText` reading what Project Settings writes (`<Prefix>.XrPlatform.Arbiter.EditorExport`).
- **Behaviour found on a device:** when a headset shows a sequence the code must handle (Meta reporting empty interaction profiles for a few hundred ms before the hand profiles), replay it in a test so the fix can't regress unnoticed.
- **Error paths that are part of the contract:** what must be logged (`AddExpectedError`) and what must not crash.

Leave out thin pass-throughs to the engine, plain getters, and tests that only restate the implementation (such as formatting three constants and comparing the result with the same format).

**Make the logic testable rather than leave it untested.** Put a decision behind a seam: an interface the test can fake (`IXrControllerSource` for `FXrControllerMonitor`), or a function that takes its inputs as arguments rather than reading the machine (`ChooseRuntime`). What truly needs the hardware or the real runtime gets a script or a device run, and the PR's Testing section says what wasn't covered.

## Simple tests and specs

| | Simple test (`IMPLEMENT_SIMPLE_AUTOMATION_TEST`) | Spec (`BEGIN_DEFINE_SPEC`) |
|---|---|---|
| Structure | One `RunTest` function | `Describe` / `It` tree |
| Session Frontend entries | One | One per `It` |
| State | Shared through the whole function | Each `It` starts clean; `BeforeEach` / `AfterEach` for shared setup |
| Failure report | The test and the assertion text | The exact behaviour that broke |
| Run one case | No | Yes, by its full name |
| Frames and async | Latent commands | `LatentIt` and the async variants |

**Use a spec** when a type has many independent scenarios (roughly eight or more), each needs fresh setup, the scenario names are worth reading as documentation, or some steps span frames. A controller monitor and a vote system are good candidates.

**Use a simple test** for a small API with a linear story: create it, use it, check it.

- Move one-line setup into each `It`. Use spec members and `BeforeEach` when the setup is longer or shared by a whole `Describe`.
- Give each assertion a message that says what it checks, as the failure report shows only that message.

## Speed and reliability

- **Editor start-up dominates.** Booting `UnrealEditor-Cmd` takes tens of seconds, while the tests take milliseconds. So the number of tests, and simple versus spec, hardly matters: run them in one batch, and narrow by prefix while working on one area.
- **Simulate time; don't wait for it.** Code with timers takes its delta time as a parameter, and tests step it with fixed frames (`UpdateFor(monitor, 2.0f)` in a controller monitor spec). That tests a two-second delay at once and gives the same result on every run.
- **Clean up global state.** Console variables, config values and delegates outlive a test. Use test-only names (`<Prefix>.Base.Tests.IntVar`) and make sure each test leaves nothing behind for the next.
- **Watch the build cost.** Test modules are built into every editor build, and a test module rebuilds when the headers it includes change. Keep one file per area, and include only what the file tests.

## Tests that need a world, PIE or a device

Tests that create a world, spawn actors, run PIE or wait real frames are slower and more fragile, but sometimes they are the only way to test a feature in depth. Write them when they are needed, and make them **opt-in**, so that the default test run stays fast and reliable:

- Name them inside their plugin as usual, so that opting in can target one area.
- Keep them out of the default run by adding `EAutomationTestFlags::Disabled` unless the run opts in. The test macros read their flags each time the tests are listed, so the flags can come from a function that checks an opt-in switch.
