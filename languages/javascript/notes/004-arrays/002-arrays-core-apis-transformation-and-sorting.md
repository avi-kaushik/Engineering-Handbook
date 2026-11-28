# 002 — Arrays: Core APIs, Transformation & Sorting

> **One-line takeaway:** Choose by **intent, mutation, return value and equality contract**.
> A new array can still share its elements; a callback's result can mean a value, a
> decision or the next accumulator. Those distinctions matter more than memorising names.

---

## 1. Core Mental Model — Select the Contract

| Need | Prefer | Why |
|---|---|---|
| Transformed array / matching elements | `map` / `filter` | Produce values / retain qualifying original elements. |
| First matching record / position | `find` / `findIndex` | Predicate search, early exit; Last variants search backward. |
| Membership / any / all | `includes` / `some` / `every` | Value equality vs predicates. |
| Aggregate / expand each input | `reduce` / `flatMap` | Carry state / map then flatten one level. |
| Immutable order or edit | `toSorted`, `toReversed`, `toSpliced`, `with` | New shallow container. |
| Grouped records | `Object.groupBy` / `Map.groupBy` | Property-key groups / arbitrary-key groups. |
| Arbitrary early termination | `for...of` | Direct break/continue; callback return is not loop control. |

These APIs generally return values or arrays, not immutable object graphs. The
[identity/copying rules](001-arrays-fundamentals-identity-and-memory.md#5-identity-sharing--copies)
apply throughout. Examples assume ordinary arrays and unmodified built-ins.

## 2. Mutation, Extraction & Combination

| Method / purpose | Mutates? | Returns | Pitfall |
|---|---|---|---|
| `push` / append | Yes | New length | Not the array. |
| `pop` / remove last | Yes | Removed value, or undefined | Undefined can also be an actual element. |
| `unshift` / prepend | Yes | New length | Reindexes existing elements. |
| `shift` / remove first | Yes | Removed value, or undefined | Later indexes move down. |
| `splice(start, count, ...items)` / edit | Yes | Array of removed elements | Changes source length/positions. |
| `sort`, `reverse` / reorder | Yes | Same array reference | Mutates aliases, props and state too. |
| `fill(value, start, end)` / overwrite | Yes | Same array | Repeats one value/reference; does not grow length. |
| `copyWithin(target, start, end)` / copy positions internally | Yes | Same array | Overlap handled; overwrites, does not insert/grow. |
| `slice(start, end)` / extract | No | New shallow array | End excluded; negative bounds count from end. |
| `concat` / combine | No | New shallow array | Ordinary array arguments spread one level; nested contents remain shared. |
| `flat(depth = 1)` / flatten | No | New shallow array | Removes holes at levels traversed; does not clone leaf objects. |
| `flatMap(fn)` / expand | No | New shallow array | Flattens returned arrays one level, not arbitrary iterables. |

Front operations may move many indexed properties, unlike appending at the end; see
[cost estimates](003-arrays-performance-internals-and-engineering.md#3-typical-costs--not-language-guarantees).

```js
const a = [1, 2, 3, 4];
console.log(a.slice(1, 3));       // [2, 3]; a unchanged
console.log(a.splice(1, 2, 9), a); // [2, 3], [1, 9, 4]
console.log(a.concat([5]), [...a, 5]); // [1, 9, 4, 5] twice
console.log([1, [2, [3]]].flat()); // [1, 2, [3]]
console.log([1, 2].flatMap(n => [n, n * 10])); // [1, 10, 2, 20]
```

Spread consumes the iterable protocol; concat follows its own spreading rules. For plain
arrays both combine values, but neither deep-copies. References:
[flat](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/flat),
[flatMap](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/flatMap).

## 3. Search — Value, Predicate, Index or Record?

| Family | Match contract | Result / missing | Holes* |
|---|---|---|---|
| `includes(value)` | SameValueZero | Boolean | Read as undefined |
| `indexOf` / `lastIndexOf` | Strict equality; first / last position | Index / `-1` | Skipped |
| `find` / `findLast` | Predicate; forward / backward | Value / undefined | Visited |
| `findIndex` / `findLastIndex` | Predicate; forward / backward | Index / `-1` | Visited |

*Assumes no inherited indexed properties. SameValueZero equates **NaN with NaN**, and
equates signed zeros; strict equality does not equate NaN. Both compare objects by identity.

```js
const users = [{ id: 7 }, { id: 9 }];
console.log([NaN].includes(NaN), [NaN].indexOf(NaN)); // true -1
console.log(users.includes({ id: 7 }), users.includes(users[0])); // false true
console.log(users.find(user => user.id === 7) === users[0]); // true
```

Use predicates to search records by ID, not a freshly created object. A found undefined
element and no match both make `find` return undefined; use `findIndex` when presence
itself matters. Never test an index by truthiness: zero is a valid hit, -1 is truthy.
References: [includes](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/includes),
[findLast](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/findLast).

## 4. Transformation & Accumulation

None of these methods mutates the receiver **by itself**; callbacks can still mutate it
or its objects. Most callbacks receive `(value, index, array)`; reduce adds an accumulator.

| Method | Callback result → method result | Stops early? | Empty / sparse* |
|---|---|---|---|
| `forEach` | Ignored → undefined | No | No calls on empty; skips holes. |
| `map` | Output element → array | No | Empty → []; skips/preserves holes. |
| `filter` | Truthy keeps original → array | No | Empty → []; skips holes, packs matches. |
| `some` / `every` | Truthiness → boolean | First decisive result | Empty → false / true; skip holes. |
| `reduce` | Next accumulator → final value | No | Needs seed without present elements; skips holes. |
| `flatMap` | Element/array → flattened array | No | Empty → []; skips source holes and holes in flattened arrays. |

```js
const nums = [1, 2, 3];
console.log(nums.map(n => n * 2), nums.filter(n => n > 1)); // [2, 4, 6], [2, 3]
console.log(nums.some(n => n > 2), nums.every(n => n > 0)); // true true
console.log(nums.forEach(() => 99)); // undefined: callback results discarded
const sum = nums.reduce((acc, n) => acc + n, 0);
console.log(sum); // 6: accumulator 0 → 1 → 3 → 6
```

`reduce` feeds each returned accumulator into the next call. Without a seed, the first
present element becomes the initial accumulator and is not passed as current value; no
present element means `TypeError`. A seed makes empty-input behaviour explicit.
Use it for sums, aggregation or building a different structure; prefer map/filter for
those specific intents and groupBy for straightforward grouping. Repeated `[...acc, item]`
or `{ ...acc, [key]: value }` can copy a growing accumulator quadratically; see
[engineering tradeoffs](003-arrays-performance-internals-and-engineering.md#5-transformation-costs--mutation-during-traversal).
Reference: [MDN: reduce](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/reduce).

The detailed [callback, hole and async pitfalls](../002-fundamentals/004-collection-traversal-and-iteration.md#3-array-callback-contracts)
remain in the traversal note; `return` from a callback never substitutes for `break`.

## 5. Sorting — Comparator Correctness Before Speed

```js
const numbers = [10, 2, 30, 4];
console.log(numbers.sort());             // [10, 2, 30, 4]: string lexicographic order
console.log(numbers.sort((a, b) => a-b)); // [2, 4, 10, 30]
console.log(numbers.toSorted((a, b) => b-a)); // [30, 10, 4, 2]; numbers unchanged
```

A comparator returns **negative / zero / positive** for before / tied / after. For ordinary
finite Numbers, `a - b` ascends and `b - a` descends; define a policy for NaN/missing values.
Returning `a > b` is not a complete ordering. Be deterministic, pure, antisymmetric and
transitive; inconsistent comparators can produce engine-dependent results.

Sort is **stable**: comparator ties preserve original relative order. Thus
`rows.toSorted((a, b) => a.priority - b.priority)` retains source order among equal
priorities. Default sort puts undefined values after defined values, and retained holes
after undefined; stability does not imply a specific sorting algorithm or complexity.

For human-facing names, reuse `new Intl.Collator(locale, options).compare`, e.g.
`rows.toSorted((a, b) => collator.compare(a.name, b.name))`; compare signs, not exact
magnitudes. See [sorting semantics](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/sort)
and the [collation refresher](../002-fundamentals/007-strings-unicode-encoding-and-i18n.md#4-normalisation--locale-aware-comparison).

## 6. Copying Edits & Grouping

| Mutating operation | Copying alternative | Result |
|---|---|---|
| `sort(compare)` | `toSorted(compare)` | New sorted array. |
| `reverse()` | `toReversed()` | New reversed array. |
| `splice(start, count, ...items)` | `toSpliced(start, count, ...items)` | New edited array, **not** the removed items. |
| `a[index] = value` | `a.with(index, value)` | New array with one replaced element. |

All copy shallowly and leave the source untouched. They produce dense results, reading
retained holes as undefined. `with(-1, value)` replaces the last position; an out-of-range
effective index throws `RangeError`, unlike `at` returning undefined. Useful for predictable
state updates, but nested objects still need deliberate path copying.
References: [with](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/with),
[toSpliced](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/toSpliced).

**Grouping consumes an iterable and retains element references:**

| API | Key contract / result | Choose when |
|---|---|---|
| `Object.groupBy(items, fn)` | Callback keys coerced to string or Symbol; null-prototype object of group arrays | Named categories such as status; use Object.hasOwn, not result.hasOwnProperty. |
| `Map.groupBy(items, fn)` | Arbitrary keys, including object identity; Map of group arrays | Domain objects or non-string keys should remain distinct. |

Grouping creates containers, not cloned records; mutating a grouped record affects the
original. Neither is an Array instance method. See [Object.groupBy](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Object/groupBy)
and [Map.groupBy](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Map/groupBy).

> **Compatibility:** findLast/findLastIndex and copying Array methods are ES2023 APIs;
> Object/Map.groupBy are ES2024. Check deployed runtimes or provide tested polyfills.
> TypeScript library declarations supply types, not runtime implementations.

---

## 7. Active Recall — Predict Before Expanding

### A. Search and copying do not agree about holes

```js
const a = [, NaN, 2];
const b = a.with(-1, 9);
console.log(a.includes(undefined), a.indexOf(undefined));
console.log(a.includes(NaN), a.indexOf(NaN));
console.log(0 in a, 0 in b, b[2], a[2]);
```

<details>
<summary>Show answer & explanation</summary>

`true -1`; `true -1`; `false true 9 2`. Includes reads holes and uses SameValueZero;
indexOf skips holes and uses strict equality. With creates a dense copy without editing a.

</details>

### B. Stable sort and grouped references

```js
const rows = [{ id: "a", rank: 2 }, { id: "b", rank: 1 }, { id: "c", rank: 2 }];
const sorted = rows.toSorted((a, b) => a.rank - b.rank);
const groups = Object.groupBy(rows, row => row.rank);
groups[2][0].rank = 0;
console.log(sorted.map(row => row.id), rows.map(row => row.rank));
console.log(Object.getPrototypeOf(groups), sorted[1] === rows[0]);
```

<details>
<summary>Show answer & explanation</summary>

`["b", "a", "c"]`, `[0, 1, 2]`; `null true`. Stable ties kept a before c. Grouping and
sorting share record identities; editing a rank does not automatically re-sort a container
or move the record between previously constructed groups.

</details>

**Previous:** [001 — Fundamentals, Identity & Memory](001-arrays-fundamentals-identity-and-memory.md).
**Next:** [003 — Performance, Internals & Engineering](003-arrays-performance-internals-and-engineering.md).

---

## 8. Quick Recall — Interview One-Liners

| Question | Crisp answer |
|---|---|
| **slice vs splice?** | Extract a shallow copy vs mutate positions and return removed elements. |
| **Which mutators return length?** | push/unshift; pop/shift return removed values, while sort/reverse/fill/copyWithin return the receiver. |
| **Why includes(NaN), not indexOf(NaN)?** | SameValueZero equates NaN; strict equality does not. |
| **How search records by ID?** | A predicate with find/findIndex; object membership otherwise tests identity. |
| **map/filter/flatMap?** | Transform each value / retain originals / transform and flatten one array level. |
| **Why seed reduce?** | Define empty-input behaviour and initial accumulator; without it, the first present element seeds the fold. |
| **Why a numeric comparator?** | Default sort orders string conversions; numeric ordering needs an appropriate comparator. |
| **What does stability guarantee?** | Comparator ties retain relative input order, not a particular algorithm. |
| **Do copying edits preserve holes or deeply clone?** | No: they create dense shallow arrays; object elements remain shared. |
| **Object.groupBy vs Map.groupBy?** | Property keys/null-prototype result vs arbitrary identity-preserving keys/Map; both share elements. |
| **When avoid a callback method?** | Arbitrary early exit or sequential awaited work may be clearer in a loop. |
