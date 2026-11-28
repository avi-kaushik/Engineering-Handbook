# 007 — Strings: Unicode, Encoding & Internationalization

> **One-line takeaway:** **Bytes ≠ code units ≠ code points ≠ grapheme clusters.** Name
> the unit before counting, slicing, validating or encoding text; choose normalisation and
> collation rules deliberately rather than trusting visual similarity.

---

## 1. Core Mental Model — Four Different Measurements

JavaScript strings are sequences of **16-bit UTF-16 code units**, including possible lone
surrogates. This is a language-level model, not a guarantee of two physical bytes per unit
inside every engine. See [ECMAScript: String objects](https://tc39.es/ecma262/multipage/text-processing.html#sec-string-objects).

```text
Displayed text → grapheme clusters → Unicode code points → UTF-16 code units
                                             └─ encode as UTF-8 → bytes
```

| Unit | Meaning / appropriate use | `"😀"` |
|---|---|---|
| **Code unit** | JS `.length`, indexes and most String API positions | 2 |
| **Code point** | Unicode numeric value; `for...of` / iterable spread | 1 |
| **Grapheme cluster** | Approximation of a user-perceived character; cursor/truncation boundaries | 1 |
| **Byte** | Encoded transport/storage quantity; specify encoding | 4 in UTF-8 |

A supplementary code point uses a **surrogate pair**: two UTF-16 units. A base letter plus
combining mark can use two code points for one grapheme. Emoji with modifiers or zero-width
joiners can contain several code points in one cluster; a glyph's appearance is also font-dependent.

## 2. Indexing, Code Points & Grapheme-Aware Work

| Operation | Unit / out-of-range result | Pitfall |
|---|---|---|
| `s[i]` | One code unit / `undefined` | Can return half a surrogate pair. |
| `s.charAt(i)` | One code unit / `""` | Different missing result from indexing. |
| `s.charCodeAt(i)` | Numeric code unit / `NaN` | Not necessarily a complete code point. |
| `s.codePointAt(i)` | Code point at a **code-unit offset** / `undefined` | At a trailing surrogate, returns that unit's value. |
| `String.fromCodePoint(n)` | Constructs text from code point values | Supports supplementary values, but also accepts surrogate values: not a well-formedness guarantee. |
| `for...of`, `[...s]` | Code points, preserving valid pairs | Still splits combining/emoji sequences. |

```js
const face = String.fromCodePoint(0x1F600);
console.log(face.length, [...face].length); // 2 1
console.log(face.charCodeAt(0).toString(16)); // d83d
console.log(face.codePointAt(0).toString(16)); // 1f600
```

Indexed iteration advances units; string iteration advances whole valid code points. Neither
is a grapheme segmenter. See [MDN: UTF-16, code points and graphemes](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String#utf-16_characters_unicode_code_points_and_grapheme_clusters).

### Segment before user-facing truncation

```js
const segmenter = new Intl.Segmenter("en", { granularity: "grapheme" });
const text = "e\u0301👩‍💻";
const parts = Array.from(segmenter.segment(text), item => item.segment);
console.log([...text].length, parts.length); // 5 2
console.log(parts.slice(0, 1).join("")); // é: complete letter + mark
```

`Intl.Segmenter` provides grapheme, word and sentence boundaries. Use graphemes for display
limits; code-point iteration for Unicode-level traversal; code-unit offsets when an API
requires them. Unicode/runtime data versions can affect segmentation; avoid hardcoding
complex emoji lengths. See [MDN: Segmenter](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Intl/Segmenter).

## 3. Well-Formed Text vs Encoded Bytes

Valid Unicode scalar values exclude surrogate code points. JavaScript permits unpaired
surrogates, so a string can be valid JS data but **ill-formed UTF-16**. `isWellFormed()`
detects this; `toWellFormed()` replaces lone surrogates with U+FFFD. Neither normalises,
sanitises nor preserves the original malformed data losslessly.

```js
const broken = "\uD800";
console.log(broken.isWellFormed(), broken.toWellFormed() === "\uFFFD"); // false true
```

Use rejection when identity/integrity matters, replacement when display policy allows it.
For example, `encodeURIComponent` can throw on lone surrogates, while UTF-8 encoding replaces
them. See [MDN: toWellFormed](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String/toWellFormed).

| Boundary | Tool / contract |
|---|---|
| JS text → UTF-8 bytes | `TextEncoder().encode(text)` → Uint8Array; encoder always uses UTF-8. |
| Bytes → JS text | `TextDecoder(encoding).decode(bytes)`; default UTF-8, replacement on invalid data unless `{ fatal: true }`. |
| Node UTF-8 byte count | `Buffer.byteLength(text, "utf8")`; no need to allocate an encoded Buffer just to count. |
| Streaming bytes | Decoder `{ stream: true }`, followed by a final flush, preserves partial sequences across chunks. |

```js
const bytes = new TextEncoder().encode("A😀");
console.log("A😀".length, bytes.length); // 3 5
console.log(new TextDecoder("utf-8", { fatal: true }).decode(bytes)); // A😀
// Node.js: Buffer.byteLength("A😀", "utf8") === 5
```

UTF-8 uses variable-length byte sequences; UTF-16 uses one or two code units per scalar
value and needs an endian convention when serialised to bytes. Do not equate JS length
with payload size, or decode each network chunk independently. References:
[TextEncoder](https://developer.mozilla.org/en-US/docs/Web/API/TextEncoder),
[TextDecoder](https://developer.mozilla.org/en-US/docs/Web/API/TextDecoder),
[Node Buffer.byteLength](https://nodejs.org/api/buffer.html#static-method-bufferbytelengthstring-encoding).

## 4. Normalisation & Locale-Aware Comparison

Visually equivalent text can have different code-point sequences. JS equality compares
the sequences, not their rendered appearance. Normalisation converts equivalent sequences
to a chosen form; it does not solve all visual confusables.

| Form | Equivalence / operation | Typical decision |
|---|---|---|
| **NFC** | Canonical decomposition, then composition | Common canonical storage/comparison policy; default for `.normalize()`. |
| **NFD** | Canonical decomposition | Work with decomposed base/mark sequences. |
| **NFKC** | Compatibility decomposition, then composition | Can merge distinctions such as fullwidth forms or ligatures; use only by policy. |
| **NFKD** | Compatibility decomposition | Same broader equivalence, decomposed output. |

```js
const a = "\u00E9", b = "e\u0301";
console.log(a === b, a.normalize("NFC") === b.normalize("NFC")); // false true
console.log("ﬀ".normalize("NFKC")); // ff: compatibility folding changes representation
```

Compatibility forms can erase meaningful distinctions. Normalisation is not lowercasing,
case folding or accent removal; an identifier policy belongs at a consistent system boundary.
Reference: [Unicode UAX #15](https://unicode.org/reports/tr15/).

`localeCompare` and `Intl.Collator` compare using locale/options rather than raw code-unit
order. **Only the sign of the result is guaranteed**, not exactly -1/0/1. Reuse a collator
for repeated sorting; specify locale and options for a clear product contract.

```js
const collator = new Intl.Collator("en", { numeric: true });
console.log(["file10", "file2"].sort(collator.compare)); // ["file2", "file10"]
```

Collation can treat distinct strings as equal; it is not a secure identifier uniqueness
rule. Runtime locale data may vary. See [MDN: Collator](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Intl/Collator).

## 5. Production Decisions

- **API/database limits:** determine whether limits count bytes, code points or another
  database-specific unit; align validation with the actual storage/transport contract.
- **UI:** segment before truncating; never split a surrogate pair or grapheme accidentally.
- **Identity:** normalise consistently before validation, uniqueness checks and storage,
  when the protocol specifies it. Do not casually rewrite passwords or opaque tokens;
  see [008 — Canonicalisation](008-strings-regex-performance-and-security.md#5-canonicalisation--security-sensitive-comparison).

---

## 6. Active Recall — Predict Before Expanding

### A. One visible letter, two representations

```js
const a = "é", b = "e\u0301";
const seg = new Intl.Segmenter("en", { granularity: "grapheme" });
console.log(a.length, b.length, [...b].length);
console.log(Array.from(seg.segment(b)).length);
console.log(a === b, a === b.normalize());
```

<details>
<summary>Show answer & reason</summary>

`1 2 2`; `1`; `false true`. The combining mark is a separate code point/unit but stays
in the same grapheme. Default NFC composes this sequence to the precomposed letter.

</details>

### B. Broken pair vs complete emoji

```js
const emoji = "😀", half = emoji.slice(0, 1);
console.log(emoji.length, [...emoji].length, half.isWellFormed());
console.log(new TextEncoder().encode(emoji).length);
console.log(half.toWellFormed() === "\uFFFD");
```

<details>
<summary>Show answer & reason</summary>

`2 1 false`; `4`; `true`. Slicing uses unit offsets and separates the pair; repair
replaces the unpaired surrogate. UTF-8 length counts bytes, not JS units.

</details>

**Previous:** [006 — Fundamentals & Core APIs](006-strings-fundamentals-and-core-apis.md).
**Next:** [008 — Regex, Performance & Security](008-strings-regex-performance-and-security.md).

---

## 7. Quick Recall — Interview One-Liners

| Question | Crisp answer |
|---|---|
| **What does length count?** | UTF-16 code units, not bytes, code points or graphemes. |
| **Why is an emoji often length 2?** | Supplementary code points use a surrogate pair. Complex emoji may contain many code points. |
| **codePointAt indexes what?** | Code units; it combines a valid leading/trailing surrogate pair at that offset. |
| **Does for...of solve character counting?** | It counts code points; use Segmenter for grapheme boundaries. |
| **Why can identical-looking strings be unequal?** | Their code-unit sequences differ; chosen normalisation can equate canonical variants. |
| **NFC vs NFKC?** | Canonical equivalence vs broader compatibility equivalence that can erase distinctions. |
| **Why use a collator?** | Locale-aware comparison with explicit options; compare result signs, not exact magnitudes. |
| **UTF-8 byte length in JS/Node?** | TextEncoder output length / Buffer.byteLength(text, "utf8"). |
| **What does toWellFormed fix?** | Lone surrogates via replacement, not normalisation, injection or visual spoofing. |
