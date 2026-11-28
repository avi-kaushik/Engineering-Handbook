# 008 — Strings: Regex, Performance & Security

> **One-line takeaway:** Use regex for patterns, measure string costs in the real workload,
> and **keep untrusted text separate from executable syntax**. Immutable values do not
> imply a fixed storage layout, cheap operations, or safe interpolation.

---

## 1. Core Mental Model — Three Independent Contracts

| Question | What determines the answer? |
|---|---|
| **What matches?** | Pattern, flags, input and any RegExp state. |
| **What does it cost?** | Input size/shape, algorithm, allocations and engine representation. |
| **Is it safe at the destination?** | The consumer's grammar and parameterisation/encoding contract. |

Core String methods live in [006](006-strings-fundamentals-and-core-apis.md); text units,
normalisation and encoding live in [007](007-strings-unicode-encoding-and-i18n.md).

## 2. RegExp Integration & State

| API | Result / best use | Recall trap |
|---|---|---|
| **`str.match(re)`** | Without `g`: match array with captures, or null; with `g`: full-match strings or null | Global mode omits per-match capture details. |
| **`str.matchAll(re)`** | Lazy iterable iterator of match arrays, including captures | A supplied RegExp must have `g`; iteration is one-shot. |
| **`str.search(re)`** | First match index or `-1` | Not a list of matches; does not scan from caller's lastIndex. |
| **`str.replace(re, replacement)`** | New string | All matches only with `g`; string replacements interpret `$&`, `$1`, `$<name>`, etc. |
| **`str.split(re)`** | Token array | Capturing separator groups are inserted into the output. |
| **`re.test(str)`** | Boolean | `g`/`y` makes repeated tests stateful. |
| **`re.exec(str)`** | One match array with captures/index/groups, or null | With `g`/`y`, advances lastIndex on success and resets it on failure. |

Capture `m[0]` is the complete match, `m[1]` the first group; named captures appear in
`m.groups`. Use noncapturing `(?:...)` when grouping should not create a result field.

```js
const text = "id=12 id=7";
const matches = text.matchAll(/id=(?<id>\d+)/g);
for (const match of matches) console.log(match.groups.id, match.index);
// "12" 0; "7" 6
```

`matchAll` clones regex state starting from its current `lastIndex`, leaving the original
unchanged. Start from a fresh regex if the full input must be scanned. In manual `exec`
loops, an empty match need not advance `lastIndex`: careless loops can run forever.
Reference: [MDN: matchAll](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String/matchAll)
and [exec](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/RegExp/exec).

### Unicode patterns are not grapheme segmentation

`u` enables Unicode-aware parsing/matching, including code-point treatment of surrogate
pairs; `v` extends this with set operations and supported properties of strings. They are
**mutually exclusive**. Property escapes such as `/^\p{Letter}+$/u` cover letters beyond
ASCII; `\w` is not a general “all Unicode letters” class. `.` still excludes line terminators
unless `s` is set; Unicode mode does not make it match a whole grapheme cluster.
A decomposed accented letter includes a combining Mark, so a letters-only pattern is not
a universal name validator.
Match indexes and `lastIndex` still use UTF-16 code-unit offsets, even with `u`/`v`.

```js
console.log(/^.$/.test("😀"), /^.$/u.test("😀")); // false true
console.log(/^\p{Letter}+$/u.test("café")); // true
console.log(new RegExp("^[\\p{ASCII}&&\\p{Letter}]+$", "v").test("ABC")); // true
```

References: [Unicode property escapes](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Regular_expressions/Unicode_character_class_escape),
[v mode](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/RegExp/unicodeSets).

## 3. Performance — Algorithms Before Folklore

**Catastrophic backtracking:** ambiguous nested repetition, such as `^(a+)+$`, can explore
many alternatives when a long input almost matches but fails near the end. This can block
a JS thread. Anchoring alone does not fix it. Prefer unambiguous structure, constrain input
length and test adversarial nonmatches; use a suitable linear-time engine when required.
Do not execute an intentionally huge hostile example on a production thread. Engine-specific
fallbacks are not portable protection; see [V8's backtracking discussion](https://v8.dev/blog/non-backtracking-regexp).

For literal substring work, use `includes`/literal replacement instead of building a regex.
If user text must become a literal pattern, use a supported [RegExp.escape](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/RegExp/escape) implementation;
escaping a regex is **not** HTML or SQL encoding.

### String storage is an implementation choice

| Possible representation | Why it exists / possible cost |
|---|---|
| **Flat string** | Contiguous storage; engines may use narrower storage for eligible text. |
| **Rope / cons string** | Links pieces, potentially delaying concatenation copying; later operations may flatten. |
| **Sliced string** | Can reference a larger parent rather than copy; a small retained slice may retain more memory. |
| **Interned/internalised string** | Shares canonical storage for selected equal strings; not every string is necessarily interned. |

These are **not ECMAScript guarantees**. V8 defines several such forms in its
[string implementation](https://github.com/v8/v8/blob/main/src/objects/string.h); thresholds
and choices change. Never infer physical identity or allocation cost from primitive `===`.

`+=` is not universally quadratic, and `Array.join` is not universally faster. Joining
already-existing pieces can be useful; building a new array solely to join may add cost.
Repeated full rescans, chained replacements and `[...text]` create avoidable work/results;
use streaming or incremental processing when the workload warrants it. Measure realistic
inputs, retained memory and GC as well as throughput; see [003 — JIT](../001-getting-started/003-jit-compilation-and-v8.md#5-interview--performance-traps).

## 4. Security — Keep Data Out of Executable Syntax

### Text vs HTML interpretation

```js
// Browser: both nodes remain detached; this input is harmless markup.
const input = "<b>Avi</b>";
const textNode = document.createElement("div");
const htmlNode = document.createElement("div");
textNode.textContent = input;
htmlNode.innerHTML = input;
console.log(textNode.children.length, htmlNode.children.length); // 0 1
```

For ordinary display elements, `textContent` inserts text without HTML parsing; do not
pre-encode it. `innerHTML` interprets markup and needs an appropriate sanitisation policy
for untrusted HTML. This is not a claim that every injected script tag executes, or that
textContent is safe for script/style content. Encoding is **context-specific**: HTML text,
attributes, URLs, JavaScript and CSS are different grammars. See [OWASP: XSS prevention](https://cheatsheetseries.owasp.org/cheatsheets/Cross_Site_Scripting_Prevention_Cheat_Sheet.html).

React escapes ordinary string text such as `<div>{input}</div>`; this does not validate
URLs or make `dangerouslySetInnerHTML` safe. Use an audited sanitizer for permitted rich
HTML and respect the destination context. See [React: raw HTML](https://react.dev/reference/react-dom/components/common#dangerously-setting-the-inner-html).

### SQL: parameters carry data, not query structure

```js
// Node + node-postgres: client is an established connection.
async function findUser(client, email) {
  return client.query("SELECT id FROM users WHERE email = $1", [email]);
}
// Avoid: client.query(`SELECT id FROM users WHERE email = '${email}'`)
```

Parameters keep values separate from SQL syntax. Identifiers/table names are not value
parameters: choose them through an allowlist or a driver-supported identifier mechanism.
See [node-postgres queries](https://node-postgres.com/features/queries) and
[OWASP: SQL injection prevention](https://cheatsheetseries.owasp.org/cheatsheets/SQL_Injection_Prevention_Cheat_Sheet.html).

A tag named `sql` or `html` is not intrinsically safe. A safe tag must implement the
correct parameterisation/encoding/sanitisation contract; a tag that concatenates values
just recreates interpolation. Tag mechanics are in [006 — Templates](006-strings-fundamentals-and-core-apis.md#4-template-literals--tags).

## 5. Canonicalisation & Security-Sensitive Comparison

**Identity policy must be consistent:** apply the specified canonicalisation before
validation and uniqueness checks, and use the same contract on registration and lookup.
Case conversion is not full Unicode case folding; locale rules and database collations
can disagree. Normalisation alone does not stop visually confusable usernames.
See [Unicode security mechanisms](https://unicode.org/reports/tr39/) for identifier policy concerns.

Do not silently trim, lowercase or normalise passwords, signatures or opaque tokens.
Apply transformations only when the protocol explicitly defines them, consistently across
creation and verification; changing exact bytes can change the secret/message. Text-level
normalisation is explained in [007](007-strings-unicode-encoding-and-i18n.md#4-normalisation--locale-aware-comparison).

`===` and `localeCompare` are not cryptographic verification APIs. Use the password-hashing
library's verify function, signature verification APIs, or an appropriate byte comparator
for a MAC. Node's `crypto.timingSafeEqual` requires equal byte lengths and does not make
the surrounding code timing-safe. Handle encoding and malformed input deliberately; do
not write a homegrown “constant-time” JS loop. See [Node: timingSafeEqual](https://nodejs.org/api/crypto.html#cryptotimingsafeequala-b).

---

## 6. Active Recall — Predict Before Expanding

### A. Reusing a global predicate

```js
const re = /a/g;
console.log(re.test("a"), re.lastIndex);
console.log(re.test("a"), re.lastIndex);
console.log(re.test("a"), re.lastIndex);
```

<details>
<summary>Show answer & reason</summary>

`true 1`; `false 0`; `true 1`. Global matching starts at lastIndex; failure resets it.
For a stateless validation predicate, normally omit `g`/`y` rather than sharing scan state.

</details>

### B. Replacement strings and separator captures

```js
const userText = "$&";
console.log("a".replace("a", userText));
console.log("a".replace("a", () => userText));
console.log("a1b".split(/(\d)/));
```

<details>
<summary>Show answer & reason</summary>

`"a"`; `"$&"`; `["a", "1", "b"]`. String replacement expands match tokens; callback
results are inserted literally. A capturing separator contributes its captures to split.

</details>

### C. A tag is just a function

```js
function html(parts, ...values) {
  return parts.reduce((out, part, i) =>
    out + part + (i < values.length ? values[i] : ""), "");
}
console.log(html`<p>${"<b>Avi</b>"}</p>`);
```

<details>
<summary>Show answer & reason</summary>

`"<p><b>Avi</b></p>"`. The tag performs ordinary concatenation, not escaping or sanitising.
Passing its result to an HTML parser would interpret the substituted markup.

</details>

**Previous:** [007 — Unicode, Encoding & Internationalization](007-strings-unicode-encoding-and-i18n.md).
**Next:** [Arrays — Fundamentals, Identity & Memory](../004-arrays/001-arrays-fundamentals-identity-and-memory.md).

---

## 7. Quick Recall — Interview One-Liners

| Question | Crisp answer |
|---|---|
| **match vs matchAll?** | Global match gives full strings; matchAll yields per-match arrays with captures and requires g for a supplied RegExp. |
| **Why does repeated test alternate?** | A global/sticky regex carries lastIndex state; failure resets it. |
| **u vs v?** | Both are Unicode-aware; v adds set/string-property capabilities; they cannot be combined. Neither segments graphemes. |
| **What causes catastrophic backtracking?** | Ambiguous alternatives/repetition on failing inputs; bound inputs and choose suitable patterns/engines. |
| **Is join always faster than +=?** | No: representations, allocation patterns and workload determine costs. Measure. |
| **Are ropes/slices language guarantees?** | No: implementation-specific representations with deferred work or retention tradeoffs. |
| **textContent vs innerHTML?** | Ordinary text insertion vs HTML interpretation; safe handling depends on destination context. |
| **Do tags prevent SQL injection/XSS?** | Only if the tag implements the correct contract; syntax alone changes nothing. |
| **Should identity inputs be normalised uniformly?** | Follow the identity/protocol policy; do not rewrite exact secrets or tokens casually. |
| **How compare security-sensitive values?** | Use appropriate crypto/library verification; ordinary string comparison has no constant-time guarantee. |
