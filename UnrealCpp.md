# Unreal C++ conventions

These apply to every Unreal Engine project that follows DevConventions. Names in angle brackets, such as `<Prefix>`, are brand values; see [`Branding.md`](Branding.md).

Anything not covered here follows [Epic's coding standard](https://dev.epicgames.com/documentation/en-us/unreal-engine/epic-cplusplus-coding-standard-for-unreal-engine): type prefixes (`U`, `A`, `F`, `T`, `E`, `I`, `S`), PascalCase for types, functions and members, and the engine's formatting.

## Scope

- **Engine code** (changed in the engine, or prepared for an upstream contribution) follows Epic's standard exactly. Don't mix styles in engine files.
- **Third-party and vendor plugins** keep their own style. Don't reformat them.

## File header

Every code file starts with the brand's copyright line: `// <Copyright>` in `.h`, `.cpp`, `.inl`, `.Build.cs`, `.Target.cs` and other `.cs` files, and `# <Copyright>` in `.ps1`. Data and config files (`.uplugin`, `.uproject`, `.ini`, `.json`, `.md`) don't need it.

## Naming

### Spelling

Use the spelling of the project's `<Language>` in identifiers, comments and display text. For `en-GB`: `Colour`, `Metres`, `Utilisation`, `Cancelled`.

- **Engine and third-party names stay as they are:** `FLinearColor`, `ETriggerEvent::Canceled`, an `Initialize()` override, and strings that must match an engine or asset name, such as a material parameter called `Color`.
- **A project's own name for an engine concept still takes the project's spelling:** `GetGpuUtilisation` in `en-GB`, even though it calls the engine's `GetGPUUtilization`.

### Spelling of the brand

Write **`<Brand>`** in prose and display text, and `<Prefix>` only where an identifier needs Unreal's camel-case.

| Where | Spelling | Example |
|---|---|---|
| Reflection categories and `ClassGroup` | `<Brand>` | `Category = "<Brand>\|Input"`, `ClassGroup = (<Brand>)` |
| Plugin `FriendlyName`, `Description` and `Category` | `<Brand>` | `"<Brand> Input"` |
| Settings page category and other authored `DisplayName` metas | `<Brand>` | `CategoryName = TEXT("<Brand>")`, `"<Brand> Hand Mesh"` |
| Comments and docs | `<Brand>` | "the `<Brand>` framework" |
| Type names, files, namespaces | `<Prefix>` | `U<Prefix>InputAction`, `<Prefix>::Input` |
| Plugin, module, repo and log category names | `<Prefix>` | `<Prefix>Input`, `Log<Prefix>Input` |
| Console variables and automation tests | `<Prefix>` | `<Prefix>.XrGame.DebugHands`, `<Prefix>.Base.Version` |
| Macros | `<MacroPrefix>` | `<MacroPrefix>LOG` |

Names the editor derives from identifiers ("`<Prefix>` Pawn" in class pickers) stay as they are. Don't sweep comments: use `<Brand>` in files you touch anyway and in new text.

### Prefixes

- **`<Prefix>`** goes on plugins, modules, log categories, repos and projects (`<Prefix>Core`, `Log<Prefix>XrPlatform`), and **`<MacroPrefix>`** only on macros.
- **Prefix reflected types** (`UCLASS`, `USTRUCT`, `UENUM`, `UINTERFACE`): `A<Prefix>Pawn`, `E<Prefix>Hand`. Their names are global and UHT can't namespace them, so the prefix stops a clash with an engine or project type, which fails at load (most likely for names that copy the engine's pattern, such as `UInputTrigger…`).
- **Plain C++ types, free functions and constants go in a `<Prefix>` namespace** instead (see [Namespaces](#namespaces)), keeping Epic's letter prefix: `<Prefix>::Input::FMotionInputKey`, not `F<Prefix>MotionInputKey`. Module classes (`F<Prefix>XrArbiterModule`) keep the prefix, because they appear in logs and crash stacks.

### Variables: members versus everything else

One difference from Epic's standard: **function arguments and local variables use camelCase**; members keep PascalCase.

| Kind | Convention | Example |
|---|---|---|
| Member variables (class or struct, reflected or not) | PascalCase; bools get `b` | `TrackingOrigin`, `bHideWhenUntracked`, `uint8 bReplicateMovement : 1` |
| Function arguments | camelCase, no `b` | `SetHand(E<Prefix>Hand hand)`, `SetActive(bool isActive)` |
| Local variables (including `static` and `constexpr`) | camelCase, no `b` | `const bool isTracked = ...;` |
| Namespace-scope and file-scope constants | PascalCase | `<Prefix>::FrameworkVersionMajor` |
| Bool-returning query functions | PascalCase question | `IsXrActive()`, `CanFire()`, `HasTarget()` |

- **camelCase bools start with a question word** (`is`, `has`, `can`, `should`, `was`, `does`, `needs`…), doing the job of the `b`: `isVisible`, never bare `visible` or `enabled`.
- **Members always use Epic style, including the `b`,** reflected or not, so a name doesn't change when `UPROPERTY()` is added and matches the engine members beside it.
- **No Blueprint exception for arguments.** `BlueprintCallable` functions and dynamic delegates use camelCase too: `FName::NameToDisplayString` turns `isActive` into "Is Active", as it does `bIsActive`.
- Functions that return bool to report success may keep a verb name (`bool SetFloorTrackingOrigin()`); document what the return value means.
- **Rider** flags camelCase arguments and locals with its built-in Unreal naming rules; turn those warnings off in your own settings.

Why: UnrealBuildTool treats shadowing as an error (`ShadowVariableWarningLevel`), so an argument or local named like a member fails the build. Engine base classes declare hundreds of PascalCase members (`Owner`, `Instigator`…), and an engine upgrade can add more; camelCase never clashes with them. Dropping the `b` outside members keeps bool locals and members apart.

### No Hungarian notation

Names say what a value means, not its type, scope or storage; case already separates members from arguments and locals. So no:

- **type prefixes:** `p`, `n`, `i`, `f`, `sz`, `str`, `arr` (`pActor`, `fSpeed`);
- **scope prefixes:** `m_`, `g_`, `s_`, `k` (`m_Health`, `kMaxHands`);
- **prefixes that only dodge a member's name:** `In`, `New`, `The`, `My`. Use the member's name in camelCase: `SetHand(E<Prefix>Hand hand) { Hand = hand; }`;
- **`io`/`InOut`:** a parameter read and then changed is an output, so use `out`.

Exceptions: Epic's type prefixes on type names; `b` on bool members; `out` on reference or pointer parameters the function writes to, even if it also reads them (`bool TryGetHit(FHitResult& outHit)`), marking intent since C++ has no `out` keyword; engine globals you use but don't define (`GEngine`, `GIsEditor`). Don't add new `G`-prefixed globals; use a subsystem or a namespaced constant.

### Naming exceptions

- **Overrides of engine virtuals** may rename arguments, preferably to camelCase (`TickComponent(float deltaTime, ELevelTick tickType, FActorComponentTickFunction* thisTickFunction)`); Epic's `Out` becomes `out`. Code generated by engine macros keeps its generated names.
- **Macro-bound arguments:** when an engine macro uses an argument by name, keep the engine's exact name, or every use of the macro fails with "undeclared identifier". Examples: `OutLifetimeProps` in `GetLifetimeReplicatedProps` (`DOREPLIFETIME` and friends), `ChangedPropertyTracker` in `PreReplication` (`DOREPLIFETIME_ACTIVE_OVERRIDE`). The other arguments still follow these conventions. Copy the name from the engine declaration with a short comment saying why, and don't work around it with an engine-named local reference.

  ```cpp
  void A<Prefix>Pawn::GetLifetimeReplicatedProps(TArray<FLifetimeProperty>& OutLifetimeProps) const // Name required by DOREPLIFETIME
  {
  	Super::GetLifetimeReplicatedProps(OutLifetimeProps);
  	DOREPLIFETIME(A<Prefix>Pawn, TrackingOrigin);
  }
  ```
- **Macro parameters** use Epic's PascalCase (`<MacroPrefix>LOG(CategoryName, Verbosity, Format, ...)`).
- **C# build files** (`.Build.cs`, `.Target.cs`) follow Epic's templates, e.g. the `ReadOnlyTargetRules Target` constructor argument.

## Namespaces

- **Name the second level for the subject,** not the plugin or module: `<Prefix>::<Subject>`.
- **Prefer a compound name to another level** (`<Prefix>::HandHideReason`). Add a third level only where it groups something, and never a fourth. Anonymous namespaces don't count.
- **A module's public utility functions go in one namespace,** named for the module without `<Prefix>` or a `Utils` suffix (`<Prefix>MathUtils` gives `<Prefix>::Math`). Here the module is the subject. A base module of general utilities uses `<Prefix>` itself.
- **Before adding a namespace for a new type, look for a scope that already fits:** a namespace, class or struct.
- **Group static members in a namespace, not a class,** unless they need access control or reflection (as a Blueprint function library does).
- **Visibility decides where a constant lives:** a header if other files use it, an anonymous namespace if not.
- **Subject decides a constant's group,** a named namespace, so related ones stay together. Always group vote and request reasons, even a lone one; group other constants once two or more relate.
- **Every reason and request ID reads `<Brand>:<What>`,** with no space, private ones included, since they all show up at runtime. It guards against accidental collisions. Other IDs, such as action IDs and menu categories, take no prefix.
- **Never put `using` at global scope in a header;** it leaks into every includer. In a header, write the namespace out or define the code inside its namespace block. In a `.cpp`, use the namespace block or list `using` declarations straight after the includes (`using <Prefix>::XrArbiter::FXrSelection;`), preferring declarations to `using namespace` so each file shows what it depends on.

## Files and folders

Each module's `Source/<Module>/` has `Public/` and `Private/`.

- **Public headers go in `Public/<Module>/`**, so every include names its module: `#include "<Prefix>Input/<Prefix>InputSettings.h"`. Module-only headers go in `Private/`.
- **Define a function where its header expects it:** inline in its header, or in that header's own `.cpp` (`Foo.h`, `Foo.cpp`), never in a `.cpp` named after another header. A header with only types and inline functions gets no `.cpp`; UHT's generated code compiles on its own.
- **Gather a module's free helper functions in one `<Module>Utils.h`** (`<Prefix>InputUtils.h`; don't double a `Utils` the module name ends in), with its `.cpp` if it needs one, rather than a header per topic, so they're easy to find. A set of helpers big enough to stand alone becomes its own module instead. This is for a feature module's helpers: a base module that is itself a collection of general utilities keeps a header per area (`<Prefix>DelegateUtils.h`, `<Prefix>ObjectUtils.h`), since the area is what names them. Helpers that serve only one area's types stay in that area's header, in a namespace named for their subject, rather than in the module's `Utils.h`.
- **Split a large `.cpp` only along clean lines,** into `<Header>_<Subcategory>.cpp` beside it (`<Prefix>XrArbiter_Runtimes.cpp`), and only when the parts are separate in what they do and what they use: each depends on the header's API, not on another part's file-local helpers or state.
- **Split by area, not by kind of type.** An area is a set of files that work together or serve one purpose; a shared base class or name suffix doesn't make one. At about six to eight files, give an area a folder (such as `MotionController/`) with the same name under `Public/<Module>/` and `Private/`, so a header and its `.cpp` sit in the same place. At most two levels deep, module-wide files at the top, no `Classes/` or `Structs/` folders. A module of general utilities, such as a base module, has no real areas, so group its files however makes them easiest to find (`Utils/`, `Patterns/`).
- **Split a module whose areas share little into modules**, rather than adding folders.

## Order within a file

- **Includes:** three groups, one blank line between them, skipping empty ones:
  1. what must come first: the `.cpp`'s own header, or `CoreMinimal.h` in a header;
  2. everything else, sorted alphabetically by path, with `#if` blocks of includes at the end. Don't separate project and engine headers: the module folder already groups them;
  3. what must come last: the `.generated.h`, or `UE_INLINE_GENERATED_CPP_BY_NAME(<File>)` in a `.cpp`. Every `.cpp` whose header has reflected types includes it.

  Includes that need a fixed order (such as between `AllowWindowsPlatformTypes.h` and `HideWindowsPlatformTypes.h`) stay as they are; sort around the block.
- **Declare functions before data members** in each access section (and any group within one): the section's functions, then its data members, `UPROPERTY` members included.
- **Keep each type's methods together in a `.cpp`,** types in header order, never interleaved. All file-local helpers go in one anonymous namespace at the top, after the includes.
- **Where a `.cpp` implements several classes or types, precede each group with a banner** naming its type. Banners that mark sections within one type take the same form. A banner has a line of dashes above and below, each 120 columns wide, and two blank lines before it:

  ```cpp
  //----------------------------------------------------------------------------------------------------------------------
  // Type or section name
  //----------------------------------------------------------------------------------------------------------------------
  ```

## Formatting

- **A blank line before a comment that follows code,** everywhere, including comments on enum values and members. A comment straight after an opening brace, access specifier or `case`/`default:` label needs none.
- **Two blank lines between types in a header** that declares several (classes, structs, enums, delegates). A type's comment and `UCLASS`/`USTRUCT`/`UENUM` macro stay attached to it.
- **A blank line between a closing `}` and the next code line,** except a line that continues the brace's statement (`else`, `catch`, a `do`'s `while`, `)`, `;`, a trailing `,`), a macro that finishes the declaration (`ENUM_CLASS_FLAGS(EMyEnum)` after its enum), another `}`, a preprocessor line, or a `case`/`default`/access label.
- **Otherwise, spacing before `if`, `for`, `return` and the like is the writer's choice:** use blank lines to separate steps.
- **Break comments at about 120 columns** as the IDE shows them (tab = four), going a few over only to save a line. Comments that share a line with code are exempt.

## Comments and tooltips

Comments on `UCLASS`, `USTRUCT`, `UENUM` (and its values), `UPROPERTY` and `UFUNCTION` become editor tooltips, and a settings class's comment describes its page. Write them for the designer or developer using the feature, not for someone reading the code.

- **Say what it does and when to change it:** the effect, the unit, the default or special value ('None' means …), and anything that needs a restart.
- **Leave out how it works:** what reads it, when config is read, why the class exists, API or extension names (`XR_EXT_user_presence`) and which runtimes support it. Say what the user sees instead ("where the device doesn't report it"). Put the how in the `.cpp`, since anything directly above the declaration becomes the tooltip.
- **On a settings class, describe the scope, not the contents:** which area the page covers and who it applies to (the project or just you). Listing the settings goes stale.
- **Keep them short, in full sentences.** A tooltip that needs a paragraph suggests a setting doing too much.
- **Write a function's doc comment in docstring style,** with an `@param` for each parameter and an `@return` for a return value, above its declaration. This matters most for a function exposed to Blueprint, whose node shows each tag on its pin's tooltip. Leave out the world-context parameter, which Blueprint hides.

  ```cpp
  /**
   * Finds the hand mesh that follows the given hand.
   * @param hand The hand whose mesh to find.
   * @return The hand mesh, or null if the pawn has none for that hand.
   */
  UFUNCTION(BlueprintCallable, Category = "<Brand>|Hands")
  U<Prefix>HandMeshComponent* FindHandMesh(E<Prefix>Hand hand) const;
  ```

In any comment, single-quote a code name only where it could read as ordinary English: a single word ('None', 'Scale') or an editor label ('Max Length'). Compound identifiers (LoadingPhase, bHideWhenUntracked) need no quotes. Double quotes mark literal text, as typed, logged or displayed, and ordinary words being quoted (the "once" state). Quote 'None' whether it is an enum value or an empty name: "'None' leaves the choice to the project override", not "None leaves the choice to the project override". A comment that becomes a tooltip names a property or enum value by its editor label ('Hide When Untracked'), and any other comment by its identifier (bHideWhenUntracked); the quoting test is the same for both. A comment becomes a tooltip only where the editor or Blueprint shows it, so a bare `UFUNCTION()`, such as a `GetOptions` provider, counts as any other.

Where code must be a certain way for a reason that isn't obvious, say so in a comment beside it, with what goes wrong otherwise. For an exposed declaration, put that comment in the `.cpp`, beside the code it explains.

Where a class holds replicated state, its doc comment says so. Don't note that a class holds none ("Local-only: holds no replicated state").

## Blueprint functions

- **Use `BlueprintCallable`, not `BlueprintPure`, for `const` member functions:** a `const` `BlueprintCallable` function is already pure. Add `BlueprintPure = false` to one that should have execution pins.
- `BlueprintPure` is still needed where a function can't be `const`, such as a `static` function in a function library.
- **Expose a setter to Blueprint only if Blueprint needs it, or if it is safe to call at any time,** play included. A value fixed once set up, such as which hand a component is for, gets an `EditAnywhere` (or `EditDefaultsOnly`) `BlueprintReadOnly` property for the details panel, and a C++-only setter for setup code that refuses changes once play has begun.

## Reflection categories

`Category` on `UPROPERTY` and `UFUNCTION` decides where an item appears in the Details panel and the Blueprint palette.

- **Format: `<Brand>|<Feature>[|<Area>]`**, e.g. `<Brand>|Input`, `<Brand>|XR Platform|HMD`. The root is always `<Brand>`, never `<Prefix>`: the editor compares categories ignoring case but shows the first spelling it sees, so mixed spellings flicker between runs.
- **The second level is the feature in plain words** as it should display (spaces allowed, like the engine's `Hand Tracking`), not a module or class name, and never "System". Add a third level only for distinct areas, never a fourth.
- **No layer in the category:** `<Brand>|GameSupport|...` describes the code's structure, not something users look for.
- **One category for a feature's properties and functions**, so the Details panel and palette agree.
- **A sub-category such as `<Brand>|Input|Advanced` or `|Debug`** for items most users don't need, with `AdvancedDisplay` on properties.
- **`UDeveloperSettings` classes** set `CategoryName = TEXT("<Brand>")` in their constructor, grouping every page under `<Brand>`, and don't override `GetCategoryName()` or `GetContainerName()` (the container comes from `Config = EditorSettings`).
  - The class `DisplayName` is the feature alone (`"Input"`); the editor already shows "`<Brand>` - Input".
  - Leave `SectionName` out unless code opens the page by ID; it is never displayed.
  - Properties get `Category = NoCategory`, which shows them without a group header. Leaving `Category` off makes UHT use the class name ("`<Prefix>` Input Settings"). Use a real category only for a group distinct from the rest of the page.
- **Components also set `ClassGroup = (<Brand>)`** (the Add Component menu) and `meta = (BlueprintSpawnableComponent)`.
- Vendor plugins keep their own categories.

## Object pointers

- **Declare `UObject` pointer members that are `UPROPERTY`s as `TObjectPtr`** (`TObjectPtr<APawn> OwningPawn`), not raw pointers. The `UPROPERTY` is what lets the garbage collector see the reference; `TObjectPtr` is Epic's standard for these members, adding access tracking and lazy loading in editor builds, and compiles to a raw pointer in packaged builds. Locals, parameters and return values stay raw pointers.

## Asset references

- **Don't hard-code asset paths in C++** (`ConstructorHelpers::FObjectFinder`, `FClassFinder` or literal paths in `FSoftObjectPath`). Expose the reference as a `UPROPERTY` and set it in a Blueprint subclass, a data asset or config, so the asset can move or be swapped without a code change.
- **Temporary code is the exception:** a placeholder, test or prototype may hard-code a path as a shortcut, and should say it is temporary.

## Build files and plugin descriptors

- **`.uplugin`:** `Plugins` entries in alphabetical order by `Name`.
- **`.Build.cs`:** each `...DependencyModuleNames` call lists its names alphabetically, one per line with a trailing comma, even when there is only one, as a collection expression (`AddRange([ ... ])`, not `new string[] { ... }`). Leave out a call that would add nothing.

## Logging

- Each module declares its `Log<Prefix><Module>` category in its public module header (`DECLARE_LOG_CATEGORY_EXTERN`) and defines it in the module's `.cpp`.
- That `.cpp` also holds `IMPLEMENT_MODULE`, with `FDefaultModuleImpl` unless the module has real startup or shutdown logic. Don't add a module class just to log start-up.
- **The category makes a message's scope obvious.** Each class or subject that logs has its own, even for a single message, defined in its `.cpp` with `DEFINE_LOG_CATEGORY_STATIC`. A subject that spans several files declares it in a private header instead. The module's category is only for module-wide messages and those with no clear scope.
- **A category of this kind is named `Log<Prefix><Class>`,** without the letter prefix or a `Component` or `Subsystem` suffix (`Log<Prefix>XrManager`), or `Log<Prefix><Subject>`. The name is unique across the module, since unity builds merge `.cpp` files.
- **A message doesn't repeat what its category says,** such as a class-name prefix. It keeps what the category can't give, such as the owner, user or hand.
- **When a component's owner lacks something it needs,** the error gives the owner's class (not the instance name), what is missing, then "therefore" and the consequence; the category gives the component: `Owner class BP_<Prefix>Pawn_C has no XR manager, therefore the user's body cannot be estimated.`
