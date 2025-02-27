# **`m` in MeTTa: The Core Execution Engine**  

## **Overview**  
The `m` function in MeTTa is the **core execution engine** responsible for **goal evaluation, rule expansion, backward chaining, backtracking, and unification**. It operates in a **context (`&self`)**, which can be **overridden (`ctx &them ...`)** inside or outside of `m`.  

**Key Features of `m`:**  
- ✅ **Expands functions and rules before execution**.  
- ✅ **Backtracks and retries on failure**.  
- ✅ **Unifies facts and rules like Prolog**.  
- ✅ **Executes in a specific logical context (`ctx &self` or `ctx &them`)**.  
- ✅ **Supports logical operators (`or`, `not`, `naf`, `call`, `eval`, `ignore`, `limit`)**.  
- ✅ **Returns all variable bindings if `True` is added at the end**.  
- ✅ **Implicit `and` behavior**—all statements inside `m` must succeed.  

---

## **How `m` Works**
When `m` is executed, it:  
1️⃣ **Expands function calls** into their definitions.  
2️⃣ **Expands rule heads** into their bodies.  
3️⃣ **Performs fact queries** against the knowledge base.  
4️⃣ **Executes in the default `&self` context** unless overridden.  
5️⃣ **Backtracks and retries on failure**.  
6️⃣ **Returns variable bindings if successful, or the last computed value if applicable**.  

---

## **Implicit `and` Behavior**
Unlike Prolog, **`and` is implicit in `m`**—all statements inside `m` must **succeed** for execution to continue.

#### **Example: Implicit `and` in `m`**
```metta
(m
    (rdf! $Gene ex:gene_name "BRCA2")  ;; Must succeed
    (rdf! $Gene ex:transcribed_to $Transcript)  ;; Must succeed
    (rdf! $Transcript ex:translates_to $Protein)  ;; Must succeed
)
```
- If **any statement fails**, `m` **backtracks and retries**.
- Unlike Prolog, you **don’t need explicit `and`**—each statement **must succeed**.

---

## **Logical Operators in `m`**
While `and` is **implicit**, `m` supports explicit **logical operators**:
- **`or`** – At least one condition must be true.  
- **`not`** – Logical negation (fails if the condition is true).  
- **`naf`** – Negation as failure (succeeds if the query fails).  
- **`call`** – Forces **head/fact unification**.  
- **`eval`** – Forces function call evaluation.  
- **`ignore`** – Allows failure without stopping execution.  
- **`limit`** – Cuts execution after a set number of answers.  

### **Example: Using `or` and `naf`**
```metta
(m
    (or
        (rdf! $Gene ex:gene_name "BRCA2")  ;; If fails, try the next
        (rdf! $Gene ex:gene_name "TP53"))
)
```
- If `"BRCA2"` is **not found**, `m` tries `"TP53"`.  

---

## **Context Handling (`ctx`)**
By default, `m` runs in **context `&self`**, but can execute in **any context**:
```metta
(ctx &them (m (rdf! $Gene ex:gene_name "BRCA2")))
```
- This allows execution in a **different logical space (`&them`)**.  
- `ctx` can be **inside or outside** of `m`.

---

## **Returning All Variable Bindings**
If **`True` is added at the end**, `m` **returns all variable bindings** instead of just one result.  

#### **Example: Returning All Variable Bindings**
```metta
(m
    (rdf! $Gene ex:gene_name "BRCA2")
    (rdf! $Gene ex:transcribed_to $Transcript)
    True
)
```
✅ **Returns:**  
```plaintext
(($Gene "BRCA2") ($Transcript "ENST00000357654"))
(($Gene "BRCA2") ($Transcript "ENST00000470094"))
```
Without `True`, `m` **returns only one result**.

---

## **Backtracking & Retry**
If a query **fails**, `m` automatically backtracks and tries an alternative.

#### **Example: Backtracking**
```metta
(m
    (rdf! "BRCA2" ex:transcribed_to $Transcript)  ;; Tries one transcript
    (rdf! $Transcript ex:translates_to $Protein)  ;; If fails, retry another transcript.
)
```
✅ **If the first transcript fails, `m` tries another.**

---

## **Limiting Execution (`limit`)**
Use `limit` to **cut off execution** after a set number of answers.

#### **Example: Limit to 2 Results**
```metta
(m
    (rdf! "BRCA2" ex:transcribed_to $Transcript)
    (rdf! $Transcript ex:translates_to $Protein)
    (limit 2)
)
```
✅ **Stops after 2 results, even if more exist.**

---

## **Ignoring Failures (`ignore`)**
If you **expect failure** but don’t want `m` to stop execution, use `ignore`.

#### **Example: Allow Failure**
```metta
(m
    (ignore (rdf! "BRCA2" ex:nonexistent_property $Value))  ;; This may fail, but `m` continues.
    (rdf! "BRCA2" ex:transcribed_to $Transcript)
)
```
✅ **If `ex:nonexistent_property` fails, `m` continues execution** instead of stopping.

---

## **Examples of Query Execution**
### **1️⃣ Retrieving a Query by Name & Type**
```metta
!(m (test-query brca2 sparql $query))
!(m (test-query igf2 prolog-rdf $query))
!(m (test-query brca2 metta-rdf $query))
```
### **2️⃣ Running a Local RDF Query**
```metta
!(m (test-query brca2 prolog-rdf $query) (call-prolog $query))
```
### **3️⃣ Executing a SPARQL Query**
```metta
!(m (test-query brca2 sparql $query) (call-fn sparql-internal ($query $Results)))
```
### **4️⃣ Evaluating a MeTTa Query**
```metta
!(m (test-query brca2 metta-rdf $metta-code) (eval $metta-code))
!(m (test-query igf2 metta-rdf $metta-code) (eval $metta-code))
```

---

## **Conclusion**
The `m` function is the **core logic execution engine in MeTTa**, enabling:
- **Implicit `and` for execution chaining**.  
- **Backward chaining for inference**.  
- **Backtracking & retrying when queries fail**.  
- **Execution in different contexts (`ctx`).**  
- **Logical operators (`or`, `not`, `naf`, `call`, `eval`, `ignore`, `limit`).**  
- **Returning all variable bindings when `True` is specified at the end.**  

Would you like:
1️⃣ **Additional examples on rule tracing?**  
2️⃣ **Debugging tools for complex logical execution?**  
3️⃣ **Integration with large-scale RDF datasets?**  

🚀 **Let’s refine MeTTa’s logical execution engine even further!** 🚀
