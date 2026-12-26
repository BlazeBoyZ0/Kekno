# Kekno

> **Kekno 1.0.0 — Final release. Development is complete. No future updates are planned.**

Kekno is a small, custom general-purpose programming language implemented in C++17. It began as a curiosity-driven hobby project and grew into a hands-on exploration of language design, lexing, compilation, bytecode, virtual machines, runtime values, and programming-language architecture.

Kekno is preserved here as a finished learning project. It is not intended to compete with mature languages such as Python, JavaScript, or Lua, and it is no longer under active development.

## Project status

- **Final archive version:** 1.0.0
- **Last language-development baseline:** 0.6.3
- **Status:** Finished / archived
- **Future updates:** None planned
- **Implementation:** C++17
- **Build system:** CMake

Version 1.0.0 is the project's final archival marker and documentation release. It does not imply that the unfinished 0.6.x roadmap items were implemented.

## What is Kekno?

Kekno uses a distinctive syntax in which statements end with `~`. Its implementation includes a lexer, bytecode compiler, bytecode representation, and stack-based virtual machine.

The language grew to include:

- Variables, constants, primitive values, arrays, maps, and strings.
- Functions declared with `task`, and returns with `give`.
- Control flow with `if`, `else`, `while`, and `for`.
- Range iteration and collection operations.
- Struct-like data types declared with `build`, including fields and methods.
- Typed collections and function values.
- Modules through `grab`.
- Error-handling constructs: `test`, `flinch`, `drop`, and `atlast`.
- Arithmetic, comparison, logical, assignment, and supported overloaded operators.

See [Language Guide](docs/LANGUAGE.md) for examples and [Development Roadmap](docs/ROADMAP.md) for the project's version history and unfinished plans.

## Quick example

```kekno
let name = "Kekno" ~
let numbers = [1, 2, 3, 4] ~

task double(x) {
    give x * 2 ~
} ~

let doubled = numbers.map(task(x) {
    give double(x) ~
}) ~

echo "Hello, " + name ~
echo doubled ~
```

## Build

Requirements:
- A C++17 compiler
- CMake 3.10 or newer

On Linux:

```sh
cmake -S . -B build
cmake --build build
```

Run the REPL:

```sh
./build/kekno
```

Run a source file:

```sh
./build/kekno path/to/program.kn
```

Run the test executable:

```sh
./build/test_kekno
```

The executable accepts one source-file path, or starts the interactive REPL when no path is supplied. Type `exit` or `quit` to leave the REPL.

## Documentation

- [Language Guide](docs/LANGUAGE.md) — syntax, data types, functions, collections, structs, control flow, modules, and error handling.
- [Development Roadmap](docs/ROADMAP.md) — completed versions, the original 0.6.x plan, and the final project status.

## Why this project exists

Kekno was created to learn by building. It provided practical experience with C++, lexers, parsers/compiler design, bytecode generation, virtual-machine execution, runtime data structures, testing, Git, GitHub, and iterative software development.

Its purpose has been fulfilled. The repository remains public as a record of that work and as a reference for anyone curious about how a small language implementation is put together.

## Maintenance policy

**This project is finished. There will be no future feature development, bug-fix releases, or planned updates.** The source code, history, and documentation are preserved as-is.

Thanks for taking a look at Kekno.
