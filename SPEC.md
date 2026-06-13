# CorpoSlopScript - Language Specification (Phase 0 artifact)

A satirical, dynamically-typed, tree-walking scripting language whose entire vocabulary is
corporate-speak. Built to a production bar (clippy-pedantic-clean, `unsafe` forbidden, fully
tested) in a day via AI orchestration. The satire is the skin; the rigor is the substance.

Host language: **Rust**. Guest language: **CorpoSlopScript** (`.corp` files).

Status: design frozen for Phase 0. Build deferred until after chorale 0.2.0 + the AI-governance
rules article ship. This document is the contract every build agent codes against.

---

## 1. Design tenets (the rules that keep the day honest)

1. **Tree-walking interpreter only.** Lexer → parser → AST → evaluator + REPL. No bytecode VM,
   no compiler, no real type system, no GC beyond Rust's. (Crafting Interpreters "jlox" scope.)
2. **Dynamically typed.** Values carry their type at runtime. No declarations beyond `deliverable`.
3. **Spec-by-example.** The golden-test suite (§7) is written FIRST and is the acceptance gate.
4. **No panics in the interpreter core.** All user-facing errors are `Result`, never `unwrap`/
   `panic`. A language that panics on bad input is buggy, not edgy.
5. **Async is real but lite.** A single-threaded cooperative scheduler (§6.5). Honest as long as
   we never call it parallelism.
6. **Single inheritance only.** `reports to` supports one parent. No multiple inheritance.
7. **Typed declarations, runtime-checked (NOT a static type system).** The type word is the
   declaration keyword (`bandwidth count = 0`); `deliverable x = ...` is the untyped "any" escape
   hatch. Types are verified at runtime on assignment, never statically. Containers take runtime-
   checked type parameters (`backlog<bandwidth>`). NO generic functions, NO generic classes, NO
   type inference engine. Those are the "weeks" scope. We stay tree-walking.

---

## 2. Type system

**Typed declarations, runtime-checked.** The type word IS the declaration keyword. Eight value types:

| Type | Keyword | Notes |
|---|---|---|
| number | `bandwidth` | one numeric type, int + float unified (f64 under the hood) |
| string | `verbiage` | UTF-8 |
| boolean | `alignment` | values: `on track` (true) / `a learning` (false) |
| null | `out of scope` | the absence of a value |
| list / array | `backlog` | ordered, growable; `backlog<T>` homogeneous, bare `backlog` = mixed |
| object / dict | `directory` | string keys; `directory<verbiage, V>` = homogeneous values; bare `directory` or `directory<verbiage, deliverable>` = mixed value types (heterogeneous object) |
| function | `action item` | first-class, closures |
| object instance | *class name* | typed by its `department` name, e.g. `Company acme = ...` |
| untyped / any | `deliverable` | the escape hatch: holds any value, no type commitment |

### 2.1 Declaration forms
- **Typed:** `<type> name = expr` - e.g. `bandwidth count = 0`, `verbiage title = "Q4"`,
  `alignment shipped = on track`, `Company acme = initiative Company(...)`.
- **Generic containers (homogeneous):** `backlog<bandwidth> tickets = [...]`,
  `directory<verbiage, bandwidth> m = {...}`.
- **Heterogeneous object (mixed value types):** bare
  `directory profile = { "name": "Bob", "headcount": 30, "active": on track }`, or spelled out as
  `directory<verbiage, deliverable>`. `deliverable` as a type param means "any," so values may
  differ per key.
- **Untyped escape hatch:** `deliverable x = expr` - any value, reassignable to any type.
- **Constant:** `low-hanging fruit X = expr` - declarer implies commitment; no separate type word.

### 2.2 What "runtime-checked" means (and what it is NOT)
- On assignment/initialization, the value must match the declared type, else a runtime error is
  raised (`TYPE MISMATCH: expected bandwidth, got verbiage`). Reassignment must keep the type.
- Containers check element type on insert: pushing a `verbiage` into a `backlog<bandwidth>` raises.
- This is NOT static typing. No compile-time checking, no inference, no generic functions/classes.
  The check happens when the line runs. `deliverable` opts out entirely.

---

## 3. Full keyword reference

### Declarations & values
| Construct | Keyword |
|---|---|
| program entry / `main` | `kickoff { ... }` |
| typed variable | `<type> x = ...` (e.g. `bandwidth x = 0`) |
| untyped variable (any) | `deliverable x = ...` |
| constant | `low-hanging fruit X = ...` |
| `null` literal | `out of scope` |
| `true` / `false` | `on track` / `a learning` |

### Functions
| Construct | Keyword |
|---|---|
| function definition | `action item f(...) { ... }` |
| parameter | `stakeholder x` |
| function call | `synergize f(...)` (alt `leverage`) |
| `return` | `the takeaway is X` |

### Control flow
| Construct | Keyword |
|---|---|
| if / else | `assuming X { } pivot { }` |
| while | `circle back while X { }` |
| for-each | `loop in each X of Y { }` |
| infinite loop | `boil the ocean { }` |
| `break` | `hard stop` |
| `continue` | `next agenda item` |
| increment (`+= 1`) | `move the needle X` |
| switch / case | `tradeoffs X { scenario A { } worst case { } }` |

### Classes
| Construct | Keyword |
|---|---|
| class definition | `department X { }` |
| instantiation (`new`) | `initiative X(...)` |
| self / `this` | `our` |
| inheritance (`extends`) | `reports to` / `supervises` (exact synonyms; single only) |

### Errors
| Construct | Keyword |
|---|---|
| `throw` | `escalate X` |
| try / catch | `pilot { } post-mortem (err) { }` |

### Modules
| Construct | Keyword |
|---|---|
| import | `onboard X from Y` |
| export / public | `socialize X` |

### Async (lite, §6.5)
| Construct | Keyword |
|---|---|
| Promise type | `workstream` |
| spawn deferred | `take X offline` |
| await | `per my last email, X` |

### Builtins & misc
| Construct | Keyword |
|---|---|
| print | `ping X` |
| delete / unset | `descope X` |
| comment | `// FYI:` or `parking lot:` (line comment) |

---

## 4. Lexical grammar

### 4.1 Multi-word keywords - THE critical design decision

Many keywords are multi-token phrases (`circle back while`, `the takeaway is`, `per my last
email`, `move the needle`, `next agenda item`, `low-hanging fruit`, `hard stop`, `out of scope`,
`reports to`, `worst case`, `take ... offline`). These are recognized **in the lexer** as single tokens via a
**phrase table + maximal munch**: at each position, try to match the longest known keyword phrase
first; if none matches, fall back to identifier/literal.

`take X offline` is the one circumfix case (keyword wraps an expression). Lex `take` and `offline`
as distinct keyword tokens; the parser pairs them around the spawn expression.

Rule: maximal munch is greedy and longest-match-wins. `circle back while` must be tried before any
hypothetical shorter `circle back`. The phrase table is sorted by descending token-length.

### 4.2 Tokens
- **Keywords**: the phrases in §3 (multi-word via §4.1).
- **Identifiers**: `[A-Za-z_][A-Za-z0-9_]*` that aren't keyword phrases.
- **Number literal**: `[0-9]+ ( "." [0-9]+ )?`
- **String literal**: `"..."` with `\n \t \\ \"` escapes.
- **Operators**: `+ - * / %  == != < <= > >=  = .  ( ) { } , `
- **Comment**: `//` or `parking lot:` to end of line. Discarded.
- **Whitespace**: insignificant except as a token separator.

Note: `assuming`, `pivot`, `synergize`, `escalate`, `ping`, etc. are single-token keywords and need
no phrase handling.

---

## 5. Grammar (EBNF)

```
file           = program | module ;
program        = "kickoff" block ;          (* the ENTRY file: has exactly one kickoff *)
module         = { declaration } ;          (* a LIBRARY file: declarations, some socialize'd;
                                               no kickoff. Only socialize'd names are importable. *)

block          = "{" { declaration } "}" ;

declaration    = varDecl | constDecl | funcDecl | classDecl | statement ;

varDecl        = ( typeRef | "deliverable" ) IDENT "=" expression ;
typeRef        = ( BUILTIN_TYPE | "deliverable" | IDENT ) [ "<" typeRef { "," typeRef } ">" ] ;
                 (* BUILTIN_TYPE = bandwidth | verbiage | alignment | backlog | directory
                                 | "action item" | workstream ;  IDENT here = a department name.
                    "deliverable" as a type OR type-param means "any" (enables heterogeneous
                    containers: directory<verbiage, deliverable>, backlog<deliverable>).
                    Type params are only meaningful on backlog<T> and directory<K,V>. *)
constDecl      = "low-hanging fruit" IDENT "=" expression ;
funcDecl       = "action item" IDENT "(" params? ")" block ;
params         = "stakeholder" [ typeRef ] IDENT { "," "stakeholder" [ typeRef ] IDENT } ;
                 (* parameter type annotation is OPTIONAL: "stakeholder bandwidth revenue" *)
classDecl      = "department" IDENT [ ( "reports to" | "supervises" ) IDENT ]
                 "{" { fieldDecl | funcDecl } "}" ;
                 (* "reports to" and "supervises" are EXACT synonyms: the defined department (left)
                    always extends the named base (right). Pick the verb that reads right for the
                    seniority: "Contractor reports to Employee", "Manager supervises Employee". *)
fieldDecl      = ( typeRef | "deliverable" ) IDENT ;
                 (* typed instance field, checked on assignment; "deliverable" field = any type *)

statement      = exprStmt
               | ifStmt | whileStmt | forStmt | infiniteStmt | switchStmt
               | returnStmt | breakStmt | continueStmt
               | incStmt | printStmt | throwStmt | tryStmt
               | importStmt | exportStmt | deleteStmt ;

ifStmt         = "assuming" expression block [ "pivot" ( ifStmt | block ) ] ;
                 (* "pivot" + "assuming" chains else-if; "pivot" + block is the final else *)
whileStmt      = "circle back while" expression block ;
forStmt        = "loop in each" IDENT "of" expression block ;
infiniteStmt   = "boil the ocean" block ;
switchStmt     = "tradeoffs" expression "{" { caseClause } [ defaultClause ] "}" ;
caseClause     = "scenario" expression { "," expression } block ;
defaultClause  = "worst case" block ;
                 (* match by `==` on the switch value; the first matching scenario runs and the
                    switch exits (NO fall-through, no explicit break needed); `worst case` is the
                    default. A scenario may list several comma-separated values. *)
returnStmt     = "the takeaway is" expression ;
breakStmt      = "hard stop" ;
continueStmt   = "next agenda item" ;
incStmt        = "move the needle" IDENT ;
printStmt      = "ping" expression ;
throwStmt      = "escalate" expression ;
tryStmt        = "pilot" block "post-mortem" "(" IDENT ")" block ;
importStmt     = "onboard" IDENT "from" IDENT ;
exportStmt     = "socialize" ( funcDecl | classDecl | varDecl ) ;
deleteStmt     = "descope" IDENT ;
exprStmt       = expression ;

expression     = assignment ;
assignment     = ( call "." )? IDENT "=" assignment | logic_or ;
logic_or       = logic_and { "or" logic_and } ;
logic_and      = equality { "and" equality } ;
equality       = comparison { ( "==" | "!=" ) comparison } ;
comparison     = term { ( "<" | "<=" | ">" | ">=" ) term } ;
term           = factor { ( "+" | "-" ) factor } ;
factor         = unary { ( "*" | "/" | "%" ) unary } ;
unary          = ( "-" | "not" ) unary | await ;
await          = "per my last email," unary | spawn ;
spawn          = "take" call "offline" | call ;
call           = primary { "(" args? ")" | "." IDENT } ;
callKw         = "synergize" | "leverage" ;     (* call sugar: synergize f(x) == f(x) *)
primary        = NUMBER | STRING | "on track" | "a learning" | "out of scope"
               | IDENT | "our" | "(" expression ")"
               | "initiative" IDENT "(" args? ")"
               | listLit | dirLit ;
listLit        = "[" ( expression { "," expression } )? "]" ;
dirLit         = "{" ( STRING ":" expression { "," STRING ":" expression } )? "}" ;
args           = expression { "," expression } ;
```

Notes:
- `synergize` / `leverage` are call sugar that read naturally; `synergize f(x)` parses identically
  to `f(x)`. Both bare-call and sugared-call are accepted.
- `and` / `or` / `not` are the logical operators (kept English; they read fine in context).
- Precedence is encoded by the rule nesting above (assignment lowest, unary/await/spawn highest
  below call/primary).

---

## 6. Evaluation semantics

### 6.1 Values
`Number(f64)`, `Str(String)`, `Bool(bool)`, `Null`, `List(Vec<Value>)`, `Dir(Map<String,Value>)`,
`Function(closure)`, `Instance(department ref + fields)`. Rust enum, one variant each.

### 6.2 Truthiness
`a learning` (false) and `out of scope` (null) are falsy. Everything else, including `0` and `""`,
is truthy. (Simple, predictable, jlox-style.)

### 6.3 Equality
Same-type structural equality. Cross-type `==` is `a learning` (false), never an error.

### 6.4 Scope & closures
Lexical scoping via an environment chain (parent pointer). Each block, function body, and loop body
gets a child environment. Functions capture their defining environment (true closures). `kickoff`
is the global scope.

### 6.5 Async-lite (the honest simplification)
Single-threaded cooperative scheduler. No OS threads, no real parallelism.
- `take EXPR offline` does NOT run `EXPR` immediately. It wraps it in a thunk, pushes it onto a
  task queue, and returns a `workstream` handle (pending).
- `per my last email, W` (await) drives the scheduler: it runs queued thunks until the workstream
  `W` resolves, then returns its value. Awaiting an already-resolved workstream returns instantly.
- This gives correct deferred-execution + await semantics deterministically. We describe it exactly
  as that: cooperative deferral, not threads.

### 6.6 Classes
- `department X { ... }` defines a class; bodies are `action item` methods.
- `initiative X(args)` creates an instance. If the department defines an `action item` named
  `kickoff` (the constructor convention), it is called with `args` and `our` bound to the instance.
- Inside a method, `our` is the instance. `our.field = v` sets a field. Fields may be declared with
  a type at the top of the department body (`bandwidth revenue`), in which case assignments are
  type-checked; an undeclared field springs into existence on first assignment (untyped).
- `reports to Parent`: method lookup walks child then parent (single chain). A child `kickoff` may
  call the parent via the parent department name. Single inheritance only.
- An instance's type IS its department name: `Company acme = initiative Company(...)`. A `reports to`
  child also satisfies its parent's type (a `Company` is accepted where a `Market` is expected).
- **Naming direction (read it right):** the defined department (left) always extends the named base
  (right). Two synonyms let the prose match the seniority: use `reports to` when the child is the
  junior role (`Contractor reports to Employee`), use `supervises` when the child is the senior role
  (`Manager supervises Employee`). Both compile to identical inheritance; the choice is pure
  readability. (OOP "extends" makes the child the larger thing while org hierarchy makes "reports to"
  point downward, so a single verb can't read right for both senior and junior children. Two do.)

### 6.6a Runtime type checking (Option B)
- A typed declaration records the declared type on the binding. On initialization and every
  reassignment, the assigned value's runtime type must match (or be a `reports to`/`supervises`
  subtype). On
  mismatch, raise a catchable runtime error: `TYPE MISMATCH: expected <T>, got <U>`.
- `deliverable` bindings record no type and accept anything (the escape hatch).
- **Containers:** `backlog<T>` checks every element against `T` on insert (`.push` and the list
  literal). `directory<verbiage, V>` checks keys are `verbiage` and values are `V` on write. A type
  param of `deliverable` means "any," so `directory<verbiage, deliverable>` is a heterogeneous object
  with mixed value types. A bare `backlog` / `directory` (no params) is shorthand for the
  `<..., deliverable>` form: holds anything.
- This is the ONLY type machinery. No inference, no static pass, no generic functions/classes.

### 6.7 Builtins (minimal standard library)
- `ping(x)` - print x + newline to stdout.
- On `backlog`: `.push(x)`, `.pop()`, `.len()`, index `lst.0`-style via `synergize get(lst, i)`
  (keep indexing as a builtin to avoid new syntax). Decide final form in Phase 4; keep it small.
- On `verbiage`: `.len()`, concatenation via `+`.
- On `directory`: `dir.key` read, `dir.key = v` write, `descope dir.key` to unset.
- Numeric: `+ - * / %`, unary `-`.
- `pull_the_numbers(query)` - the ONE impure builtin: an HTTP GET against a free public quote API,
  returning a `bandwidth` (e.g. the day's index change). Pairs naturally with the `workstream` async
  path: `workstream w = take pull_the_numbers("S&P 500") offline`. Lives in `network.rs`. Because it
  is non-deterministic, programs that call it are DEMOS, never golden tests; tests inject a stub (see
  §8). Every other builtin is pure.

---

## 7. Error model
- **Parse errors**: reported with line number; halt before execution. Not catchable.
- **Runtime errors**: produced by `escalate X` (user) or by the interpreter (e.g. calling a
  non-function, undefined variable). Catchable with `pilot { } post-mortem (err) { }`, where `err`
  binds the escalated value (or an interpreter error object with a `.message`).
- Uncaught runtime error: print `ESCALATED: <message>` and a one-line stack note, exit non-zero.
- The interpreter never `panic!`s on user input. Internal invariant violations may `debug_assert!`.

---

## 8. Golden-test skeleton (write these FIRST)

Each is a `.corp` program + expected stdout. The acceptance gate. Minimum set for Phase 0:

```
tests/golden/
  hello.corp              -> "hello"
  arithmetic.corp         -> precedence + % correct
  variables.corp          -> deliverable + low-hanging fruit (const reassign = error)
  truthiness.corp         -> on track / a learning / out of scope branches
  if_else.corp            -> assuming / pivot
  else_if.corp            -> assuming / pivot assuming / pivot (full chain)
  while.corp              -> circle back while + move the needle
  foreach.corp            -> loop in each over a backlog
  break_continue.corp     -> hard stop / next agenda item
  functions.corp          -> action item + stakeholder + the takeaway is + synergize
  closures.corp           -> captured env (counter factory)
  recursion.corp          -> factorial via the takeaway is
  list_ops.corp           -> backlog push/pop/len
  dir_ops.corp            -> directory read/write/descope
  classes.corp            -> department + initiative + our
  inheritance.corp        -> reports to / supervises (method override + parent call)
  switch.corp             -> tradeoffs / scenario / worst case (no fall-through, multi-value case)
  try_catch.corp          -> pilot / post-mortem / escalate
  async_lite.corp         -> take offline + per my last email (ordering proves deferral)
  modules.corp            -> socialize + onboard across two files
  typed_decl.corp         -> bandwidth/verbiage/alignment decls + Company-typed instance
  type_mismatch.corp      -> assign verbiage to a bandwidth -> escalation (caught, prints message)
  generic_container.corp  -> backlog<bandwidth> rejects a verbiage on push; directory<verbiage,V> ok
  hetero_object.corp      -> directory<verbiage, deliverable> holds mixed value types, no error
  any_escape_hatch.corp   -> deliverable holds a number then a string, no error
  market_reaction.corp    -> pull_the_numbers STUBBED to a fixed value -> deterministic up/down branch
```

### Canonical showcase (`examples/shareholders.corp`) - "will the shareholders be happy?"
The headline proof program. Computes shareholder sentiment; the punchline is that the answer comes
from booking 600 layoffs as $51M of "value." Exercises: const, two departments, single inheritance
(`reports to`, with an inherited method actually called), constructor convention, `our`/self + field
assignment, the full `assuming / pivot assuming / pivot` ladder, `the takeaway is`, boolean return,
`escalate`, `pilot`/`post-mortem`, both comment styles. Also shows typed fields (`bandwidth revenue`),
typed params (`stakeholder bandwidth value`), and class-name types (`Company acme = ...`).

```
// FYI: Q4 board deck. fully automated, as is tradition.
kickoff {
    low-hanging fruit WALL_STREET_EXPECTATION = 1000000

    department Market {
        action item reaction(stakeholder bandwidth value) {
            assuming value > WALL_STREET_EXPECTATION {
                the takeaway is "stock pops"
            } pivot {
                the takeaway is "stock dips"
            }
        }
    }

    department Company reports to Market {
        bandwidth revenue
        bandwidth headcount

        action item kickoff(stakeholder bandwidth revenue, stakeholder bandwidth headcount) {
            our revenue = revenue
            our headcount = headcount
        }

        // FYI: the only lever that has ever moved the needle
        action item maximize_value() {
            bandwidth savings = our headcount * 85000
            our headcount = 0
            the takeaway is our revenue + savings
        }
    }

    action item shareholders_happy(stakeholder bandwidth projected) {
        assuming projected > WALL_STREET_EXPECTATION {
            the takeaway is on track
        } pivot assuming projected == WALL_STREET_EXPECTATION {
            the takeaway is on track
        } pivot {
            escalate "missed projections"
        }
    }

    Company acme = initiative Company(950000, 600)

    pilot {
        bandwidth optimized = synergize acme.maximize_value()
        ping synergize acme.reaction(optimized)

        alignment verdict = synergize shareholders_happy(optimized)
        assuming verdict {
            ping "shareholders are on track"
        }
    } post-mortem (miss) {
        ping "let's take the morale survey offline"
    }

    parking lot: nobody reads this far down the deck anyway
}
```
Expected stdout:
```
stock pops
shareholders are on track
```
The knife: real revenue (950,000) *missed* the 1,000,000 target, but firing all 600 employees books
51,000,000 in "savings", the number becomes 51,950,000, the stock pops, and the shareholders are
delighted. The morale survey is taken offline.

### Secondary example (`examples/standup.corp`) - covers while-loop + async-lite
```
kickoff {
    low-hanging fruit TARGET = 100

    action item review(stakeholder bandwidth revenue) {
        assuming revenue > TARGET {
            the takeaway is on track
        } pivot {
            escalate "missed projections"
        }
    }

    bandwidth quarter = 1
    circle back while quarter < 5 {
        pilot {
            alignment status = synergize review(quarter * 30)
            ping status
        } post-mortem (issue) {
            ping "let's parking-lot that"
        }
        move the needle quarter
    }

    workstream pendingAudit = take runAudit() offline
    deliverable findings = per my last email, pendingAudit
    ping findings
}
```

### Third example (`examples/sprint.corp`) - generic containers + for-each
Covers: const, `backlog<bandwidth>` (typed list), `directory<verbiage, bandwidth>` (typed map),
`loop in each`, boundary `>` (not `>=`), `next agenda item`, `move the needle`, directory field access.

```
// FYI: sprint planning, automated so we can skip the meeting.
kickoff {
    low-hanging fruit CAPACITY = 10

    backlog<bandwidth> tickets = [3, 5, 2, 8, 1]
    bandwidth committed = 0
    bandwidth count = 0

    loop in each item of tickets {
        assuming committed + item > CAPACITY {
            ping "deferring a ticket to next sprint"
            next agenda item
        }
        committed = committed + item
        move the needle count
    }

    directory<verbiage, bandwidth> summary = { "committed": committed, "tickets": count }
    ping "sprint locked:"
    ping summary.committed
    ping summary.tickets
}
```
Expected stdout:
```
deferring a ticket to next sprint
deferring a ticket to next sprint
sprint locked:
10
3
```
Trace note: at item `2`, `committed` is 8, so `8 + 2 = 10`, and `10 > 10` is false, so it commits
(final `committed = 10`). This pins `>` vs `>=`. Items `8` and `1` push over capacity and defer.

### Worked golden test (`tests/golden/closures.corp`) - the test format every file follows
Each golden file is a tiny program isolating ONE feature + the exact bytes it must print.

```
kickoff {
    action item make_counter() {
        bandwidth n = 0
        action item tick() {
            move the needle n
            the takeaway is n
        }
        the takeaway is tick
    }

    action item next = synergize make_counter()
    ping synergize next()
    ping synergize next()
    ping synergize next()
}
```
Expected stdout:
```
1
2
3
```
If this prints `1 1 1`, closures are broken (env not captured). `1 2 3` proves true closures over a
mutable captured binding. The test IS the proof.

### Worked golden test (`tests/golden/type_mismatch.corp`) - Option B's check fires
Proves the runtime type check actually triggers and is catchable.

```
kickoff {
    pilot {
        bandwidth headcount = 500
        headcount = "a lot"          // assigning verbiage to a bandwidth
        ping "this never runs"
    } post-mortem (issue) {
        ping issue
    }
}
```
Expected stdout:
```
TYPE MISMATCH: expected bandwidth, got verbiage
```
The reassignment violates the declared type, raises a catchable runtime error, `post-mortem` binds it
to `issue`, and we `ping` the message. If `"this never runs"` ever prints, the type check didn't fire.
The `deliverable` escape hatch is the inverse test (`any_escape_hatch.corp`): the same reassignment
under `deliverable headcount = 500` must NOT raise.

### Flagship proof-of-concept - TWO versions (the golden/demo split)
The headline POC is a Q4 performance review cycle, shipped in two deliberately separate forms so the
demo never contaminates the test suite:

- **`examples/review_cycle.corp` (GOLDEN, deterministic).** Single file, no network. Exercises nearly
  the whole language: typed decls + fields + params, `Manager supervises Employee` inheritance with an
  override, the `tradeoffs` switch driving the HR action, `backlog<Employee>` (with a `Manager`
  subtype element), `directory<verbiage, bandwidth>`, the `assuming/pivot assuming/pivot` ladder, a
  `circle back while` + `move the needle` + `hard stop` loop, `pilot`/`post-mortem`/`escalate` (catch
  fires), and deterministic async-lite. Exact expected stdout is checked in at
  `examples/review_cycle.out` - this doubles as an integration golden test.
- **`examples/live/` (DEMO, non-deterministic).** Two files (`people.corp` socializes the departments,
  `review_live.corp` onboards them) so it ALSO showcases modules. The day's S&P 500 change is pulled
  via `take pull_the_numbers("S&P 500") offline` and decides whether layoffs proceed. Output varies by
  day, so it has NO golden fixture.

**The two-version rule (load-bearing for the testing thesis):** any program that calls an impure
builtin (`pull_the_numbers`) is a DEMO and gets no golden fixture. For test coverage of the same
logic, `network.rs` exposes `pull_the_numbers` behind an injectable trait; tests substitute a stub
that returns a fixed value, so a `market_reaction.corp` golden test can pin the up/down branch
deterministically without touching the network. Demo dazzles; suite stays reproducible; never blur them.

---

## 9. Crate / module layout (so parallel agents don't collide)

```
corposlopscript/
  Cargo.toml              # unsafe forbidden, clippy::pedantic = warn-as-error in CI
  src/
    main.rs               # CLI: run a .corp file
    repl.rs               # interactive prompt
    lexer.rs              # tokens + multi-word phrase table + maximal munch
    token.rs              # Token enum
    parser.rs             # recursive descent + Pratt for expressions
    ast.rs                # Expr / Stmt enums
    interpreter.rs        # tree-walking evaluator
    value.rs              # Value enum + truthiness + equality
    types.rs              # Type repr (incl. container params) + runtime match check (Option B)
    environment.rs        # scope chain (bindings carry an optional declared Type)
    scheduler.rs          # async-lite cooperative queue
    builtins.rs           # ping, backlog/verbiage/directory ops (all pure)
    network.rs            # pull_the_numbers HTTP builtin (impure) + injectable stub for tests
    error.rs              # ParseError / RuntimeError (no panics)
  tests/
    golden.rs             # runs every tests/golden/*.corp, asserts stdout
    golden/*.corp
  examples/shareholders.corp   # the headline showcase
    examples/standup.corp        # while-loop + async-lite
    examples/sprint.corp         # for-each + backlog + directory
    examples/review_cycle.corp   # flagship POC (GOLDEN, deterministic)
    examples/review_cycle.out    # its exact expected stdout (integration golden fixture)
    examples/live/people.corp        # DEMO module: socialize'd departments
    examples/live/review_live.corp   # DEMO entry: live S&P 500 (non-deterministic)
```

---

## 10. Build phases (the orchestration plan)

- **Phase 0 - freeze spec.** THIS DOCUMENT + write the golden `.corp` programs and their expected
  output. Most important phase. No interpreter code until done.
- **Phase 1 - lexer.** `token.rs`, `lexer.rs`, phrase table, maximal munch. Test against token
  snapshots.
- **Phase 2 - parser + AST.** `ast.rs`, `parser.rs`. Recursive descent + Pratt expressions.
- **Phase 3 - evaluator.** `value.rs`, `types.rs`, `environment.rs`, `interpreter.rs`. Control flow,
  functions, closures, classes, inheritance, errors, and Option B runtime type checks (typed decls,
  typed fields, generic-container element checks, the `deliverable` escape hatch).
- **Phase 4 - builtins + async-lite + REPL.** `builtins.rs`, `scheduler.rs`, `network.rs` (the
  `pull_the_numbers` HTTP builtin, behind an injectable trait so tests stub it), `repl.rs`, `main.rs`.
- **Phase 5 - harden.** All golden tests green, `clippy::pedantic` clean, `unsafe` forbidden,
  error messages humane, README led by the shareholders example.

The single biggest risk to "in a day" is grammar ambiguity, which Phase 0 eliminates. Phases 1-5
are well-seamed, contract-driven work that orchestration handles cleanly.

---

## 11. Companion tool: `optics` (the satirical linter)

A linter for CorpoSlopScript that performs **real static analysis** dressed in corporate-feedback
language. On-thesis: a linter is rules-enforcement tooling, which is the heart of the governance
story. Same bar as the language (clippy-pedantic-clean, tested). Name: **`optics`** ("the optics on
this code aren't great"; a linter is literally about how code looks). Open: name not final.

Cheap to build on top of the interpreter: the AST + parser already exist, so each lint is an
AST-walk that emits a diagnostic. Estimated half-day add. Lives as a subcommand: `optics run x.corp`.

### 11.1 Severity = performance ratings (the spine of the joke)
| Diagnostic level | Corporate label | Behavior |
|---|---|---|
| clean | **Meets Expectations** | no finding |
| warn | **Needs Improvement** | reported, non-blocking |
| deny | **Performance Improvement Plan (PIP)** | reported, fails the gate (non-zero exit) |

### 11.2 Lint tiers (analogous to clippy categories)
- `standard` - on by default.
- `micromanaged` - opt-in, the pedantic tier (extra nitpicks).
- `visionary` - opt-in experimental/unstable lints ("big-picture, not fully baked").

### 11.3 The lints (each a genuine check in a corporate skin)
| Real static check | Lint name | Tier | Default | "Feedback" message |
|---|---|---|---|---|
| unused variable | `unactioned_deliverable` | standard | warn | "This deliverable was never actioned." |
| unused function | `no_owner` | standard | warn | "This action item has no owner." |
| unused parameter | `disengaged_stakeholder` | standard | warn | "Stakeholder `x` was looped in but never consulted." |
| too many params | `too_many_stakeholders` | standard | warn | "7 stakeholders on one action item. Consider a smaller working group." |
| unreachable code | `out_of_scope_work` | standard | deny | "Work scheduled after `the takeaway is`; it will never ship." |
| constant-true condition | `foregone_conclusion` | standard | warn | "This `assuming` is always `on track`." |
| infinite loop, no break | `boiling_the_ocean` | standard | warn | "`boil the ocean` with no `hard stop`; this initiative will never conclude." |
| deep nesting | `too_many_layers` | micromanaged | warn | "Nesting depth 6. Too many layers of management." |
| over-long function | `scope_creep` | micromanaged | warn | "This action item is 80 lines. It has experienced scope creep." |
| magic number | `unbudgeted_figure` | micromanaged | warn | "Magic number `85000` with no `low-hanging fruit`. Please get this into the budget." |
| variable shadowing | `reorg` | standard | warn | "`x` shadows an earlier `x`; the previous owner has been reorged." |
| empty block | `placeholder_slot` | standard | warn | "Reserved but never staffed." |

### 11.4 Out of scope for day-one (stretch)
- **Autofix** (`optics --action-plan`, applies remediations). Rewriting source is the scope-balloon;
  defer. Diagnostics-only on day one.

### 11.5 Build note
Add as **Phase 6** after the language hardens: `optics.rs` (lint registry + AST visitor) +
`tests/optics/*.corp` golden files asserting the emitted findings. Reuses the existing `ast.rs`
and `parser.rs`; no new front-end work.
```
