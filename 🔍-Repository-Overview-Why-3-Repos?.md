### 🔍 Repository Overview

| **URL**                                                                                         | **Name**                                | **Primary Purpose**             | **Intended Branches**                                   | **Mettalog PRs** | **Test PRs** | **Runs Test on Commit** | **Runs Tests Nightly** |
|-------------------------------------------------------------------------------------------------|-----------------------------------------|---------------------------------|---------------------------------------------------------|------------------|--------------|-------------------------|------------------------|
| [trueagi-io/metta-wam](https://github.com/trueagi-io/metta-wam/)                                | **TrueAGI MeTTaLog Development**        | Official MeTTaLog Source         | `master`, `constraints`                                 | ✅               |            |                       |                      |
| [logicmoo/metta-wam](https://github.com/logicmoo/metta-wam/)                                    | **MeTTa Unstable Development**          | Active Development (compiler, LSP, interpreter, features) | `master`, `constraints`, `roy_dev`, `canary`, etc. | ✅               |            | ⚠️ (Optional)           |                      |
| [logicmoo/metta-testsuite](https://github.com/logicmoo/metta-testsuite/)                        | **MeTTa Test Suite**                    | Stores **all test logs/results** | `master`, `development`, `test-results`, CI/CD branches` |                | ✅           |                       | ✅                     |

### 🔹 Why These Repositories Are Separate
- **TrueAGI MeTTaLog Development**  
  - The **lightest repo (~20MB)**, containing **only source code** to keep cloning and syncing fast.
- **MeTTa Heavy Development**  
  - **Doesn’t run tests on every commit** to avoid excessive logs bloating the repo.
  - Stores **active development branches** where features and changes are worked on.
- **MeTTa Test Suite**  
  - **Stores all test outputs and logs**, separate from the code.
  - If merged into `metta-wam`, that repo would **bloat to 3GB+**.

---
