# 006 — Strings: Fundamentals & Core APIs

> **One-line takeaway:** Strings are **immutable primitive values**; wrappers, coercion
> rules and API contracts explain the surprises. Choose operations by their input/output
> behaviour, and remember that most positions count UTF-16 code units.

---

## 1. Core Mental Model — Value, Binding, Wrapper

| Expression | Result | Consequence |
|---|---|---|
| `"x"` | String primitive | `typeof` → `"string"`; compare contents. |
| `String("x")` | String primitive | Explicit conversion; not a wrapper. |
| `new String("x")` | Wrapper object | `typeof` → `"object"`; object equality uses identity. Avoid in application data. |

Primitive property access uses **wrapper semantics** (autoboxing), enabling methods such
as `"hi".toUpperCase()`. This does not require an engine to allocate a physical temporary
object on every access. See [MDN: String primitives and objects](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String#string_primitives_and_string_objects).

```js
let word = "cat";
const upper = word.toUpperCase();
word = "dog";
console.log(word, upper); // dog CAT: original values were not edited
```

Index/property writes cannot mutate a primitive string: ignored in sloppy mode,
`TypeError` in strict mode. `const` prevents rebinding, not “making strings more immutable”.
The general [binding/mutation model](002-var-let-const.md#1-core-mental-model--three-independent-questions)
applies unchanged.

## 2. Conversion, Equality & Concatenation

### Explicit conversion is not interchangeable with a method call

| Input | `String(value)` | `value.toString()` |
|---|---|---|
| `null` / `undefined` | `"null"` / `"undefined"` | Throws: no receiver method. |
| `Symbol("id")` | `"Symbol(id)"` | Also returns `"Symbol(id)"`; Symbol defines its own method. |
| Ordinary object | String-hint primitive conversion | Calls that method directly; overrides can behave differently. |

`String()` with **no argument** returns `""`, while `String(undefined)` returns
`"undefined"`. Use `String(value ?? "")` only if your domain deliberately treats nullish
values as empty; conversion alone is not input validation.

**Symbol exception:** `${symbol}` and `"" + symbol` throw, despite `String(symbol)` working.
The explicit constructor call special-cases a primitive Symbol. Wrapping a Symbol in an
object does not grant that special case. Reference: [MDN: String()](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String/String).

### Equality and ordering

Primitive strings compare equal only when their code-unit sequences match: no automatic
normalisation or case folding. `===` avoids coercion; `new String("x") === "x"` is false,
and two separately created wrappers are unequal. Loose equality may unwrap an object,
but is a poor fix for using wrapper objects.

```js
console.log("10" < "2", "10" < 2); // true false: string order vs numeric conversion
console.log(["2", "10"].sort());  // ["10", "2"]: default sort uses string order
console.log(["2", "10"].sort((a, b) => Number(a) - Number(b))); // ["2", "10"]
console.log(1 + 2 + "3", "1" + 2 + 3); // "33" "123"
```

`+` groups left to right: each intermediate result affects the next operation. After
primitive conversion, a string operand selects concatenation; otherwise numeric addition
applies. Object coercion uses the **default hint**, while ordinary template interpolation
uses the string hint, so these forms can invoke different hooks. For user-facing ordering,
use [locale-aware comparison](007-strings-unicode-encoding-and-i18n.md#4-normalisation--locale-aware-comparison).

## 3. Core API Selection

String operations return results; they do not edit the receiver. Matching below is
case-sensitive and literal unless a supported RegExp is supplied.

| Intent | APIs | Recall / example |
|---|---|---|
| Presence / boundary | `includes`, `startsWith`, `endsWith` | Boolean; `"report.csv".endsWith(".csv")` → true. Optional positions adjust where to check; RegExp arguments rejected. |
| Locate | `indexOf`, `lastIndexOf` | First/last index or **`-1`**; `"banana".lastIndexOf("an")` → 3. Test `!== -1`, not truthiness. |
| Extract | `slice(start, end)`, `substring(start, end)` | End excluded; see differences below. |
| Substitute | `replace`, `replaceAll` | String search: first vs all occurrences; neither mutates. |
| Tokenise | `split(separator, limit)` | Array; `"a,,b".split(",")` → `["a", "", "b"]`. Not a CSV parser. |
| Boundary whitespace | `trim` | Removes specified whitespace/line terminators at both ends; preserves interior spacing. |
| Minimum width | `padStart`, `padEnd` | Target total code-unit length; no truncation. `"7".padStart(3, "0")` → `"007"`. |
| Repeat | `repeat(count)` | `"ab".repeat(2)` → `"abab"`; negative/infinite counts throw `RangeError`, large results may exceed limits. |

### `slice` vs `substring`: negative and reversed bounds

```js
const s = "abcdef";
console.log(s.slice(-3), s.substring(-3)); // def abcdef
console.log(s.slice(4, 2), s.substring(4, 2)); // "" cd
```

`slice` interprets negative indexes relative to the end and does not swap reversed bounds.
`substring` clamps negative indexes to zero and swaps reversed bounds. Prefer `slice`
for predictable ranges; do not depend on accidental argument swapping.
See [MDN: comparison](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String/substring#differences_between_substring_and_slice).

### Replacement and splitting boundaries

```js
console.log("a.a".replace("a", "x"));    // x.a
console.log("a.a".replaceAll("a", "x")); // x.x
console.log("a.a".replace(/a/g, "x"));   // x.x
```

`replaceAll` requires `g` when passed a RegExp; `/a/` without `g` throws. Replacement
strings interpret tokens such as `$&`; a callback returning user text avoids interpreting
those tokens. RegExp captures and split behaviour live in [008 — Regex](008-strings-regex-performance-and-security.md#2-regexp-integration--state).
Reference: [MDN: replaceAll](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String/replaceAll).

`split("")` splits code units and can break surrogate pairs. `slice` and padding also
operate on code-unit positions; use [007 — Unicode](007-strings-unicode-encoding-and-i18n.md)
when “character” means something else.

## 4. Template Literals & Tags

Backticks support interpolation and literal newlines, including indentation you write.
An ordinary template produces a string; a **tag receives literal segments and substitution
values separately**, and may return any type.

```js
function inspect(parts, ...values) {
  return { literals: [...parts], values };
}
console.log(inspect`limit=${3}`); // { literals: ["limit=", ""], values: [3] }
```

Tags see cooked segments and `parts.raw` (raw escape spelling); `String.raw` exposes the
latter behaviour. Tags can implement DSLs, but syntax alone provides no escaping or
parameterisation. See [MDN: tagged templates](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Template_literals#tagged_templates)
and [008 — Security Boundaries](008-strings-regex-performance-and-security.md#4-security--keep-data-out-of-executable-syntax).

---

## 5. Active Recall — Predict Before Expanding

### A. Wrapper identity and truthiness

```js
const a = String("x"), b = new String("x");
console.log(typeof a, typeof b, a === b, a === b.valueOf());
console.log(new String("") ? "yes" : "no");
```

<details>
<summary>Show answer & reason</summary>

`"string" "object" false true`; `"yes"`. Explicit conversion produces a primitive;
construction produces a truthy object, even when its contained string is empty.

</details>

### B. Conversion hooks are observable

```js
const value = {
  [Symbol.toPrimitive](hint) { return hint === "string" ? "S" : 2; },
};
console.log(String(value), `${value}`, value + "!");
console.log("abcdef".slice(-2), "abcdef".substring(4, 2));
```

<details>
<summary>Show answer & reason</summary>

`"S" "S" "2!"`; `"ef" "cd"`. String conversion requests the string hint; `+` requests
default conversion before choosing concatenation. Extraction methods handle bounds differently.

</details>

**Previous:** [005 — Iteration Protocols & Generators](005-iterable-iterator-protocols-and-generators.md).
**Next:** [007 — Unicode, Encoding & Internationalization](007-strings-unicode-encoding-and-i18n.md).

---

## 6. Quick Recall — Interview One-Liners

| Question | Crisp answer |
|---|---|
| **Primitive vs String() vs new String()?** | Literal/conversion produce primitives; construction creates an identity-bearing wrapper. |
| **Why do primitives have methods?** | Property access uses wrapper semantics; physical temporary allocation is not required. |
| **Does calling a method mutate a string?** | No. Operations produce values; reassignment changes a binding. |
| **String(value) vs toString()?** | Explicit conversion handles nullish inputs and primitive Symbols; a method call needs a valid receiver and may be overridden. |
| **Why `"10" < "2"`?** | Both operands are strings, so comparison follows code-unit lexicographic order. |
| **Why does + evaluation order matter?** | Each left-associated intermediate result changes whether the next operation adds or concatenates. |
| **slice vs substring?** | Relative negative indexes/no swapping vs clamp negatives/swap reversed bounds. |
| **replace vs replaceAll?** | Literal search replaces first vs all; a RegExp passed to replaceAll must be global. |
| **Is a tagged template just a string?** | No: a tag receives segments and raw values and can return anything; safety depends on its implementation. |
