## 🔗 Table of Contents

- [`call-p!`](#call-p)
- [`call-fn!`](#call-fn)
- [`call-unit!`](#call-unit)
- [`call-for!`](#call-for)
- [🧾 Summary Table](#-summary-table)

---

## `call-p!`

**Usage:**

```metta
(call-p! (predicate arg1 arg2 ...))
</code></pre>
<p><strong>Description:</strong><br>
Calls a <strong>host predicate</strong> with the given arguments.</p>
<p><strong>Return:</strong></p>
<ul>
<li>
<p>Returns <code inline="">True</code> if the predicate succeeds.</p>
</li>
<li>
<p>Returns <code inline="">False</code> if the predicate fails.</p>
</li>
</ul>
<p><strong>Example:</strong></p>
<pre><code class="language-metta">(call-p! (member 2 [1 2 3])) ; =&gt; True
(call-p! (member 5 [1 2 3])) ; =&gt; False
</code></pre>
<hr>
<h2><code inline="">call-fn!</code></h2>
<p><strong>Usage:</strong></p>
<pre><code class="language-metta">(call-fn! (predicate arg1 arg2 ... result))
</code></pre>
<p><strong>Description:</strong><br>
Calls a <strong>host predicate</strong> and returns the value of the <strong>last argument</strong>.</p>
<p><strong>Return:</strong></p>
<ul>
<li>
<p>If the predicate succeeds, the last argument is returned.</p>
</li>
<li>
<p>If it fails, the call fails.</p>
</li>
</ul>
<p><strong>Example:</strong></p>
<pre><code class="language-metta">(call-fn! (append [1 2] [3 4] _)) ; =&gt; (1 2 3 4)
</code></pre>
<hr>
<h2><code inline="">call-unit!</code></h2>
<p><strong>Usage:</strong></p>
<pre><code class="language-metta">(call-unit! (predicate arg1 arg2 ...))
</code></pre>
<p><strong>Description:</strong><br>
Calls a <strong>host predicate</strong> that performs a side effect and ignores the return value.</p>
<p><strong>Return:</strong></p>
<ul>
<li>
<p><code inline="">()</code> (UnitAtom) if the predicate succeeds.</p>
</li>
<li>
<p><code inline="">Empty</code> if it fails.</p>
</li>
</ul>
<p><strong>Example:</strong></p>
<pre><code class="language-metta">(call-unit! (write "Hello")) ; =&gt; ()
(call-unit! (fail))          ; =&gt; Empty
</code></pre>
<hr>
<h2><code inline="">call-for!</code></h2>
<p><strong>Usage:</strong></p>
<pre><code class="language-metta">(call-for! $var (predicate arg1 arg2 ...))
</code></pre>
<p><strong>Description:</strong><br>
Calls a <strong>nondeterministic host predicate</strong>, returning all answers via binding the <strong>first argument</strong> to <code inline="">$var</code>.</p>
<p><strong>Return:</strong></p>
<ul>
<li>
<p>Yields multiple results through <code inline="">$var</code> by backtracking.</p>
</li>
</ul>
<p><strong>Example:</strong></p>
<pre><code class="language-metta">(call-for! $x (member $x [a b c]))
; $x will iterate over a, b, c
</code></pre>
<hr>
<h2>🧾 Summary Table</h2>

Primitive | Behavior | Return Value | Example
-- | -- | -- | --
call-p! | Deterministic check | True or False | (call-p! (member 2 [1 2 3]))
call-fn! | Functional result | Final argument value | (call-fn! (append [1 2] [3 4] _))
call-unit! | Side-effect | () or Empty | (call-unit! (write "Hello"))
call-for! | Generator (nondet.) | Binds $var on each call | (call-for! $x (member $x [a b c]))


<hr>
<h2>💬 Notes</h2>
<ul>
<li>
<p>These primitives require the underlying predicate to be exposed from the host (e.g., registered via <code inline="">mc/mt</code> in Prolog).</p>
</li>
<li>
<p>The argument syntax must exactly match the expected host arity and ordering.</p>
</li>
</ul>
<hr>
<p>For more examples or to define your own host predicates, see the <a href="https://chatgpt.com/c/interop-examples.md">Interop Examples</a> page.</p>
<pre><code>
Let me know if you'd like me to generate a second file for `interop-examples.md`, or a version with embedded anchor links and sidebar support if you're using a wiki theme.
</code></pre></body></html><!--EndFragment-->
</body>
</html>Here is a ready-to-paste `host-call-primitives.md` file for your GitHub Wiki:

````markdown
# 🧠 MeTTaLog Host Call Primitives

This page documents the host interop primitives in **MeTTaLog**, which allow MeTTa programs to invoke logic predicates implemented in the host language (e.g., Prolog, Rust). These calls differ in purpose, determinism, and return behavior.

---

## 🔗 Table of Contents

- [`call-p!`](#call-p)
- [`call-fn!`](#call-fn)
- [`call-unit!`](#call-unit)
- [`call-for!`](#call-for)
- [🧾 Summary Table](#-summary-table)

---

## `call-p!`

**Usage:**

```metta
(call-p! (predicate arg1 arg2 ...))
````

**Description:**
Calls a **host predicate** with the given arguments.

**Return:**

* Returns `True` if the predicate succeeds.
* Returns `False` if the predicate fails.

**Example:**

```metta
(call-p! (member 2 [1 2 3])) ; => True
(call-p! (member 5 [1 2 3])) ; => False
```

---

## `call-fn!`

**Usage:**

```metta
(call-fn! (predicate arg1 arg2 ... result))
```

**Description:**
Calls a **host predicate** and returns the value of the **last argument**.

**Return:**

* If the predicate succeeds, the last argument is returned.
* If it fails, the call fails.

**Example:**

```metta
(call-fn! (append [1 2] [3 4] _)) ; => (1 2 3 4)
```

---

## `call-unit!`

**Usage:**

```metta
(call-unit! (predicate arg1 arg2 ...))
```

**Description:**
Calls a **host predicate** that performs a side effect and ignores the return value.

**Return:**

* `()` (UnitAtom) if the predicate succeeds.
* `Empty` if it fails.

**Example:**

```metta
(call-unit! (write "Hello")) ; => ()
(call-unit! (fail))          ; => Empty
```

---

## `call-for!`

**Usage:**

```metta
(call-for! $var (predicate arg1 arg2 ...))
```

**Description:**
Calls a **nondeterministic host predicate**, returning all answers via binding the **first argument** to `$var`.

**Return:**

* Yields multiple results through `$var` by backtracking.

**Example:**

```metta
(call-for! $x (member $x [a b c]))
; $x will iterate over a, b, c
```

---

## 🧾 Summary Table

| Primitive    | Behavior            | Return Value              | Example                              |
| ------------ | ------------------- | ------------------------- | ------------------------------------ |
| `call-p!`    | Deterministic check | `True` or `False`         | `(call-p! (member 2 [1 2 3]))`       |
| `call-fn!`   | Functional result   | Final argument value      | `(call-fn! (append [1 2] [3 4] _))`  |
| `call-unit!` | Side-effect         | `()` or `Empty`           | `(call-unit! (write "Hello"))`       |
| `call-for!`  | Generator (nondet.) | Binds `$var` on each call | `(call-for! $x (member $x [a b c]))` |

---

## 💬 Notes

* These primitives require the underlying predicate to be exposed from the host (e.g., registered via `mc/mt` in Prolog).
* The argument syntax must exactly match the expected host arity and ordering.

