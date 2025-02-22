### **🔍 How We Use Each Repo & Its Branches**

### **Combined Repository Table**

| **Name**                          | **Repo URL**                                                                               | **Mettalog PRs** | **Test PRs** | **Runs Test Commit** | **Runs Tests Nightly** | **Primary Purpose**                                   | **Intended Branches**                                                    | **Why It’s Separate?**                                                                                          |
|----------------------------------|--------------------------------------------------------------------------------------------|-------------------|-------------|-----------------------|------------------------|--------------------------------------------------------|---------------------------------------------------------------------------|------------------------------------------------------------------------------------------------------------------|
| **TrueAGI MeTTaLog Development** | [https://github.com/trueagi-io/metta-wam/](https://github.com/trueagi-io/metta-wam/)       | [x]               | []          | []                    | []                     | Official MeTTaLog source code. <br> _Light repo (~20MB)_ | `master`, `constraints`                                                   | Contains **only** code; test logs would add unnecessary bloat.                                                  |
| **MeTTa Unstable Development**   | [https://github.com/logicmoo/metta-wam/](https://github.com/logicmoo/metta-wam/)           | [x]               | []          | [x] _(optional)_      | []                     | Active dev of compiler, LSP, interpreter, features     | `master`, `development`, `canary`, `constraints`, `roy_dev*`, `douglasdev`, etc.                                 | Does **not** run tests on every commit. Including logs would bloat repo.                                         |
| **MeTTa Test Suite**             | [https://github.com/logicmoo/metta-testsuite/](https://github.com/logicmoo/metta-testsuite/)| []                | [x]         | []                    | [x]                    | Stores **all test logs & regression results**           | `master`, `development`, `test-results`, CI/CD branches                                                        | Large repo (~3GB+). Separating logs prevents bloating the source-code repos. Tests run & store outputs nightly.  |

* * *

### **⚡ Why This Approach Works**

1️⃣ **Keeps Each Repo Small & Fast to Clone**

*   **Source code repos stay small** (~20MB to ~200MB).
*   **Test repos grow large** (~3GB+), but they **only store test results, not source code**.

2️⃣ **Prevents Test Logs from Bloating Development Branches**

*   Developers don’t **pull or rebase test data** just to work on source code.

3️⃣ **Allows Different Teams to Focus on Their Work**

*   **Compiler engineers** don’t need to worry about test logs.
*   **CI/CD systems** can work independently from source development.

4️⃣ **Allows Tests to Run Efficiently & Be Archived**

*   **Push to `LogicMoo MeTTa Compiler/Interpreter Repo`** → **Runs tests but doesn’t store logs**.
*   **Push to `LogicMoo MeTTa Test Development`** → **Runs tests & stores results**.
*   **Nightly reports run for all development branches** in the **test suite repo**.

* * *

🚀 **TL;DR: The only real difference between these repos is which branches are intended to be stored there! Keeping tests separate ensures development remains fast, and test results are properly archived.** 🎯
