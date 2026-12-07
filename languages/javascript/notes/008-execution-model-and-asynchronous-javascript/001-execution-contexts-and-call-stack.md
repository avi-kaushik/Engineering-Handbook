# 001 — Execution Contexts & Call Stack

> **One-line takeaway:** Every piece of running JavaScript runs inside an **execution
> context**. Contexts are **prepared** (bindings created), then **executed** (statements
> run). They are stacked LIFO: the top context runs, callers are suspended, and a context
> leaves the stack when it returns or throws. Leaving the stack does **not** mean the async
> work it started is finished.

---

## 1. Core Mental Model — Three Questions for Any Line of Code

```text
WHICH code is running?          → the running execution context (top of the stack)
WHAT do its names refer to?     → its LexicalEnvironment → outer → … → global
WHO resumes when it finishes?   → the context directly below it on the stack
```

An **execution context** is a specification device that tracks the evaluation of one
piece of code: global script, module or function call. It records what is running, which
environment resolves identifiers, which realm (set of built-ins) applies, and where to
resume. ECMAScript defines it abstractly; engines implement the observable behaviour with
frames, registers, closures and optimised code, not a literal "context object".

Why it is needed: a call must have **its own** parameters and locals, must resolve
outer names **lexically**, and must hand control **back** to its caller at the right point.
The execution context plus the stack answer all three.

| Context kind | Created when | Its environment | `this` at top level |
|---|---|---|---|
| **Global (GEC)** | A classic script is evaluated | The realm's shared **Global Environment Record** | Global object (`globalThis`) |
| **Function** | A function is **called** (not defined) | A new Function Environment Record, outer = where the function was **defined** | Depends on call form / arrow |
| **Module** | An ES module is evaluated | A Module Environment Record, outer = global | `undefined` |
| **`eval`** | Direct/indirect `eval` | Special rules; avoid | Inherits / global |

> **Nuance:** in a browser, **each** `<script>` gets its own script execution context, but
> all classic scripts share **one** Global Environment Record. That is why a top-level
> `let` in one script is visible to a later script.

---

## 2. Global Execution Context — Environment vs Global Object

The **Global Environment Record** is the global scope. It has two parts:

```text
Global Environment Record
├── Object Record  ──► backed by the global object (window / globalThis)
│     holds: top-level var, function declarations, built-ins (Array, setTimeout…)
└── Declarative Record (not visible on the global object)
      holds: top-level let, const, class
```

```js
// Browser classic script
var a = 1;
let b = 2;
console.log(window.a, window.b); // 1 undefined
console.log(a, b);               // 1 2 → both are global *bindings*
```

So: **the global object is one component of the global environment, not the same
thing.** In ES modules and Node.js CommonJS files, top-level declarations are module-scoped
and do not touch the global object at all ([var, let & const §5](../002-fundamentals/002-var-let-const.md#5-edge-cases--globals-strict-mode--loops)).

### What happens when a classic script starts

```text
1. Parse the whole script        → syntax errors stop everything; nothing runs
2. Create script execution context, push it on the stack
3. Global declaration instantiation (preparation):
     · check for conflicts (e.g. a let vs an existing global var → SyntaxError, script never runs)
     · function declarations → binding created AND function object assigned
     · var                   → binding created, initialised to undefined (if new)
     · let / const / class   → binding created, left UNINITIALISED (TDZ)
4. Execute statements top to bottom
5. Script finishes → context popped → stack empty → host may run microtasks / next task
```

---

## 3. Preparation → Execution (the "Two Phases")

"Creation phase" and "execution phase" are an **educational simplification** of what the
spec calls **declaration instantiation** followed by **statement evaluation**. Engines do
not necessarily do two literal passes over your file. They parse ahead of time and may
compile lazily. What the model reliably predicts is **which bindings exist and in what
state** before the first statement runs.

```js
console.log(total);     // ①
console.log(add(2, 3)); // ②
var total = 10;         // ③
let rate = 0.2;         // ④
function add(a, b) { return a + b; }
console.log(rate * total); // ⑤
```

| Moment | `total` | `rate` | `add` | What happens |
|---|---|---|---|---|
| **After preparation** | `undefined` | *uninitialised* | function object | Nothing has executed yet |
| ① | `undefined` | uninit | fn | Logs `undefined` |
| ② | `undefined` | uninit | fn | Logs `5`: declaration was fully prepared |
| ③ | `10` | uninit | fn | Assignment happens **now** |
| ④ | `10` | `0.2` | fn | TDZ ends: binding initialised |
| ⑤ | `10` | `0.2` | fn | Logs `2` |

Reading `rate` before ④ throws `ReferenceError`. Details and edge cases live in
[003 — Hoisting & TDZ](003-hoisting-and-temporal-dead-zone.md).

---

## 4. What an Execution Context Contains

| Component | Role |
|---|---|
| **Code evaluation state** | Where to resume (needed for suspension of generators/async functions) |
| **Function** | The function being run (`null` for script/module) |
| **Realm** | Which set of built-ins/global object applies (iframes have separate realms) |
| **LexicalEnvironment** | Environment used to resolve identifiers *right now*; changes as blocks are entered |
| **VariableEnvironment** | Environment that holds `var` bindings of this function/script |
| **PrivateEnvironment** | Class `#private` names in scope |

An **Environment Record** maps identifiers to bindings and has an **outer reference**.
Identifier resolution walks: current record → outer → … → global → `ReferenceError`.

**`this`** is conceptually "part of the context", but in the modern spec it lives on the
**function or global Environment Record**. Arrow functions have no own `this` binding,
so the lookup continues outward, just like a variable.

```text
          EXECUTION CONTEXT  (call of greet)
   ┌──────────────────────────────────────────┐
   │ Function: greet     Realm: page realm    │
   │ resume point: line 3                     │
   │ LexicalEnvironment ─────┐                │
   └─────────────────────────┼────────────────┘
                             ▼
   Block record { msg }  ──outer──►  Function record { name, this=… }
                                          │ outer = greet.[[Environment]]
                                          ▼  (captured where greet was DEFINED)
                                     Global record { greet, prefix, … }  ──► null
```

**Read it as:** the context *points at* an environment chain. The chain was fixed when the
function object was created (closure capture), not by who called it. That is why the call
stack and the scope chain are different structures.

> **Spec vs implementation:** contexts, environment records and "the stack" are abstract.
> Engines keep locals in registers or stack frames, move captured variables to heap-allocated
> contexts, inline calls, and so on. The **observable** behaviour is what the spec fixes. Background:
> [003 — JIT Compilation & V8](../001-getting-started/003-jit-compilation-and-v8.md).

### What happens on a function call

```text
caller evaluates  f(args)
  1. Evaluate callee and arguments (in the CALLER's context)
  2. Create new function context; new Function Environment Record
       outer = f.[[Environment]]  (definition-time scope)
  3. Bind this (unless arrow)
  4. Function declaration instantiation:
       params → bound to args (defaults evaluated in order)
       var    → undefined;  inner function declarations → function objects
       let/const/class → uninitialised
  5. Suspend caller; push new context; it becomes the running context
  6. Execute body
  7. return / throw / end of body → pop; caller resumes with the value or exception
```

---

## 5. Call Stack Lifecycle — Nested Calls

```js
function first() {
  console.log("First: start");
  second();
  console.log("First: end");
}
function second() {
  console.log("Second: start");
  third();
  console.log("Second: end");
}
function third() {
  console.log("Third");
}
first();
```

```text
 ①            ②            ③            ④            ⑤            ⑥            ⑦          ⑧
                                      ┌────────┐
                         ┌────────┐   │ third  │   ┌────────┐
            ┌────────┐   │ second │   │ second*│   │ second │   ┌────────┐
            │ first  │   │ first* │   │ first* │   │ first* │   │ first  │
┌────────┐  ├────────┤   ├────────┤   ├────────┤   ├────────┤   ├────────┤   ┌────────┐
│ global │  │ global*│   │ global*│   │ global*│   │ global*│   │ global*│   │ global │  (empty)
└────────┘  └────────┘   └────────┘   └────────┘   └────────┘   └────────┘   └────────┘
 start      first()      second()     third()      third         second       first      script
                                      logs Third   returns       resumes,     resumes,   done
                                                                 logs end,    logs end,
                                                                 returns      returns
Each column = the stack AFTER that step. Top box = running context.
* = suspended context (waiting at a call site, local state intact)
```

```text
Output:
First: start
Second: start
Third
Second: end
First: end
```

**LIFO is forced by semantics:** `second` cannot finish until `third` has returned a
value to it, so the last context pushed must be the first popped.

| Suspended caller | Completed context |
|---|---|
| Still on the stack, paused at a call site | Removed from the stack |
| Locals alive, will resume at the next statement | No resume point; it is finished |
| Example: `first*` while `second` runs | Example: `third` after step ⑤ |

A completed context's **environment** can still survive if a closure references it.
The context is gone; the bindings live on in the heap for as long as they are reachable.

---

## 6. Synchronous Execution & Completion

### Run to completion

The running context runs **until it returns, throws, or hits a defined suspension point**
(`yield`, `await`). Nothing else interrupts it. No timer callback, click handler or Promise
reaction can run "in the middle" of a synchronous function on the same agent.

```text
async work completes ─► host records it, schedules a callback ─► waits
                                                                  │
running JS must return all the way to an EMPTY stack  ◄───────────┘ only then can it run
```

The scheduling half of that picture is [002 — Web APIs, Task Queues & Event Loop](002-web-apis-task-queues-and-event-loop.md).

### Returning ≠ the work is done

```js
function load() {
  let data = "pending";
  setTimeout(() => { data = "ready"; }, 0); // asks the HOST to call back later
  return data;                               // runs now
}
console.log(load()); // "pending"
```

`load`'s context completes immediately. The timer is a **host operation** still in
progress. The callback will get its **own new context** later, long after `load` has gone.
Synchronous code never waits for pending host work unless you **structure** it to
(callbacks, Promises, `await`); see [005 — Asynchronous Programming](005-asynchronous-programming.md).

### A callback is not automatically asynchronous

Passing a function somewhere says nothing about **when** it runs.

| Synchronous callbacks (run on the current stack) | Asynchronous callbacks (run later, from an empty stack) |
|---|---|
| `arr.map/forEach/sort` callbacks | `setTimeout`, `setInterval` callbacks |
| `new Promise(executor)` executor | `.then/.catch/.finally` handlers |
| `el.dispatchEvent(e)` / `el.click()` listeners | Listeners for real user input |
| `JSON.parse` reviver, `String.replace` function | `fetch` response handling |

### Blocking and stack overflow

```js
const end = Date.now() + 3000;
while (Date.now() < end) {} // stack never empties for 3 s: no clicks, timers or paint
```

A long synchronous loop occupies the agent's only stack. Everything else waits, including
rendering on the browser main thread.

```js
function down(n) { return down(n + 1); } // no base case
down(0); // RangeError: Maximum call stack size exceeded  (V8 wording)
```

Each call pushes a context. The engine's stack limit is **implementation-defined**,
not a fixed number from the spec. Proper tail calls are specified but only shipped in
Safari, so do not rely on deep recursion. Use iteration or an explicit stack.

---

## 7. Critical Distinctions

| Pair | The difference |
|---|---|
| **Execution context vs scope** | Context = a running activation (one per *call*). Scope = the region where a name is visible (fixed by *source*). Two calls of one function share a scope shape but get separate contexts. |
| **Call stack vs lexical environment chain** | Stack = *who called whom* (dynamic). Environment chain = *where it was written* (lexical). Name lookup follows the chain, never the stack. |
| **Binding vs value** | A binding is a name slot in an environment; it may be uninitialised, or point at a value/object shared with other bindings. |
| **Definition vs invocation** | Definition creates a function object and captures `[[Environment]]`. Invocation creates a context. Defining a function runs nothing. |
| **Sync completion vs workflow completion** | Popping a context ends *that synchronous run*. Timers, requests and Promise chains it started continue independently. |

### Common misconceptions

| Misconception | Reality |
|---|---|
| "Hoisting moves code to the top." | Bindings are created during preparation; source order of statements is unchanged. |
| "The creation phase is a separate engine pass." | It is a model of declaration instantiation; engines may parse/compile lazily. |
| "Callers' variables are visible to callees." | Only through lexical nesting or explicit arguments, never through the stack. |
| "A function's context disappears so its variables die." | Closures keep environments alive as long as they are reachable. |
| "JS can pause a function to run a timer." | Only `await`/`yield` suspend; everything else runs to completion. |

---

## 8. Active Recall — Predict Before Expanding

### A. Stack vs scope

```js
const label = "global";
function show() { console.log(label); }
function run() {
  const label = "run";
  show();
}
run();
```

<details>
<summary>Show answer & reason</summary>

`global`. Stack at the log: `global* → run* → show`. But `show`'s environment's outer
reference is the **global** record (where `show` was defined), not `run`'s record.
Lookup follows environments, not the stack. If `show` were defined *inside* `run`, it
would print `run`.

</details>

### B. Which callbacks are synchronous?

```js
console.log(1);
[2, 3].forEach(n => console.log(n));
setTimeout(() => console.log(4), 0);
new Promise(resolve => { console.log(5); resolve(); })
  .then(() => console.log(6));
console.log(7);
```

<details>
<summary>Show answer & reason</summary>

`1 2 3 5 7 6 4`. `forEach` and the Promise **executor** call their functions on the
current stack. The `.then` handler is a microtask and the timer callback is a task. Both
wait for the script context to finish, and microtasks run before the next task
([002 §5](002-web-apis-task-queues-and-event-loop.md#5-tasks-vs-microtasks)).

</details>

### C. Reconstruct the stack when the error happens

```js
function a() { b(); }
function b() { [1].map(c); }
function c() { throw new Error("x"); }
try { a(); } catch (e) { console.log("caught"); }
console.log("after");
```

<details>
<summary>Show answer & reason</summary>

At the throw: `global* → a* → b* → map* (built-in) → c`. The exception pops `c`, `map`, `b`
and `a`, with no remaining code running in any of them, until the `try` in the global
context catches it. Output: `caught`, `after`. Built-ins that take callbacks appear in the
stack trace too (e.g. `at Array.map`).

</details>

**Next:** [002 — Web APIs, Task Queues & Event Loop](002-web-apis-task-queues-and-event-loop.md).

---

## 9. Quick Recall — Interview One-Liners

| Question | Crisp answer |
|---|---|
| **What is an execution context?** | The spec's record of one running piece of code: its environment for name lookup, realm, function and resume point. |
| **GEC vs global object?** | GEC runs the script; the global environment has an object part (`globalThis`: `var`, functions) and a declarative part (`let`/`const`/`class`). |
| **What happens before the first statement runs?** | Declaration instantiation: functions bound to objects, `var` to `undefined`, lexical bindings created uninitialised. |
| **Is the creation phase real?** | As semantics, yes; as a separate engine pass, not necessarily. It is a teaching model. |
| **Where does a function's outer scope come from?** | `[[Environment]]` captured at function creation (lexical scoping), not from the caller. |
| **Why is the call stack LIFO?** | A caller cannot continue until its callee returns a value or throws. |
| **What can interrupt synchronous code?** | Nothing on the same agent; only `await`/`yield` suspend, and only the function using them. |
| **Function returned; is the async work done?** | No. The host operation continues; its callback runs later in a fresh context. |
| **Is every callback async?** | No: `map`, `sort`, Promise executors and `dispatchEvent` listeners run synchronously. |
| **What causes "Maximum call stack size exceeded"?** | Too many nested contexts (usually unbounded recursion); the limit is engine-defined. |
| **Does a popped context free its variables?** | Not if a closure still references its environment; the GC decides by reachability. |
| **Why does a 3 s `while` loop freeze the page?** | The stack never empties, so no tasks, microtasks or rendering can run. |
