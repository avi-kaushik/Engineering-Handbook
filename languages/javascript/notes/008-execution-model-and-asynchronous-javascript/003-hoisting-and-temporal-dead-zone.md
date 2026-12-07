# 003 — Hoisting & Temporal Dead Zone

> **One-line takeaway:** Nothing moves. When a scope is entered, **all** its declarations
> get bindings **before** any statement runs. Declarations differ only in **when the binding
> is initialised**: functions immediately (with their object), `var` immediately (with
> `undefined`), and `let`/`const`/`class` only when their declaration executes. The gap is
> the **TDZ**.

Basics (scope, redeclaration, `const` vs freeze, loop bindings) live in
[var, let & const](../002-fundamentals/002-var-let-const.md). This note goes deeper into the
**mechanism**: declaration instantiation, initialisation state and the TDZ.

---

## 1. The Real Meaning of "Hoisting"

"Hoisting" is **informal** terminology; the spec never uses it. What the spec defines is
**declaration instantiation**: on entering a script, module, function or block, the engine
scans that scope's declarations and creates bindings in its Environment Record.

```text
Every binding goes through:     CREATE ──► INITIALISE ──► (assign / read / write)
                                   │            │
var                             at entry     at entry (undefined)
function declaration            at entry     at entry (function object)
let / class                     at entry     when the declaration line executes
const                           at entry     when the declaration line executes (must have initializer)
```

Observed "hoisting" behaviour = **a binding exists before its line runs**. Whether you can
**use** it depends on whether it is initialised yet. Engines are free to implement this
lazily; the observable result is what is fixed
([001 §3](001-execution-contexts-and-call-stack.md#3-preparation--execution-the-two-phases)).

---

## 2. What Gets Hoisted — The Full Comparison

| Declaration | Binding created | Initialised | Access before the line | Notes |
|---|---|---|---|---|
| `var x = 1` | Scope entry (function/script) | Scope entry → `undefined` | Reads `undefined` | Assignment `= 1` happens on its line |
| `let x = 1` | Scope entry (block) | On its line | `ReferenceError` (TDZ) | `let x;` initialises to `undefined` on its line |
| `const x = 1` | Scope entry (block) | On its line | `ReferenceError` (TDZ) | Initializer required; never reassignable |
| `function f() {}` | Scope entry | Scope entry → **function object** | Callable | Block-level declarations: see §5 |
| `var f = function () {}` | Like `var` | `undefined` | `f()` → **`TypeError`** (not a function) | Function created on its line |
| `let/const f = function () {}` | Like `let` | On its line | `ReferenceError` | |
| `const f = () => {}` | Like `const` | On its line | `ReferenceError` | Arrows are just expressions |
| `class C {}` | Scope entry (block) | On its line | `ReferenceError` | Behaves like `let`; class bodies are strict |
| `import { x } from "./m.js"` | Module linking, **before any module code** | Live binding to the exporter's binding | Works if the exporter's binding is initialised | Imported `let`/`const` in a cycle can still be in TDZ |

**Do not say "`let` and `const` are not hoisted."** Their bindings provably exist at
scope entry. Otherwise an inner `let` couldn't **shadow** an outer one before its line
(§3 example). They are created early but initialised late.

---

## 3. The Temporal Dead Zone

**TDZ** = the time between **entering a scope** (binding created) and **completing
the binding's initialisation**. Any read **or write** of the binding during that time
throws `ReferenceError`.

```text
 { ─────────────────────────────── block / function / script entered
   │  binding `x` CREATED, state = uninitialised
   │  ░░░░░░░░░░░░░ TDZ ░░░░░░░░░░░░░   x → ReferenceError (read, write, typeof)
   │
   let x = compute();   ← initializer evaluated FIRST (still TDZ), then binding initialised
   │  ████████ valid ████████            x → value
 } ─────────────────────────────── scope exits
```

It is **temporal** (about execution time), not positional (about source position):

```js
function readLater() { return value; } // written ABOVE the declaration
let value = 42;
console.log(readLater()); // 42: called AFTER initialisation, so fine
```

### TDZ vs unresolvable identifier

| | TDZ binding | Unresolvable (undeclared) name |
|---|---|---|
| Binding exists? | Yes, uninitialised | No, in any environment |
| Read | `ReferenceError: Cannot access 'x' before initialization` | `ReferenceError: x is not defined` |
| `typeof` | **Throws** | `"undefined"` |
| Sloppy-mode assignment | Throws | Creates a global property (strict: throws) |

The error messages (V8 wording shown) tell you which case you are in.

### Shadowing: the inner binding wins from the very start

```js
let theme = "dark";
{
  console.log(theme); // ReferenceError: NOT "dark"
  let theme = "light";
}
```

On block entry, the block record gets its own `theme`. Lookup stops at the **first record
that has the name**, even though it is uninitialised. It never falls through to the outer
`"dark"`. Same reason `let x = x;` throws: the right side reads the inner, uninitialised `x`.

---

## 4. Why the TDZ Exists

| Design goal | How TDZ helps |
|---|---|
| No silent reads of "not yet" variables | `var` returns `undefined` and the bug propagates; TDZ throws at the faulty line. |
| Surface declaration-order mistakes | Using a binding before its setup is almost always a bug; now it is loud. |
| Make `const` meaningful | A `const` must never be observed holding two values (`undefined`, then its real value). |
| Predictable lexical scoping | A name inside a block always means **that block's** binding, from its first line. |

**It does not catch all initialisation bugs.** A function that reads a binding is only
checked when it **runs**. Code paths that never execute before initialisation pass. Logic
errors like using a wrong default are also out of scope.

---

## 5. Tricky Cases

### `var` reads `undefined`; function expressions via `var` throw `TypeError`

```js
console.log(count);  // undefined
console.log(greet);  // undefined
greet();             // TypeError: greet is not a function
var count = 1;
var greet = function () { return "hi"; };
```

### Function vs `var` of the same name

```js
console.log(typeof f); // "function": function declaration initialised at entry
var f = 1;             // `var f` adds nothing at entry; this line assigns 1
function f() {}
console.log(typeof f); // "number"
```

### Default parameters: left-to-right, with their own TDZ

```js
function ok(a, b = a * 2) { return [a, b]; }
ok(3);                                  // [3, 6]

function bad(a = b, b = 1) { return a; }
bad();                                  // ReferenceError: b is still in TDZ when a's default runs
```

Parameters are initialised in order. A default can see **earlier** parameters only. When
defaults exist, the body's `var`s live in a separate environment from the parameters.

### Block-level function declarations

In **strict** code (modules, classes, `"use strict"`), a function declared inside a block
is scoped to that block and initialised at block entry. In **sloppy** scripts, legacy
web-compatibility rules (Annex B) also create a `var`-like binding in the enclosing
function, assigned when the block is evaluated. Avoid relying on it. Declare functions at
function/module level or use `const f = …` inside blocks.

### `const`: binding fixed, object mutable

```js
const cfg = { retries: 1 };
cfg.retries = 3;   // OK: mutates the object
cfg = {};          // TypeError: Assignment to constant variable.
```

(Freezing and nested objects: [var, let & const §4](../002-fundamentals/002-var-let-const.md#4-critical-distinction--const-vs-immutability).)

### Scripts vs modules vs strict mode

| Aspect | Classic script | ES module |
|---|---|---|
| Top-level `var` / functions | Become global object properties | Module-scoped |
| Strict mode | Opt-in | Always |
| Imports | n/a | Bindings created and **linked before any module code runs** |
| `let` in another script | Shared global lexical record; may clash (`SyntaxError`, whole script skipped) | Isolated per module |

Strict mode does not change TDZ behaviour (it always throws). It does change undeclared
assignment (throws instead of creating a global) and block-function semantics.

---

## 6. Active Recall — Predict Before Expanding

### A. When does each binding become usable?

```js
console.log(typeof a, typeof b);
var a = 1;
function b() {}
console.log(typeof c);
let c = 3;
```

<details>
<summary>Show answer & reason</summary>

Logs `undefined function`, then throws `ReferenceError` at `typeof c`.
At script entry: `a` → `undefined`, `b` → function object, `c` → created, uninitialised.
`typeof` only protects **unresolvable** names; `c` resolves to a TDZ binding.

</details>

### B. Shadowing across a function boundary

```js
const x = "outer";
function show() {
  console.log(x);
  if (false) { var x = "never"; }
}
show();
```

<details>
<summary>Show answer & reason</summary>

`undefined`. `var` ignores the `if` block and is instantiated in `show`'s scope as
`undefined`, shadowing the outer `x`. The assignment never executes. With `let` inside the
`if`, the binding would belong to the never-entered block and the log would print `"outer"`.

</details>

### C. TDZ is about time

```js
function getLimit() { return limit; }
try { getLimit(); } catch (e) { console.log(e.constructor.name); }
const limit = 10;
console.log(getLimit());
```

<details>
<summary>Show answer & reason</summary>

`ReferenceError`, then `10`. The same function body throws or succeeds depending only on
**when** it runs relative to `limit`'s initialisation.

</details>

**Previous:** [002 — Web APIs, Task Queues & Event Loop](002-web-apis-task-queues-and-event-loop.md).
**Next:** [004 — JavaScript Execution Architecture](004-javascript-execution-architecture.md).

---

## 7. Quick Recall — Interview One-Liners

| Question | Crisp answer |
|---|---|
| **What is hoisting, really?** | Declaration instantiation: bindings are created at scope entry, before statements run. Nothing moves. |
| **Are `let`/`const` hoisted?** | Their bindings are created at entry but stay uninitialised until the declaration executes. |
| **What is the TDZ?** | The period from scope entry until a lexical binding is initialised; any access throws `ReferenceError`. |
| **Why does `var` give `undefined` but `let` throws?** | `var` is initialised at entry; `let` is not. TDZ was designed to make early access loud. |
| **`typeof undeclared` vs `typeof` in TDZ?** | `"undefined"` vs `ReferenceError`. |
| **Why does calling a `var` function expression early throw `TypeError`?** | The binding exists and holds `undefined`; calling `undefined` is a type error. |
| **Why can an inner `let` break access to an outer variable?** | Lookup stops at the inner record, which already has the (uninitialised) name. |
| **Is TDZ positional or temporal?** | Temporal: a function written above the declaration works if called after initialisation. |
| **Default parameter `(a = b, b = 1)`?** | `ReferenceError`: parameters initialise left-to-right with their own TDZ. |
| **Are imports hoisted?** | Imports are linked before any module code runs; values are live bindings to the exporter. |
| **Does `const` make data immutable?** | No: it fixes the binding; the object can still change. |
| **Does strict mode affect TDZ?** | No; it changes undeclared assignment and block function scoping. |
