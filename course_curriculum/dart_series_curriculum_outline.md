# Dart Programming Series — BedarMind (`bedarlabs/yt-dart`)

## Module 1: Foundations & Syntax

### Episode 01: Setup, `main()`, Hello World & Comments (`~6 mins`)
* **Folder:** `01_hello_world/`
* **Topics:**
  * Dart SDK & VS Code setup (or DartPad quick start)
  * Entry point: `void main()` and statement semicolons `;`
  * Printing output (`print()`) and string interpolation (`$variable`, `${expression}`)
  * Single-line (`//`), multi-line (`/* */`), and documentation (`///`) comments

### Episode 02: Variables, Data Types & Type Inference (`~8 mins`)
* **Folder:** `02_variables_data_types/`
* **Topics:**
  * Core types: `int`, `double`, `num`, `String`, `bool`
  * Explicit typing vs. type inference (`var`) vs. `dynamic` (and why to avoid `dynamic` in Flutter)
  * `final` (runtime constant — used heavily in Flutter Widgets) vs. `const` (compile-time constant)

### Episode 03: Null Safety & the `late` Keyword (`~8 mins`)
* **Folder:** `03_null_safety/`
* **Topics:**
  * Non-nullable by default vs. nullable types (`String?`, `int?`)
  * Null-aware operators: `?.` (safe access), `??` (fallback value), `??=` (null assignment), `!` (null assertion)
  * The `late` keyword: deferred initialization (`late final` for controllers in Flutter `State`)

### Episode 04: Operators (`~7 mins`)
* **Folder:** `04_operators/`
* **Topics:**
  * Arithmetic (`+`, `-`, `*`, `/`, `~/` integer division, `%` modulo)
  * Equality & relational (`==`, `!=`, `>`, `<`, `>=`, `<=`)
  * Logical (`&&`, `||`, `!`)
  * Type test operators (`is`, `is!`, `as`)

---

## Module 2: Control Flow & Functions

### Episode 05: Conditionals (`if-else`, Ternary & `switch`) (`~8 mins`)
* **Folder:** `05_conditionals/`
* **Topics:**
  * `if`, `else if`, `else` blocks
  * Ternary operator (`condition ? expr1 : expr2`) — critical for conditional UI rendering in Flutter
  * Modern Dart `switch` statements and `switch` expressions

### Episode 06: Loops (`for`, `for-in`, `while`) (`~7 mins`)
* **Folder:** `06_loops/`
* **Topics:**
  * Standard `for` loop
  * `for-in` loop and `.forEach()`
  * `while` and `do-while` loops
  * Loop control with `break` and `continue`

### Episode 07: Functions & Parameters (`~9 mins`)
* **Folder:** `07_functions/`
* **Topics:**
  * Return types, `void`, and arrow syntax (`=>`) for one-line functions
  * Positional parameters vs. optional positional (`[int? age]`)
  * Named parameters (`{required String title, bool isActive = false}`) — the backbone of Flutter widget constructors
  * Anonymous functions (callbacks) and `typedef` / `VoidCallback`

---

## Module 3: Data Structures & Modularity

### Episode 08: Collections (`List`, `Set`, `Map`) (`~10 mins`)
* **Folder:** `08_collections/`
* **Topics:**
  * `List`: ordered arrays, indexing, `.add()`, `.remove()`, `.map()`, `.where()`, `.toList()`
  * `Set`: unique unordered items (`{1, 2, 3}`)
  * `Map`: key-value pairs (`Map<String, dynamic>` — essential for JSON/API responses)
  * Collection `if`, collection `for`, and spread operator (`...`) inside lists

### Episode 09: Imports, Exports & Multi-File Architecture (`~6 mins`)
* **Folder:** `09_imports_exports/`
* **Topics:**
  * Splitting code across multiple `.dart` files
  * Relative imports vs. package imports
  * Avoiding naming collisions with `as`, `show`, and `hide`
  * Barrel files using `export` (clean project structure for Flutter apps)

---

## Module 4: Object-Oriented Programming (Flutter Focus)

### Episode 10: Classes, Objects & Constructors (`~9 mins`)
* **Folder:** `10_classes_constructors/`
* **Topics:**
  * Defining a `class`, properties, and methods
  * Default constructors with `this.` shorthand
  * Named constructors (`User.fromJson(...)`) and `const` constructors
  * Private members using underscore (`_secretKey`)

### Episode 11: Encapsulation & Inheritance (`~10 mins`)
* **Folder:** `11_inheritance/`
* **Topics:**
  * Getters and setters (`get`, `set`)
  * Extending classes with `extends`, `super` keyword, and `@override` (how `StatelessWidget` & `StatefulWidget` work)
  * Calling parent constructors (`super.key`)

### Episode 12: Abstract Classes, Interfaces & Enums (`~8 mins`)
* **Folder:** `12_abstraction_enums/`
* **Topics:**
  * `abstract class` and enforcing method contracts
  * `implements` vs. `extends`
  * Enhanced `enum`s with properties and methods (great for app states like `Loading`, `Success`, `Error`)

### Episode 13: Mixins & Extensions (`~8 mins`)
* **Folder:** `13_mixins_extensions/`
* **Topics:**
  * Code reuse across unrelated classes using `mixin` and `with` (e.g., `SingleTickerProviderStateMixin`)
  * Restricting mixins with `on`
  * Adding helper methods to existing types using `extension` (e.g., `'hello'.capitalize()`, `context.screenWidth`)

---

## Module 5: Asynchronous Dart & Capstone

### Episode 14: Asynchronous Dart (`Future`, `async/await`, `Stream`) (`~10 mins`)
* **Folder:** `14_async_dart/`
* **Topics:**
  * Why async matters (keeping UI smooth while fetching network data)
  * `Future`, `async`, and `await`
  * Error handling with `try`, `catch`, `finally`
  * Brief intro to `Stream` (`async*`, `yield`, `.listen()`)

### Episode 15: Mini Capstone Project — CLI Task / API Model App (`~10 mins`)
* **Folder:** `15_capstone_project/`
* **Topics:**
  * Combining classes, `Map` JSON parsing (`fromJson`), `List` filtering, `extension` formatting, and `async/await` simulated API calls into one clean multi-file program.

