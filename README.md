# PyRunner

**A Python interpreter built for Roblox.**

PyRunner is an experimental Python execution environment built entirely with Roblox Luau. It brings a Python-style coding experience into Roblox, featuring a custom code editor, syntax highlighting, multiple tabs, and an interpreter that executes Python code directly.

> **Status:** ALPHA — Missing libraries and important features.

## Features

### Python Interpreter
- Custom Python lexer, parser, and AST.
- Direct interpretation of Python code without translating it into Luau.
- Independent execution environments for each run.
- Variable scopes and function execution.
- Python-style error reporting with line and column information.
- Execution limits to help prevent runaway programs.
- Ability to stop running programs.

### Code Editor
- Python syntax highlighting.
- Line numbering.
- Code folding.
- Automatic text scaling.
- Scrollable editing area.
- Multiple editor tabs.
- Split-pane editing.

### Execution Environment
- Dedicated output console for each tab.
- Run and stop controls.
- Clear code and clear output options.
- Execution status reporting.
- Execution time reporting.
- `Ctrl + Enter` keyboard shortcut to run code.
- Up to three visible editor panes.

### Python Libraries

PyRunner includes its own Python library modules:

| Module | Description |
|---|---|
| `math` | Mathematical functions and constants |
| `random` | Random number generation |
| `string` | String utilities |
| `time` | Time-related functionality |
| `functools` | Functional programming utilities |
| `builtins` | Built-in Python functions |

Additional Roblox functionality is available through Roblox APIs and data types.

## Example

Write Python code directly inside the PyRunner editor:

\`\`\`python
def add(a, b):
    return a + b

for i in range(3):
    print(f"{i} + 10 = {add(i, 10)}")
\`\`\`

Output:

\`\`\`text
0 + 10 = 10
1 + 10 = 11
2 + 10 = 12
\`\`\`

## Architecture

PyRunner is written in Luau and uses a custom interpreter pipeline.

\`\`\`text
Python Source Code
        |
        v
      Lexer
        |
        v
      Parser
        |
        v
       AST
        |
        v
     Analyzer
        |
        v
    Interpreter
        |
        v
   Execution Output
\`\`\`

### Core Modules

| Module | Responsibility |
|---|---|
| `AST` | Creates and traverses syntax tree nodes |
| `Lexer` | Converts source code into tokens |
| `Parser` | Parses tokens into an AST |
| `Analyzer` | Analyzes the parsed program |
| `Interpreter` | Executes the Python program |
| `Runtime` | Provides Python runtime functionality |
| `Numbers` | Handles Python numeric behavior |
| `Coroutines` | Supports coroutine functionality |
| `Match` | Supports pattern matching |
| `Tests` | Interpreter tests |

The interpreter walks the parsed syntax tree directly. It does not rely on Python-to-Luau translation or `loadstring` to execute Python programs.

## Roblox Integration

PyRunner is designed to operate inside Roblox experiences.

It provides access to Roblox functionality, including:
- `game` and `workspace`
- `Instance`
- `task`
- Roblox data types such as `Vector3`, `CFrame`, and `Color3`
- Roblox services and their APIs

## Interpreter API

The main entry point is `TranslationModule`.

### Run Python Code

\`\`\`lua
local TranslationModule = require(path.To.TranslationModule)

local handle = TranslationModule.start([[
print("Hello from Python!")
]], {
    output = function(line)
        print(line)
    end,

    onDone = function(success, message)
        print(success, message)
    end,

    maxSteps = 3000000
})
\`\`\`

### Stop Execution

\`\`\`lua
handle:Stop()
\`\`\`

### Check Python Code

PyRunner can parse and analyze source code without executing it:

\`\`\`lua
local result = TranslationModule.Check([[
print("Hello, world!")
]])

print(result.Success)

for _, issue in result.Results do
    print(issue.ErrorType, issue.Message)
    print(issue.Line, issue.Column)
end
\`\`\`

## Installation

1. Download or clone this repository.
2. Open your Roblox Studio experience.
3. Place the `PyRunner` ScreenGui inside `StarterGui`.
4. Make sure its child scripts and ModuleScripts retain their original hierarchy.
5. Run the experience to launch PyRunner.

PyRunner is currently designed as a Roblox GUI application and requires a Roblox client environment.

## Project Status

PyRunner is an ongoing experimental project.

The interpreter, runtime, editor, and standard-library implementations are actively being developed. Python compatibility is not complete, and some Python syntax and standard-library functionality may not yet be implemented.

## Disclaimer

PyRunner is not CPython and does not execute native Python bytecode. It implements a Python-like language using a custom Luau interpreter.

**Built with Luau for Roblox.**
