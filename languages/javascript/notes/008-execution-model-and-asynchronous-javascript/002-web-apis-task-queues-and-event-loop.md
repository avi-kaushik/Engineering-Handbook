# 002 — Web APIs, Task Queues & Event Loop

> **One-line takeaway:** The engine only runs JavaScript; the **host** (browser, Node.js)
> performs timers, I/O and input in parallel, then **schedules** callbacks as **tasks**
> or **microtasks**. The event loop picks one task, runs it to completion, **drains all
> microtasks**, may render, and repeats. Callbacks never interrupt running code.

---

## 1. Core Mental Model — Who Does What

| Layer | Provides | Examples |
|---|---|---|
| **ECMAScript (language)** | Syntax, semantics, Promises and their **job** abstraction | `Promise`, `async/await`, closures |
| **Engine** | Parses, compiles, executes JS; manages heap & GC | V8, SpiderMonkey, JavaScriptCore |
| **Browser host** | Web APIs, task sources, event loop, rendering | `setTimeout`, DOM, `fetch`, `requestAnimationFrame` |
| **Node.js host** | Its own APIs and a **libuv**-based, phase-structured loop | `fs`, `net`, `setImmediate`, `process.nextTick` |

The ECMAScript spec has **no event loop and no timers**. It says Promise reactions become
**jobs** and asks the host to enqueue them (`HostEnqueuePromiseJob`). The **HTML Standard**
defines the browser event loop; **Node.js/libuv** define Node's. Same engine (V8), but a
different loop. Background: [JavaScript vs ECMAScript](../001-getting-started/004-javascript-vs-ecmascript-engines-and-runtimes.md).

```text
"JavaScript is single-threaded" = one agent runs one stack at a time.
The host is multi-threaded: network, timers, decoding, GC, compositing run elsewhere.
Workers are separate agents with their own stacks and loops.
```

---

## 2. Browser Execution Architecture

```mermaid
flowchart LR
    JS["① Running JS<br/>execution context stack"]
    API["② Web APIs<br/>timers · fetch · DOM"]
    BG["③ Host work in parallel<br/>timer clock · network · input"]
    TQ["④ Task queues<br/>timer · networking · user input …"]
    MQ["⑤ Microtask queue<br/>Promise reactions · queueMicrotask"]
    EL{"⑥ Event loop"}
    R["⑦ Rendering opportunity<br/>rAF → style → layout → paint"]

    JS -- "calls host API" --> API
    API -- "starts operation" --> BG
    BG -- "completion: queue a task" --> TQ
    JS -- "promise settles / queueMicrotask" --> MQ
    EL -- "pick ONE runnable task" --> TQ
    TQ -- "run callback in new context" --> JS
    JS -- "stack empties: checkpoint" --> MQ
    MQ -- "run ALL microtasks, including new ones" --> JS
    EL -- "if it's time for a frame" --> R
```

**How to read it:**

1. **JS → Web APIs:** calling `setTimeout` or `fetch` is a normal **synchronous** call. It
   registers work with the host and returns immediately (an id, a Promise).
2. **Web APIs → host work:** the host waits on a clock, network or OS *outside* the JS stack.
   JavaScript keeps running other code meanwhile.
3. **Host work → task queues:** on completion, the host **queues a task** on the relevant
   **task source** (timer, networking, user interaction, …).
4. **JS → microtask queue:** settling a Promise with registered reactions, or calling
   `queueMicrotask`, enqueues **microtasks** directly. No host wait is involved.
5. **Event loop → task queue:** when no JS is running, the loop chooses **one** runnable task.
6. **Task → JS:** running a task calls its callback, which creates a new execution context.
7. **JS → microtasks:** when the stack empties, a **microtask checkpoint** runs every
   queued microtask, including microtasks queued *during* the checkpoint.
8. **Event loop → render:** between tasks, the browser *may* update the rendering.

> **Not literal transport.** Callbacks don't "move" from a box onto the stack. Queues hold
> references to work. "The event loop pushes the callback" means: *the host invokes the
> function, which creates a new execution context.*

---

## 3. The Complete `setTimeout()` Lifecycle

```js
// Environment: browser classic script
console.log("Start");
setTimeout(() => {
  console.log("Timer callback");
}, 1000);
console.log("End");
```

```text
time ─────────────────────────────────────────────────────────────────────────►
STACK   [script: Start, setTimeout(), End]  (empty)        [callback]  (empty)
HOST              └─ timer registered ── waits ≥1000 ms ─┐
TASKS                                                    └─ task queued ─┘
OUTPUT  Start End                                                Timer callback
```

| # | Step | What actually happens |
|---|---|---|
| 1 | Script starts | Script context pushed; `console.log("Start")` runs |
| 2 | `setTimeout(cb, 1000)` | Host stores `cb`, starts timing **in parallel**, returns a numeric id. `cb` has **not** run |
| 3 | Continue | `console.log("End")` runs immediately; nothing waits |
| 4 | Script completes | Context popped; stack empty → microtask checkpoint (none here) |
| 5 | Wait | Loop runs other tasks / renders / idles. JS is not "waiting" anywhere |
| 6 | ≥ 1000 ms elapsed | Host **queues a task** on the timer task source |
| 7 | Selection | Loop picks it once the stack is empty and it wins task selection |
| 8 | Invocation | `cb` is called → **new function execution context** → logs |
| 9 | Completion | Context popped → microtask checkpoint → loop continues |

**The delay is a minimum, not a deadline.** The callback runs no earlier than the delay.
It can run much later if the stack is busy, earlier tasks are pending, nested timers are
clamped (≥ 4 ms after 5 nesting levels), or the tab is in the background (throttled).
`setTimeout` does not create a thread. The callback runs on the same agent as all other code.

---

## 4. Which Operations Use Which Mechanism?

| API | Host operation | How the JS callback gets scheduled |
|---|---|---|
| `setTimeout` | Timer runs in parallel | **Task** (timer task source) after ≥ delay |
| `setInterval` | Repeating timer | A **task** per repetition; a busy stack delays them |
| DOM listener (real user input) | OS/browser input handling | **Task** (user-interaction source); listeners run inside it |
| `el.dispatchEvent()` / `el.click()` | None | **Synchronous**: listeners run on the *current* stack before the call returns |
| `fetch()` | Network request in parallel | Its Promise is settled from a networking **task**; your `.then`/`await` continuation is a **microtask** |
| Promise reactions | None | **Microtask** (ECMAScript job via the host) |
| `new Promise(executor)` | None | Executor runs **synchronously**, immediately |
| `queueMicrotask()` | None | **Microtask** |
| `MutationObserver` | DOM tracks mutations | Records delivered in a **microtask** after the mutations |
| `requestAnimationFrame()` | Frame timing | Runs in the **rendering step**, before paint; not a timer task; often paused in hidden tabs |

> Each API's exact timing lives in its own spec. Don't flatten everything into "the
> callback queue". Ask: *what does the host do, and what kind of job finally runs my code?*

---

## 5. Tasks vs Microtasks

**Task (macrotask):** a unit of work the event loop selects **one at a time**: run a
script, fire a timer, dispatch a user event, deliver a message.

**Microtask:** a short follow-up that runs **as soon as the stack empties**, before
the loop moves on. Promise reactions are microtasks so a Promise result is handled
**promptly and consistently**: always asynchronously (never synchronously in `.then`),
yet before any unrelated task or render can see intermediate state.

| | Task | Microtask |
|---|---|---|
| **Common sources** | Script, timers, input events, `MessageChannel`, network events | Promise reactions, `await` continuations, `queueMicrotask`, `MutationObserver` |
| **How many per turn** | **One** | **All** until the queue is empty |
| **Queued while draining?** | Waits for a later turn | Joins the **current** checkpoint |
| **Queues** | **Multiple** task queues; browser may prioritise between them | One microtask queue per event loop |
| **Rendering between?** | Possible | Never during a checkpoint |

### When microtask checkpoints happen

- After each task completes.
- Whenever the **JS execution context stack becomes empty** after running a callback.
  With a real click and two listeners, microtasks queued by listener 1 run **before**
  listener 2. With `el.click()` from script the stack isn't empty, so they run after
  both listeners.

### Why there is no single FIFO "callback queue"

The HTML loop has **several task queues** (grouped by task source). Each turn it may pick
from **any** queue with a runnable task, e.g. prioritise input over timers. Ordering is
guaranteed **within a task source**, not across sources. A timer and a network response
that become ready "at the same time" have no portable relative order.

### Starvation

```js
function loop() { queueMicrotask(loop); } // each microtask queues another
loop(); // the checkpoint never ends: no task, no paint, page frozen
```

A recursive `setTimeout` chain, by contrast, yields between tasks: the browser can handle
input and paint between them.

---

## 6. Event-Loop Walkthrough — Sync, Microtasks, Timer

```js
// Environment: browser classic script (Node.js CommonJS prints the same)
console.log("A");
setTimeout(() => console.log("B"), 0);
Promise.resolve().then(() => console.log("C"));
queueMicrotask(() => console.log("D"));
console.log("E");
```

```text
Output: A  E  C  D  B
```

| Phase | Stack | Microtask queue | Task queues | Output |
|---|---|---|---|---|
| Run script | `script` | — | — | `A` |
| `setTimeout(…, 0)` | `script` | — | timer pending in host → task queued `[B]` | |
| `.then(C)` on fulfilled promise | `script` | `[C]` | `[B]` | |
| `queueMicrotask(D)` | `script` | `[C, D]` | `[B]` | |
| Last line | `script` | `[C, D]` | `[B]` | `E` |
| Script task ends → checkpoint | `C` then `D` | `[]` | `[B]` | `C D` |
| (rendering opportunity possible) | — | — | `[B]` | |
| Next task | `B` callback | — | `[]` | `B` |

**Why:** the script is itself a task. Nothing runs until it completes. Then **all**
microtasks drain in FIFO order (`C` was queued before `D`). Only then can the loop pick the
next task (the timer), even with a 0 ms delay.

---

## 7. Rendering & Responsiveness (Browser)

- **Rendering opportunity:** after a task and its microtasks, the browser *may* run
  "update the rendering" (rAF callbacks → style → layout → paint), typically aligned to
  the display refresh rate. It is **not** guaranteed between every two tasks.
- **Long synchronous JS blocks paint:** rendering happens on the same main thread
  between tasks. A 200 ms task means 200 ms with no paint and no input handling.
- **Microtask floods block paint too:** rendering can't happen mid-checkpoint.
- **Fixes:** split work into chunks that yield (`setTimeout`, `scheduler.postTask`
  where available, `scheduler.yield()`), or move CPU work to a **Web Worker** (a separate
  agent with its own thread, stack and loop).

```js
async function processAll(items) {
  for (let i = 0; i < items.length; i++) {
    handle(items[i]);
    if (i % 500 === 0) await new Promise(r => setTimeout(r)); // yield: a new TASK
  }
}
```

`await Promise.resolve()` would **not** yield to rendering. It only queues a microtask.

---

## 8. Node.js Differences

Node's loop (libuv) runs in **phases**, each with its own FIFO of callbacks:

```text
   ┌─► timers          setTimeout / setInterval callbacks whose time has come
   │   pending I/O     some deferred system callbacks
   │   poll            retrieve new I/O events; run I/O callbacks; may block here
   │   check           setImmediate callbacks
   └── close           'close' event callbacks
   After EACH callback: process.nextTick queue drained, then Promise microtasks
```

| Feature | Behaviour |
|---|---|
| `process.nextTick(cb)` | Node-specific queue, drained **before** Promise microtasks (in CommonJS code; ES-module entry evaluation can order differently) |
| Promise microtasks | Same V8 jobs; drained after nextTick queue |
| `setImmediate(cb)` | Runs in the **check** phase, right after poll |
| `setTimeout(cb, 0)` | Minimum 1 ms; runs in the **timers** phase |
| No rendering / DOM | No rAF, no paint step |

```js
// Node.js, inside an I/O callback: order is deterministic
require("fs").readFile(__filename, () => {
  setTimeout(() => console.log("timeout"), 0);
  setImmediate(() => console.log("immediate"));
});
// immediate → timeout   (check phase comes before the next timers phase)
```

From the **main module**, the same two lines can print in either order (it depends on
timer granularity and process timing). Never assume browser ordering in Node or vice
versa. Recursive `nextTick` starves I/O just like recursive microtasks.
Source: [Node.js: event loop, timers & nextTick](https://nodejs.org/en/learn/asynchronous-work/event-loop-timers-and-nexttick).

---

## 9. Active Recall — Predict Before Expanding

### A. Microtasks queued during a checkpoint

```js
// Browser classic script
setTimeout(() => console.log("T1"), 0);
Promise.resolve().then(() => {
  console.log("M1");
  queueMicrotask(() => console.log("M2"));
  setTimeout(() => console.log("T2"), 0);
});
console.log("S");
```

<details>
<summary>Show answer & reason</summary>

`S M1 M2 T1 T2`. M2 joins the **current** checkpoint, so it runs before any task. T2 is
queued after T1 on the same timer source, so it runs after T1 on a later turn.

</details>

### B. Timer callback that spawns microtasks

```js
setTimeout(() => {
  console.log("T1");
  Promise.resolve().then(() => console.log("M-from-T1"));
}, 0);
setTimeout(() => console.log("T2"), 0);
```

<details>
<summary>Show answer & reason</summary>

`T1 M-from-T1 T2` (browser, and Node ≥ 11). Each task is followed by a full checkpoint
before the next task runs. (Node ≤ 10 ran all expired timers before microtasks, which is
another reason not to assume cross-runtime equivalence.)

</details>

### C. Synchronous dispatch

```js
// Browser
const btn = document.createElement("button");
btn.addEventListener("click", () => {
  console.log("L1");
  Promise.resolve().then(() => console.log("micro"));
});
btn.addEventListener("click", () => console.log("L2"));
btn.click();
console.log("after click()");
```

<details>
<summary>Show answer & reason</summary>

`L1 L2 after click() micro`. `click()` dispatches **synchronously** on the current stack.
The stack never empties between listeners, so the microtask waits until the script
finishes. A **real** user click would print `L1 micro L2`, because each listener is invoked
from an empty stack inside the input task.

</details>

**Previous:** [001 — Execution Contexts & Call Stack](001-execution-contexts-and-call-stack.md).
**Next:** [003 — Hoisting & Temporal Dead Zone](003-hoisting-and-temporal-dead-zone.md).

---

## 10. Quick Recall — Interview One-Liners

| Question | Crisp answer |
|---|---|
| **Is the event loop part of JavaScript?** | No. ECMAScript defines jobs; the HTML Standard (browser) or libuv/Node define the loop. |
| **What does `setTimeout(fn, 0)` mean?** | "Queue a task after at least ~0 ms": it runs after the current script and all microtasks, never immediately. |
| **One loop turn in a browser?** | Run one task → drain all microtasks → maybe render → repeat. |
| **Why are Promise callbacks microtasks?** | Always-async but prompt handling: they run before the next task or paint. |
| **Can microtasks starve the page?** | Yes: microtasks queued during a checkpoint run in that same checkpoint, so an endless chain blocks tasks and rendering. |
| **Is there one FIFO task queue?** | No: multiple task sources/queues; order is only guaranteed within a source. |
| **Is the `fetch` callback a task or microtask?** | The network work is host-side; the Promise settles from a task; your `.then` runs as a microtask. |
| **Are event listeners always async?** | No: `dispatchEvent`/`click()` call them synchronously; real input dispatches from a task. |
| **Where does `requestAnimationFrame` run?** | In the rendering step before paint, roughly once per frame, not in the timer queue. |
| **Why does a long loop freeze the UI?** | Rendering and input need the main thread between tasks; the loop never yields. |
| **`nextTick` vs Promise vs `setImmediate` in Node?** | `nextTick` queue first, then Promise microtasks (both after each callback); `setImmediate` in the check phase. |
| **Is JavaScript single-threaded?** | Each agent runs one stack at a time. Hosts use many threads, and Workers add more agents. |
