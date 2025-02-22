Below is the **combined** table with **properly displayed checkboxes** (`[x]` for checked, `[ ]` for unchecked). Each row indicates whether the repository:

1. Accepts **Mettalog PRs**  
2. Accepts **Test PRs**  
3. **Runs Tests** on commits/pushes  
4. **Runs Tests** nightly  

```markdown
### 🔍 Repository Overview

| **URL**                                                                                         | **Name**                                | **Primary Purpose**                              | **Intended Branches**                                            | **Mettalog PRs** | **Test PRs** | **Runs Test Commit** | **Runs Tests Nightly** | **Why It’s Separate?**                                                                      |
|-------------------------------------------------------------------------------------------------|-----------------------------------------|--------------------------------------------------|-------------------------------------------------------------------|------------------|--------------|----------------------|------------------------|-------------------------------------------------------------------------------------------------|
| [trueagi-io/metta-wam](https://github.com/trueagi-io/metta-wam/)                                | **TrueAGI MeTTaLog Development**        | Official MeTTaLog source code (lightweight, ~20MB) | `master`, `constraints`                                          | [x]              | [ ]          | [ ]                  | [ ]                    | Contains **only** source code for MeTTaLog; minimal size to keep clones fast.                    |
| [logicmoo/metta-wam](https://github.com/logicmoo/metta-wam/)                                    | **MeTTa Unstable Development**          | Active dev (compiler, LSP, interpreter, etc.)    | `master`, `development`, `canary`, `constraints`, `roy_dev`, etc. | [x]              | [ ]          | [x] (optional)       | [ ]                    | Doesn’t store logs (would bloat); focuses on **source**. Tests may be optional on each push.     |
| [logicmoo/metta-testsuite](https://github.com/logicmoo/metta-testsuite/)                        | **MeTTa Test Suite**                    | Stores **all test logs & regression results**     | `master`, `development`, `test-results`, CI/CD branches           | [ ]              | [x]          | [ ]                  | [x]                    | Dedicated repo for logs/results (~3GB+). Keeping them separate prevents bloating the dev repos. |
```

### Column Explanations

- **Mettalog PRs**: Accepts *pull requests* for MeTTaLog-related code or updates.  
- **Test PRs**: Accepts *pull requests* for test data and logs.  
- **Runs Test Commit**: Automatically tests new commits (continuous integration).  
- **Runs Tests Nightly**: Scheduled nightly test runs.  

This layout ensures:

- **Lightweight Development Repos** stay focused on code (`trueagi-io/metta-wam`, `logicmoo/metta-wam`).  
- **Heavy Test Logs** go to a specialized repo (`logicmoo/metta-testsuite`), preventing large binary/log files from bloating the main codebase.
