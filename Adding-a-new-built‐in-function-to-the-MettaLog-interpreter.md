These are instructions for how to add a new built-in function to the MettaLog interpreter. The process includes updating several files within the codebase to ensure the function is properly defined, implemented, and documented.

# **Tasks**


1. **Define the Function in `stdlib_mettalog.metta`:**
   - Add the function definition to `stdlib_mettalog.metta` so that MettaLog recognizes it as a built-in function.
   - Example:
```metta
;; Public MeTTa
(@doc stringToChars
  (@desc "Converts a String to an Expression of Chars")
  (@params (
    (@param "String to be expanded")))
  (@return "Expression with a list of Chars"))
(: stringToChars (-> String Expresson))
;; Implemented from Interpreters
```

2. **Implement the Function in `metta_eval.pl`:**
   - Add the implementation of the function to the `eval_20` predicate in `metta_eval.pl`.
   - Use the existing implementations, like `'stringToChars'` and `'charsToString'`, as a reference.
   - Example:
     ```prolog
     eval_20(Eq, RetType, Depth, Self, ['yourFunctionName', Arg1], Result) :- 
         !, eval_args(Eq, RetType, Depth, Self, Arg1, EvaluatedArg),
          /* Your implementation logic here */,
         Result = /* Your result here */.
     ```

3. **Update the Help Documentation in `metta_ontology.pfc.pl`:**
   - Add the function to the help documentation in `metta_ontology.pfc.pl`.
   - Example:
     ```prolog
     properties('&corelib', 'yourFunctionName', [category, qhelp("Description of your function."), your_function_name]).
     ```


4. **Add Test Cases:**
   - Add relevant test cases to ensure the function behaves as expected.
   - Example test:
     ```prolog
     !(assertEqualToResults (yourFunctionName (inputValues)) (expectedOutput)).
     ```

### Acceptance Criteria

- The new function is defined in `metta_interp.pl`, implemented in `metta_eval.pl`, documented in `metta_ontology.pfc.pl`, and tested.
- All tests pass successfully, demonstrating that the function behaves as expected.

### Reference Documentation

- [MettaLog Function Evaluation Documentation](https://github.com/trueagi-io/metta-wam/blob/e09480810b412bf995f55329260feb7805eec9aa/src/canary/metta_eval.pl#L1807-L1814) 
