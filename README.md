# PyRunner

**An experimental Python-style programming environment and interpreter written in Luau for Roblox.**

PyRunner provides a client-side Python-like editor and a tree-walking interpreter. Source code is tokenized, parsed into an AST, analyzed, and then evaluated directly by the Luau interpreter. The optional Luau preview is a separate code-generation feature; generated Luau is not the normal execution engine.

> **Project status: Alpha.** PyRunner implements a substantial but incomplete subset of Python. It is not CPython, and compatibility with every Python syntax feature, built-in, module, or edge case is not guaranteed.

## Features

- Python-style lexer, parser, AST, and static analyzer.
- Direct AST interpretation in Luau; normal execution does not compile Python into Luau.
- Python-like numbers, strings, lists, tuples, dictionaries, sets, functions, classes, exceptions, operators, iterators, and generators.
- Function arguments including positional, keyword, `*args`, and `**kwargs` support where implemented.
- Scope handling for closures, `global`, and `nonlocal`.
- Special methods and method descriptors, including `classmethod` and `staticmethod`.
- Generator and coroutine infrastructure, including `yield`, `yield from`, `async def`, and `await` where supported.
- Built-ins and bundled Python-style modules.
- Access to exposed Roblox globals, Instances, services, and datatypes.
- Client GUI with syntax highlighting, autocomplete, code folding, tabs, split panes, output, input prompts, and run/stop controls.
- File explorer and search UI components.
- Optional Python-to-Luau preview.
- A remote loader that creates the GUI/module hierarchy and downloads the corresponding source files from the repository.

## Installation

### Load PyRunner

The repository's `Loader` is the setup entry point. In an environment that permits the loader's HTTP requests and Luau compilation, run:

```lua
local LoaderURL = "https://raw.githubusercontent.com/Roomy91827/PyRunner/refs/heads/main/Loader"
local Loader = loadstring(game:HttpGet(LoaderURL))
assert(Loader, "Could not compile the PyRunner loader")

local PyRunnerGui, PyRunnerRequire = Loader()
```

The loader:

1. Creates the PyRunner GUI and its ModuleScript hierarchy.
2. Downloads the current source for the client, interpreter modules, UI modules, preview modules, and bundled libraries from the repository's `main` branch.
3. Compiles downloaded Luau modules and loads them through its custom `require` function.
4. Starts the client interface.
5. Returns the created GUI and the custom module-require function.

The loader's custom `require` downloads each mapped module on first use, caches successful results, and reports circular module dependencies. Modules not mapped to a remote source fall back to Roblox's native `require`.

**Requirements and security notes**

- The environment must allow HTTP requests to GitHub raw-content URLs.
- The environment must support `loadstring` and the loader's GUI parenting approach. These capabilities are not available in every normal Roblox runtime context; the loader is intended for a compatible development/execution environment.
- The loader downloads and compiles Luau source. Review the loader and repository code before running it, and review updates before using a newly downloaded version.
- The GUI workflow runs on the client. This does not install a server-side Python runtime.
- The loader tracks individual source URLs in `Loader`. If repository files are renamed or moved, the URL map must be updated as well.

### Access the interpreter from Luau

The loader returns both the GUI root and its custom require function. Use that custom function for repository modules that the loader downloads:

```lua
local PyRunnerGui, PyRunnerRequire = Loader()
local TranslationModule = PyRunnerRequire(
    PyRunnerGui:WaitForChild("TranslationModule")
)

local handle = TranslationModule.start([[
def add(a, b):
    return a + b

for i in range(3):
    print(f"{i} + 10 = {add(i, 10)}")
]], {
    output = function(line)
        print(line)
    end,
    onDone = function(success, message)
        print(success, message)
    end,
    maxSteps = 3000000,
})
```

`TranslationModule.Run` is an alias of `TranslationModule.start`. The returned execution handle supports:

```lua
handle:Stop()
handle:Kill()
```

`Stop()` requests cooperative cancellation. `Kill()` additionally cancels suspended work and disconnects Roblox connections recorded as resources created by that execution.

Each call to `start` creates an execution session. The `output` callback receives printed output, `onDone` receives the completion result, and `maxSteps` can override the default instruction budget.

## Front-end and preview APIs

### Validate code without running it

`TranslationModule.Check(source)` performs lexing, parsing, and static analysis without executing the program.

```lua
local result = TranslationModule.Check([[
print("Hello, world!")
]])

print("Valid:", result.Success)

for _, issue in result.Results do
    warn(issue.ErrorType, issue.Message, issue.Line, issue.Column)
end
```

The result contains:

- `Success`: whether the source passed the front-end checks.
- `Results`: diagnostic records with fields such as `ErrorType`, `Message`, `Line`, `Column`, and `Text`.

### Generate Luau preview text

`TranslationModule.TranslatePythonToLua(source, root)` parses and analyzes the source, then asks `LuauGenerator` to produce Luau text.

```lua
local result = TranslationModule.TranslatePythonToLua([[
def greet(name):
    print("Hello", name)

greet("Roblox")
]])

if result.Success then
    print(result.Code)
else
    for _, issue in result.Results do
        warn(issue.ErrorType, issue.Message, issue.Line, issue.Column)
    end
end
```

The optional `root` argument is a Luau expression used by generated code when referring to the PyRunner GUI/module root. The returned `Code` is preview output only. `start` and `Run` continue to execute the AST through the interpreter; they do not execute the generated preview.

## Editor interface

The client interface includes:

- **Run / Stop:** execute or stop the active tab's program.
- **Clear / Clear Output:** clear source or the active tab's output.
- **Tabs:** maintain separate source, output, status, and execution state for each session.
- **Split panes:** display up to three editor panes at once.
- **Run all / Stop all:** operate across open tabs.
- **Input prompts:** Python `input()` can request text through the terminal UI.
- **Syntax highlighting:** color Python tokens in the editor.
- **Autocomplete:** provide suggestions using bundled completion and Roblox API/member data.
- **Code folding:** collapse and expand indented blocks.
- **Luau preview:** inspect generated Luau without changing the normal execution path.
- **File explorer and search:** browse and search the UI's supported source/script entries.
- **Window controls:** move, resize, minimize, maximize, close, and reopen the interface.

The UI and exact interactions may change as the project develops.

## Language coverage

The current implementation covers many common Python constructs. The following is a feature-area guide, not a claim of full Python compatibility:

- **Values and expressions:** numeric, string, boolean, and `None` values; arithmetic, comparison, boolean, bitwise, and augmented operators; calls; attributes; indexing; slicing; and formatted strings.
- **Collections:** lists, tuples, dictionaries, sets, and frozensets; common methods; unpacking; and list, set, and dictionary comprehensions.
- **Control flow:** `if` / `elif` / `else`, `while`, `for`, `break`, `continue`, `pass`, and `del`.
- **Functions:** definitions, return values, defaults, positional and keyword arguments, `*args`, `**kwargs`, keyword-only arguments, lambdas, closures, and recursion.
- **Scope:** local-name analysis, `global`, and `nonlocal`.
- **Classes:** class definitions, inheritance, instances, bound instance methods, supported special methods, properties, `classmethod`, and `staticmethod`.
- **Exceptions:** `raise`, `try`, `except`, `else` / `finally` behavior where implemented, and Python-style exception classes.
- **Context managers:** `with` and supported asynchronous context-manager behavior.
- **Iteration:** iterators, generators, `yield`, `yield from`, and lazy iterator helpers such as `map` and `zip`.
- **Coroutines:** `async def`, `await`, and the project's supported asyncio/coroutine functionality.
- **Pattern matching:** `match` / `case` parser and runtime support where implemented.
- **Built-ins:** common conversion, numeric, collection, iteration, inspection, and utility functions.

Some features are partial, and some combinations or edge cases may differ from CPython. Unsupported syntax and operations may produce diagnostics or runtime errors. The implementation and `Core/Tests` are the authoritative references for the current behavior.

## Bundled modules and imports

The loader creates the following modules under `TranslationModule.PythonLibraries`:

| Module | Purpose |
|---|---|
| `builtins` | Core built-in functions and types used by the interpreter |
| `collections` | Additional collection types and helpers |
| `functools` | Functional helpers, including supported partial/caching utilities |
| `io` | Project-provided in-memory and file-like I/O abstractions |
| `itertools` | Iterator-building utilities |
| `json` | JSON encoding and decoding helpers |
| `math` | Mathematical constants and functions |
| `random` | Pseudo-random values, choices, and sampling helpers |
| `string` | String constants and text helpers |
| `time` | Time, clock, timestamp, and date-formatting helpers |

The interpreter also provides `copy` and `asyncio` through its own import handling; they are not separate files in the `Libraries/` directory. These are PyRunner implementations, not the CPython standard library. API coverage and edge-case behavior vary. Imports are restricted to the modules and import forms implemented by the interpreter; for example, do not assume that arbitrary Python modules such as `os` or `sys` are available.

## Roblox integration

Python code can access Roblox globals exposed by the interpreter, including `game`, `workspace`, `script`, `Enum`, `Instance`, `task`, and supported Roblox datatypes.

```python
print(game.Name)
print(workspace)
print(Vector3.new(1, 2, 3))
print(CFrame.new(0, 5, 0))
print(Color3.fromRGB(255, 128, 0))

players = game.GetService("Players")
for player in players.GetPlayers():
    print(player.Name)
```

Roblox objects and methods are accessed through the interpreter's Roblox integration and API/member metadata. Calls use Python's dot-and-parentheses syntax, not Luau's colon syntax. The exact members available depend on the object, Roblox API behavior, and the current integration.

## Architecture

Normal execution follows this path:

```text
Python source
    |
    v
Lexer          tokenizes source
    |
    v
Parser         builds the AST
    |
    v
Analyzer       resolves names and reports static diagnostics
    |
    v
Interpreter    evaluates the AST using Luau runtime values
    |
    v
Client         displays output, prompts, and execution status
```

The preview path is separate:

```text
Python source -> Lexer -> Parser -> Analyzer -> LuauGenerator -> preview text
```

The generated preview is not used by `TranslationModule.start` / `Run` to execute programs.

## Repository layout

```text
PyRunner-main/
├── Loader                 Remote loader and module download map
├── Client                 Client GUI, editor sessions, and execution controls
├── Translation            Public interpreter/front-end API
├── CodeEditor             Editor behavior
├── Autocomplete           Completion engine
├── Folding                Code folding
├── Highlighter            Syntax highlighting
├── SearchBar              Search UI
├── FileExplorer           File explorer UI
├── RobloxApi              Roblox API metadata
├── RobloxMembers          Roblox member metadata
├── LuauPreview            Luau preview UI
├── Core/
│   ├── AST                AST definitions
│   ├── Lexer              Tokenizer
│   ├── Parser             Parser
│   ├── Analyzer           Static analysis
│   ├── Runtime            Runtime value/model support
│   ├── Interpreter        AST interpreter
│   ├── Numbers            Numeric representation/helpers
│   ├── Coroutines         Coroutine and generator support
│   ├── Match              Pattern-matching support
│   ├── LuauGenerator      Python-to-Luau preview generator
│   ├── PreviewBuiltins    Helpers for generated preview code
│   └── Tests              Interpreter test suite
└── Libraries/
    ├── builtins
    ├── collections
    ├── functools
    ├── io
    ├── itertools
    ├── json
    ├── math
    ├── random
    ├── string
    └── time
```

## Running the tests

With the module hierarchy loaded, run the test suite through the interpreter module:

```lua
local TranslationModule = PyRunnerRequire(
    PyRunnerGui:WaitForChild("TranslationModule")
)
local Tests = PyRunnerRequire(
    TranslationModule:WaitForChild("Tests")
)

local passed, total, failures = Tests(
    PyRunnerRequire(TranslationModule:WaitForChild("Interpreter"))
)

print(passed .. "/" .. total .. " tests passed")
for _, failure in failures do
    warn(failure)
end
```

The tests cover selected successful and failing programs, runtime values, language constructs, libraries, and Roblox integration. A passing test suite does not prove full Python compatibility.

## Execution limits and safety

The interpreter currently defines default limits for instruction steps, recursion depth, collection sizes, and text sizes. In the checked-in implementation, the defaults are `3,000,000` steps, depth `100`, `100,000` collection items, and `200,000` text units. A caller can override the instruction budget with `maxSteps`; inspect `Core/Interpreter` for the exact behavior and any future changes.

- The standard GUI workflow runs programs on the client.
- The interpreter's step budget is intended to help catch runaway execution, such as an infinite loop.
- Stop/kill behavior is cooperative and depends on interpreter scheduling.
- These limits are not an operating-system sandbox and do not make untrusted code safe.
- Python code can interact with the Roblox objects exposed to it. Treat scripts as trusted code.
- The remote loader downloads and compiles Luau source. Verify the source before running it.

## Contributing

Useful contributions include:

1. Improving lexer, parser, AST, and analyzer behavior.
2. Implementing or fixing interpreter/runtime operations.
3. Expanding built-ins and bundled modules.
4. Improving Roblox integration and API/member metadata.
5. Improving autocomplete, syntax highlighting, folding, search, and editor usability.
6. Adding focused regression tests to `Core/Tests`.
7. Keeping the loader's generated hierarchy and remote URL map synchronized with repository files.

When changing language behavior, add tests for successful cases and relevant failure cases. Keep direct interpreter execution distinct from the optional generated Luau preview.
