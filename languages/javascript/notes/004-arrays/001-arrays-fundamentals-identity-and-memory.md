# 001 — Arrays: Fundamentals, Identity & Memory

> **One-line takeaway:** An Array is an **object with indexed-property and length rules**,
> not a contiguous-memory promise. Distinguish **length from presence**, and **copying a
> container from copying the objects it references**.

---

## 1. Core Mental Model — Object, Indexes, Identity

An ordinary array instance inherits through `Array.prototype → Object.prototype → null`.
Its methods come from that chain; special array behaviour comes from its internal property
semantics, not merely its prototype. `{ 0: "a", length: 1 }` is array-like, not an Array.

| Check / structure | Meaning |
|---|---|
| `typeof []` | `"object"`; Array is not an additional ECMAScript language type. |
| `Array.isArray(value)` | Array-brand check; works across realms such as iframes. |
| `value instanceof Array` | Prototype relationship; may fail for arrays from another realm or be affected by prototype changes. |
| `Uint8Array`, other TypedArrays | Buffer-backed numeric/BigInt element types, no ordinary array holes; not Arrays under `Array.isArray`. View size may depend on a resizable buffer. |

Arrays can grow and hold heterogeneous values. Consistent types and record shapes often
improve domain clarity and can help engine specialisation; neither is a language
requirement. Representation and cost belong in [003 — Internals](003-arrays-performance-internals-and-engineering.md).
References: [array exotic objects](https://tc39.es/ecma262/multipage/ordinary-and-exotic-objects-behaviours.html#sec-array-exotic-objects),
[Array.isArray](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/isArray).

## 2. Creation — Elements or Empty Slots?

| Form | Contract / pitfall |
|---|---|
| `[]`, `[a, b]` | Literal elements; usually the clearest choice. |
| `Array()` / `new Array()` | Same overloads: one Number specifies length, otherwise arguments are elements. |
| `Array.of(...values)` | Every argument is an element, including a single Number. |
| `Array.from(source, mapFn)` | Consumes an iterable, otherwise indexed array-like properties/length; maps during construction without a separate intermediate array. |

```js
console.log(Array(3).length, 0 in Array(3)); // 3 false: not three undefined properties
console.log(Array.of(3)); // [3]
console.log(Array.from({ length: 3 }, (_, i) => i)); // [0, 1, 2]
console.log(Array.from(new Set([2, 2, 4]), n => n / 2)); // [1, 2]
```

`Array(3)` creates three empty slots; `Array("3")` creates `["3"]`. Invalid numeric lengths
such as `3.5` throw `RangeError`. `Array.from` produces present values, substituting
`undefined` for missing indexed reads. Iterable vs array-like is explained in
[Collection Traversal](../002-fundamentals/004-collection-traversal-and-iteration.md#2-property-enumeration-vs-value-iteration).
References: [Array constructor](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/Array),
[Array.from](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/from).

## 3. Indexing & Length — An Upper Bound, Not a Count

Array indexes are canonical string property names for integers **0 through `2 ** 32 - 2`**.
`"01"`, `"-1"` and `"4294967295"` are ordinary property names, not array indexes.
`length` ranges from 0 through **`2 ** 32 - 1`**; allocation limits can be much lower.

```js
const arr = [];
arr[5] = "Hello";
console.log(arr.length, 0 in arr); // 6 false
arr[-1] = "metadata";
console.log(arr[-1], arr.at(-1), arr.length); // metadata Hello 6
arr.length = 2;
console.log(5 in arr, arr[-1]); // false metadata
```

Writing an index at/above current length extends length to `index + 1`, leaving gaps.
Increasing length creates holes, not stored values; decreasing it deletes indexed
properties beyond the new boundary. Non-writable length/non-configurable properties can
prevent these operations; truncation is not a transactional rollback mechanism.
`at(-1)` reads relative to the end; `arr[-1]` accesses a named property. Out-of-range
`at` returns `undefined`.

## 4. Sparse Arrays — Missing Is Not Undefined

A hole is an **absent own indexed property** below length. Reading it normally returns
`undefined`, but prototype lookup can supply a value. `index in arr` tests the entire
prototype chain; use `Object.hasOwn(arr, index)` for own presence.

| Operation | Ordinary holes, without inherited indexed properties |
|---|---|
| `delete arr[i]` | Removes the property, leaves length/other indexes unchanged. |
| `arr.splice(i, 1)` | Removes a position and shifts later indexes; changes length. |
| `for...of`, array spread, `Array.from` | Read the position as `undefined`; copies create present entries. |
| `forEach`, `map` | Skip absent indexes; `map` preserves their output positions as holes. |
| `find` | Reads holes as `undefined`, until a match is found. |
| `slice`, ordinary `concat` | Preserve absent positions in their shallow copies. |

Presence-testing methods may visit inherited indexed properties. A sparse array therefore
changes correctness as well as possible engine paths; do not use holes as an accidental
substitute for explicit application state. Full callback contracts are in
[Collection Traversal](../002-fundamentals/004-collection-traversal-and-iteration.md#3-array-callback-contracts).
Reference: [MDN: array methods and empty slots](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array#array_methods_and_empty_slots).

## 5. Identity, Sharing & Copies

`[1, 2] === [1, 2]` is false: separate objects, not structural comparison. Assignment
aliases an array; `const` prevents rebinding but permits `push` and element writes.
Function arguments are **passed by value**: a copied reference permits shared mutation,
but rebinding the parameter cannot rebind the caller's variable.

```text
source ──→ array A ──→ record X
copy   ──→ array B ──→ record X    shallow copy: two containers, shared element
```

```js
const source = [{ done: false }];
const alias = source, copy = source.slice();
copy[0].done = true;
copy.push({ done: false });
console.log(source.length, copy.length, source[0].done); // 1 2 true
console.log(alias === source, copy === source, copy[0] === source[0]); // true false true
```

| Technique | What gets copied? |
|---|---|
| `b = a` | Reference only; same array. |
| `[...a]`, `a.slice()`, `Array.from(a)`, `a.concat()` | New shallow container; nested arrays/objects remain shared. Hole handling differs above. |
| `structuredClone(a)` | Deep clone of supported data, preserving cycles and sharing relationships within the clone. |

`structuredClone` is a host API, not a universal object-graph duplicator: functions, symbol
values and DOM nodes cannot be cloned; custom prototypes, accessor descriptors and class
private elements are not preserved. Shared-memory data also needs its own ownership policy.
See [structured clone limitations](https://developer.mozilla.org/en-US/docs/Web/API/Web_Workers_API/Structured_clone_algorithm)
and the [general value model](../002-fundamentals/001-variables-and-data-types.md#4-critical-distinctions--values-identity--copying).

## 6. Destructuring, Spread & Nested Arrays

```js
const [a = 1, b = 2, , ...tail] = [undefined, null, 9, 4, 5];
console.log(a, b, tail); // 1 null [4, 5]
const combined = [0, ...tail]; // [0, 4, 5]: expand values, not their object graphs
```

Destructuring consumes an iterator: a comma skips a value; defaults apply only to
`undefined` (including missing yielded values), **not null**. Rest collects remaining
values into a new array; spread expands an iterable in an expression. Neither deep-clones
elements. See [Iteration Protocols](../002-fundamentals/005-iterable-iterator-protocols-and-generators.md#2-iterable-vs-iterator).

Nested arrays form matrices via `matrix[row][column]`, but rows are still independent
objects only if constructed independently. `Array(n).fill([])` repeats **one row reference**;
use `Array.from({ length: n }, () => [])`. For a zero-initialised DP table:
`Array.from({ length: rows }, () => Array(cols).fill(0))`. Primitive zeros are safe to repeat.

---

## 7. Active Recall — Predict Before Expanding

### A. Presence survives some copies, not others

```js
const a = [undefined, , 3];
delete a[2];
const sliced = a.slice(), spread = [...a];
console.log(a.length, 0 in a, Object.hasOwn(a, 1));
console.log(1 in sliced, 1 in spread, spread[2]);
```

<details>
<summary>Show answer & explanation</summary>

`3 true false`; `false true undefined`. Delete leaves a hole and keeps length. Slice
preserves absent indexes; iterable spread reads them and writes present undefined values.

</details>

### B. Separate bindings, shared rows

```js
const bad = Array(2).fill([]);
const good = Array.from({ length: 2 }, () => []);
bad[0].push(1);
good[0].push(1);
function change(rows) { rows[0].push(2); rows = []; }
change(good);
console.log(bad, good);
console.log(bad[0] === bad[1], good[0] === good[1]);
```

<details>
<summary>Show answer & explanation</summary>

`[[1], [1]]`, `[[1, 2], []]`; `true false`. Fill shares one row; the factory creates two.
Parameter mutation reaches the shared array, while parameter reassignment stays local.

</details>

**Previous:** [Strings: Regex, Performance & Security](../002-fundamentals/008-strings-regex-performance-and-security.md).
**Next:** [002 — Core APIs, Transformation & Sorting](002-arrays-core-apis-transformation-and-sorting.md).

---

## 8. Quick Recall — Interview One-Liners

| Question | Crisp answer |
|---|---|
| **What makes an Array special?** | Indexed-property/length semantics, not a new language type or guaranteed memory layout. |
| **Why prefer Array.isArray?** | It checks the Array brand across realms; instanceof checks prototype relationships. |
| **Array(3) vs Array.of(3)?** | Length 3 with holes vs one present element containing 3. |
| **Does length count elements?** | No: it bounds indexed positions; present properties may be fewer. |
| **Maximum index vs length?** | Index `2 ** 32 - 2`; length `2 ** 32 - 1`. Larger numeric-looking keys can be ordinary properties. |
| **Hole vs undefined?** | Missing indexed property vs a present property whose value is undefined; own presence needs Object.hasOwn. |
| **delete vs splice?** | Remove a property without shifting vs remove positions and shift later elements. |
| **Why does a shallow copy still share changes?** | Only the container is new; referenced objects retain identity. |
| **Are array parameters passed by reference?** | By value; the copied reference permits mutation, but rebinding a parameter is local. |
| **Why does fill([]) break a matrix?** | It repeats one object reference; a per-row factory creates independent rows. |
