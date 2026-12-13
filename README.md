# PyRunner

**An experimental Python-style interpreter and code environment for Roblox.**

PyRunner implements a Python lexer, parser, abstract syntax tree, analyzer, runtime, and interpreter in Luau, then presents them in a Roblox client GUI. It does not translate Python into Luau for execution and does not execute CPython bytecode. Programs are parsed and walked directly by the interpreter while the user remains inside Roblox Studio or a Roblox experience.

> **Alpha status:** The project is actively evolving. Python compatibility is partial, and standard-library and language coverage should be treated as experimental.

## What Is Included

- A hand-written Python lexer and recursive-descent parser.
- AST construction and static name analysis.
- Direct tree-walking interpretation in Luau.
- Python values, containers, classes, exceptions, operators, functions, generators, and coroutines.
- Big-integer and floating-point numeric behavior.
- Built-in functions and several Python-style library modules.
- Roblox object exposure and Roblox datatype support.
- A dark-theme Python editor with syntax highlighting, line numbers, and indentation folding.
- Multiple editor tabs, independent output sessions, split panes, and run/stop controls.
- A remote loader that builds the complete `ScreenGui` and module hierarchy from the repository.

## Quick Start

### Run the loader in Roblox Studio

1. Enable **Game Settings > Security > Allow HTTP Requests** for the place.
2. Open the Studio command bar.
3. Run:

   ```lua
   loadstring(game:HttpGet(
       "https://raw.githubusercontent.com/Roomy91827/PyRunner/refs/heads/main/Loader"
   ))()
   ```

4. The loader creates a `StarterGui.PyRunner` hierarchy, downloads the source modules, compiles them, and starts the client LocalScript.
5. Type Python code in the editor and press **Run** or **Ctrl+Enter**.

The loader is the intended installation path: it assembles the GUI and module hierarchy at runtime instead of requiring a pre-exported `.rbxm` model.

### Run a program from Luau

The `TranslationModule` is the embedded interpreter entry point.

```lua
local TranslationModule = require(path.To.TranslationModule)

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

`start` and `Run` are aliases. The returned handle has `:Stop()` to stop execution and `:Kill()` to stop execution, cancel suspended threads, and disconnect Roblox connections created by the program.

### Check code without running it

```lua
local result = TranslationModule.Check([[
print("Hello, world!")
]])

print(result.Success)
for _, issue in result.Results do
    print(issue.ErrorType, issue.Message)
    print(issue.Line, issue.Column)
end
```

`Check` runs lexing, parsing, and static analysis but does not execute the program.

## Editor and Runtime UI

- **Run / Ctrl+Enter:** Start the current session.
- **Stop:** Stop the current session.
- **Clear:** Clear the editor for the active tab.
- **Clear Output:** Remove output lines for the active session.
- **Split:** Add another visible editor pane, up to three panes.
- **Tabs:** Create, rename, close, and switch between independent sessions.
- **Tab menu:** Run or stop all tabs.
- **Window controls:** Minimize, maximize, close, drag, and resize the application.
- **Reopen:** Restore PyRunner after the window is closed.

Every tab has its own source text, output history, execution status, running handle, and output scroll state. Closing or stopping a program affects only its tab; split panes make multiple active tabs visible at once.

The code editor provides Python-aware syntax colors, selection/caret rendering, automatic text scaling, scrolling, line numbers, and indentation-based fold/unfold markers.

## Supported Language Areas

Coverage is implemented and tested incrementally rather than by a CPython compatibility target. The repository currently includes support for many common constructs, including:

- Assignments, unpacking, tuple/list/dict/set literals, indexing, and slicing.
- `if`, `elif`, `else`, `while`, `for`, `break`, `continue`, `pass`, and `del`.
- Function definitions, default arguments, `*args`, `**kwargs`, lambda expressions, closures, `global`, `nonlocal`, and recursion.
- Classes, inheritance, instance attributes, methods, special methods, `isinstance`, and `issubclass`.
- `try`, `except`, `finally`, `raise`, exception classes, and exception-as-variable handling.
- `with` context managers.
- `async def`, `await`, generators, `yield`, `yield from`, async iteration, and `async with`.
- Pattern matching infrastructure.
- Formatted strings and format specifications.
- List, tuple, dict, set, and frozenset operations.
- Iterators and built-ins such as `range`, `enumerate`, `zip`, `map`, `filter`, `all`, `any`, `sum`, `min`, `max`, `sorted`, and `reversed`.

Some constructs are still unsupported or incomplete. In particular, this is an alpha implementation: syntax and library behavior may differ from CPython, and unsupported features are expected to produce explicit parser or interpreter errors.

## Libraries

### Built-in Module

The `builtins` implementation provides core functions and types, including:

`abs`, `all`, `any`, `bool`, `dict`, `enumerate`, `filter`, `float`, `frozenset`, `hex`, `int`, `isinstance`, `issubclass`, `len`, `list`, `map`, `max`, `min`, `oct`, `pow`, `range`, `reversed`, `round`, `set`, `sorted`, `str`, `sum`, `tuple`, `type`, `zip`, and integer/byte formatting helpers.

### Python-style Libraries

| Module | Scope |
|---|---|
| `math` | Constants and math functions including trig, logarithms, factorial, integer square root, gamma, error, floating-point, and summation helpers |
| `random` | Seedable pseudo-random state and random choices, ranges, distributions, shuffling, bytes, and sample helpers |
| `string` | ASCII constants and string operations such as formatting, splitting, joining, classification, padding, slicing, conversion, and translation |
| `time` | Clocks, timestamps, date structures, formatting/parsing, sleeping, timezone helpers, and performance clocks |
| `functools` | `reduce`, `partial`, `lru_cache`, `cache`, `cached_property`, `cmp_to_key`, `singledispatch`, `wraps`, and update-wrapper helpers |
| `copy` | Shallow and deep copy support |
| `asyncio` | Coroutine scheduling, tasks, locks, queues, waits, timeouts, sleeps, and selected event-loop primitives |

Import forms tested by the interpreter include `import math`, `import random`, `from math import sqrt`, and aliases such as `import math as m`.

## Roblox Integration

The interpreter exposes Roblox globals and permits Roblox data types instead of executing ordinary Luau syntax. For example:

```python
print(game.Name)
print(workspace)
print(Vector3.new(1, 2, 3))
print(CFrame.new(0, 5, 0))
print(Color3.fromRGB(255, 128, 0))

for player in game:GetService("Players"):GetPlayers():
    print(player.Name)
```

Accessible Roblox areas include `game`, `workspace`, `task`, Roblox services, Instances, Vector3, CFrame, Color3, and other Roblox-created values. Roblox syntax remains Luau syntax, so code such as `game:GetService("Players")` is represented by normal Luau objects behind the interpreter; it must not be mixed with Luau colon syntax in Python source.

## Repository Structure

```text
Loader                 Downloads sources and builds the complete Roblox hierarchy
Client                 LocalScript for the GUI, tabs, output, controls, and sessions
CodeEditor             RichText Python highlighting and text-box caret/selection logic
Folding                Indentation folding and hidden-block state management
Translation            Public interpreter entry point (start, Run, and Check)

Core/
  AST                  AST node definitions and interpreter error helpers
  Lexer                Python source tokenization
  Parser               Recursive-descent parser
  Analyzer             Binding collection and static name-resolution checks
  Runtime              Python containers, truth rules, indexing, repr, and metatypes
  Numbers              Integer magnitude and numeric behavior
  Interpreter          Execution engine and Roblox/Python integration
  Coroutines           Generators and asyncio scheduling primitives
  Match                Pattern-matching helpers
  Tests                Embedded interpreter test suite

Libraries/
  builtins             Core Python functions and constructors
  math                 Mathematical library
  random               Random generation library
  string               String constants and helpers
  time                 Time and date library
  functools            Functional-programming helpers

README.md              Project documentation
```

## Execution Pipeline

```text
Python source
     |
     v
Lexer        tokenizes indentation, strings, operators, and keywords
     |
     v
Parser       builds AST nodes with Python operator precedence
     |
     v
Analyzer     resolves names and diagnostics
     |
     v
Runtime      implements Python containers and values
     |
     v
Interpreter  walks the AST in isolated stateful execution sessions
     |
     v
Client UI    prints output and reports success, errors, and status
```

Every `start` call creates a separate execution state with its own scopes and resources. The interpreter applies limits for source size, instructions, recursion depth, collection size, and text size. Defaults include a 3,000,000-instruction budget, 200,000-character/text limit, 100,000-item limit, and maximum recursion depth of 100. Callers may raise or lower `maxSteps`, subject to the fixed safety limits.

## Running the Tests

`Core/Tests` exports a runner function:

```lua
local Tests = require(path.To.TranslationModule.Tests)
local passed, total, failures = Tests(require(path.To.TranslationModule.Interpreter))

print(passed .. "/" .. total)
for _, failure in failures do
    print(failure)
end
```

The suite runs interpreter cases with a 50,000-step limit and waits up to five seconds for asynchronous completion. Cases cover expressions, control flow, functions, classes, containers, exceptions, imports, Roblox globals, numeric behavior, libraries, and representative unsupported syntax.

## Important Limitations

- PyRunner is not CPython and has no native Python virtual machine or bytecode.
- It does not implement the complete Python language or standard library.
- A few features intentionally remain incomplete or unsupported, including package/module loading outside the supplied libraries and comprehensive list/dict/set comprehensions.
- Python source is executed on the Roblox client in the GUI workflow.
- HTTP access is needed for the remote loader and for downloading modules; Roblox network permissions and Studio security settings apply.
- Execution limits protect the client experience but are not equivalent to OS process isolation.
- `stop` requests are cooperative; `kill` additionally cancels suspended threads and disconnects recorded Roblox connections.
- Python/Roblox behavior may differ around memory, precision, threads, garbage collection, and API availability.

## Contributing

This repository is an experimental Luau implementation rather than a standard Python package. Useful contributions usually include:

1. Adding or correcting parser and AST behavior.
2. Expanding interpreter nodes and runtime methods.
3. Implementing focused standard-library modules or built-ins.
4. Adding cases to `Core/Tests`.
5. Improving analyzer diagnostics and source locations.
6. Maintaining compatibility between `Loader`, `Translation`, and the GUI hierarchy.

New interpreter behavior should be accompanied by an appropriate case in `Core/Tests`, because the suite checks both successful output and expected failures.
