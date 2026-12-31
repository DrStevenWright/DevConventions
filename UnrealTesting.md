# Unreal testing

These apply to every Unreal Engine project that follows DevConventions. Names in angle brackets, such as `<Prefix>`, are brand values; see [`Branding.md`](Branding.md).

## Where tests live

- UE Automation tests, inside `#if WITH_DEV_AUTOMATION_TESTS`, with `EditorContext | ProductFilter`.
- Named `<Prefix>.<Plugin>.<Area>`; specs add `<Describe>.<It>`.
- Each plugin keeps its tests in a `DeveloperTool` module ending in `Tests`, inside the plugin, mirroring the folders of the module it tests.
- A spec gets its own file, named after what it tests (`<Prefix>VoteSystem.spec.cpp`). Simple tests for one module can share a file.

A full test name runs one test, a prefix runs a group. In the editor: Tools > Session Frontend > Automation, filter on `<Prefix>`.

## When to test

Tests pay for themselves on code whose design has settled. While a design is still changing, tests of its internals mostly add rework.

- **Test settled contracts now:** pure logic, data formats and validation, and rules that span files.
- **Leave code in flux untested on purpose.** Check it in play and through debug views, and say in the PR's Testing section that it isn't covered.
- **Test a component's behaviour once its design settles,** through its public API, in a world if it needs one (see below).
- **When fixing a bug,** add a test if one is cheap at the level the code already lives at.

## What to test

Test decisions, not wiring: code that makes a choice a reader could get wrong, or a later change could quietly break.

- **Logic and small state machines:** vote systems, config parsing, runtime selection, a controller monitor.
- **Contracts the signature doesn't show:** "a tie goes to the first vote cast", "a mask query is false for `None`". A rule that lives only in a doc comment or an `AGENTS.md` stays true only with a test.
- **Rules that span files:** a version header matching every `.uplugin`'s `VersionName`, or a config parser reading what Project Settings writes.
- **Behaviour found on a device:** replay a sequence a headset produced (such as empty interaction profiles for a few hundred ms before the hand profiles), so the fix can't regress unnoticed.
- **Error paths in the contract:** what the code returns or does instead, and what must not crash.

Skip thin pass-throughs to the engine, plain getters, and tests that only restate the implementation.

**Don't reorganise code to test it.** Code keeps the place its design gives it: move logic out of a class only when it is useful on its own, not so a test can reach it. Logic that already stands apart can take its inputs as arguments rather than reading the machine (`ChooseRuntime`), or use an interface the test can fake (`IXrControllerSource` for `FXrControllerMonitor`). Otherwise test it through the class's behaviour, in a world if need be, or leave it untested and say so. What truly needs hardware gets a script or a device run, and the PR's Testing section says what wasn't covered.

**Never widen access for a test.** Don't make a function public, or Blueprint-callable, or drop a restriction on its caller, only so a test can reach it. Test through the public API where it reaches the decision; a new type or file that exists only so a test can call it is complexity, not coverage. When a test truly needs a restricted function, use a test-only access token: one shared way in for tests, kept out of production code by a check script rather than by a comment. Avoid per-class `friend` declarations naming a test, which put test names into production headers.

## Simple tests and specs

| | Simple test (`IMPLEMENT_SIMPLE_AUTOMATION_TEST`) | Spec (`BEGIN_DEFINE_SPEC`) |
|---|---|---|
| Structure | One `RunTest` function | `Describe` / `It` tree |
| Session Frontend entries | One | One per `It` |
| State | Shared through the function | Each `It` starts clean; `BeforeEach` / `AfterEach` for shared setup |
| Failure report | The test and assertion text | The exact behaviour that broke |
| Run one case | No | Yes, by full name |
| Frames and async | Latent commands | `LatentIt` and async variants |

- **Use a spec** for many independent scenarios (roughly eight or more), each needing fresh setup, with names worth reading as documentation, or with steps that span frames.
- **Use a simple test** for a small API with a linear story: create it, use it, check it.
- Put short, cheap setup in each `It`; use spec members and `BeforeEach` for longer or expensive setup shared by a `Describe`.
- Give each assertion a message saying what it checks: the failure report shows only that.

## Speed and reliability

- **Editor start-up dominates** (tens of seconds against milliseconds of tests), so the number of tests, and simple versus spec, hardly matters. Run them in one batch, narrowing by prefix while working on one area.
- **Simulate time; don't wait for it.** Code with timers takes delta time as a parameter, and tests step it with fixed frames (`UpdateFor(monitor, 2.0f)`), so a two-second delay tests at once and the same way every run.
- **Clean up global state.** Console variables, config values and delegates outlive a test: use test-only names (`<Prefix>.Base.Tests.IntVar`) and leave nothing behind.
- **Don't depend on the wording of log output,** in a test or a check script, since rewording a message would break it. Check the result instead: a return value, a state or a call. Where a test has to cause an error, use `AddExpectedError` only to stop that error failing the test, and match as little of its text as you can.
- **Watch the build cost.** Test modules build into every editor build and rebuild when their included headers change: one file per area, including only what it tests.

## Tests that need a world, PIE or a device

These are slower and more fragile, but they test a component as it is organised, through its own behaviour, so they suit components whose design has settled. Write them when needed, and make them **opt-in** so the default run stays fast and reliable:

- Name them inside their plugin as usual, so opting in can target one area.
- Add `EAutomationTestFlags::Disabled` unless the run opts in. The test macros read their flags each time tests are listed, so the flags can come from a function that checks an opt-in switch.
