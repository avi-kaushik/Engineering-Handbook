# 003 — Arrays: Performance, Internals & Engineering

> **One-line takeaway:** Separate **language semantics, engine representation, algorithmic
> cost and ownership policy**. Choose structures and data flow for the workload; profile
> before trading clear code for fewer allocations or speculative engine advantages.

---

## 1. Core Mental Model — Four Layers of Reasoning

| Layer | Interview question |
|---|---|
| **ECMAScript semantics** | Which indexed properties exist, what mutates, and which references are shared? |
| **Engine implementation** | Can this representation/code path be specialised? |
| **Algorithm/data structure** | How much work and memory grows with input size and query count? |
| **Application architecture** | Who owns the data, where should it be processed, and how much must be materialised? |

An Array's indexed-property contract does **not** require contiguous memory or a particular
capacity-growth strategy. Accessors, proxies, sparse properties and user callbacks can
invalidate simple performance assumptions. Revisit [semantics](001-arrays-fundamentals-identity-and-memory.md)
before attributing observable behaviour to an imagined memory diagram.

## 2. V8 Elements Kinds — A Useful, Qualified Model

V8 can optimise ordinary dense arrays using specialised backing stores and element kinds:

```text
                         packed (present positions) / holey (possible missing positions)
Element category:        small tagged integers → doubles → general tagged values
```

Small integers, floating-point numbers and general references can need different handling.
A new value kind or a hole may trigger a representation transition and additional checks
or invalidate optimised assumptions. Packed arrays permit simpler fast paths; holey access
may require checking presence/prototypes. Very sparse arrays can use dictionary-like storage.
Record object shapes are a separate optimisation dimension from the array's element kind.

**Do not turn this into a language rule or “never mix types” mandate.** Stable domain
schemas and intentional construction help clarity first. Exact representations and
transitions are version-dependent; even the older “holey forever” rule has a modern
`fill()` exception. Source: [V8: elements kinds](https://v8.dev/blog/elements-kinds).

For numeric buffers or binary protocols, consider TypedArrays when their numeric and
buffer semantics fit; they are not a blanket replacement for object sequences.

## 3. Typical Costs — Not Language Guarantees

Planning estimates below assume ordinary optimised dense arrays, constant-cost callbacks
and comparisons, and no observable exotic-property behaviour. `n` is input length, `k`
copied/inserted elements, `m` total concatenated output length.

| Operation | Typical cost | Why / caveat |
|---|---|---|
| Index read/write | O(1) | Sparse, accessor/proxy or representation changes can differ. |
| `push` / `pop` one element | Amortised O(1) / O(1) | Growth can allocate/copy; appending k items adds O(k). |
| `shift` / `unshift` | O(n) | Later indexes may need reindexing/moving. |
| `includes` / `find` | O(n) worst case | Early match may finish sooner. |
| `map` / `filter` | O(n) time, up to O(n) result space | Callback work can dominate. |
| `slice` / shallow copy | O(k) time and result space | Copies container entries, not nested graphs. |
| `splice` | O(n + k) worst case | Removal/insertion may move a suffix and produce removed elements. |
| `concat` | O(m) time and result space | All retained output entries must be represented. |
| `sort` / `toSorted` | Often O(n log n) comparisons; toSorted adds O(n) result storage | Algorithm, scratch memory, comparator calls and adaptivity vary. |
| Repeated growing accumulator spread | O(n²) total copied entries | 1 + 2 + … + n; allocation/GC cost accompanies it. |

ECMAScript specifies results and observable steps, **not these universal time bounds**.
Sorting does not promise a specific algorithm or auxiliary-space bound; V8's
[sorting discussion](https://v8.dev/blog/array-sort) illustrates implementation tradeoffs.
An O(n²) join/search pipeline usually matters more than shaving one callback invocation.

## 4. Array vs Set vs Map

| Structure | Best fit | Typical lookup / tradeoff |
|---|---|---|
| **Array** | Ordered indexed sequence, duplicates meaningful | Membership scans O(n); often simplest for small/one-off work. |
| **Set** | Unique values, repeated membership checks | Commonly average O(1) has; construction O(n) in typical hash implementations plus extra storage. |
| **Map** | Key → record lookup, object keys | Commonly average O(1) get; index construction and maintaining consistency cost work/memory. |

Set/Map require **average sublinear access**, not a mandated hash table or universal O(1).
They use SameValueZero for keys/values; objects still compare by identity.
See [MDN: Set performance](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Set#performance).

For many permission checks, `const allowed = new Set(permissionIds)` avoids rescanning the
list on every request check. For repeated user-ID lookups, build
`new Map(users.map(user => [user.id, user]))`; define how duplicate IDs are handled
(later entries replace earlier ones). Rebuilding either structure for a single tiny lookup
may cost more than scanning. Cached indexes also need an invalidation/update policy.

## 5. Transformation Costs & Mutation During Traversal

`filter().map()` clearly separates selection from transformation, at the cost of an
intermediate array. A hot path may use one loop and a locally owned result array to reduce
allocations. Local `push` into a fresh result is compatible with immutable public state;
mutating shared input is a different ownership decision.

Avoid growing-array/object spread inside every reducer call. Mutating a private accumulator
can be linear; choose a dedicated grouping method or a loop if it reads more clearly.
Deep-cloning every record is not a free substitute: it consumes time and memory and destroys
useful sharing. Measure representative sizes, retained memory and GC; do not extrapolate
from a tiny warmed-up microbenchmark.

**Traversal is not a snapshot:** indexed loop conditions and array iterators may observe
live length. Callback methods generally capture initial length but read later values;
presence-testing methods skip deleted indexes, while find reads them. Removing index i
with splice shifts the next item into i, so a forward loop increment can skip it.

Prefer `filter` for non-mutating removal, or deliberately traverse backward when in-place
removal and ownership make sense. Hole-sensitive code should use the
[presence/copying recap](001-arrays-fundamentals-identity-and-memory.md#4-sparse-arrays--missing-is-not-undefined),
not assume every callback visits the same positions.

## 6. Immutable Application State — Copy Affected Paths

React/Redux-style state relies on reference changes for predictable updates and memoisation.
Mutating a state/prop array with sort can change a previous snapshot while retaining its
identity; a state update using the same reference may be skipped. Copying only the outer
array is insufficient when editing a shared record.

```js
const previous = [{ id: 1, profile: { name: "Avi" } }, { id: 2, profile: { name: "Sam" } }];
const next = previous.map(user => user.id === 1
  ? { ...user, profile: { ...user.profile, name: "Ada" } }
  : user);
console.log(previous[0].profile.name, next[0].profile.name); // Avi Ada
console.log(next === previous, next[0] === previous[0], next[1] === previous[1]); // false false true
```

The changed path gets new references; unchanged records stay shared. Use `toSorted` for
an ordered copy or `with` for a positional replacement; neither clones nested objects.
Do not copy unchanged state gratuitously: unstable references can defeat memoisation and
increase allocation. See [React: updating arrays in state](https://react.dev/learn/updating-arrays-in-state).

## 7. Async Workflows & Large Data

```js
async function loadUsers(ids, loadUser, concurrent = false) {
  if (concurrent) return Promise.all(ids.map(id => loadUser(id)));
  const users = [];
  for (const id of ids) users.push(await loadUser(id));
  return users;
}
```

`forEach(async ...)` ignores callback promises; `map(async ...)` returns promises, not loaded
records. Await a loop for sequential starts, or aggregate independent starts with Promise.all.
An awaited rejection propagates; Promise.all rejects without cancelling already-started
work. Bound concurrency when database pools, rate limits or memory make unbounded fan-out
unsafe. Sequentially consuming existing promises does not un-start their work.
See the existing [async iteration/work recap](../002-fundamentals/005-iterable-iterator-protocols-and-generators.md#6-sequential-vs-concurrent-work).

For large API/database results, decide **where processing belongs**:

- Filter/project/sort in the database when that reduces transferred/materialised data;
  request stable ordering for meaningful pagination.
- Paginate or stream rather than load every record; async iterables can process chunks
  incrementally. Spreading or Array.from materialises a whole iterable again.
- Avoid repeated full copies and unnecessary intermediate arrays; keep only fields/results
  the next stage needs. Peak live data and retained references drive memory pressure and GC.
- Use indexes/sets/maps for repeated access patterns; budget their construction and memory.

Concurrency control, query plans and stream backpressure deserve their own notes; a faster
local array loop does not fix transferring millions of unnecessary records.

---

## 8. Active Recall — Predict Before Expanding

### A. Removing while advancing

```js
const values = [1, 2, 2, 3];
for (let i = 0; i < values.length; i++) {
  if (values[i] === 2) values.splice(i, 1);
}
console.log(values);
console.log([1, 2, 2, 3].filter(n => n !== 2));
```

<details>
<summary>Show answer & explanation</summary>

`[1, 2, 3]`; `[1, 3]`. Splice moved the second 2 into the just-visited index, then i++
skipped it. Filter instead constructs the selected sequence without shifting its source.

</details>

### B. A new array is not necessarily new state

```js
const old = [{ id: 1, done: false }, { id: 2, done: false }];
const copy = [...old];
copy[0].done = true;
const updated = old.map(item => item.id === 2 ? { ...item, done: true } : item);
console.log(old[0].done, old[1].done);
console.log(updated[0] === old[0], updated[1] === old[1]);
```

<details>
<summary>Show answer & explanation</summary>

`true false`; `true false`. Spread copied the container but shared the first record,
mutating old state. Map replaced only record 2 and preserved the other identity.

</details>

**Previous:** [002 — Core APIs, Transformation & Sorting](002-arrays-core-apis-transformation-and-sorting.md).

---

## 9. Quick Recall — Interview One-Liners

| Question | Crisp answer |
|---|---|
| **Are Arrays guaranteed contiguous?** | No: ECMAScript defines indexed-property behaviour, not a physical storage layout. |
| **Why do elements kinds matter?** | Engines may specialise types/presence; representation transitions can add work or change optimised paths. |
| **Is holey forever a language rule?** | No; even V8 implementation guidance has version-dependent exceptions. |
| **Why avoid repeated front removals for a queue?** | Reindexing can make each operation linear; consider a head index or a dedicated queue representation. |
| **Is Set.has guaranteed O(1)?** | No: average sublinear access is required; typical implementations often provide average constant lookup. |
| **When is an index worth building?** | Repeated queries can amortise construction/storage; one tiny scan may be cheaper. |
| **What is structural sharing?** | Copy changed containers/records while reusing unchanged identities; copying everything is unnecessary. |
| **Why can accumulator spread be quadratic?** | Every step copies the growing prior result, summing to quadratic total work. |
| **Why does forward splice skip items?** | Removal shifts the next item backward, then the loop advances past it. |
| **Does Promise.all enforce limits or cancellation?** | Neither: apply a concurrency/cancellation policy separately. |
| **First response to huge datasets?** | Reduce transfer/materialisation with suitable database work, pagination and streaming before micro-optimising loops. |
