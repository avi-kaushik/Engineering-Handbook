# 📒 JavaScript Notes

Short, revision-ready notes on JavaScript.

Each note is a **summary, not a deep dive**. It holds enough to recall a whole topic in a
few minutes and to answer it confidently in an interview.

---

## 🗂️ How These Notes Are Organised

```text
notes/
├── README.md                         ← this index
└── <NNN>-<category>/                 ← one folder per topic area
    └── <NNN>-<topic>.md              ← one file per topic, in reading order
```

- Folder prefix `001-`, `002-`, … → order of the topic areas
- File prefix `001-`, `002-`, … → order within a topic area
- Every note ends with a **Quick Recall** table for last-minute revision.

---

## 📚 Index

### 001 — Getting Started

| # | Topic | Notes |
|---|---|---|
| 001 | Introduction to JavaScript: Definition, Origin, Pros & Cons, Applications | [001-introduction-to-javascript.md](001-getting-started/001-introduction-to-javascript.md) |
| 002 | Origins: Netscape–Sun, Naming, the 10-Day Prototype, Quirks & Compatibility | [002-origins-netscape-sun-and-the-10-day-prototype.md](001-getting-started/002-origins-netscape-sun-and-the-10-day-prototype.md) |
| 003 | JIT Compilation: Ignition, Sparkplug, Maglev, TurboFan & Deoptimisation | [003-jit-compilation-and-v8.md](001-getting-started/003-jit-compilation-and-v8.md) |
| 004 | JavaScript vs ECMAScript: Standardisation, TC39, Engines & Runtimes | [004-javascript-vs-ecmascript-engines-and-runtimes.md](001-getting-started/004-javascript-vs-ecmascript-engines-and-runtimes.md) |

### 002 — Fundamentals

| # | Topic | Notes |
|---|---|---|
| 001 | Variables & Data Types: The 8 Types, `typeof`, Primitives vs Objects, Truthy & Falsy | [001-variables-and-data-types.md](002-fundamentals/001-variables-and-data-types.md) |
| 002 | var, let & const: Scope, Hoisting, TDZ & the Classic Loop Question | [002-var-let-const.md](002-fundamentals/002-var-let-const.md) |
| 003 | Loops & Control Flow: Conditions, Execution Order, break & continue | [003-loops-and-control-flow.md](002-fundamentals/003-loops-and-control-flow.md) |
| 004 | Collection Traversal: Enumeration, Iterables, Array Methods & Sparse Arrays | [004-collection-traversal-and-iteration.md](002-fundamentals/004-collection-traversal-and-iteration.md) |
| 005 | Iterable & Iterator Protocols, Generators & Async Iteration | [005-iterable-iterator-protocols-and-generators.md](002-fundamentals/005-iterable-iterator-protocols-and-generators.md) |
| 006 | Strings: Primitive Semantics, Coercion, Core APIs & Templates | [006-strings-fundamentals-and-core-apis.md](002-fundamentals/006-strings-fundamentals-and-core-apis.md) |
| 007 | Strings: Unicode Units, Normalisation, Encoding & Internationalization | [007-strings-unicode-encoding-and-i18n.md](002-fundamentals/007-strings-unicode-encoding-and-i18n.md) |
| 008 | Strings: Regex, Performance, Injection Boundaries & Identity Policies | [008-strings-regex-performance-and-security.md](002-fundamentals/008-strings-regex-performance-and-security.md) |

### 004 — Arrays

| # | Topic | Notes |
|---|---|---|
| 001 | Arrays: Object Model, Length, Holes, Identity, Copying & Nested Arrays | [001-arrays-fundamentals-identity-and-memory.md](004-arrays/001-arrays-fundamentals-identity-and-memory.md) |
| 002 | Arrays: Mutation, Search, Transformation, Sorting, Copying Edits & Grouping | [002-arrays-core-apis-transformation-and-sorting.md](004-arrays/002-arrays-core-apis-transformation-and-sorting.md) |
| 003 | Arrays: Engine Internals, Complexity, State, Async Work & Large Data | [003-arrays-performance-internals-and-engineering.md](004-arrays/003-arrays-performance-internals-and-engineering.md) |

### 008 — Execution Model & Asynchronous JavaScript

| # | Topic | Notes |
|---|---|---|
| 001 | Execution Contexts & Call Stack: GEC, Function Contexts, Preparation vs Execution, Run-to-Completion | [001-execution-contexts-and-call-stack.md](008-execution-model-and-asynchronous-javascript/001-execution-contexts-and-call-stack.md) |
| 002 | Web APIs, Task Queues & Event Loop: Tasks vs Microtasks, Rendering, Node.js Phases | [002-web-apis-task-queues-and-event-loop.md](008-execution-model-and-asynchronous-javascript/002-web-apis-task-queues-and-event-loop.md) |
| 003 | Hoisting & Temporal Dead Zone: Declaration Instantiation, Initialisation & Tricky Cases | [003-hoisting-and-temporal-dead-zone.md](008-execution-model-and-asynchronous-javascript/003-hoisting-and-temporal-dead-zone.md) |
| 004 | JavaScript Execution Architecture: One Diagram, One Program, One 90-Second Answer | [004-javascript-execution-architecture.md](008-execution-model-and-asynchronous-javascript/004-javascript-execution-architecture.md) |
| 005 | Asynchronous Programming: Callbacks, Promises, async/await, Combinators & Production Patterns | [005-asynchronous-programming.md](008-execution-model-and-asynchronous-javascript/005-asynchronous-programming.md) |

---

## ✍️ Note Format

**Concept note:** explains an idea:

```text
# <NNN> — <Title>
> One-line takeaway

1..n  Concept sections (definition → why → diagram → example)
      Mental model / summary diagram
      Quick Recall — interview one-liners table (final section)
```
