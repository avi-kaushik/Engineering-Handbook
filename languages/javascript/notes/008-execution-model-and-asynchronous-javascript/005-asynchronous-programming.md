# 005 — Asynchronous Programming

> **One-line takeaway:** Async JavaScript is **concurrency on one stack**: start host
> operations, return immediately, and **continue later** in a callback. Callbacks express
> "later" directly; **Promises** turn it into a composable value; **async/await** writes it
> as sequential-looking code that **suspends one function**, never the whole thread.

Runtime mechanics: [004 — Execution Architecture](004-javascript-execution-architecture.md).
Async iteration and generators: [Iterable & Iterator Protocols](../002-fundamentals/005-iterable-iterator-protocols-and-generators.md#5-asynchronous-iteration).

---

## 1. Sync vs Async — Precise Vocabulary

| Term | Meaning |
|---|---|
| **Synchronous operation** | Result is available when the call returns; caller waits by construction. |
| **Asynchronous operation** | Call returns **before** the result exists; completion is delivered later (callback / Promise). |
| **Non-blocking** | The caller's thread is free to do other work while the operation is in flight. |
| **Concurrency** | Multiple operations are **in progress** over the same period (interleaved). |
| **Parallelism** | Multiple computations **execute at the same instant** on different cores. |

```text
One JS stack, three fetches in flight (concurrency, not parallel JS):
JS     ▓start A▓start B▓start C▓ ······ ▓handle B▓ ··· ▓handle A▓ ▓handle C▓
Host        A ═══════════════════════════════╗
                 B ═════════════════╗        ║        (network runs in parallel in the host)
                      C ════════════════════════════╗
```

Async JavaScript gets throughput by **overlapping waiting**, not by running JS in parallel.
Consequently **`async` does not make CPU work non-blocking**:

```js
async function hash(data) { return slowSyncHash(data); } // still blocks the stack while hashing
```

CPU-bound work needs chunking, a Worker (browser), or `worker_threads` / a separate
service (Node.js).

---

## 2. Callbacks

A callback is just a function passed as an argument; whether it is called **now** or
**later** is the API's contract ([001 §6](001-execution-contexts-and-call-stack.md#6-synchronous-execution--completion)).

```js
[1, 2].map(n => n * 2);                      // sync: called on the current stack
setTimeout(() => {}, 100);                   // async: timer task
button.addEventListener("click", onClick);   // async per user event (from a task)

// Node.js error-first convention
fs.readFile("cfg.json", "utf8", (err, text) => {
  if (err) return handle(err); // always check first
  use(text);
});
```

**Problems that motivated Promises:**

| Problem | Why it hurts |
|---|---|
| **Nesting ("callback pyramid")** | Each dependent step nests deeper; control flow is hard to follow. |
| **Error handling** | `try/catch` can't catch errors thrown later; every level must forward `err` manually. |
| **Inversion of control** | You trust a third party to call your callback **exactly once**, not twice, not never, not synchronously sometimes. |
| **Composition** | "Wait for all three", "first one wins" and "timeout" need hand-written counters. |

A Promise inverts that again: the API returns an **object you control**, settled at
most once, always notified asynchronously, with standard composition and error flow.

---

## 3. Promises

A Promise is an object representing the **eventual completion or failure** of an operation.

```text
               resolve(value) / fulfil
   pending ──────────────────────────────► fulfilled (value)   ┐
      │                                                        ├─ settled (final, immutable)
      └────────── reject(reason) / throw ─► rejected (reason)  ┘
```

| Term | Precise meaning |
|---|---|
| **Pending** | Not yet settled |
| **Fulfilled / rejected** | Settled with a value / reason; never changes again |
| **Settled** | Fulfilled or rejected |
| **Resolved** | Its fate is **locked in**: settled, *or* following another promise/thenable. A resolved promise can **still be pending**. |

```js
const p = new Promise(resolve => {
  console.log("executor runs NOW");                    // synchronous
  resolve(new Promise(r => setTimeout(() => r(1), 100))); // resolved, but pending ~100 ms
});
```

Executor throwing ⇒ the promise rejects. Calling `resolve`/`reject` a second time is ignored.

### Chaining: every `.then` returns a **new** promise

| Handler does… | The promise returned by `.then` |
|---|---|
| Returns a value `v` | Fulfils with `v` |
| Returns a promise/thenable | **Adopts** its eventual state (waits for it) |
| Throws `e` | Rejects with `e` |
| Handler missing for this outcome | Passes the value/reason through unchanged |

```js
Promise.resolve(2)
  .then(n => n * 10)                                   // 20
  .then(n => { throw new Error(`bad ${n}`); })         // rejects
  .then(() => console.log("skipped"))                  // no rejection handler: skipped
  .catch(err => { console.log("caught:", err.message); return "recovered"; })
  .finally(() => console.log("cleanup"))               // no argument; passes value through
  .then(v => console.log("value:", v));
```

```text
Output:
caught: bad 20
cleanup
value: recovered
```

- `.catch(f)` is `.then(undefined, f)`. It handles rejections from **anything above** it,
  then the chain continues as fulfilled unless the handler throws again.
- `.finally(f)` doesn't see or change the outcome, **unless** `f` throws or returns a
  rejected promise.
- Every handler runs as a **microtask**, even if the promise was already settled.
- **Forgetting `return`** inside a `.then` breaks the chain: the next step runs without waiting.

### Unhandled rejections

A rejection with no handler is reported: browsers fire `unhandledrejection` (logged to the
console); **Node.js (v15+) crashes the process by default**. Every chain needs an owner
who either `await`s/returns it or attaches `.catch`. Fire-and-forget calls (`void save()`)
must handle their own errors.

---

## 4. async / await

```js
async function f() { return 1; }   // f() returns Promise<1>
async function g() { throw err; }  // g() returns a REJECTED promise; it does not throw at the call site
```

`await x`:
1. Converts `x` to a promise (`Promise.resolve(x)` semantics; any thenable works).
2. **Suspends this function**: its context leaves the stack and the caller continues.
3. When the promise settles, a **microtask** resumes the function with the value, or
   **throws** the reason at the `await` line.

It suspends **even if the promise is already fulfilled**. The continuation is always a later microtask.

```js
// Browser or Node.js
async function task() {
  console.log("2 task start");     // sync part of the call
  await null;                      // suspend: continuation queued
  console.log("4 task resumed");
  return "done";
}
console.log("1 before");
task().then(v => console.log("5", v));
console.log("3 after");
```

```text
Output: 1 before → 2 task start → 3 after → 4 task resumed → 5 done
```

1. `task()` runs synchronously up to `await` (prints 2), then returns a pending promise.
2. The caller attaches `.then` and prints 3; the script ends.
3. Checkpoint: continuation prints 4 and returns `"done"`, which fulfils the promise and queues
   the `.then` reaction → prints 5.

### Errors and cleanup

```js
async function loadProfile(id) {
  const spinner = showSpinner();
  try {
    const res = await fetch(`/api/users/${id}`);
    if (!res.ok) throw new Error(`HTTP ${res.status}`); // fetch only rejects on network failure
    return await res.json();       // `return await` inside try so errors are caught HERE
  } catch (err) {
    report(err);
    throw err;                     // rethrow: caller's promise rejects
  } finally {
    spinner.hide();                // runs on success, error or early return
  }
}
```

### Sequential awaits vs concurrent starts

```js
// Sequential: ~200 ms. B doesn't START until A finishes.
const a = await getA();   // 100 ms
const b = await getB();   // 100 ms

// Concurrent: ~100 ms. Both start now; await their completion together.
const [a2, b2] = await Promise.all([getA(), getB()]);
```

A promise represents an operation **already started**. Calling `getA()` begins the work;
`await` only decides *where this function waits*. So when you `await`, the promise may be
pending, or long since fulfilled.

> **Pitfall:** `const pA = getA(); const pB = getB(); await pA; await pB;` is concurrent,
> but if `pB` rejects while you wait on `pA`, it is briefly unhandled. Prefer `Promise.all`.

---

## 5. Promise Combinators

| Combinator | Fulfils when | Rejects when | Result shape | Empty input | Use for |
|---|---|---|---|---|---|
| `Promise.all` | **All** fulfil | **First** rejection (fail-fast) | Values in **input order** | `[]` immediately | Independent required results |
| `Promise.allSettled` | **All** settle | Never | `{status, value}` / `{status, reason}` | `[]` | Batches where partial failure is acceptable |
| `Promise.race` | First **settles** fulfilled | First settles rejected | That single value/reason | **Pending forever** | Timeouts, first response |
| `Promise.any` | First **fulfils** | **All** reject | Single value / `AggregateError` | Rejects `AggregateError` | Redundant sources, fastest mirror |

**Combinators coordinate, they don't control.** When `all` rejects or `race` settles, the
other operations **keep running**: no cancellation, no parallel JS. Their later results are
ignored (and later rejections are considered handled). Cancel explicitly with `AbortSignal`.

---

## 6. Practical Patterns

### Sequential vs concurrent collections

```js
for (const id of ids) await save(id);           // sequential: order matters, or rate limits
await Promise.all(ids.map(id => save(id)));     // concurrent: independent, small n

ids.forEach(async id => { await save(id); });   // ✗ forEach ignores returned promises:
console.log("done?");                           //   prints before any save completes, errors unhandled

const active = users.filter(async u => await isActive(u)); // ✗ a Promise is always truthy → keeps all
const flags  = await Promise.all(users.map(isActive));    // ✓ resolve first…
const active2 = users.filter((_, i) => flags[i]);         //   …then filter synchronously
```

More traversal pitfalls: [Collection Traversal §4](../002-fundamentals/004-collection-traversal-and-iteration.md#4-mutation--async-callback-pitfalls).

### Bounded concurrency (API limits, DB pools)

```js
async function mapWithLimit(items, limit, fn) {
  const results = new Array(items.length);
  let next = 0;
  async function worker() {
    while (next < items.length) {
      const i = next++;               // safe: no other JS runs between read and increment
      results[i] = await fn(items[i], i);
    }
  }
  const workers = Array.from({ length: Math.min(limit, items.length) }, worker);
  await Promise.all(workers);
  return results;                     // input order preserved
}
```

At most `limit` operations are in flight. Run-to-completion makes the shared counter safe.
Production libraries (e.g. `p-limit`) add error policies.

### Timeouts & cancellation with `AbortController`

```js
// Browser, or Node.js 20.3+ (AbortSignal.any)
const controller = new AbortController();           // user can cancel: controller.abort()
const signal = AbortSignal.any([controller.signal, AbortSignal.timeout(5000)]);

try {
  const res = await fetch(url, { signal });
  return await res.json();
} catch (err) {
  if (err.name === "TimeoutError") { /* took > 5 s */ }
  else if (err.name === "AbortError") { /* cancelled by user */ }
  else throw err;
}
```

- A signal is a **request**; only APIs that accept it (fetch, Node streams/timers, your own
  code checking `signal.aborted` / listening for `abort`) actually stop.
- `Promise.race([work, timeout])` only stops **waiting**; `work` keeps consuming resources.
- Always release resources in `finally` (locks, connections, spinners, listeners).

### Async sequences

Paginated APIs and streams are best modelled as **async iterables** consumed with
`for await...of`. See [Asynchronous Iteration](../002-fundamentals/005-iterable-iterator-protocols-and-generators.md#5-asynchronous-iteration).

---

## 7. Production Engineering Implications

| Concern | Practice |
|---|---|
| **Accidental serial awaits** | Independent calls → start together (`Promise.all`); a request waterfall adds up latencies. |
| **Unbounded concurrency** | `Promise.all(10_000 requests)` overwhelms APIs, pools and memory. Bound it. |
| **Event-loop blocking** | Large `JSON.parse`, sync crypto/fs, heavy loops stall *every* request (Node) or the UI (browser). Measure, chunk or offload. |
| **Partial failure** | Decide per use case: fail-fast (`all`), collect (`allSettled`), or fallback (`any`). |
| **Retries** | Use backoff + jitter, retry only transient errors, and make operations **idempotent** (idempotency keys) or retries may double-charge. |
| **Races on shared state** | Each `await` is a point where other code can run. Re-check assumptions after it; ignore stale responses (request ids / `AbortController`) in UIs. |
| **Ownership of promises** | Every promise is awaited, returned or `.catch`ed; lint with `no-floating-promises`. |
| **Right tool** | I/O-bound → async APIs. CPU-bound → Workers / worker threads / services. UI updates → rAF or framework scheduling. |

---

## 8. Active Recall — Predict Before Expanding

### A. Executor, then, await interleaving

```js
console.log("A");
const p = new Promise(resolve => { console.log("B"); resolve("C"); });
(async () => {
  console.log("D");
  console.log(await p);
  console.log("E");
})();
p.then(() => console.log("F"));
console.log("G");
```

<details>
<summary>Show answer & reason</summary>

`A B D G C E F`. The executor (B) and the async function up to `await` (D) run
synchronously. The `await p` reaction is registered **before** `p.then(F)`, so its
continuation is queued first: it logs `C` and then `E` in the same microtask before `F`
runs.

</details>

### B. Where does the error go?

```js
async function run() {
  try {
    return fail();          // fail() returns a rejected promise
  } catch {
    return "handled";
  }
}
async function fail() { throw new Error("x"); }
run().then(console.log, e => console.log("rejected:", e.message));
```

<details>
<summary>Show answer & reason</summary>

`rejected: x`. `return fail()` hands the promise outward **without awaiting it inside
`try`**, so the local `catch` never sees the rejection. `return await fail()` would print
`handled`.

</details>

### C. Combinator outcomes

```js
const ok  = v  => new Promise(r => setTimeout(() => r(v), 10));
const bad = e  => new Promise((_, j) => setTimeout(() => j(new Error(e)), 5));
Promise.all([ok(1), bad("x")]).catch(e => console.log("all:", e.message));
Promise.any([ok(2), bad("y")]).then(v => console.log("any:", v));
Promise.race([ok(3), bad("z")]).catch(e => console.log("race:", e.message));
```

<details>
<summary>Show answer & reason</summary>

`all: x`, `race: z` (at ~5 ms, in registration order), then `any: 2` (~10 ms).
`all` fails fast on the first rejection; `race` takes the first settlement, which is the
5 ms rejection; `any` ignores rejections until a fulfilment arrives. The 10 ms timers still
fire: nothing was cancelled.

</details>

**Previous:** [004 — JavaScript Execution Architecture](004-javascript-execution-architecture.md).

---

## 9. Quick Recall — Interview One-Liners

| Question | Crisp answer |
|---|---|
| **Concurrency vs parallelism in JS?** | JS overlaps waiting (concurrency) on one stack; parallel execution needs Workers or other processes. |
| **Does `async` make code run in the background?** | No: it returns a promise; CPU work inside still blocks the stack. |
| **When does a Promise executor run?** | Synchronously, inside the `new Promise` call. |
| **Resolved vs fulfilled?** | Resolved = fate locked in (may still be pending, following another promise); fulfilled = settled with a value. |
| **What does `.then` return?** | A new promise settled by its handler's return value, adopted promise, or thrown error. |
| **What happens at `await`?** | The function suspends; the caller continues; resumption is a microtask after settlement. |
| **Code before the first `await`?** | Runs synchronously as part of the call. |
| **`return p` vs `return await p` in `try`?** | Only `return await` lets the local `catch`/`finally` observe the rejection. |
| **Why is `forEach(async …)` wrong?** | Returned promises are ignored: no waiting, no error propagation. |
| **`all` vs `allSettled` vs `race` vs `any`?** | Fail-fast all · all outcomes · first settlement · first fulfilment (AggregateError if none). |
| **Do combinators cancel losers?** | No: use `AbortController`/`AbortSignal` with APIs that honour it. |
| **How to cap concurrency?** | A worker-pool/limiter: at most N in-flight promises; start the next as one finishes. |
