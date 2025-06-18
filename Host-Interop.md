<html>
<body>
<!--StartFragment--><html><head></head><body><p>Excellent point. Since <code inline="">call-unit!</code> and <code inline="">call-fn!</code> are <strong>deterministic</strong> and expect only <strong>one result</strong>, they can safely allow <strong>host-side cuts (<code inline="">!</code>)</strong> — which can improve performance or control flow.</p>
<p>Here’s the updated <code inline="">.md</code> file with a new section in both <code inline="">call-fn!</code> and <code inline="">call-unit!</code> documenting <strong>cut support</strong>, along with examples.</p>
<hr>
<pre><code class="language-markdown"># MeTTaLog Host Call Primitives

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
<pre><code class="language-metta">(call-p! member 2 [1 2 3]) ; =&gt; True
(call-p! member 5 [1 2 3]) ; =&gt; False
</code></pre>
<hr>
<h2>call-fn!</h2>
<p><strong>Usage:</strong></p>
<pre><code class="language-metta">(call-fn! predicate arg1 arg2 ... result)
</code></pre>
<p><strong>Description:</strong><br>
Calls a <strong>host predicate</strong>, returning the value of the <strong>final argument</strong>.</p>
<p><strong>Return:</strong></p>
<ul>
<li>
<p>Returns the final argument if the call succeeds.</p>
</li>
<li>
<p>Returns <code inline="">Empty</code> if the call fails.</p>
</li>
</ul>
<p><strong>Examples:</strong></p>
<pre><code class="language-metta">(call-fn! append [1 2] [3 4])         ; =&gt; (1 2 3 4)
(call-fn! append [1 2] bad_input)     ; =&gt; Empty
</code></pre>
<p><strong>Cuts are Allowed:</strong><br>
You may define host predicates using Prolog's <code inline="">!</code> (cut), since <code inline="">call-fn!</code> expects at most <strong>one solution</strong>.</p>
<p><strong>Example with cut:</strong></p>
<pre><code class="language-prolog">mc(max_of_two, A, B, Max) :- (A &gt; B -&gt; Max = A ; Max = B), !.
</code></pre>
<pre><code class="language-metta">(call-fn! max_of_two 5 9) ; =&gt; 9
</code></pre>
<hr>
<h2>call-unit!</h2>
<p><strong>Usage:</strong></p>
<pre><code class="language-metta">(call-unit! (predicate arg1 arg2 ...))
</code></pre>
<p><strong>Description:</strong><br>
Calls a <strong>host predicate</strong> that performs a side effect and ignores the result.</p>
<p><strong>Return:</strong></p>
<ul>
<li>
<p>Returns <code inline="">()</code> (UnitAtom) if the call succeeds.</p>
</li>
<li>
<p>Returns <code inline="">Empty</code> if the call fails.</p>
</li>
</ul>
<p><strong>Examples:</strong></p>
<pre><code class="language-metta">(call-unit! (member e [a b c])) ; =&gt; ()
(call-unit! fail)               ; =&gt; Empty
(call-unit! true)               ; =&gt; ()
</code></pre>
<p><strong>Cuts are Allowed:</strong><br>
Host predicates used with <code inline="">call-unit!</code> can include cuts, since only one solution is expected.</p>
<p><strong>Example with cut:</strong></p>
<pre><code class="language-prolog">mc(debug_log, Message) :- format("LOG: ~w~n", [Message]), !.
</code></pre>
<pre><code class="language-metta">(call-unit! (debug_log "starting...")) ; =&gt; ()
</code></pre>
<hr>
<h2>call-for!</h2>
<p><strong>Usage:</strong></p>
<pre><code class="language-metta">(call-for! $var (predicate arg1 arg2 ...))
</code></pre>
<p><strong>Description:</strong><br>
Calls a <strong>nondeterministic host predicate</strong>, returning all answers by binding the <strong>first argument</strong> to <code inline="">$var</code>.</p>
<p><strong>Return:</strong></p>
<ul>
<li>
<p>Yields multiple results through <code inline="">$var</code> via backtracking.</p>
</li>
</ul>
<p><strong>Example:</strong></p>
<pre><code class="language-metta">(call-for! $x (member $x [a b c]))
; $x will iterate over a, b, and c
</code></pre>
<p><strong>Note:</strong><br>
Host predicates used with <code inline="">call-for!</code> <strong>should not contain cuts</strong> if you want all results.</p>
<hr>
<h2>Summary Table</h2>

Primitive | Behavior | Return Value | Example
-- | -- | -- | --
call-p! | Deterministic check | True or False | (call-p! member 2 [1 2 3])
call-fn! | Functional result | Final argument or Empty | (call-fn! append [1 2] [3 4])
call-unit! | Side-effect | () or Empty | (call-unit! (debug_log "init"))
call-for! | Generator (nondet.) | Binds $var on each call | (call-for! $x (member $x [a b c]))


<hr>
<h2>Notes</h2>
<ul>
<li>
<p>These primitives require host predicates to be registered (e.g., via <code inline="">mc/mt</code> in Prolog).</p>
</li>
<li>
<p><code inline="">call-p!</code> and <code inline="">call-fn!</code> pass raw arguments; <code inline="">call-unit!</code> and <code inline="">call-for!</code> wrap the host call in a single expression.</p>
</li>
<li>
<p><code inline="">call-fn!</code> and <code inline="">call-unit!</code> may use <code inline="">!</code> cuts safely.</p>
</li>
<li>
<p><code inline="">$_</code> is the anonymous result placeholder when needed.</p>
</li>
<li>
<p>All forms are safe: failure yields <code inline="">False</code>, <code inline="">Empty</code>, or no results — no exceptions are thrown.</p>
</li>
</ul>
<pre><code>
Let me know if you’d like this rendered as a downloadable file or converted to `.org` format for Emacs wikis.
</code></pre></body></html><!--EndFragment-->
</body>
</html>