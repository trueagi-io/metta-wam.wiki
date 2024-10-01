The Metta language processing system is designed to handle Metta source code through several stages, ensuring efficient compilation and execution. Below is a comprehensive overview of each stage, including all relevant modules and their functions, along with additional details to enhance understanding.

---

## **Process Flow Overview**

The system processes Metta language source code through several stages:

Each stage plays a crucial role in transforming raw Metta code into executable programs, leveraging logical inference, optimization, and integration with external systems.

---

### **Adding New Source Code**

**Purpose:** Introduce new Metta source code into the system, often through the REPL or by loading files. This stage initiates the processing pipeline by accepting user inputs or files and preparing them for parsing and compilation.

- **[`metta_repl.pl`](src/canary/metta_repl.pl)**: Provides the REPL (Read-Eval-Print Loop) environment for interactive Metta programming. It handles user inputs, executes commands, and displays results, allowing developers to test and debug code in real-time.

- **[`metta_corelib.pl`](src/canary/metta_corelib.pl)**: Provides core functionalities and definitions essential for the Metta language. This includes built-in functions, standard libraries, and fundamental data types that form the basis of Metta programming.

- **[`metta_loader.pl`](src/canary/metta_loader.pl)**: Manages the inclusion of new source files, ensuring dependencies are loaded. It handles file paths, module imports, and resolves dependencies to prevent errors during compilation.

- **[`metta_parser.pl`](src/canary/metta_parser.pl)**: Converts raw code into abstract syntax trees (ASTs). The parser interprets the syntax of the Metta language, checking for grammatical correctness, and builds a tree representation of the code structure for further processing.

- **[`metta_printer.pl`](src/canary/metta_printer.pl)**: Formats parsed code for debugging or further processing. It can output the AST in a human-readable format, assist in code analysis, or prepare code for other tools that require specific formatting.

- **[`metta_convert.pl`](src/canary/metta_convert.pl)**: Provides utilities for data representation conversions. This module handles the transformation of data between different formats or types, which is essential for compatibility with various components or external systems.

---

### **Forward Chaining (PFC System)**

**Purpose:** Use the forward chainer to decide what and how to recompile the code. It applies logical inference to derive new information and determine the compilation process, optimizing efficiency and ensuring up-to-date execution.

- **[`metta_ontology.pfc.pl`](src/canary/metta_ontology.pfc.pl)**: Enriches code with ontological relationships, aiding the forward chainer in making decisions. By understanding the relationships between different code elements, the system can optimize the compilation and execution paths.

- **[`metta_pfc_base.pl`](src/canary/metta_pfc_base.pl)**: Establishes foundational rules for the Prolog Forward Chaining (PFC) system. It defines the basic inference mechanisms and logic used in the forward chaining process.

- **[`metta_pfc_support.pl`](src/canary/metta_pfc_support.pl)**: Provides auxiliary functions for forward chaining. These support functions assist in the logical inference process, handling tasks such as rule application, fact management, and conflict resolution.

---

### **Compilation**

**Purpose:** Transform code into executable forms based on the decisions made by the forward chainer. This stage converts the ASTs into optimized, executable code, ready for interpretation or further compilation into lower-level languages.

- **[`metta_compiler.pl`](src/canary/metta_compiler.pl)**: The main compiler module responsible for orchestrating the compilation process. It takes the parsed ASTs and applies various transformations and optimizations to generate executable code.

- **[`metta_comp_templates.pl`](src/canary/metta_comp_templates.pl)**: Contains templates for code generation. These templates define patterns and structures used during the compilation process, enabling consistent and efficient code output.

- **[`metta_compiler_eval_for.pl`](src/canary/metta_compiler_eval_for.pl)**: Compiles `for` loops and iterative constructs. It handles the translation of loop constructs into executable code, ensuring proper iteration and control flow.

- **[`metta_compiler_inlining.pl`](src/canary/metta_compiler_inlining.pl)**: Optimizes code by inlining functions. Function inlining replaces function calls with the function's body code, reducing overhead and potentially increasing execution speed.

- **[`metta_transpile.pl`](src/canary/metta_transpile.pl)**: Translates Metta code into other languages or formats. This module allows Metta code to be converted into languages like Python or C++, facilitating integration with external systems or improving performance.

---

### **Execution by Interpreter**

**Purpose:** Execute compiled code. The interpreter runs the executable code generated by the compiler, managing runtime behavior, memory allocation, and other execution details.

- **[`metta_interp.pl`](src/canary/metta_interp.pl)**: The main interpreter that executes compiled Metta code. It reads the executable code, performs computations, and manages the overall execution flow.

- **[`metta_eval.pl`](src/canary/metta_eval.pl)**: Defines evaluation strategies and rules for code execution. It includes different evaluation models (e.g., lazy, eager) and determines how expressions are computed at runtime.

- **[`metta_threads.pl`](src/canary/metta_threads.pl)**: Implements concurrency support, allowing for multi-threaded execution. This module enables parallel processing and improves performance for concurrent tasks.

- **[`metta_space.pl`](src/canary/metta_space.pl)**: Manages the OpenCog AtomSpace 2.0, a knowledge representation framework that stores and manipulates symbolic data, crucial for AI applications within Metta.

- **[`metta_persists.pl`](src/canary/metta_persists.pl)**: Provides state persistence, ensuring that the state of the system can be saved and restored. This is essential for long-running computations or recovery from interruptions.

---

### **Utilities and Support**

**Purpose:** Provide auxiliary functions and ensure smooth operation. These modules enhance the system's capabilities, offer integration with other languages, and assist in development and debugging.

- **[`metta_server.pl`](src/canary/metta_server.pl)**: Implements a Peer-to-Peer distributed processing server. It allows Metta processes to communicate over a network, enabling distributed computing and resource sharing.

- **[`metta_python.pl`](src/canary/metta_python.pl)**: Integrates Python functionalities, such as those used in MeTTa-Motto. It allows Metta code to interact with Python libraries, expanding the range of available functionalities.

- **[`metta_python_override.py`](src/canary/metta_python_override.py)**, **[`metta_python_override_new.py`](src/canary/metta_python_override_new.py)**: Modify or extend Python integration. These scripts allow for customization of the Python-Metta interface, potentially overriding default behaviors.

- **[`metta_python_patcher.py`](src/canary/metta_python_patcher.py)**: Patches Python modules at runtime. It enables dynamic modifications to Python code, useful for hot-fixes or adapting external libraries.

- **[`metta_python_proxy.py`](src/canary/metta_python_proxy.py)**: Facilitates communication between Metta and Python. It acts as an intermediary, handling data exchange and function calls between the two environments.

- **[`metta_types.pl`](src/canary/metta_types.pl)**: Defines the MeTTa type system. It ensures type safety, enforces type rules, and assists in type inference during compilation and execution.

- **[`metta_utils.pl`](src/canary/metta_utils.pl)**: Contains utility functions like string manipulation and error handling. These helper functions are used throughout the system to perform common tasks.

- **[`swi_support.pl`](src/canary/swi_support.pl)**: Provides an SWI-Prolog compatibility layer. It ensures that the Metta system can run smoothly on the SWI-Prolog platform, leveraging its features and libraries.

- **[`metta_debug.pl`](src/canary/metta_debug.pl)**: Offers debugging tools. It includes functions and utilities to assist developers in tracing and resolving issues within the Metta code.

- **[`metta_testing.pl`](src/canary/metta_testing.pl)**: Contains test cases and utilities. It is essential for verifying the correctness of the system and ensuring stability across updates.

---

## **Other Directories and Files**

The other directories and files in the project provide additional functionality and support. Each top-level directory is expandable, and the link is provided outside the spoiler.

### **[`src`](src/): Main Source Code of the Project**

<details>
  <summary>Click to expand the <code>src</code> directory contents.</summary>

#### **[`src/ext`](src/ext/): External Modules Interfacing with External Libraries**

These modules provide integration with external libraries and tools, extending the capabilities of the Metta system.

- **[`bhv_binding.py`](src/ext/bhv_binding.py)**: Implements behavior bindings, potentially for integrating AI behavior models.
- **[`dasgate.py`](src/ext/dasgate.py)**: Gateway to the Distributed Annotation System (DAS), used for accessing and integrating biological data.
- **[`kwargsme.py`](src/ext/kwargsme.py)**: Experiments with PyTorch keyword arguments, potentially for machine learning applications.
- **[`metta_repl.py`](src/ext/metta_repl.py)**: Interactive REPL for Metta written in Python, providing an alternative interface.
- **[`neurospace.py`](src/ext/neurospace.py)**: Defines neural spaces for simulations, aiding in neural network modeling.
- **[`numme.py`](src/ext/numme.py)**: Numerical experiments using NumPy, supporting mathematical computations.
- **[`parse_torch_func_signatures.py`](src/ext/parse_torch_func_signatures.py)**: Parses PyTorch function signatures, facilitating integration with PyTorch.
- **[`parsing_exceptions.py`](src/ext/parsing_exceptions.py)**: Handles parsing exceptions, improving error handling during code parsing.
- **[`r.py`](src/ext/r.py)**: Utility script for resolution tasks, possibly related to logic programming.
- **[`resolve.py`](src/ext/resolve.py)**: Implements resolution logic, essential for logical inference mechanisms.
- **[`sql_space.py`](src/ext/sql_space.py)**: Provides SQL space integration, enabling database interactions.
- **[`tm_test.py`](src/ext/tm_test.py)**: Test script for PyTorch models, useful for machine learning development.
- **[`torchme.py`](src/ext/torchme.py)**: Script interfacing with PyTorch, aiding in deep learning tasks.

#### **[`src/main`](src/main/): Contains the Last Known Good Version of the Source Code**

This directory holds a stable version of the source code, ensuring that a working copy is available for reference or rollback.

#### **[`src/metta_jupyter_kernel.py`](src/metta_jupyter_kernel.py)**: Implements a Jupyter Kernel for the Metta Language

Allows Metta code to be executed within Jupyter notebooks, facilitating interactive development and data analysis.

#### **[`src/mettalog`](src/mettalog/): Python Metta Logic Library for Logical Reasoning**

This library provides logical reasoning capabilities within the Metta environment.

- **[`logic.py`](src/mettalog/logic.py)**: Core logic functions that implement fundamental logical operations.
- **[`reasoning.py`](src/mettalog/reasoning.py)**: Reasoning algorithms that enable inference and deduction.
- **[`utils.py`](src/mettalog/utils.py)**: Utility functions supporting the logic library.

</details>

---

### **[`docs`](docs/): Contains Project Documentation, Including User Guides and API References**

<details>
  <summary>Contents</summary>

- **[`user_guide.md`](docs/user_guide.md)**: Comprehensive guide for users, covering installation, usage, and best practices.
- **[`api_reference.md`](docs/api_reference.md)**: Detailed API documentation, outlining functions, classes, and modules.
- **[`developer_guide.md`](docs/developer_guide.md)**: Guidelines for developers contributing to the project, including coding standards and development workflows.

</details>

---

### **[`setup.py`](setup.py): Build Script Specifying How to Package and Install Project Components**

This script ensures that the project components are correctly packaged and installed, managing dependencies and configurations.

---

### **[`notebooks`](notebooks/): Contains Jupyter Notebooks for Experimentation and Data Analysis**

<details>
  <summary>Contents</summary>

- **[`experiment1.ipynb`](notebooks/experiment1.ipynb)**: Analysis of dataset X, showcasing data processing capabilities.
- **[`visualization.ipynb`](notebooks/visualization.ipynb)**: Data visualization examples, illustrating how to create visual representations of data.
- **[`from_das`](notebooks/from_das/)**: Demonstrations of data retrieval from the Distributed Annotation System (DAS).
  - **[`das_example.ipynb`](notebooks/from_das/das_example.ipynb)**: Using DAS data, demonstrating how to access and utilize biological data.
- **[`images`](notebooks/images/)**: Visual assets used in notebooks, such as charts and diagrams.

</details>

---

### **[`scripts`](scripts/): Utility Scripts for Data Processing, Testing, and Environment Setup**

<details>
  <summary>Files</summary>

- **[`Defragmenter.py`](scripts/Defragmenter.py)**: Defragments data files for optimization, improving performance.
- **[`generate_allure_environment.py`](scripts/generate_allure_environment.py)**: Generates configurations for Allure reports, aiding in test reporting.
- **[`generate_allure_executor.py`](scripts/generate_allure_executor.py)**: Creates executor configurations for Allure, facilitating test execution tracking.
- **[`into_junit.py`](scripts/into_junit.py)**: Converts test results into JUnit format, standardizing test reporting.

</details>

---

### **[`library`](library/): Reusable Code Modules and Libraries**

<details>
  <summary>Click to expand the <code>library</code> directory contents.</summary>

#### **[`graphml`](library/graphml/): Scripts Related to the GraphML Format**

- **[`ext_loader_graphml.pl`](library/graphml/ext_loader_graphml.pl)**: Parses GraphML files, enabling the import of graph data.
- **[`tests`](library/graphml/tests/)**: Test cases for the GraphML loader, ensuring correct functionality.

#### **[`genome`](library/genome/): Prolog Scripts for Genomic Data Processing**

Modules focused on processing genomic data, integrating with bioinformatics databases.

- **[`chado_xml_loader.pl`](library/genome/chado_xml_loader.pl)**: Loads genomic data from Chado XML files, used in biological databases.
- **[`das_classic_loader.pl`](library/genome/das_classic_loader.pl)**: Loads data using the DAS classic protocol, facilitating access to genomic annotations.
- **[`ext_loader_csv.pl`](library/genome/ext_loader_csv.pl)**: Loads data from CSV files, a common format for biological data.
- **[`ext_loader_fasta.pl`](library/genome/ext_loader_fasta.pl)**: Loads sequences from FASTA files, essential for genetic sequence data.
- **[`ext_loader_gff.pl`](library/genome/ext_loader_gff.pl)**: Parses GFF files, another format for genomic annotations.
- **[`ext_loader_json.pl`](library/genome/ext_loader_json.pl)**: Processes genomic data in JSON format.
- **[`ext_loader_obo.pl`](library/genome/ext_loader_obo.pl)**: Handles OBO files, used for ontologies in biology.
- **[`ext_loader_tsv.pl`](library/genome/ext_loader_tsv.pl)**: Loads data from TSV files.
- **[`flybase_convert.pl`](library/genome/flybase_convert.pl)**: Converts FlyBase data, a database of Drosophila genetics.
- **[`flybase_induced_types.pl`](library/genome/flybase_induced_types.pl)**: Generates induced types from FlyBase data, aiding in data classification.
- **[`flybase_learn.pl`](library/genome/flybase_learn.pl)**: Implements learning algorithms using FlyBase data.
- **[`flybase_loader.pl`](library/genome/flybase_loader.pl)**: Loads FlyBase data into the system.
- **[`flybase_main.pl`](library/genome/flybase_main.pl)**: Main entry point for processing FlyBase data.
- **[`flybase_scheme.pl`](library/genome/flybase_scheme.pl)**: Defines data structures for FlyBase data.

</details>

---

### **[`tests`](tests/): Various Test Suites to Ensure Correctness and Stability**

<details>
  <summary>Test Suites</summary>

- **[`baseline_compat`](tests/baseline_compat/)**: Tests for baseline compatibility, ensuring fundamental functionalities work as expected.
- **[`compiler_baseline`](tests/compiler_baseline/)**: Tests for compiler baseline functionality.
- **[`direct_comp`](tests/direct_comp/)**: Tests for direct compilation processes without intermediate steps.
- **[`extended_compat`](tests/extended_compat/)**: Tests for compatibility with extended features and modules.
- **[`features`](tests/features/)**: Tests focused on specific features of the Metta language and system.
- **[`flybase`](tests/flybase/)**: Tests related to the processing of FlyBase data.
- **[`more-anti-regression`](tests/more-anti-regression/)**: Additional regression tests to catch unintended changes.
- **[`nars_interp`](tests/nars_interp/)**: Tests for the NARS (Non-Axiomatic Reasoning System) interpreter integration.
- **[`nars_w_comp`](tests/nars_w_comp/)**: Tests for NARS with compiler integrations, ensuring reasoning capabilities.
- **[`performance`](tests/performance/)**: Performance measurement tests to benchmark system efficiency.
- **[`python_compat`](tests/python_compat/)**: Tests for Python compatibility, verifying the integration between Metta and Python.
- **[`timing`](tests/timing/)**: Scripts and tests focused on measuring execution times and performance metrics.

</details>

---

## **Conclusion**

This detailed overview provides an in-depth look into the architecture and workflow of the Metta language processing system. Starting from the REPL interface, which allows users to interact with the interpreter and load files, the system efficiently manages code addition, parsing, forward chaining for logical inference, compilation, and execution. The inclusion of utilities and support modules enhances the system's capabilities, offering integration with external languages like Python and providing tools for debugging and testing.

Understanding each component's role and how they interact enhances appreciation of the system's workflow and capabilities. This comprehensive guide serves as a valuable resource for both users and developers navigating and utilizing the Metta language processing system.

For further clarification, refer to the [`docs`](docs/) directory or contact the development team.

