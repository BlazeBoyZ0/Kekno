# Kekno Language Guide

This guide documents the language as it stood at the final language-development baseline, **0.6.3**. The repository's 1.0.0 version is an archival/documentation marker, not a claim that later planned features were implemented.

Kekno source statements end with `~`. Blocks use braces.

## 1. Values and variables

Kekno supports integer, floating-point, string, character, boolean, and nil values.

```kekno
let count = 12 ~
let ratio = 3.5 ~
let title = "Kekno" ~
let initial = 'K' ~
let enabled = true ~
let nothing = nil ~

const answer = 42 ~
echo count ~
echo title ~
```

Use `let` for variables and `const` for constants. The language also supports typed declarations and typed collections.

## 2. Arrays

Arrays are written with square brackets and can be indexed and sliced.

```kekno
let numbers = [10, 20, 30, 40] ~

echo numbers[0] ~
echo numbers[-1] ~
echo numbers[1:3] ~
echo numbers[::-1] ~

numbers.push(50) ~
numbers.insert(ind=1, val=15) ~
echo numbers.pop() ~
echo numbers ~
```

Array methods include operations such as `push`, `pop`, `insert`, `remove`, `contains`, `index_of`, `reverse`, `clear`, `sort`, `slice`, and `join`.

## 3. Maps

Maps use key-value pairs inside braces. Square brackets access a value by key.

```kekno
let user = {
    "name": "BBZ",
    "age": 15
} ~

echo user["name"] ~
user["age"] = 16 ~
user.put(key="active", val=true) ~

echo user.keys() ~
echo user.values() ~
echo user.length ~
```

Map keys support scalar types. Maps preserve insertion order. Methods include `put`, `get`, `contains`, `remove`, `keys`, `values`, and `clear`.

## 4. Conditions and loops

```kekno
let score = 82 ~

if (score >= 90) {
    echo "Excellent" ~
} else if (score >= 75) {
    echo "Good" ~
} else {
    echo "Keep practising" ~
} ~

let i = 0 ~
while (i < 3) {
    echo i ~
    i++ ~
} ~

for (let n in 0:10:2) {
    echo n ~
} ~
```

The range form is `start:end:step`; the end is exclusive. `halt` exits a loop and `skip` moves to its next iteration.

## 5. Tasks and callbacks

Functions are declared with `task`, and values are returned with `give`.

```kekno
task add(a, b) {
    give a + b ~
} ~

echo add(4, 5) ~

let values = [1, 2, 3, 4] ~
let doubled = values.map(task(x) {
    give x * 2 ~
}) ~

let even = values.filter(task(x) {
    give x % 2 == 0 ~
}) ~

let total = values.reduce(task(acc, x) {
    give acc + x ~
}, 0) ~

echo doubled ~
echo even ~
echo total ~
```

Tasks can be passed as values and used as callbacks. The collection operations shown above return transformed results rather than requiring a manual loop.

## 6. Strings

Strings use double quotes; character literals use single quotes. String operations include indexing, slicing, concatenation, comparison, and common transformations.

```kekno
let message = "Hello, Kekno" ~
echo message.length ~
echo message[0] ~
echo message.upper() ~
echo message.lower() ~
echo message[0:5] ~
```

## 7. Structs

Struct-like types are declared with `build`. Structs provide named fields and can define methods.

```kekno
build Point {
    let x: int
    let y: int

    task sum() {
        give self.x + self.y ~
    }
} ~

let point = Point(x=3, y=4) ~
echo point.x ~
echo point.sum() ~
```

Structs support typed fields, visibility modifiers, construction, methods, and the operator overloads implemented by the language. Struct values use value-copy behavior.

## 8. Error handling

Kekno provides `test`, `flinch`, `drop`, and `atlast` constructs for handling runtime errors and cleanup.

```kekno
test {
    echo 10 / 0 ~
} flinch (err) {
    echo err ~
} atlast {
    echo "Finished" ~
} ~
```

Use the error-handling form supported by the compiler for the operation being guarded. `drop` is the explicit error-propagation construct.

## 9. Modules

The `grab` keyword loads another Kekno module. An alias can be used when importing a module.

```kekno
grab math_tools as math ~

echo math.someFunction(5) ~
```

A module is resolved from the module search locations used by the runtime. The imported module must exist and expose the requested public member.

## 10. Operators

The language includes arithmetic operators (`+`, `-`, `*`, `/`, `%`, `^`), comparisons (`==`, `!=`, `<`, `<=`, `>`, `>=`), logical operators (`and`, `or`, `not`, `!`), and increment/decrement and compound-assignment forms. Struct operator overloading is supported where implemented by the runtime.

## 11. Built-in functions and collection helpers

The tested built-in surface includes helpers such as:

- `size(value)` — size of supported strings and collections.
- `keys(map)` and `values(map)` — map keys and values.
- `has(collection, value)` — membership check.
- `scan(value)` — reports the runtime type.
- Numeric helpers including `abs`, `floor`, `ceil`, `sqrt`, and `clamp`.

Collection methods include higher-order `map`, `filter`, and `reduce` for arrays and maps.

## 12. Interpreter workflow

Build with CMake, then run `kekno` with no arguments to enter the REPL, or pass a source-file path to execute a program:

```sh
cmake -S . -B build
cmake --build build
./build/kekno
./build/kekno examples/hello.kn
```

This guide is a practical overview of the final implemented language surface, not a promise of compatibility with features that appeared only in the unfinished roadmap.
