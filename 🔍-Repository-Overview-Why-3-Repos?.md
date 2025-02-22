### 🔹 Explanation of Columns
- **URL**: Link to the GitHub repository.
- **Name**: Short descriptive label for the repository.
- **Primary Purpose**: What the repository is primarily used for (e.g., source code, testing, etc.).
- **Intended Branches**: Which main or development branches are typically maintained in this repo.
- **Mettalog PRs**: Indicates whether Pull Requests are accepted for MeTTaLog-related code.
- **Test PRs**: Indicates whether Pull Requests are accepted for test-related code.
- **Runs Test on Commit**: Shows if the repository automatically triggers tests on each push/commit.
- **Runs Tests Nightly**: Shows if the repository triggers nightly tests (e.g., via a scheduled CI/CD).

### 🔹 Why These Repositories Are Separate
- **TrueAGI MeTTaLog Development**  
  - The **lightest repo (~20MB)**, containing **only source code** to keep cloning and syncing fast.
- **MeTTa Unstable Development**  
  - **Doesn’t run tests on every commit** to avoid excessive logs bloating the repo.
  - Stores **active development branches** where features and changes are worked on.
- **MeTTa Test Suite**  
  - **Stores all test outputs and logs**, separate from the code.
  - If merged into `metta-wam`, the repo would **bloat to 3GB+**.

---

### 🔍 Repository Overview

| **URL**                                                                                         | **Name**                                | **Primary Purpose**             | **Intended Branches**                                   | **Mettalog PRs** | **Test PRs** | **Runs Test on Commit** | **Runs Tests Nightly** |
|-------------------------------------------------------------------------------------------------|-----------------------------------------|---------------------------------|---------------------------------------------------------|------------------|--------------|-------------------------|------------------------|
| [trueagi-io/metta-wam](https://github.com/trueagi-io/metta-wam/)                                | **TrueAGI MeTTaLog Development**        | Official MeTTaLog Source         | `master`, `constraints`                                 | ✅               | ❌           | ❌                      | ❌                     |
| [logicmoo/metta-wam](https://github.com/logicmoo/metta-wam/)                                    | **MeTTa Unstable Development**          | Active Development (compiler, LSP, interpreter, features) | `master`, `development`, `canary`, `constraints`, `roy_dev`, `douglasdev`, etc. | ✅               | ❌           | ⚠️ (Optional)           | ❌                     |
| [logicmoo/metta-testsuite](https://github.com/logicmoo/metta-testsuite/)                        | **MeTTa Test Suite**                    | Stores **all test logs/results** | `master`, `development`, `test-results`, CI/CD branches` | ❌               | ✅           | ❌                      | ✅                     |
