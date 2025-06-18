# MeTTaLog Host Call Primitives

This page documents the host interop primitives in **MeTTaLog**, which allow MeTTa programs to invoke logic predicates implemented in the host language (e.g., Prolog, Rust). These calls differ in purpose, determinism, and return behavior.

---

## Table of Contents

- [call-p!](#call-p)
- [call-fn!](#call-fn)
- [call-unit!](#call-unit)
- [call-for!](#call-for)
- [Summary Table](#summary-table)

---

## call-p!

**Usage:**

```metta
(call-p! predicate arg1 arg2 ...)
```

**Description:**
Calls a **host predicate** with the given arguments.

**Return:**

* Returns `True` if the predicate succeeds.
* Returns `False` if the predicate fails.

**Example:**

```metta
(call-p! member 2 [1 2 3]) ; => True
(call-p! member 5 [1 2 3]) ; => False
```

---

## call-fn!

**Usage:**

```metta
(call-fn! predicate arg1 arg2 ... result)
```

**Description:**
Calls a **host predicate**, returning the value of the **final argument**.

**Return:**

* Returns the final argument if the call succeeds.
* Returns `Empty` if the call fails.

**Examples:**

```metta
(call-fn! append [1 2] [3 4])         ; => (1 2 3 4)
(call-fn! append [1 2] bad_input)     ; => Empty
```

**Cuts are Allowed:**
You may define host predicates using Prolog's `!` (cut), since `call-fn!` expects at most **one solution**.

**Example with cut:**

```prolog
mc(max_of_two, A, B, Max) :- (A > B -> Max = A ; Max = B), !.
```

```metta
(call-fn! max_of_two 5 9) ; => 9
```

---

## call-unit!

**Usage:**

```metta
(call-unit! (predicate arg1 arg2 ...))
```

**Description:**
Calls a **host predicate** that performs a side effect and ignores the result.

**Return:**

* Returns `()` (UnitAtom) if the call succeeds.
* Returns `Empty` if the call fails.

**Examples:**

```metta
(call-unit! (member e [a b c])) ; => ()
(call-unit! fail)               ; => Empty
(call-unit! true)               ; => ()
```

**Cuts are Allowed:**
Host predicates used with `call-unit!` can include cuts, since only one solution is expected.

**Example with cut:**

```prolog
mc(debug_log, Message) :- format("LOG: ~w~n", [Message]), !.
```

```metta
(call-unit! (debug_log "starting...")) ; => ()
```

---

## call-for!

**Usage:**

```metta
(call-for! $x (member $x [a b c]))
```

**Description:**
Calls a **nondeterministic host predicate**, returning all answers by binding the **first argument** to `$x`.

**Return:**

* Yields multiple results through `$x` via backtracking.

**Note:**
Host predicates used with `call-for!` should **not include cuts** if you want all possible results.

---

## Summary Table

| Primitive    | Behavior            | Return Value              | Example                              |
| ------------ | ------------------- | ------------------------- | ------------------------------------ |
| `call-p!`    | Deterministic check | `True` or `False`         | `(call-p! member 2 [1 2 3])`         |
| `call-fn!`   | Functional result   | Final argument or `Empty` | `(call-fn! append [1 2] [3 4])`      |
| `call-unit!` | Side-effect         | `()` or `Empty`           | `(call-unit! (debug_log "init"))`   |
| `call-for!`  | Generator (nondet.) | Binds `$var` on each call | `(call-for! $x (member $x [a b c]))` |

---

## Notes

* All host predicates must be registered (e.g., via `mc/mt` in Prolog).
* `call-p!` and `call-fn!` pass flat argument lists.
* `call-unit!` and `call-for!` take a full `(predicate ...)` S-expression.
* `call-fn!` and `call-unit!` may use `!` (cut) to prevent backtracking.
* `call-for!` should avoid cuts if all answers are needed.
* Use `$_` to ignore output variables if needed.
* All forms are safe: failure returns `False`, `Empty`, or nothing.
