# 004 — JavaScript Execution Architecture

> **One-line takeaway:** The **engine** runs one execution context stack to completion,
> resolving names through lexical environments and objects in the heap. The **host** does
> the waiting and decides **when** the stack runs again: one **task**, then all
> **microtasks** (Promise reactions, `await` continuations), then maybe a **render**.
> Every asynchronous callback is just a fresh synchronous run that the host scheduled.

This is the synthesis of [001](001-execution-contexts-and-call-stack.md),
[002](002-web-apis-task-queues-and-event-loop.md) and [003](003-hoisting-and-temporal-dead-zone.md).
Read it first when revising; drop into those notes for detail.

---

## 1. The Big Picture

```mermaid
flowchart TB
    subgraph SPEC["ECMAScript semantics: implemented by the engine (V8, SpiderMonkey, JSC)"]
        STACK["Execution context stack<br/>running context on top"]
        ENV["Lexical environments<br/>bindings + outer links"]
        HEAP["Heap<br/>objects · closures · promises"]
        JOBS["Promise jobs<br/>HostEnqueuePromiseJob"]
    end
    subgraph HOST["Browser host: HTML event loop"]
        API["Web APIs<br/>timers · fetch · DOM"]
        TQ["Task queues<br/>per task source"]
        MQ["Microtask queue"]
        LOOP{"Event loop"}
        REN["Rendering<br/>rAF · style · layout · paint"]
    end

    STACK -- "resolves names via" --> ENV
    ENV -- "bindings reference" --> HEAP
    STACK -- "calls" --> API
    API -- "completes in parallel → queue task" --> TQ
    STACK -- "promise settles / await" --> JOBS
    JOBS -- "host enqueues as" --> MQ
    LOOP -- "1: run one task" --> TQ
    TQ -- "invoke callback = push context" --> STACK
    LOOP -- "2: stack empty → drain all" --> MQ
    LOOP -- "3: maybe" --> REN
```

**How to read it:**

- **Top box = specification abstractions.** Contexts, environments and jobs are spec
  models. The engine is free to use registers, frames and optimised code. The heap is
  where objects and captured environments live *conceptually*; no physical layout is
  mandated.
- **Bottom box = host.** The ECMAScript spec contains no timers, no event loop and no
  rendering. The browser (HTML Standard) supplies them; Node.js supplies a different,
  phase-based loop ([002 §8](002-web-apis-task-queues-and-event-loop.md#8-nodejs-differences)).
- **The only way into the stack from outside is the loop invoking a callback.** Tasks one at
  a time, microtasks until empty, then a possible render.
- **Promise jobs cross the boundary:** the language says *what* a reaction does; the host
  decides it is a microtask.

---

## 2. One Program, the Whole Model

```js
// Environment: browser classic script (Node.js CommonJS prints the same)
console.log("1 script start");
setTimeout(() => console.log("9 timer task"), 0);

function compute(n) {
  console.log("2 compute (sync)");
  return n * 2;
}

async function loadUser() {
  console.log("4 loadUser: before await");
  const user = await Promise.resolve("Ada");
  console.log("7 loadUser resumed with", user);
  return user;
}

const doubled = compute(21);
console.log("3 doubled =", doubled);

Promise.resolve().then(() => console.log("6 promise reaction"));
loadUser().then(name => console.log("8 loadUser fulfilled:", name));

console.log("5 script end");
```

```text
Output (labels are print order):
1 script start
2 compute (sync)
3 doubled = 42
4 loadUser: before await
5 script end
6 promise reaction
7 loadUser resumed with Ada
8 loadUser fulfilled: Ada
9 timer task
```

### Execution trace

```text
PREPARE   global record: compute=fn, loadUser=fn, doubled=<uninitialised>
SCRIPT    [script] ─ log 1
          [script] ─ setTimeout → host timer started (id returned)
          [script, compute] ─ log 2 → return 42 → pop
          [script] ─ doubled = 42 (TDZ ends) ─ log 3
          [script] ─ .then on fulfilled promise → microtasks: [R6]
          [script, loadUser] ─ log 4 ─ await → loadUser SUSPENDED & removed from stack
                                        continuation queued → microtasks: [R6, K7]
          [script] ─ loadUser() returned pending promise P; P.then(R8) registered (not queued)
          [script] ─ log 5 → script ends → stack EMPTY
CHECKPOINT R6 → log 6
           K7 → loadUser context RESTORED, log 7, return "Ada" → P fulfilled → queue R8
           R8 → log 8                      (added during checkpoint, still runs now)
           microtasks empty
(render?)  browser may paint here
TASK       timer task (queued once ≥0 ms elapsed) → [timer cb] → log 9 → stack empty
DONE       no pending host work, nothing queued
```

---

## 3. Step-by-Step Architecture Table

| Step | Currently executing | Stack / context state | Host work / queued work | Why the next step happens |
|---|---|---|---|---|
| 1 | Declaration instantiation | `[script]` | — | Bindings ready; statements can start |
| 2 | Global statements, `compute(21)` | `[script, compute]` → `[script]` | Timer running in host | `compute` returns, so script resumes |
| 3 | `.then(R6)`, call `loadUser()` | `[script, loadUser]` | Microtasks `[R6]` | `await` suspends `loadUser` |
| 4 | Rest of script | `[script]`; `loadUser` saved off-stack | Microtasks `[R6, K7]`; P pending | Script reaches its end |
| 5 | Microtask checkpoint | `[R6]`, `[loadUser]`, `[R8]` one at a time | R8 queued by K7 | Queue drained, including new entries |
| 6 | Rendering opportunity (maybe) | empty | Timer task queued | Loop picks next runnable task |
| 7 | Timer task | `[timer cb]` → empty | Nothing left | Program's work complete |

**Key observation:** `loadUser`'s context **left the stack** at `await` and **returned** later,
with locals intact. This is suspension, the one exception to run-to-completion, and it
blocks nothing else.

---

## 4. Critical Mental Models

| Model | Consequence |
|---|---|
| **A running job is synchronous** | Between suspension points, code runs to completion. No callback ever interleaves. |
| **The host waits, not JavaScript** | Timers and I/O progress while the stack does other things or is empty. |
| **Promise reactions & `await` continuations are jobs** | They run as microtasks: after the current stack empties, before the next task. |
| **The event loop grants turns** | It decides *when* queued work may run; it doesn't run JS itself or transport callbacks. |
| **Context completion ≠ operation completion** | `loadUser()` returned at step 3; its Promise fulfilled at step 5. |
| **Name lookup is lexical; scheduling is dynamic** | A callback run hours later still resolves names through the environment it closed over. |
| **"Single-threaded" means one stack per agent** | Browsers and Node use many internal threads; Workers are extra agents with their own loops. |
| **Browser ≠ Node** | Same Promise semantics, different loops (`nextTick`, `setImmediate`, phases, no rendering). |

---

## 5. Rapid Architecture Recall — 60–90 Second Answer

> "JavaScript code always runs inside **execution contexts** on a **call stack**. When a
> script starts, the engine creates the global context and **instantiates declarations**:
> function declarations are ready immediately, `var` starts as `undefined`, and `let`,
> `const` and `class` exist but stay in the **temporal dead zone** until their line runs. Each
> function **call** pushes a new context whose scope chain comes from where the function
> was **defined**, and it pops on return or throw. The stack is LIFO and runs to
> completion. Nothing interrupts it.
>
> Asynchrony comes from the **host**, not the language. Calling `setTimeout`, `fetch` or adding
> a listener hands work to the browser or Node, which does the waiting in parallel. When
> that work completes, the host **queues a task**. Promise reactions and `await`
> continuations are **microtasks**. The **event loop** runs one task, then drains every
> microtask, including newly queued ones, and in browsers may then render. So
> `setTimeout(0)` always runs after pending Promise callbacks, and long synchronous code
> or endless microtasks freeze the page.
>
> `async`/`await` is sugar over Promises: the function runs synchronously until its first
> `await`, then its context is suspended and resumed later as a microtask, while the rest
> of the program continues. A function returning doesn't mean its async work is done; that
> is what the returned Promise represents. Node uses the same engine semantics, but its
> loop has phases plus `process.nextTick` and `setImmediate`, so ordering isn't identical
> to browsers."

---

## 6. Active Recall — Predict Before Expanding

### A. Reorder the registrations

In §2, move `loadUser().then(…)` **above** `Promise.resolve().then(…)`. What changes?

<details>
<summary>Show answer & reason</summary>

Lines 6 and 7 swap: `K7` (loadUser continuation) is queued first, so it prints
"7 … resumed" before "6 promise reaction". Then R8 runs, queued by K7 when it finished,
behind R6. Order: `1 2 3 4 5 7 6 8 9`. The *labels* stop matching, which proves the
microtask queue is FIFO by **enqueue time**, not by source position.

</details>

### B. Where is everything at "5 script end"?

<details>
<summary>Show answer & reason</summary>

Stack: `[script]`. `loadUser`: suspended, saved off-stack, waiting on its continuation job.
Microtask queue: `[R6, K7]`. P: pending with reaction R8 registered. Timer: owned by the
host, possibly already queued as a task. `doubled`: initialised to `42`.

</details>

**Previous:** [003 — Hoisting & Temporal Dead Zone](003-hoisting-and-temporal-dead-zone.md).
**Next:** [005 — Asynchronous Programming](005-asynchronous-programming.md).

---

## 7. Quick Recall — Interview One-Liners

| Question | Crisp answer |
|---|---|
| **Which parts are language vs host?** | Language: contexts, environments, Promises, jobs. Host: APIs, task queues, event loop, rendering. |
| **What creates a new execution context?** | Running a script or module, calling a function, and each callback invocation by the host. |
| **How does async code get back onto the stack?** | The loop invokes its callback as a task or microtask when the stack is empty. |
| **Why does `await` not block?** | It suspends only its own function's context; the stack unwinds and other work runs. |
| **When does an `await` continuation run?** | As a microtask once the awaited Promise settles and the current stack has emptied. |
| **Timer 0 vs resolved Promise: which first?** | The Promise reaction: the microtask checkpoint precedes the next task. |
| **Where does a closure's data live after its context pops?** | In its environment record, kept reachable (conceptually on the heap) by the closure. |
| **Can rendering happen during a microtask chain?** | No; only between tasks, after the checkpoint completes. |
| **What does "single-threaded" actually mean?** | One execution context stack per agent; the runtime itself is multi-threaded. |
| **Is Node's loop the browser's loop?** | No: same engine semantics, different scheduling (phases, `nextTick`, `setImmediate`). |
