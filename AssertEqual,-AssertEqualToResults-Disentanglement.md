These two statements, assertEqual and assertEqualToResult appear superficially simple. In both, the first expression is evaluated and the result compared to the second expression. However, crucial nuances exist as described below.


***
```
;; Public MeTTa
(@doc assertEqual
  (@desc "Compares (sets of) results of evaluation of two expressions")
  (@params (
    (@param "First expression")
    (@param "Second expression")))
  (@return "Unit atom if both expression after evaluation is equal, error - otherwise"))
(: assertEqual (-> Atom Atom Atom))
;; Implemented from Interpreters
```

***
```
;; Public MeTTa
(@doc assertEqualToResult
  (@desc "Same as assertEqual but it doesn't evaluate second argument. Second argument is considered as a set of values of the first argument's evaluation")
  (@params (
    (@param "First expression (it will be evaluated)")
    (@param "Second expression (it won't be evaluated)")))
  (@return "Unit atom if both expression after evaluation is equal, error - otherwise"))
(: assertEqualToResult (-> Atom Atom Atom))
;; Implemented from Interpreters
```


In the assertEqual, **both** expressions are evaluated.


In assertEqualToResult, the second expression is **not** evaluated. 

assertEqualToResult uses == which is a hard equal while assertEqual uses  =@= which is the alpha equivalent.

The alpha equivalent =@=  means "if you rename the variables to their subjective meaning that the structures would be the same."
while the ==  must pass pointer equality.

```
(= (loves $x $y) (likes $x $y))
(= (loves $a $b) (likes $a $b))

Above are   =@= alpha equivalent Edited

(= (loves $x $y) (likes $x $y))

(= (loves $x $y) (likes $x $y))

Above are == variable pointer equivalence Edited

NOTE: https://github.com/trueagi-io/hyperon-experimental/issues/744

(= (loves $x $y) (likes $x $y))
(= (loves $a $b) (likes $a $b))
are   =@= alpha equivalent Edited
(= (loves $x $y) (likes $x $y))
(= (loves $x $y) (likes $x $y))
are == variable pointer equivalence Edited
(let $c1 (-> (loves $x $y) (likes $x $y))
(let $c2 (-> (loves $x $y) (likes $x $y))
   $c1 $c2 ..))
are not same_term
(let $c1 (-> (loves $x $y) (likes $x $y))
(let $c2 $c1 ..)
 $c1 $c2 are same_term Edited
```
In the AssertEqual* commands with the ToResults version the second expression is not evaluated. I BELIEVE BOTH VERSIONS ARE SUBJECT TO NONDETERMINISM AND MULTIPLE OUTPUTS. Ben G apparently does not understand either. Monday’s long synch and last Friday’s coders (Sept 6th) meeting both had discussions of.  

“Both do backchaining” ??

