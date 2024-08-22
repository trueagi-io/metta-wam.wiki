# Function coverage across source files.

The can be found at: https://docs.google.com/spreadsheets/d/1-ICkIlV1cCCDe8RVu1Y6is3q72wAu2g51aiCaNjS8d8/edit?gid=0#gid=0

The purpose of this spreadsheet is to see what functions are listed where across the metta-wam and hyperion-experimental repositories, so that we can best work out how to complete the coverage.

NOTE: Some functions have been included that are commented out in the code and possibly shouldn't be there. Better to have some things to remove than to overlook something that needs to be added later.

## Columns:

* **name** - the predicate name in metta_eval.pl file (or other files if they don't exist there). The rows starting with `%%%%%` are not predicates, but included to try and keep some structure.

* **arity** Arity of the predicate. 