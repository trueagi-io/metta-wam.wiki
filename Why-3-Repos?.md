### **🔍 How We Use Each Repo & Its Branches**



| **URL**                                                                                         | **Name**                                | **Mettalog PRs** | **Test PRs** | **Runs Test Commit** | **Runs Tests Nightly** |
|-------------------------------------------------------------------------------------------------|-----------------------------------------|-------------------|-----------------------|------------------|--------------------|
| [trueagi-io/metta-wam](https://github.com/trueagi-io/metta-wam/)                                | **TrueAGI MeTTaLog Development**        | [x]               | []                   | []               | []                 |
| [logicmoo/metta-wam](https://github.com/logicmoo/metta-wam/)                                    | **MeTTa Unstable Development**          | [x]               | []                    | [x](optional)               | []                |
| [logicmoo/metta-testsuite](https://github.com/logicmoo/metta-testsuite/)                        | **MeTTa Test Suite**                    | []                | [x]                   | []              | [x]                |



| **Repository** | **Primary Purpose** | **Intended Branches** | **Why It’s Separate?** | **Repo URL** |
| --- | --- | --- | --- | --- |
| **TrueAGI MeTTaLog Repo** | Official MeTTaLog source code | `master`, `constraints` | The **lightest repo (~20MB)**, contains **only code** | [https://github.com/trueagi-io/metta-wam/](https://github.com/trueagi-io/metta-wam/) |
| **LogicMoo MeTTa Compiler/Interpreter Repo** | Active development of compiler, LSP, interpreter, and features | `master`, `development`, `canary`, `constraints`, `roy_dev`, `roy_dev2`, `douglasdev`, etc experimental branches | This repo **doesn’t run tests on every commit. Keeping logs here would **bloat the repo**. | [https://github.com/logicmoo/metta-wam/](https://github.com/logicmoo/metta-wam/) |
| **LogicMoo MeTTa Test Suite** | Stores **all test logs and regression results** | `master`, `development`, `test-results`, CI/CD branches | This repo **stores all test outputs**. If included in `metta-wam`, it would **bloat the repo** to **3GB+**. | [https://github.com/logicmoo/metta-testsuite/](https://github.com/logicmoo/metta-testsuite/) |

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
