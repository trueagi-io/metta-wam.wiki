;; MeTTa code generated from dsl.py

;; def identity(x: Any) -> Any:
;;     """ identity function """
;;     return x
;; ```
;; (= (identity $x $output)
;;    (match-and &self
;;      "identity function"
;;      (var $output $x)))
;; ```
```metta
(= (identity $x $output)
   (match-and &self
     "identity function"
     (var $output $x)))
```

;; def add(a: Numerical, b: Numerical) -> Numerical:
;;     """ addition """
;;     if isinstance(a, int) and isinstance(b, int):
;;         return a + b
;;     elif isinstance(a, tuple) and isinstance(b, tuple):
;;         return (a[0] + b[0], a[1] + b[1])
;;     elif isinstance(a, int) and isinstance(b, tuple):
;;         return (a + b[0], a + b[1])
;;     return (a[0] + b, a[1] + b)
;; ```
;; (= (add $a $b $output)
;;    (match-and &self
;;      "addition"
;;      (is-int $a)
;;      (is-int $b)
;;      (+ $a $b $output)))
;; 
;; (= (add $a $b $output)
;;    (match-and &self
;;      "addition"
;;      (is-tuple $a)
;;      (is-tuple $b)
;;      (tuple-index $a 0 $a0)
;;      (tuple-index $a 1 $a1)
;;      (tuple-index $b 0 $b0)
;;      (tuple-index $b 1 $b1)
;;      (+ $a0 $b0 $out0)
;;      (+ $a1 $b1 $out1)
;;      (make-tuple ($out0 $out1) $output)))    
;; 
;; (= (add $a $b $output)
;;    (match-and &self
;;      "addition"
;;      (is-int $a)
;;      (is-tuple $b)
;;      (tuple-index $b 0 $b0)
;;      (tuple-index $b 1 $b1)
;;      (+ $a $b0 $out0)
;;      (+ $a $b1 $out1)
;;      (make-tuple ($out0 $out1) $output)))    
;; 
;; (= (add $a $b $output)
;;    (match-and &self
;;      "addition"
;;      (is-tuple $a)
;;      (is-int $b)
;;      (tuple-index $a 0 $a0)
;;      (tuple-index $a 1 $a1)
;;      (+ $a0 $b $out0)
;;      (+ $a1 $b $out1)
;;      (make-tuple ($out0 $out1) $output)))    
;; 
;; ;; Fall through case
;; (= (add $a $b $output) 
;;     (match-and &self
;;       "addition"
;;       (not (is-int $a))
;;       (not (is-tuple $a))
;;       (not (is-int $b))
;;       (not (is-tuple $b))
;;       (tuple-index $a 0 $a0)
;;       (tuple-index $a 1 $a1)
;;       (+ $a0 $b $out0)
;;       (+ $a1 $b $out1)
;;       (make-tuple ($out0 $out1) $output)))    
;; ```
```metta
(= (add $a $b $output)
   (match-and &self
     "addition"
     (is-int $a)
     (is-int $b)
     (+ $a $b $output)))

(= (add $a $b $output)
   (match-and &self
     "addition"
     (is-tuple $a)
     (is-tuple $b)
     (tuple-index $a 0 $a0)
     (tuple-index $a 1 $a1)
     (tuple-index $b 0 $b0)
     (tuple-index $b 1 $b1)
     (+ $a0 $b0 $out0)
     (+ $a1 $b1 $out1)
     (make-tuple ($out0 $out1) $output)))    

(= (add $a $b $output)
   (match-and &self
     "addition"
     (is-int $a)
     (is-tuple $b)
     (tuple-index $b 0 $b0)
     (tuple-index $b 1 $b1)
     (+ $a $b0 $out0)
     (+ $a $b1 $out1)
     (make-tuple ($out0 $out1) $output)))    

(= (add $a $b $output)
   (match-and &self
     "addition"
     (is-tuple $a)
     (is-int $b)
     (tuple-index $a 0 $a0)
     (tuple-index $a 1 $a1)
     (+ $a0 $b $out0)
     (+ $a1 $b $out1)
     (make-tuple ($out0 $out1) $output)))    

;; Fall through case
(= (add $a $b $output) 
    (match-and &self
      "addition"
      (not (is-int $a))
      (not (is-tuple $a))
      (not (is-int $b))
      (not (is-tuple $b))
      (tuple-index $a 0 $a0)
      (tuple-index $a 1 $a1)
      (+ $a0 $b $out0)
      (+ $a1 $b $out1)
      (make-tuple ($out0 $out1) $output)))    
```

;; def subtract(a: Numerical, b: Numerical) -> Numerical:
;;     """ subtraction """
;;     if isinstance(a, int) and isinstance(b, int):
;;         return a - b
;;     elif isinstance(a, tuple) and isinstance(b, tuple):
;;         return (a[0] - b[0], a[1] - b[1])
;;     elif isinstance(a, int) and isinstance(b, tuple):
;;         return (a - b[0], a - b[1])
;;     return (a[0] - b, a[1] - b)
;; ```
;; (= (subtract $a $b $output)
;;    (match-and &self
;;      "subtraction"
;;      (is-int $a)
;;      (is-int $b)
;;      (- $a $b $output)))
;; 
;; (= (subtract $a $b $output)
;;    (match-and &self
;;      "subtraction"
;;      (is-tuple $a)
;;      (is-tuple $b)
;;      (tuple-index $a 0 $a0)
;;      (tuple-index $a 1 $a1)
;;      (tuple-index $b 0 $b0)
;;      (tuple-index $b 1 $b1)
;;      (- $a0 $b0 $out0)
;;      (- $a1 $b1 $out1)
;;      (make-tuple ($out0 $out1) $output)))
;; 
;; (= (subtract $a $b $output)
;;    (match-and &self
;;      "subtraction"
;;      (is-int $a)
;;      (is-tuple $b)
;;      (tuple-index $b 0 $b0)
;;      (tuple-index $b 1 $b1)
;;      (- $a $b0 $out0)
;;      (- $a $b1 $out1)
;;      (make-tuple ($out0 $out1) $output)))
;; 
;; (= (subtract $a $b $output)
;;    (match-and &self
;;      "subtraction"
;;      (is-tuple $a)
;;      (is-int $b)
;;      (tuple-index $a 0 $a0)
;;      (tuple-index $a 1 $a1)
;;      (- $a0 $b $out0)
;;      (- $a1 $b $out1)
;;      (make-tuple ($out0 $out1) $output)))
;; 
;; ;; Fall through case
;; (= (subtract $a $b $output) 
;;     (match-and &self
;;       "subtraction"
;;       (not (is-int $a))
;;       (not (is-tuple $a))
;;       (not (is-int $b))
;;       (not (is-tuple $b))
;;       (tuple-index $a 0 $a0)
;;       (tuple-index $a 1 $a1)
;;       (- $a0 $b $out0)
;;       (- $a1 $b $out1)
;;       (make-tuple ($out0 $out1) $output)))
;; ```
```metta
(= (subtract $a $b $output)
   (match-and &self
     "subtraction"
     (is-int $a)
     (is-int $b)
     (- $a $b $output)))

(= (subtract $a $b $output)
   (match-and &self
     "subtraction"
     (is-tuple $a)
     (is-tuple $b)
     (tuple-index $a 0 $a0)
     (tuple-index $a 1 $a1)
     (tuple-index $b 0 $b0)
     (tuple-index $b 1 $b1)
     (- $a0 $b0 $out0)
     (- $a1 $b1 $out1)
     (make-tuple ($out0 $out1) $output)))

(= (subtract $a $b $output)
   (match-and &self
     "subtraction"
     (is-int $a)
     (is-tuple $b)
     (tuple-index $b 0 $b0)
     (tuple-index $b 1 $b1)
     (- $a $b0 $out0)
     (- $a $b1 $out1)
     (make-tuple ($out0 $out1) $output)))

(= (subtract $a $b $output)
   (match-and &self
     "subtraction"
     (is-tuple $a)
     (is-int $b)
     (tuple-index $a 0 $a0)
     (tuple-index $a 1 $a1)
     (- $a0 $b $out0)
     (- $a1 $b $out1)
     (make-tuple ($out0 $out1) $output)))

;; Fall through case
(= (subtract $a $b $output) 
    (match-and &self
      "subtraction"
      (not (is-int $a))
      (not (is-tuple $a))
      (not (is-int $b))
      (not (is-tuple $b))
      (tuple-index $a 0 $a0)
      (tuple-index $a 1 $a1)
      (- $a0 $b $out0)
      (- $a1 $b $out1)
      (make-tuple ($out0 $out1) $output)))
```

;; def multiply(a: Numerical, b: Numerical) -> Numerical:
;;     """ multiplication """
;;     if isinstance(a, int) and isinstance(b, int):
;;         return a * b
;;     elif isinstance(a, tuple) and isinstance(b, tuple):
;;         return (a[0] * b[0], a[1] * b[1])
;;     elif isinstance(a, int) and isinstance(b, tuple):
;;         return (a * b[0], a * b[1])
;;     return (a[0] * b, a[1] * b)
;; ```
;; (= (multiply $a $b $output)
;;    (match-and &self
;;      "multiplication"
;;      (is-int $a)
;;      (is-int $b)
;;      (* $a $b $output)))
;; 
;; (= (multiply $a $b $output)
;;    (match-and &self
;;      "multiplication"
;;      (is-tuple $a)
;;      (is-tuple $b)
;;      (tuple-index $a 0 $a0)
;;      (tuple-index $a 1 $a1)
;;      (tuple-index $b 0 $b0)
;;      (tuple-index $b 1 $b1)
;;      (* $a0 $b0 $out0)
;;      (* $a1 $b1 $out1)
;;      (make-tuple ($out0 $out1) $output)))    
;; 
;; (= (multiply $a $b $output)
;;    (match-and &self
;;      "multiplication"
;;      (is-int $a)
;;      (is-tuple $b)
;;      (tuple-index $b 0 $b0)
;;      (tuple-index $b 1 $b1)
;;      (* $a $b0 $out0)
;;      (* $a $b1 $out1)
;;      (make-tuple ($out0 $out1) $output)))    
;; 
;; (= (multiply $a $b $output)
;;    (match-and &self
;;      "multiplication"
;;      (is-tuple $a)
;;      (is-int $b)
;;      (tuple-index $a 0 $a0)
;;      (tuple-index $a 1 $a1)
;;      (* $a0 $b $out0)
;;      (* $a1 $b $out1)
;;      (make-tuple ($out0 $out1) $output)))    
;; 
;; ;; Fall through case
;; (= (multiply $a $b $output) 
;;     (match-and &self
;;       "multiplication"
;;       (not (is-int $a))
;;       (not (is-tuple $a))
;;       (not (is-int $b))
;;       (not (is-tuple $b))
;;       (tuple-index $a 0 $a0)
;;       (tuple-index $a 1 $a1)
;;       (* $a0 $b $out0)
;;       (* $a1 $b $out1)
;;       (make-tuple ($out0 $out1) $output)))    
;; ```
```metta
(= (multiply $a $b $output)
   (match-and &self
     "multiplication"
     (is-int $a)
     (is-int $b)
     (* $a $b $output)))

(= (multiply $a $b $output)
   (match-and &self
     "multiplication"
     (is-tuple $a)
     (is-tuple $b)
     (tuple-index $a 0 $a0)
     (tuple-index $a 1 $a1)
     (tuple-index $b 0 $b0)
     (tuple-index $b 1 $b1)
     (* $a0 $b0 $out0)
     (* $a1 $b1 $out1)
     (make-tuple ($out0 $out1) $output)))

(= (multiply $a $b $output)
   (match-and &self
     "multiplication"
     (is-int $a)
     (is-tuple $b)
     (tuple-index $b 0 $b0)
     (tuple-index $b 1 $b1)
     (* $a $b0 $out0)
     (* $a $b1 $out1)
     (make-tuple ($out0 $out1) $output)))

(= (multiply $a $b $output)
   (match-and &self
     "multiplication"
     (is-tuple $a)
     (is-int $b)
     (tuple-index $a 0 $a0)
     (tuple-index $a 1 $a1)
     (* $a0 $b $out0)
     (* $a1 $b $out1)
     (make-tuple ($out0 $out1) $output)))

;; Fall through case
(= (multiply $a $b $output) 
    (match-and &self
      "multiplication"
      (not (is-int $a))
      (not (is-tuple $a))
      (not (is-int $b))
      (not (is-tuple $b))
      (tuple-index $a 0 $a0)
      (tuple-index $a 1 $a1)
      (* $a0 $b $out0)
      (* $a1 $b $out1)
      (make-tuple ($out0 $out1) $output)))
```

;; def divide(a: Numerical, b: Numerical) -> Numerical:
;;     """ floor division """
;;     if isinstance(a, int) and isinstance(b, int):
;;         return a // b
;;     elif isinstance(a, tuple) and isinstance(b, tuple):
;;         return (a[0] // b[0], a[1] // b[1])
;;     elif isinstance(a, int) and isinstance(b, tuple):
;;         return (a // b[0], a // b[1])
;;     return (a[0] // b, a[1] // b)
;; ```metta
;; (= (divide $a $b $output)
;;    (match-and &self
;;      "floor division"
;;      (is-int $a)
;;      (is-int $b)
;;      (floor-div $a $b $output)))
;; 
;; (= (divide $a $b $output)
;;    (match-and &self
;;      "floor division"
;;      (is-tuple $a)
;;      (is-tuple $b)
;;      (tuple-index $a 0 $a0)
;;      (tuple-index $a 1 $a1)
;;      (tuple-index $b 0 $b0)
;;      (tuple-index $b 1 $b1)
;;      (floor-div $a0 $b0 $out0)
;;      (floor-div $a1 $b1 $out1)
;;      (make-tuple ($out0 $out1) $output)))
;; 
;; (= (divide $a $b $output)
;;    (match-and &self
;;      "floor division"
;;      (is-int $a)
;;      (is-tuple $b)
;;      (tuple-index $b 0 $b0)
;;      (tuple-index $b 1 $b1)
;;      (floor-div $a $b0 $out0)
;;      (floor-div $a $b1 $out1)
;;      (make-tuple ($out0 $out1) $output)))
;; 
;; (= (divide $a $b $output)
;;    (match-and &self
;;      "floor division"
;;      (is-tuple $a)
;;      (is-int $b)
;;      (tuple-index $a 0 $a0)
;;      (tuple-index $a 1 $a1)
;;      (floor-div $a0 $b $out0)
;;      (floor-div $a1 $b $out1)
;;      (make-tuple ($out0 $out1) $output)))
;; ```
```metta
(= (divide $a $b $output)
   (match-and &self
     "floor division"
     (is-int $a)
     (is-int $b)
     (floor-div $a $b $output)))

(= (divide $a $b $output)
   (match-and &self
     "floor division"
     (is-tuple $a)
     (is-tuple $b)
     (tuple-index $a 0 $a0)
     (tuple-index $a 1 $a1)
     (tuple-index $b 0 $b0)
     (tuple-index $b 1 $b1)
     (floor-div $a0 $b0 $out0)
     (floor-div $a1 $b1 $out1)
     (make-tuple ($out0 $out1) $output)))

(= (divide $a $b $output)
   (match-and &self
     "floor division"
     (is-int $a)
     (is-tuple $b)
     (tuple-index $b 0 $b0)
     (tuple-index $b 1 $b1)
     (floor-div $a $b0 $out0)
     (floor-div $a $b1 $out1)
     (make-tuple ($out0 $out1) $output)))

(= (divide $a $b $output)
   (match-and &self
     "floor division"
     (is-tuple $a)
     (is-int $b)
     (tuple-index $a 0 $a0)
     (tuple-index $a 1 $a1)
     (floor-div $a0 $b $out0)
     (floor-div $a1 $b $out1)
     (make-tuple ($out0 $out1) $output)))
```

;; def invert(n: Numerical) -> Numerical:
;;     """ inversion with respect to addition """
;;     return -n if isinstance(n, int) else (-n[0], -n[1])
;; ```
;; (= (invert $n $output)
;;    (match-and &self
;;      "inversion with respect to addition"
;;      (is-int $n)
;;      (- 0 $n $output)))
;; 
;; (= (invert $n $output)
;;    (match-and &self
;;      "inversion with respect to addition"
;;      (is-tuple $n)
;;      (tuple-index $n 0 $n0)
;;      (tuple-index $n 1 $n1)
;;      (- 0 $n0 $out0)
;;      (- 0 $n1 $out1)
;;      (make-tuple ($out0 $out1) $output)))
;; ```
```
(= (invert $n $output)
   (match-and &self
     "inversion with respect to addition"
     (is-int $n)
     (- 0 $n $output)))

(= (invert $n $output)
   (match-and &self
     "inversion with respect to addition"
     (is-tuple $n)
     (tuple-index $n 0 $n0)
     (tuple-index $n 1 $n1)
     (- 0 $n0 $out0)
     (- 0 $n1 $out1)
     (make-tuple (tuple $out0 $out1) $output)))
```

;; def even(n: Integer) -> Boolean:
;;     """ evenness """
;;     return n % 2 == 0
;; ```
;; (= (even $n $output)
;;    (match-and &self
;;      "evenness"
;;      (% $n 2 $remainder)
;;      (== $remainder 0 $output)))
;; ```
```metta
(= (even $n $output)
   (match-and &self
     "evenness"
     (% $n 2 $remainder)
     (== $remainder 0 $output)))
```

;; def double(n: Numerical) -> Numerical:
;;     """ scaling by two """
;;     return n * 2 if isinstance(n, int) else (n[0] * 2, n[1] * 2)
;; ```
;; (= (double $n $output)
;;    (match-and &self
;;      "scaling by two"
;;      (is-int $n)
;;      (* $n 2 $output)))
;; 
;; (= (double $n $output)
;;    (match-and &self
;;      "scaling by two"
;;      (is-tuple $n)
;;      (tuple-index $n 0 $n0)
;;      (tuple-index $n 1 $n1)
;;      (* $n0 2 $out0)
;;      (* $n1 2 $out1)
;;      (make-tuple ($out0 $out1) $output)))
;; ```
```metta
(= (double $n $output)
   (match-and &self
     "scaling by two"
     (is-int $n)
     (* $n 2 $output)))

(= (double $n $output)
   (match-and &self
     "scaling by two"
     (is-tuple $n)
     (tuple-index $n 0 $n0)
     (tuple-index $n 1 $n1)
     (* $n0 2 $out0)
     (* $n1 2 $out1)
     (make-tuple ($out0 $out1) $output)))
```

;; def halve(n: Numerical) -> Numerical:
;;     """ scaling by one half """
;;     return n // 2 if isinstance(n, int) else (n[0] // 2, n[1] // 2)
;; ``` 
;; (= (halve $n $output)
;;    (match-and &self
;;      "scaling by one half"
;;      (is-int $n)
;;      (// $n 2 $output)))
;; 
;; (= (halve $n $output)
;;    (match-and &self
;;      "scaling by one half"
;;      (is-tuple $n)
;;      (tuple-index $n 0 $n0)
;;      (tuple-index $n 1 $n1)
;;      (// $n0 2 $out0)
;;      (// $n1 2 $out1)
;;      (make-tuple ($out0 $out1) $output)))
;; ```
```
(= (halve $n $output)
   (match-and &self
     "scaling by one half"
     (is-int $n)
     (// $n 2 $output)))

(= (halve $n $output)
   (match-and &self
     "scaling by one half"
     (is-tuple $n)
     (tuple-index $n 0 $n0)
     (tuple-index $n 1 $n1)
     (// $n0 2 $out0)
     (// $n1 2 $out1)
     (make-tuple ($out0 $out1) $output)))
```

;; def flip(b: Boolean) -> Boolean:
;;     """ logical not """
;;     return not b
;; ```
;; (= (flip $b $output)
;;    (match-and &self
;;      "logical not"
;;      (not $b $output)))
;; ```
```metta
(= (flip $b $output)
   (match-and &self
     "logical not"
     (not $b $not-b) ;; Extracted not into a separate statement
     (= $not-b $output))) ;; Use the extracted variable
```

;; def equality(a: Any, b: Any) -> Boolean:
;;     """ equality """
;;     return a == b
;; ```
;; (= (equality $a $b $output)
;;    (match-and &self
;;      "equality"
;;      (== $a $b $output)))
;; ```
```metta
(= (equality $a $b $output)
   (match-and &self
     "equality"
     (== $a $b $eq-result)
     (assign $eq-result $output)))
```

;; def contained(value: Any, container: Container) -> Boolean:
;;     """ element of """
;;     return value in container
;; ```
;; (= (contained $value $container $output)
;;    (match-and &self
;;      "element of"
;;      (length $container $len)
;;      (match-all &self
;;        "iterate over container"
;;        (range 0 $len 1 $i)
;;        (tuple-index $container $i $element)
;;        (== $element $value $found))
;;      (if $found
;;        (var $output true)
;;        (var $output false))))
;; ```
```metta
(= (contained $value $container $output)
   (match-and &self
     "element of"
     (length $container $len)
     (match-all &self
       "iterate over container"
       (range 0 $len 1 $i)
       (tuple-index $container $i $element)
       (== $element $value $found))
     (if $found
       (var $output true)
       (var $output false))))
```

;; def combine(a: Container, b: Container) -> Container:
;;     """ union """
;;     return type(a)((*a, *b))
;; ```metta
;; (= (combine $a $b $output)
;;    (match-and &self
;;      "union"
;;      (type $a $container-type)
;;      (length $a $len-a)
;;      (length $b $len-b)
;;      (match-all &self
;;        "iterate over elements in a"
;;        (range 0 $len-a 1 $i)
;;        (tuple-index $a $i $e-a)
;;        (collect $e-a $elements))
;;      (match-all &self
;;        "iterate over elements in b"
;;        (range 0 $len-b 1 $j)
;;        (tuple-index $b $j $e-b)
;;        (collect $e-b $elements))
;;      (make-tuple $elements $combined-elements)
;;      (cast $combined-elements $container-type $output)))
;; ```
```metta
(= (combine $a $b $output)
   (match-and &self
     "union"
     (type $a $container-type)
     (length $a $len-a)
     (length $b $len-b)
     (match-all &self
       "iterate over elements in a"
       (range 0 $len-a 1 $i)
       (tuple-index $a $i $e-a)
       (collect $e-a $elements))
     (match-all &self
       "iterate over elements in b"
       (range 0 $len-b 1 $j)
       (tuple-index $b $j $e-b)
       (collect $e-b $elements))
     (make-tuple $elements $combined-elements)
     (cast $combined-elements $container-type $output)))
```

;; def intersection(a: FrozenSet, b: FrozenSet) -> FrozenSet:
;;     """ returns the intersection of two containers """
;;     return a & b
;; ```metta
;; (= (intersection $a $b $output)
;;    (match-and &self
;;      "returns the intersection of two containers"
;;      (make-frozenset $a $set-a)
;;      (make-frozenset $b $set-b)
;;      (intersection $set-a $set-b $result)
;;      (var $output $result)))
;; ```
```metta
(= (intersection $a $b $output)
   (match-and &self
     "returns the intersection of two containers"
     (make-frozenset $a $set-a)
     (make-frozenset $b $set-b)
     (intersection $set-a $set-b $result)
     (var $output $result)))
```

;; def difference(a: FrozenSet, b: FrozenSet) -> FrozenSet:
;;     """ set difference """
;;     return a - b
;; ```metta
;; (= (difference $a $b $output)
;;    (match-and &self
;;      "set difference"
;;      (make-frozenset $a $set-a)
;;      (make-frozenset $b $set-b)
;;      (set-difference $set-a $set-b $output)))
;; ```
```metta
(= (difference $a $b $output)
   (match-and &self
     "set difference"
     (make-frozenset $a $set-a)
     (make-frozenset $b $set-b)
     (set-difference $set-a $set-b $output)))
```

;; def dedupe(tup: Tuple) -> Tuple:
;;     """ remove duplicates """
;;     return tuple((e for i, e in enumerate(tup) if tup.index(e) == i))
;; ```  
;; (= (dedupe $tup $output)
;;    (match-and &self
;;      "remove duplicates"
;;      (length $tup $len)
;;      (match-all &self
;;        "iterate over elements with index"
;;        (range 0 $len 1 $i)
;;        (tuple-index $tup $i $e)
;;        (index-of $tup $e $first-index)
;;        (== $i $first-index)
;;        (collect $e $unique-elements))
;;      (make-tuple $unique-elements $output)))
;; ```
```
(= (dedupe $tup $output)
   (match-and &self
     "remove duplicates"
     (length $tup $len)
     (match-all &self
       "iterate over elements with index"
       (range 0 $len 1 $i)
       (tuple-index $tup $i $e)
       (index-of $tup $e $first-index)
       (== $i $first-index)
       (collect $e $unique-elements))
     (make-tuple $unique-elements $output)))
```

;; def order(container: Container, compfunc: Callable) -> Tuple:
;;     """ order container by custom key """
;;     return tuple(sorted(container, key=compfunc))
;; ```
;; (= (order $container $compfunc $output)
;;    (match-and &self
;;      "order container by custom key"
;;      (sorted $container $compfunc $sorted-container)
;;      (make-tuple $sorted-container $output)))
;; ```
```metta
(= (order $container $compfunc $output)
   (match-and &self
     "order container by custom key"
     (sorted $container $compfunc $sorted-container)
     (make-tuple $sorted-container $output)))
```

;; def repeat(item: Any, num: Integer) -> Tuple:
;;     """ repetition of item within vector """
;;     return tuple((item for i in range(num)))
;; ```metta
;; (= (repeat $item $num $output)
;;    (match-and &self
;;      "repetition of item within vector"
;;      (- $num 1 $num-1)
;;      (match-all &self
;;        "iterate over indices"
;;        (range 0 $num-1 1 $i)
;;        (collect $item $items))
;;      (make-tuple $items $output)))
;; ```
```metta
(= (repeat $item $num $output)
   (match-and &self
     "repetition of item within vector"
     (- $num 1 $num-1)
     (match-all &self
       "iterate over indices"
       (range 0 $num-1 1 $i)
       (collect $item $items))
     (make-tuple $items $output)))
```

;; def greater(a: Integer, b: Integer) -> Boolean:
;;     """ greater """
;;     return a > b
;; ```
;; (= (greater $a $b $output)
;;    (match-and &self
;;      "greater"
;;      (> $a $b $output)))
;; ```
```metta
(= (greater $a $b $output)
   (match-and &self
     "greater"
     (> $a $b $result)
     (= $result $output)))
```

;; def size(container: Container) -> Integer:
;;     """ cardinality """
;;     return len(container)
;; ```
;; (= (size $container $output)
;;    (match-and &self
;;      "cardinality"
;;      (length $container $output)))
;; ```
```metta
(= (size $container $output)
   (match-and &self
     "cardinality"
     (length $container $len)
     (= $len $output)))
```

;; def merge(containers: ContainerContainer) -> Container:
;;     """ merging """
;;     return type(containers)((e for c in containers for e in c))
;; ```metta
;; (= (merge $containers $result)
;;    (match-and &self
;;      "merging"
;;      (type $containers $container-type)
;;      (length $containers $len)
;;      (match-all &self
;;        "iterate over containers"
;;        (range 0 $len 1 $i)
;;        (tuple-index $containers $i $c)
;;        (length $c $len-c)
;;        (match-all &self
;;          "iterate over elements in container"
;;          (range 0 $len-c 1 $j)
;;          (tuple-index $c $j $e)
;;          (collect $e $elements)))
;;      (make-tuple $elements $output)
;;      (cast $output $container-type $result)))
;; ```
```metta
(= (merge $containers $result)
   (match-and &self
     "merging"
     (type $containers $container-type)
     (length $containers $len)
     (match-all &self
       "iterate over containers"
       (range 0 $len 1 $i)
       (tuple-index $containers $i $c)
       (length $c $len-c)
       (match-all &self
         "iterate over elements in container"
         (range 0 $len-c 1 $j)
         (tuple-index $c $j $e)
         (collect $e $elements)))
     (make-tuple $elements $output)
     (cast $output $container-type $result)))
```

;; def maximum(container: IntegerSet) -> Integer:
;;     """ maximum """
;;     return max(container, default=0)
;; ``` 
;; (= (maximum $container $output)
;;    (match-and &self
;;      "maximum"
;;      (is-empty $container)
;;      (var $output 0)))
;; 
;; (= (maximum $container $output)
;;    (match-and &self
;;      "maximum"
;;      (not (is-empty $container))
;;      (length $container $len)
;;      (tuple-index $container 0 $max)
;;      (match-all &self
;;        "find maximum"
;;        (range 1 $len 1 $i)
;;        (tuple-index $container $i $val)
;;        (greater-than $val $max $is-greater)
;;        (if $is-greater
;;            (var $max $val)
;;            (var $max $max)))
;;      (var $output $max)))
;; ```
``` 
(= (maximum $container $output)
   (match-and &self
     "maximum"
     (is-empty $container)
     (var $output 0)))

(= (maximum $container $output)
   (match-and &self
     "maximum"
     (not (is-empty $container))
     (length $container $len)
     (tuple-index $container 0 $max)
     (match-all &self
       "find maximum"
       (range 1 $len 1 $i)
       (tuple-index $container $i $val)
       (greater-than $val $max $is-greater)
       (if $is-greater
           (var $max $val)
           (var $max $max)))
     (var $output $max)))
```

;; def minimum(container: IntegerSet) -> Integer:
;;     """ minimum """
;;     return min(container, default=0)
;; ```
;; (= (minimum $container $output)
;;    (match-and &self
;;      "minimum"
;;      (length $container $len)
;;      (== $len 0)
;;      (var $output 0)))
;; 
;; (= (minimum $container $output)
;;    (match-and &self
;;      "minimum"
;;      (length $container $len)
;;      (not (== $len 0))
;;      (tuple-index $container 0 $first)
;;      (length $container $len)
;;      (match-all &self
;;        "find minimum"
;;        (range 1 $len 1 $i)
;;        (tuple-index $container $i $val)
;;        (less-than $val $first $is-less)
;;        (if $is-less
;;          (var $first $val)
;;          (var $first $first)))
;;      (var $output $first)))
;; ```
```metta
(= (minimum $container $output)
   (match-and &self
     "minimum"
     (length $container $len)
     (== $len 0)
     (var $output 0)))

(= (minimum $container $output)
   (match-and &self
     "minimum"
     (length $container $len)
     (not (== $len 0))
     (tuple-index $container 0 $first)
     (length $container $len)
     (match-all &self
       "find minimum"
       (range 1 $len 1 $i)
       (tuple-index $container $i $val)
       (less-than $val $first $is-less)
       (if $is-less
         (var $first $val)
         (var $first $first)))
     (var $output $first)))
```

;; def valmax(container: Container, compfunc: Callable) -> Integer:
;;     """ maximum by custom function """
;;     return compfunc(max(container, key=compfunc, default=0))
;; ```
;; (= (valmax $container $compfunc $output)
;;    (match-and &self
;;      "maximum by custom function"
;;      (length $container $len)
;;      (match-all &self
;;        "find maximum element by custom function"
;;        (range 0 $len 1 $i)
;;        (tuple-index $container $i $element)
;;        (apply $compfunc $element $comp-value)
;;        (collect (make-tuple ($comp-value $element)) $comp-values))
;;      (max-by $comp-values first $max-comp-value)
;;      (tuple-index $max-comp-value 1 $max-element)
;;      (apply $compfunc $max-element $output)))
;; ```
```metta
(= (valmax $container $compfunc $output)
   (match-and &self
     "maximum by custom function"
     (length $container $len)
     (match-all &self
       "find maximum element by custom function"
       (range 0 $len 1 $i)
       (tuple-index $container $i $element)
       (apply $compfunc $element $comp-value)
       (make-tuple ($comp-value $element) $comp-tuple) ;; Extracted make-tuple into a separate statement
       (collect $comp-tuple $comp-values))
     (max-by $comp-values first $max-comp-value)
     (tuple-index $max-comp-value 1 $max-element)
     (apply $compfunc $max-element $output)))
```

;; def valmin(container: Container, compfunc: Callable) -> Integer:
;;     """ minimum by custom function """
;;     return compfunc(min(container, key=compfunc, default=0))
;; ```
;; (= (valmin $container $compfunc $output)
;;    (match-and &self
;;      "minimum by custom function"
;;      (length $container $len)
;;      (match-all &self
;;        "find minimum element by custom function"
;;        (range 0 $len 1 $i)
;;        (tuple-index $container $i $element)
;;        (apply $compfunc $element $comp-value)
;;        (make-tuple ($comp-value $element) $comp-element)
;;        (collect $comp-element $comp-elements))
;;      (min-by $comp-elements first $min-comp-element)
;;      (tuple-index $min-comp-element 1 $min-element)
;;      (apply $compfunc $min-element $output)))
;; ```
```metta
(= (valmin $container $compfunc $output)
   (match-and &self
     "minimum by custom function"
     (length $container $len)
     (match-all &self
       "find minimum element by custom function"
       (range 0 $len 1 $i)
       (tuple-index $container $i $element)
       (apply $compfunc $element $comp-value)
       (make-tuple ($comp-value $element) $comp-element)
       (collect $comp-element $comp-elements))
     (min-by $comp-elements first $min-comp-element)
     (tuple-index $min-comp-element 1 $min-element)
     (apply $compfunc $min-element $min-comp-value) ;; Extracted apply into a separate statement
     (make-tuple ($min-comp-value $min-element) $output))) ;; Use the extracted variable
```

;; def argmax(container: Container, compfunc: Callable) -> Any:
;;     """ largest item by custom order """
;;     return max(container, key=compfunc)
;; ```metta
;; (= (argmax $container $compfunc $output)
;;    (match-and &self
;;      "largest item by custom order"
;;      (length $container $len)
;;      (tuple-index $container 0 $max-item)
;;      (match-all &self
;;        "iterate over items"
;;        (range 1 $len 1 $i)
;;        (tuple-index $container $i $item)
;;        (call $compfunc $item $item-comp)
;;        (call $compfunc $max-item $max-item-comp)
;;        (> $item-comp $max-item-comp)
;;        (assign $item $max-item))
;;      (var $output $max-item)))
;; ```
```metta
(= (argmax $container $compfunc $output)
   (match-and &self
     "largest item by custom order"
     (length $container $len)
     (tuple-index $container 0 $max-item)
     (match-all &self
       "iterate over items"
       (range 1 $len 1 $i)
       (tuple-index $container $i $item)
       (call $compfunc $item $item-comp)
       (call $compfunc $max-item $max-item-comp)
       (> $item-comp $max-item-comp)
       (assign $item $max-item))
     (var $output $max-item)))
```

;; def argmin(container: Container, compfunc: Callable) -> Any:
;;     """ smallest item by custom order """
;;     return min(container, key=compfunc)
;; ```
;; (= (argmin $container $compfunc $output)
;;    (match-and &self
;;      "smallest item by custom order"
;;      (length $container $len)
;;      (match-all &self
;;        "iterate over elements"
;;        (range 0 $len 1 $i)
;;        (tuple-index $container $i $item)
;;        (call $compfunc $item $comp-value)
;;        (make-tuple ($comp-value $item) $comp-item)
;;        (collect $comp-item $comp-items))
;;      (min-by $comp-items first $min-comp-item)
;;      (tuple-index $min-comp-item 1 $output)))
;; ```
```metta
(= (argmin $container $compfunc $output)
   (match-and &self
     "smallest item by custom order"
     (length $container $len)
     (match-all &self
       "iterate over elements"
       (range 0 $len 1 $i)
       (tuple-index $container $i $item)
       (call $compfunc $item $comp-value)
       (make-tuple ($comp-value $item) $comp-item)
       (collect $comp-item $comp-items))
     (min-by $comp-items first $min-comp-item)
     (tuple-index $min-comp-item 1 $output)))
```

;; def mostcommon(container: Container) -> Any:
;;     """ most common item """
;;     return max(set(container), key=container.count)
;; ```metta
;; (= (mostcommon $container $output)
;;    (match-and &self
;;      "most common item"
;;      (make-set $container $unique-items)
;;      (length $unique-items $unique-len)
;;      (match-all &self
;;        "find most common item"
;;        (range 0 $unique-len 1 $i)
;;        (tuple-index $unique-items $i $item)
;;        (count $container $item $count)
;;        (make-tuple ($count $item) $count-item)
;;        (collect $count-item $count-items))
;;      (max-by $count-items first $max-count-item)
;;      (tuple-index $max-count-item 1 $output)))
;; ```
```metta
(= (mostcommon $container $output)
   (match-and &self
     "most common item"
     (make-set $container $unique-items)
     (length $unique-items $unique-len)
     (match-all &self
       "find most common item"
       (range 0 $unique-len 1 $i)
       (tuple-index $unique-items $i $item)
       (count $container $item $count)
       (make-tuple ($count $item) $count-item)
       (collect $count-item $count-items))
     (max-by $count-items first $max-count-item)
     (tuple-index $max-count-item 1 $max-count-item-output)
     (= $max-count-item-output $output)))
```

;; def leastcommon(container: Container) -> Any:
;;     """ least common item """
;;     return min(set(container), key=container.count)
;; ```metta
;; (= (leastcommon $container $output)
;;    (match-and &self
;;      "least common item"
;;      (make-set $container $unique-items)
;;      (length $unique-items $unique-len)
;;      (match-all &self
;;        "find least common item"
;;        (range 0 $unique-len 1 $i)
;;        (tuple-index $unique-items $i $item)
;;        (count $container $item $count)
;;        (make-tuple ($count $item) $count-item)
;;        (collect $count-item $count-items))
;;      (min-by $count-items first $min-count-item)
;;      (tuple-index $min-count-item 1 $output)))
;; ```
```metta
(= (leastcommon $container $output)
   (match-and &self
     "least common item"
     (make-set $container $unique-items)
     (length $unique-items $unique-len)
     (match-all &self
       "find least common item"
       (range 0 $unique-len 1 $i)
       (tuple-index $unique-items $i $item)
       (count $container $item $count)
       (make-tuple ($count $item) $count-item)
       (collect $count-item $count-items))
     (min-by $count-items first $min-count-item)
     (tuple-index $min-count-item 1 $min-count-item-output)
     (assign $min-count-item-output $output)))
```

;; def initset(value: Any) -> FrozenSet:
;;     """ initialize container """
;;     return frozenset({value})
;; ```
;; (= (initset $value $output)
;;    (match-and &self
;;      "initialize container"
;;      (make-frozenset ($value) $output)))
;; ```
```metta
(= (initset $value $output)
   (match-and &self
     "initialize container"
     (make-frozenset (tuple $value) $output))) ;; Extracted tuple into a separate statement
```

;; def both(a: Boolean, b: Boolean) -> Boolean:
;;     """ logical and """
;;     return a and b
;; ```
;; (= (both $a $b $output)
;;    (match-and &self
;;      "logical and"
;;      (and $a $b $output)))
;; ```
```metta
(= (both $a $b $output)
   (match-and &self
     "logical and"
     (and $a $b $output)))
```

;; def either(a: Boolean, b: Boolean) -> Boolean:
;;     """ logical or """
;;     return a or b
;; ``` 
;; (= (either $a $b $output)
;;    (match-and &self
;;      "logical or"
;;      (or $a $b $output)))
;; ```
```
(= (either $a $b $output)
   (match-and &self
     "logical or"
     (or $a $b $output)))
```

;; def increment(x: Numerical) -> Numerical:
;;     """ incrementing """
;;     return x + 1 if isinstance(x, int) else (x[0] + 1, x[1] + 1)
;; ```
;; (= (increment $x $output)
;;    (match-and &self
;;      "incrementing"
;;      (is-int $x)
;;      (+ $x 1 $output)))
;; 
;; (= (increment $x $output)
;;    (match-and &self
;;      "incrementing"
;;      (is-tuple $x)
;;      (tuple-index $x 0 $x0)
;;      (tuple-index $x 1 $x1)
;;      (+ $x0 1 $out0)
;;      (+ $x1 1 $out1)
;;      (make-tuple ($out0 $out1) $output)))
;; ```
```metta
(= (increment $x $output)
   (match-and &self
     "incrementing"
     (is-int $x)
     (+ $x 1 $output)))

(= (increment $x $output)
   (match-and &self
     "incrementing"
     (is-tuple $x)
     (tuple-index $x 0 $x0)
     (tuple-index $x 1 $x1)
     (+ $x0 1 $out0)
     (+ $x1 1 $out1)
     (make-tuple ($out0 $out1) $output)))
```

;; def decrement(x: Numerical) -> Numerical:
;;     """ decrementing """
;;     return x - 1 if isinstance(x, int) else (x[0] - 1, x[1] - 1)
;; ```
;; (= (decrement $x $output)
;;    (match-and &self
;;      "decrementing"
;;      (is-int $x)
;;      (- $x 1 $output)))
;; 
;; (= (decrement $x $output)
;;    (match-and &self
;;      "decrementing"
;;      (is-tuple $x)
;;      (tuple-index $x 0 $x0)
;;      (tuple-index $x 1 $x1)
;;      (- $x0 1 $out0)
;;      (- $x1 1 $out1)
;;      (make-tuple ($out0 $out1) $output)))
;; ```
```metta
(= (decrement $x $output)
   (match-and &self
     "decrementing"
     (is-int $x)
     (- $x 1 $output)))

(= (decrement $x $output)
   (match-and &self
     "decrementing"
     (is-tuple $x)
     (tuple-index $x 0 $x0)
     (tuple-index $x 1 $x1)
     (- $x0 1 $out0)
     (- $x1 1 $out1)
     (make-tuple ($out0 $out1) $output)))
```

;; def crement(x: Numerical) -> Numerical:
;;     """ incrementing positive and decrementing negative """
;;     if isinstance(x, int):
;;         return 0 if x == 0 else x + 1 if x > 0 else x - 1
;;     return (0 if x[0] == 0 else x[0] + 1 if x[0] > 0 else x[0] - 1, 0 if x[1] == 0 else x[1] + 1 if x[1] > 0 else x[1] - 1)
;; ```metta
;; (= (crement $x $output)
;;    (match-and &self
;;      "incrementing positive and decrementing negative"
;;      (is-int $x)
;;      (== $x 0)
;;      (var $output 0)))
;; 
;; (= (crement $x $output)
;;    (match-and &self
;;      "incrementing positive and decrementing negative"
;;      (is-int $x)
;;      (> $x 0)
;;      (+ $x 1 $output)))
;; 
;; (= (crement $x $output)
;;    (match-and &self
;;      "incrementing positive and decrementing negative"
;;      (is-int $x)
;;      (< $x 0)
;;      (- $x 1 $output)))
;; 
;; (= (crement $x $output)
;;    (match-and &self
;;      "incrementing positive and decrementing negative"
;;      (is-tuple $x)
;;      (tuple-index $x 0 $x0)
;;      (tuple-index $x 1 $x1)
;;      (== $x0 0)
;;      (== $x1 0)
;;      (make-tuple (0 0) $output)))
;; 
;; (= (crement $x $output)
;;    (match-and &self
;;      "incrementing positive and decrementing negative"
;;      (is-tuple $x)
;;      (tuple-index $x 0 $x0)
;;      (tuple-index $x 1 $x1)
;;      (> $x0 0)
;;      (> $x1 0)
;;      (+ $x0 1 $out0)
;;      (+ $x1 1 $out1)
;;      (make-tuple ($out0 $out1) $output)))
;; 
;; (= (crement $x $output)
;;    (match-and &self
;;      "incrementing positive and decrementing negative"
;;      (is-tuple $x)
;;      (tuple-index $x 0 $x0)
;;      (tuple-index $x 1 $x1)
;;      (< $x0 0)
;;      (< $x1 0)
;;      (- $x0 1 $out0)
;;      (- $x1 1 $out1)
;;      (make-tuple ($out0 $out1) $output)))
;; 
;; (= (crement $x $output)
;;    (match-and &self
;;      "incrementing positive and decrementing negative"
;;      (is-tuple $x)
;;      (tuple-index $x 0 $x0)
;;      (tuple-index $x 1 $x1)
;;      (== $x0 0)
;;      (> $x1 0)
;;      (+ $x1 1 $out1)
;;      (make-tuple (0 $out1) $output)))
;; 
;; (= (crement $x $output)
;;    (match-and &self
;;      "incrementing positive and decrementing negative"
;;      (is-tuple $x)
;;      (tuple-index $x 0 $x0)
;;      (tuple-index $x 1 $x1)
;;      (== $x0 0)
;;      (< $x1 0)
;;      (- $x1 1 $out1)
;;      (make-tuple (0 $out1) $output)))
;; 
;; (= (crement $x $output)
;;    (match-and &self
;;      "incrementing positive and decrementing negative"
;;      (is-tuple $x)
;;      (tuple-index $x 0 $x0)
;;      (tuple-index $x 1 $x1)
;;      (> $x0 0)
;;      (== $x1 0)
;;      (+ $x0 1 $out0)
;;      (make-tuple ($out0 0) $output)))
;; 
;; (= (crement $x $output)
;;    (match-and &self
;;      "incrementing positive and decrementing negative"
;;      (is-tuple $x)
;;      (tuple-index $x 0 $x0)
;;      (tuple-index $x 1 $x1)
;;      (< $x0 0)
;;      (== $x1 0)
;;      (- $x0 1 $out0)
;;      (make-tuple ($out0 0) $output)))
;; ```
```metta
(= (crement $x $output)
   (match-and &self
     "incrementing positive and decrementing negative"
     (is-int $x)
     (== $x 0)
     (var $output 0)))

(= (crement $x $output)
   (match-and &self
     "incrementing positive and decrementing negative"
     (is-int $x)
     (> $x 0)
     (+ $x 1 $output)))

(= (crement $x $output)
   (match-and &self
     "incrementing positive and decrementing negative"
     (is-int $x)
     (< $x 0)
     (- $x 1 $output)))

(= (crement $x $output)
   (match-and &self
     "incrementing positive and decrementing negative"
     (is-tuple $x)
     (tuple-index $x 0 $x0)
     (tuple-index $x 1 $x1)
     (== $x0 0)
     (== $x1 0)
     (make-tuple (0 0) $output)))

(= (crement $x $output)
   (match-and &self
     "incrementing positive and decrementing negative"
     (is-tuple $x)
     (tuple-index $x 0 $x0)
     (tuple-index $x 1 $x1)
     (> $x0 0)
     (> $x1 0)
     (+ $x0 1 $out0)
     (+ $x1 1 $out1)
     (make-tuple ($out0 $out1) $output)))

(= (crement $x $output)
   (match-and &self
     "incrementing positive and decrementing negative"
     (is-tuple $x)
     (tuple-index $x 0 $x0)
     (tuple-index $x 1 $x1)
     (< $x0 0)
     (< $x1 0)
     (- $x0 1 $out0)
     (- $x1 1 $out1)
     (make-tuple ($out0 $out1) $output)))

(= (crement $x $output)
   (match-and &self
     "incrementing positive and decrementing negative"
     (is-tuple $x)
     (tuple-index $x 0 $x0)
     (tuple-index $x 1 $x1)
     (== $x0 0)
     (> $x1 0)
     (+ $x1 1 $out1)
     (make-tuple (0 $out1) $output)))

(= (crement $x $output)
   (match-and &self
     "incrementing positive and decrementing negative"
     (is-tuple $x)
     (tuple-index $x 0 $x0)
     (tuple-index $x 1 $x1)
     (== $x0 0)
     (< $x1 0)
     (- $x1 1 $out1)
     (make-tuple (0 $out1) $output)))

(= (crement $x $output)
   (match-and &self
     "incrementing positive and decrementing negative"
     (is-tuple $x)
     (tuple-index $x 0 $x0)
     (tuple-index $x 1 $x1)
     (> $x0 0)
     (== $x1 0)
     (+ $x0 1 $out0)
     (make-tuple ($out0 0) $output)))

(= (crement $x $output)
   (match-and &self
     "incrementing positive and decrementing negative"
     (is-tuple $x)
     (tuple-index $x 0 $x0)
     (tuple-index $x 1 $x1)
     (< $x0 0)
     (== $x1 0)
     (- $x0 1 $out0)
     (make-tuple ($out0 0) $output)))
```

;; def sign(x: Numerical) -> Numerical:
;;     """ sign """
;;     if isinstance(x, int):
;;         return 0 if x == 0 else 1 if x > 0 else -1
;;     return (0 if x[0] == 0 else 1 if x[0] > 0 else -1, 0 if x[1] == 0 else 1 if x[1] > 0 else -1)
;; ```
;; (= (sign $x $output)
;;    (match-and &self
;;      "sign"
;;      (is-int $x)
;;      (== $x 0 $zero)
;;      (if $zero
;;          (assign $output 0)
;;          (if (> $x 0)
;;              (assign $output 1)
;;              (assign $output -1)))))
;; 
;; (= (sign $x $output)
;;    (match-and &self
;;      "sign"
;;      (not (is-int $x))
;;      (tuple-index $x 0 $x0)
;;      (tuple-index $x 1 $x1)
;;      (== $x0 0 $zero0)
;;      (== $x1 0 $zero1)
;;      (if $zero0
;;          (assign $out0 0)
;;          (if (> $x0 0)
;;              (assign $out0 1)
;;              (assign $out0 -1)))
;;      (if $zero1
;;          (assign $out1 0)
;;          (if (> $x1 0)
;;              (assign $out1 1)
;;              (assign $out1 -1)))
;;      (make-tuple ($out0 $out1) $output)))
;; ```
```metta
(= (sign $x $output)
   (match-and &self
     "sign"
     (is-int $x)
     (== $x 0 $zero)
     (if $zero
         (assign $output 0)
         (if (> $x 0)
             (assign $output 1)
             (assign $output -1)))))

(= (sign $x $output)
   (match-and &self
     "sign"
     (not (is-int $x))
     (tuple-index $x 0 $x0)
     (tuple-index $x 1 $x1)
     (== $x0 0 $zero0)
     (== $x1 0 $zero1)
     (if $zero0
         (assign $out0 0)
         (if (> $x0 0)
             (assign $out0 1)
             (assign $out0 -1)))
     (if $zero1
         (assign $out1 0)
         (if (> $x1 0)
             (assign $out1 1)
             (assign $out1 -1)))
     (make-tuple ($out0 $out1) $output)))
```

;; def positive(x: Integer) -> Boolean:
;;     """ positive """
;;     return x > 0
;; ```
;; (= (positive $x $output)
;;    (match-and &self
;;      "positive"
;;      (> $x 0 $output)))
;; ```
```metta
(= (positive $x $output)
   (match-and &self
     "positive"
     (> $x 0 $is-positive)
     (= $is-positive $output)))
```

;; def toivec(i: Integer) -> IntegerTuple:
;;     """ vector pointing vertically """
;;     return (i, 0)
;; ```
;; (= (toivec $i $output)
;;    (match-and &self
;;      "vector pointing vertically"
;;      (make-tuple ($i 0) $output)))
;; ```
```metta
(= (toivec $i $output)
   (match-and &self
     "vector pointing vertically"
     (make-tuple $temp $output))) ;; Extracted the tuple into a separate statement
     (make-tuple ($i 0) $temp))) ;; Use the extracted variable
```

;; def tojvec(j: Integer) -> IntegerTuple:
;;     """ vector pointing horizontally """
;;     return (0, j)
;; ``` 
;; (= (tojvec $j $output)
;;    (match-and &self
;;      "vector pointing horizontally"
;;      (make-tuple (0 $j) $output)))
;; ```
```
(= (tojvec $j $output)
   (match-and &self
     "vector pointing horizontally"
     (make-tuple (tuple 0 $j) $output)))
```

;; def sfilter(container: Container, condition: Callable) -> Container:
;;     """ keep elements in container that satisfy condition """
;;     return type(container)((e for e in container if condition(e)))
;; ```
;; (= (sfilter $container $condition $output)
;;    (match-and &self
;;      "keep elements in container that satisfy condition"
;;      (type $container $container-type)
;;      (length $container $len)
;;      (match-all &self
;;        "iterate over elements in container"
;;        (range 0 $len 1 $i)
;;        (tuple-index $container $i $e)
;;        (condition $e $satisfies)
;;        (if $satisfies
;;            (collect $e $filtered-elements))))
;;      (make-tuple $filtered-elements $output)
;;      (cast $output $container-type $result)))
;; ```
```metta
(= (sfilter $container $condition $output)
   (match-and &self
     "keep elements in container that satisfy condition"
     (type $container $container-type)
     (length $container $len)
     (match-all &self
       "iterate over elements in container"
       (range 0 $len 1 $i)
       (tuple-index $container $i $e)
       (condition $e $satisfies)
       (if $satisfies
           (collect $e $filtered-elements))))
     (make-tuple $filtered-elements $output)
     (cast $output $container-type $result)))
```

;; def mfilter(container: Container, function: Callable) -> FrozenSet:
;;     """ filter and merge """
;;     return merge(sfilter(container, function))
;; ``` 
;; (= (mfilter $container $function $output)
;;    (match-and &self
;;      "filter and merge"
;;      (sfilter $container $function $filtered)
;;      (merge $filtered $output)))
;; ```
```
(= (mfilter $container $function $output)
   (match-and &self
     "filter and merge"
     (sfilter $container $function $filtered)
     (merge $filtered $output)))
```

;; def extract(container: Container, condition: Callable) -> Any:
;;     """ first element of container that satisfies condition """
;;     return next((e for e in container if condition(e)))
;; ```
;; (= (extract $container $condition $output)
;;    (match-and &self
;;      "first element of container that satisfies condition"
;;      (length $container $len)
;;      (match-all &self
;;        "iterate over elements"
;;        (range 0 $len 1 $i)
;;        (tuple-index $container $i $e)
;;        (condition $e $satisfies)
;;        (if $satisfies
;;            (collect $e $result))))
;;      (tuple-index $result 0 $output)))
;; ```
```metta
(= (extract $container $condition $output)
   (match-and &self
     "first element of container that satisfies condition"
     (length $container $len)
     (match-all &self
       "iterate over elements"
       (range 0 $len 1 $i)
       (tuple-index $container $i $e)
       (condition $e $satisfies)
       (if $satisfies
           (collect $e $result))))
     (tuple-index $result 0 $output-temp)
     (assign $output-temp $output)))
```

;; def totuple(container: FrozenSet) -> Tuple:
;;     """ conversion to tuple """
;;     return tuple(container)
;; ```metta
;; (= (totuple $container $output)
;;    (match-and &self
;;      "conversion to tuple"
;;      (make-tuple $container $output)))
;; ```
```metta
(= (totuple $container $output)
   (match-and &self
     "conversion to tuple"
     (make-tuple $container $temp-output) ;; Extracted make-tuple into a separate statement
     (= $temp-output $output))) ;; Use the extracted variable
```

;; def first(container: Container) -> Any:
;;     """ first item of container """
;;     return next(iter(container))
;; ```
;; (= (first $container $output)
;;    (match-and &self
;;      "first item of container"
;;      (iter $container $iterator)
;;      (next $iterator $output)))
;; ```
```metta
(= (first $container $output)
   (match-and &self
     "first item of container"
     (iter $container $iterator)
     (next $iterator $output)))
```

;; def last(container: Container) -> Any:
;;     """ last item of container """
;;     return max(enumerate(container))[1]
;; ```metta
;; (= (last $container $output)
;;    (match-and &self
;;      "last item of container"
;;      (length $container $len)
;;      (- $len 1 $last-index)
;;      (tuple-index $container $last-index $output)))
;; ```
```metta
(= (last $container $output)
   (match-and &self
     "last item of container"
     (length $container $len)
     (- $len 1 $last-index)
     (tuple-index $container $last-index $output)))
```

;; def insert(value: Any, container: FrozenSet) -> FrozenSet:
;;     """ insert item into container """
;;     return container.union(frozenset({value}))
;; ```
;; (= (insert $value $container $output)
;;    (match-and &self
;;      "insert item into container"
;;      (make-frozenset ($value) $value-set)
;;      (union $container $value-set $output)))
;; ```
```metta
(= (insert $value $container $output)
   (match-and &self
     "insert item into container"
     (make-frozenset ($value) $value-set)
     (union $container $value-set $output)))
```

;; def remove(value: Any, container: Container) -> Container:
;;     """ remove item from container """
;;     return type(container)((e for e in container if e != value))
;; ```
;; (= (remove $value $container $output)
;;    (match-and &self
;;      "remove item from container"
;;      (type $container $container-type)
;;      (length $container $len)
;;      (match-all &self
;;        "iterate over elements in container"
;;        (range 0 $len 1 $i)
;;        (tuple-index $container $i $e)
;;        (not (== $e $value))
;;        (collect $e $filtered-elements))
;;      (make-tuple $filtered-elements $filtered-tuple)
;;      (cast $filtered-tuple $container-type $output)))
;; ```
```metta
(= (remove $value $container $output)
   (match-and &self
     "remove item from container"
     (type $container $container-type)
     (length $container $len)
     (match-all &self
       "iterate over elements in container"
       (range 0 $len 1 $i)
       (tuple-index $container $i $e)
       (not (== $e $value))
       (collect $e $filtered-elements))
     (make-tuple $filtered-elements $filtered-tuple)
     (cast $filtered-tuple $container-type $output)))
```

;; def other(container: Container, value: Any) -> Any:
;;     """ other value in the container """
;;     return first(remove(value, container))
;; ```
;; (= (other $container $value $output)
;;    (match-and &self
;;      "other value in the container"
;;      (remove $value $container $remaining)
;;      (first $remaining $output)))
;; ```
```metta
(= (other $container $value $output)
   (match-and &self
     "other value in the container"
     (remove $value $container $remaining)
     (first $remaining $output)))
```

;; def interval(start: Integer, stop: Integer, step: Integer) -> Tuple:
;;     """ range """
;;     return tuple(range(start, stop, step))
;; ```
;; (= (interval $start $stop $step $output)
;;    (match-and &self
;;      "range"
;;      (range $start $stop $step $range)
;;      (make-tuple $range $output)))
;; ```
```metta
(= (interval $start $stop $step $output)
   (match-and &self
     "range"
     (range $start $stop $step $range)
     (make-tuple $range $output)))
```

;; def astuple(a: Integer, b: Integer) -> IntegerTuple:
;;     """ constructs a tuple """
;;     return (a, b)
;; ``` 
;; (= (astuple $a $b $output)
;;    (match-and &self
;;      "constructs a tuple"
;;      (make-tuple ($a $b) $output)))
;; ```
``` 
(= (astuple $a $b $output)
   (match-and &self
     "constructs a tuple"
     (make-tuple $tuple $output)) ;; Use the extracted variable
   (make-tuple ($a $b) $tuple)) ;; Extracted make-tuple into a separate statement
```

;; def product(a: Container, b: Container) -> FrozenSet:
;;     """ cartesian product """
;;     return frozenset(((i, j) for j in b for i in a))
;; ```
;; (= (product $a $b $output)
;;    (match-and &self
;;      "cartesian product"
;;      (length $a $len-a)
;;      (length $b $len-b)
;;      (match-all &self
;;        "iterate over elements in b"
;;        (range 0 $len-b 1 $j)
;;        (tuple-index $b $j $bj)
;;        (match-all &self
;;          "iterate over elements in a"
;;          (range 0 $len-a 1 $i)
;;          (tuple-index $a $i $ai)
;;          (make-tuple ($ai $bj) $pair)
;;          (collect $pair $pairs)))
;;      (make-frozenset $pairs $output)))
;; ```
```metta
(= (product $a $b $output)
   (match-and &self
     "cartesian product"
     (length $a $len-a)
     (length $b $len-b)
     (match-all &self
       "iterate over elements in b"
       (range 0 $len-b 1 $j)
       (tuple-index $b $j $bj)
       (match-all &self
         "iterate over elements in a"
         (range 0 $len-a 1 $i)
         (tuple-index $a $i $ai)
         (make-tuple ($ai $bj) $pair)
         (collect $pair $pairs)))
     (make-frozenset $pairs $output)))
```

;; def pair(a: Tuple, b: Tuple) -> TupleTuple:
;;     """ zipping of two tuples """
;;     return tuple(zip(a, b))
;; ```
;; (= (pair $a $b $output)
;;    (match-and &self
;;      "zipping of two tuples"
;;      (length $a $len-a)
;;      (length $b $len-b)
;;      (min $len-a $len-b $min-len)
;;      (- $min-len 1 $max-index)
;;      (match-all &self
;;        "iterate over indices"
;;        (range 0 $max-index 1 $i)
;;        (tuple-index $a $i $a-val)
;;        (tuple-index $b $i $b-val)
;;        (make-tuple ($a-val $b-val) $pair)
;;        (collect $pair $pairs))
;;      (make-tuple $pairs $output)))
;; ```
```metta
(= (pair $a $b $output)
   (match-and &self
     "zipping of two tuples"
     (length $a $len-a)
     (length $b $len-b)
     (min $len-a $len-b $min-len)
     (- $min-len 1 $max-index)
     (match-all &self
       "iterate over indices"
       (range 0 $max-index 1 $i)
       (tuple-index $a $i $a-val)
       (tuple-index $b $i $b-val)
       (make-tuple ($a-val $b-val) $pair)
       (collect $pair $pairs))
     (make-tuple $pairs $output)))
```

;; def branch(condition: Boolean, a: Any, b: Any) -> Any:
;;     """ if else branching """
;;     return a if condition else b
;; ```
;; (= (branch $condition $a $b $output)
;;    (match-and &self
;;      "if else branching"
;;      (== $condition true)
;;      (var $output $a)))
;; 
;; (= (branch $condition $a $b $output)
;;    (match-and &self
;;      "if else branching"
;;      (not (== $condition true))
;;      (var $output $b)))
;; ```
```
(= (branch $condition $a $b $output)
   (match-and &self
     "if else branching"
     (== $condition true)
     (var $output $a)))

(= (branch $condition $a $b $output)
   (match-and &self
     "if else branching"
     (== $condition true $is-true) ;; Extracted the nested call
     (not $is-true) ;; Use the extracted variable
     (var $output $b)))
```

;; def compose(outer: Callable, inner: Callable) -> Callable:
;;     """ function composition """
;;     return lambda x: outer(inner(x))
;; ```
;; (= (compose $outer $inner $output)
;;    (match-and &self
;;      "function composition"
;;      (make-lambda (lambda-helper $outer $inner) $output)))
;; 
;; (= (lambda-helper $outer $inner $x $result)
;;    (match-and &self
;;      "apply inner function"
;;      ($inner $x $inner-result)
;;      "apply outer function"
;;      ($outer $inner-result $result)))
;; ```
```
(= (compose $outer $inner $output)
   (match-and &self
     "function composition"
     (make-lambda (lambda-helper $outer $inner) $output)))

(= (lambda-helper $outer $inner $x $result)
   (match-and &self
     "apply inner function"
     ($inner $x $inner-result)
     "apply outer function"
     ($outer $inner-result $result)))
```

;; def chain(h: Callable, g: Callable, f: Callable) -> Callable:
;;     """ function composition with three functions """
;;     return lambda x: h(g(f(x)))
;; ```
;; (= (chain $h $g $f $output)
;;    (match-and &self
;;      "function composition with three functions"
;;      (make-lambda (lambda-helper $h $g $f) $output)))
;; 
;; (= (lambda-helper $h $g $f $x $result)
;;    (match-and &self
;;      "apply composed functions"
;;      (f $x $fx)
;;      (g $fx $gfx)
;;      (h $gfx $result)))
;; ```
```
(= (chain $h $g $f $output)
   (match-and &self
     "function composition with three functions"
     (make-lambda (lambda-helper $h $g $f) $output)))

(= (lambda-helper $h $g $f $x $result)
   (match-and &self
     "apply composed functions"
     (f $x $fx)
     (g $fx $gfx)
     (h $gfx $result)))
```

;; def matcher(function: Callable, target: Any) -> Callable:
;;     """ construction of equality function """
;;     return lambda x: function(x) == target
;; ```
;; (= (matcher $function $target $output)
;;    (match-and &self
;;      "construction of equality function"
;;      (make-lambda (lambda-helper $function $target) $output)))
;; 
;; (= (lambda-helper $function $target $x $out)
;;    (match-and &self
;;      "check equality"
;;      ($function $x $fx)
;;      (== $fx $target $out)))
;; ```
```metta
(= (matcher $function $target $output)
   (match-and &self
     "construction of equality function"
     (lambda-helper $function $target $lambda-helper-output)
     (make-lambda $lambda-helper-output $output)))

(= (lambda-helper $function $target $x $out)
   (match-and &self
     "check equality"
     ($function $x $fx)
     (== $fx $target $out)))
```

;; def rbind(function: Callable, fixed: Any) -> Callable:
;;     """ fix the rightmost argument """
;;     n = function.__code__.co_argcount
;;     if n == 2:
;;         return lambda x: function(x, fixed)
;;     elif n == 3:
;;         return lambda x, y: function(x, y, fixed)
;;     else:
;;         return lambda x, y, z: function(x, y, z, fixed)
;; ```
;; (= (rbind $function $fixed $output)
;;    (match-and &self
;;      "fix the rightmost argument"
;;      (argcount $function $n)
;;      (match-and &self
;;        "check if n is 2"
;;        (== $n 2)
;;        (make-lambda (lambda-helper-2 $function $fixed) $output))
;;      (match-and &self
;;        "check if n is 3"
;;        (== $n 3)
;;        (make-lambda (lambda-helper-3 $function $fixed) $output))
;;      (match-and &self
;;        "default case for n > 3"
;;        (not (== $n 2))
;;        (not (== $n 3))
;;        (make-lambda (lambda-helper-4 $function $fixed) $output))))
;; 
;; (= (lambda-helper-2 $function $fixed $x $out)
;;    (match-and &self
;;      "apply function with fixed argument"
;;      ($function $x $fixed $out)))
;; 
;; (= (lambda-helper-3 $function $fixed $x $y $out)
;;    (match-and &self
;;      "apply function with fixed argument"
;;      ($function $x $y $fixed $out)))
;; 
;; (= (lambda-helper-4 $function $fixed $x $y $z $out)
;;    (match-and &self
;;      "apply function with fixed argument"
;;      ($function $x $y $z $fixed $out)))
;; ```
```metta
(= (rbind $function $fixed $output)
   (match-and &self
     "fix the rightmost argument"
     (argcount $function $n)
     (match-and &self
       "check if n is 2"
       (== $n 2)
       (lambda-helper-2 $function $fixed $lambda-helper-2-output)
       (make-lambda $lambda-helper-2-output $output))
     (match-and &self
       "check if n is 3"
       (== $n 3)
       (lambda-helper-3 $function $fixed $lambda-helper-3-output)
       (make-lambda $lambda-helper-3-output $output))
     (match-and &self
       "default case for n > 3"
       (not (== $n 2) $not-eq-2)
       (not (== $n 3) $not-eq-3)
       (make-lambda (lambda-helper-4 $function $fixed) $output))))

(= (lambda-helper-2 $function $fixed $x $out)
   (match-and &self
     "apply function with fixed argument"
     ($function $x $fixed $out)))

(= (lambda-helper-3 $function $fixed $x $y $out)
   (match-and &self
     "apply function with fixed argument"
     ($function $x $y $fixed $out)))

(= (lambda-helper-4 $function $fixed $x $y $z $out)
   (match-and &self
     "apply function with fixed argument"
     ($function $x $y $z $fixed $out)))
```

;; def lbind(function: Callable, fixed: Any) -> Callable:
;;     """ fix the leftmost argument """
;;     n = function.__code__.co_argcount
;;     if n == 2:
;;         return lambda y: function(fixed, y)
;;     elif n == 3:
;;         return lambda y, z: function(fixed, y, z)
;;     else:
;;         return lambda y, z, a: function(fixed, y, z, a)
;; ```  
;; (= (lbind $function $fixed $output)
;;    (match-and &self
;;      "fix the leftmost argument"
;;      (argcount $function $n)
;;      (match-and &self
;;        "handle two arguments"
;;        (== $n 2)
;;        (make-lambda (lambda-helper-2 $function $fixed) $output))
;;      (match-and &self
;;        "handle three arguments"
;;        (== $n 3)
;;        (make-lambda (lambda-helper-3 $function $fixed) $output))
;;      (match-and &self
;;        "handle four arguments"
;;        (== $n 4)
;;        (make-lambda (lambda-helper-4 $function $fixed) $output))))
;; 
;; (= (lambda-helper-2 $function $fixed $y $out)
;;    (match-and &self
;;      "apply function with two arguments"
;;      ($function $fixed $y $out)))
;; 
;; (= (lambda-helper-3 $function $fixed $y $z $out)
;;    (match-and &self
;;      "apply function with three arguments"
;;      ($function $fixed $y $z $out)))
;; 
;; (= (lambda-helper-4 $function $fixed $y $z $a $out)
;;    (match-and &self
;;      "apply function with four arguments"
;;      ($function $fixed $y $z $a $out)))
;; ```
```
(= (lbind $function $fixed $output)
   (match-and &self
     "fix the leftmost argument"
     (argcount $function $n)
     (match-and &self
       "handle two arguments"
       (== $n 2)
       (lambda-helper-2 $function $fixed $lambda-helper-2-output)
       (make-lambda $lambda-helper-2-output $output))
     (match-and &self
       "handle three arguments"
       (== $n 3)
       (lambda-helper-3 $function $fixed $lambda-helper-3-output)
       (make-lambda $lambda-helper-3-output $output))
     (match-and &self
       "handle four arguments"
       (== $n 4)
       (lambda-helper-4 $function $fixed $lambda-helper-4-output)
       (make-lambda $lambda-helper-4-output $output))))

(= (lambda-helper-2 $function $fixed $y $out)
   (match-and &self
     "apply function with two arguments"
     ($function $fixed $y $out)))

(= (lambda-helper-3 $function $fixed $y $z $out)
   (match-and &self
     "apply function with three arguments"
     ($function $fixed $y $z $out)))

(= (lambda-helper-4 $function $fixed $y $z $a $out)
   (match-and &self
     "apply function with four arguments"
     ($function $fixed $y $z $a $out)))
```

;; def power(function: Callable, n: Integer) -> Callable:
;;     """ power of function """
;;     if n == 1:
;;         return function
;;     return compose(function, power(function, n - 1))
;; ``` 
;; (= (power $function $n $output)
;;    (match-and &self
;;      "power of function"
;;      (== $n 1)
;;      (var $output $function)))
;; 
;; (= (power $function $n $output)
;;    (match-and &self
;;      "power of function"
;;      (not (== $n 1))
;;      (- $n 1 $n-1)
;;      (power $function $n-1 $recursive-result)
;;      (compose $function $recursive-result $output)))
;; ```
```
(= (power $function $n $output)
   (match-and &self
     "power of function"
     (== $n 1)
     (var $output $function)))

(= (power $function $n $output)
   (match-and &self
     "power of function"
     (not (== $n 1))
     (- $n 1 $n-1)
     (power $function $n-1 $recursive-result)
     (compose $function $recursive-result $output)))
```

;; def fork(outer: Callable, a: Callable, b: Callable) -> Callable:
;;     """ creates a wrapper function """
;;     return lambda x: outer(a(x), b(x))
;; ``` 
;; (= (fork $outer $a $b $output)
;;    (match-and &self
;;      "creates a wrapper function"
;;      (make-lambda (lambda-helper $outer $a $b) $output)))
;; 
;; (= (lambda-helper $outer $a $b $x $result)
;;    (match-and &self
;;      "apply outer to results of a and b"
;;      ($a $x $result-a)
;;      ($b $x $result-b)
;;      ($outer $result-a $result-b $result)))
;; ```
```
(= (fork $outer $a $b $output)
   (match-and &self
     "creates a wrapper function"
     (lambda-helper $outer $a $b $lambda-helper-result)
     (make-lambda $lambda-helper-result $output)))

(= (lambda-helper $outer $a $b $x $result)
   (match-and &self
     "apply outer to results of a and b"
     ($a $x $result-a)
     ($b $x $result-b)
     ($outer $result-a $result-b $result)))
```

;; def apply(function: Callable, container: Container) -> Container:
;;     """ apply function to each item in container """
;;     return type(container)((function(e) for e in container))
;; ```
;; (= (apply $function $container $output)
;;    (match-and &self
;;      "apply function to each item in container"
;;      (type $container $container-type)
;;      (length $container $len)
;;      (match-all &self
;;        "iterate over elements in container"
;;        (range 0 $len 1 $i)
;;        (tuple-index $container $i $e)
;;        ($function $e $result)
;;        (collect $result $results))
;;      (make-tuple $results $output)
;;      (cast $output $container-type $output)))
;; ```
```metta
(= (apply $function $container $output)
   (match-and &self
     "apply function to each item in container"
     (type $container $container-type)
     (length $container $len)
     (match-all &self
       "iterate over elements in container"
       (range 0 $len 1 $i)
       (tuple-index $container $i $e)
       ($function $e $result)
       (collect $result $results))
     (make-tuple $results $intermediate-output) ;; Extracted intermediate output
     (cast $intermediate-output $container-type $output))) ;; Used the extracted variable
```

;; def rapply(functions: Container, value: Any) -> Container:
;;     """ apply each function in container to value """
;;     return type(functions)((function(value) for function in functions))
;; ```
;; (= (rapply $functions $value $output)
;;    (match-and &self
;;      "apply each function in container to value"
;;      (type $functions $container-type)
;;      (length $functions $len)
;;      (match-all &self
;;        "iterate over functions"
;;        (range 0 $len 1 $i)
;;        (tuple-index $functions $i $function)
;;        (apply $function $value $result)
;;        (collect $result $results))
;;      (make-tuple $results $output)
;;      (cast $output $container-type $output)))
;; ```
```metta
(= (rapply $functions $value $output)
   (match-and &self
     "apply each function in container to value"
     (type $functions $container-type)
     (length $functions $len)
     (match-all &self
       "iterate over functions"
       (range 0 $len 1 $i)
       (tuple-index $functions $i $function)
       (apply $function $value $result)
       (collect $result $results))
     (make-tuple $results $temp-output)
     (cast $temp-output $container-type $output)))
```

;; def mapply(function: Callable, container: ContainerContainer) -> FrozenSet:
;;     """ apply and merge """
;;     return merge(apply(function, container))
;; ```
;; (= (mapply $function $container $output)
;;    (match-and &self
;;      "apply and merge"
;;      (apply $function $container $applied)
;;      (merge $applied $output)))
;; ```
```metta
(= (mapply $function $container $output)
   (match-and &self
     "apply and merge"
     (apply $function $container $applied)
     (merge $applied $output)))
```

;; def papply(function: Callable, a: Tuple, b: Tuple) -> Tuple:
;;     """ apply function on two vectors """
;;     return tuple((function(i, j) for i, j in zip(a, b)))
;; ``` 
;; (= (papply $function $a $b $output)
;;    (match-and &self
;;      "apply function on two vectors"
;;      (length $a $len-a)
;;      (length $b $len-b)
;;      (== $len-a $len-b)
;;      (match-all &self
;;        "iterate over pairs"
;;        (range 0 $len-a 1 $i)
;;        (tuple-index $a $i $ai)
;;        (tuple-index $b $i $bi)
;;        ($function $ai $bi $result)
;;        (collect $result $results))
;;      (make-tuple $results $output)))
;; ```
``` 
(= (papply $function $a $b $output)
   (match-and &self
     "apply function on two vectors"
     (length $a $len-a)
     (length $b $len-b)
     (== $len-a $len-b)
     (match-all &self
       "iterate over pairs"
       (range 0 $len-a 1 $i)
       (tuple-index $a $i $ai)
       (tuple-index $b $i $bi)
       ($function $ai $bi $result)
       (collect $result $results))
     (make-tuple $results $output)))
```

;; def mpapply(function: Callable, a: Tuple, b: Tuple) -> Tuple:
;;     """ apply function on two vectors and merge """
;;     return merge(papply(function, a, b))
;; ```
;; (= (mpapply $function $a $b $output)
;;    (match-and &self
;;      "apply function on two vectors and merge"
;;      (papply $function $a $b $papply-result)
;;      (merge $papply-result $output)))
;; ```
```metta
(= (mpapply $function $a $b $output)
   (match-and &self
     "apply function on two vectors and merge"
     (papply $function $a $b $papply-result)
     (merge $papply-result $output)))
```

;; def prapply(function, a: Container, b: Container) -> FrozenSet:
;;     """ apply function on cartesian product """
;;     return frozenset((function(i, j) for j in b for i in a))
;; ```metta
;; (= (prapply $function $a $b $output)
;;    (match-and &self
;;      "apply function on cartesian product"
;;      (length $a $len-a)
;;      (length $b $len-b)
;;      (match-all &self
;;        "iterate over elements in b"
;;        (range 0 $len-b 1 $j)
;;        (tuple-index $b $j $bj)
;;        (match-all &self
;;          "iterate over elements in a"
;;          (range 0 $len-a 1 $i)
;;          (tuple-index $a $i $ai)
;;          (apply $function ($ai $bj) $result)
;;          (collect $result $results)))
;;      (make-frozenset $results $output)))
;; ```
```metta
(= (prapply $function $a $b $output)
   (match-and &self
     "apply function on cartesian product"
     (length $a $len-a)
     (length $b $len-b)
     (match-all &self
       "iterate over elements in b"
       (range 0 $len-b 1 $j)
       (tuple-index $b $j $bj)
       (match-all &self
         "iterate over elements in a"
         (range 0 $len-a 1 $i)
         (tuple-index $a $i $ai)
         (apply $function ($ai $bj) $result)
         (collect $result $results)))
     (make-frozenset $results $output)))
```

;; def mostcolor(element: Element) -> Integer:
;;     """ most common color """
;;     values = [v for r in element for v in r] if isinstance(element, tuple) else [v for v, _ in element]
;;     return max(set(values), key=values.count)
;; ```
;; (= (mostcolor $element $output)
;;    (match-and &self
;;      "most common color"
;;      (is-tuple $element)
;;      (length $element $len)
;;      (match-all &self
;;        "iterate over rows"
;;        (range 0 $len 1 $i)
;;        (tuple-index $element $i $r)
;;        (length $r $len-r)
;;        (match-all &self
;;          "iterate over values in row"
;;          (range 0 $len-r 1 $j)
;;          (tuple-index $r $j $v)
;;          (collect $v $values))))
;;      (not (is-tuple $element))
;;      (length $element $len)
;;      (match-all &self
;;        "iterate over element pairs"
;;        (range 0 $len 1 $i)
;;        (tuple-index $element $i $pair)
;;        (tuple-index $pair 0 $v)
;;        (collect $v $values)))
;;      (make-set $values $unique-values)
;;      (length $unique-values $unique-len)
;;      (match-all &self
;;        "find most common color"
;;        (range 0 $unique-len 1 $k)
;;        (tuple-index $unique-values $k $val)
;;        (count $values $val $count)
;;        (make-tuple ($count $val) $count-val)
;;        (collect $count-val $count-values))
;;      (max-by $count-values first $max-count-val)
;;      (tuple-index $max-count-val 1 $output)))
;; ```
```metta
(= (mostcolor $element $output)
   (match-and &self
     "most common color"
     (is-tuple $element)
     (length $element $len)
     (match-all &self
       "iterate over rows"
       (range 0 $len 1 $i)
       (tuple-index $element $i $r)
       (length $r $len-r)
       (match-all &self
         "iterate over values in row"
         (range 0 $len-r 1 $j)
         (tuple-index $r $j $v)
         (collect $v $values))))
     (not (is-tuple $element))
     (length $element $len)
     (match-all &self
       "iterate over element pairs"
       (range 0 $len 1 $i)
       (tuple-index $element $i $pair)
       (tuple-index $pair 0 $v)
       (collect $v $values)))
     (make-set $values $unique-values)
     (length $unique-values $unique-len)
     (match-all &self
       "find most common color"
       (range 0 $unique-len 1 $k)
       (tuple-index $unique-values $k $val)
       (count $values $val $count)
       (make-tuple ($count $val) $count-val)
       (collect $count-val $count-values))
     (max-by $count-values first $max-count-val)
     (tuple-index $max-count-val 1 $output)))
```

;; def leastcolor(element: Element) -> Integer:
;;     """ least common color """
;;     values = [v for r in element for v in r] if isinstance(element, tuple) else [v for v, _ in element]
;;     return min(set(values), key=values.count)
;; ```metta
;; (= (leastcolor $element $output)
;;    (match-and &self
;;      "least common color"
;;      (is-tuple $element)
;;      (length $element $len)
;;      (match-all &self
;;        "iterate over rows"
;;        (range 0 $len 1 $i)
;;        (tuple-index $element $i $r)
;;        (length $r $len-r)
;;        (match-all &self
;;          "iterate over values in row"
;;          (range 0 $len-r 1 $j)
;;          (tuple-index $r $j $v)
;;          (collect $v $values))))
;;      (not (is-tuple $element))
;;      (length $element $len)
;;      (match-all &self
;;        "iterate over element pairs"
;;        (range 0 $len 1 $i)
;;        (tuple-index $element $i $pair)
;;        (tuple-index $pair 0 $v)
;;        (collect $v $values)))
;;      (make-set $values $unique-values)
;;      (length $unique-values $unique-len)
;;      (match-all &self
;;        "find least common color"
;;        (range 0 $unique-len 1 $k)
;;        (tuple-index $unique-values $k $val)
;;        (count $values $val $count)
;;        (make-tuple ($count $val) $count-val)
;;        (collect $count-val $count-values))
;;      (min-by $count-values first $min-count-val)
;;      (tuple-index $min-count-val 1 $output)))
;; ```
```metta
(= (leastcolor $element $output)
   (match-and &self
     "least common color"
     (is-tuple $element)
     (length $element $len)
     (match-all &self
       "iterate over rows"
       (range 0 $len 1 $i)
       (tuple-index $element $i $r)
       (length $r $len-r)
       (match-all &self
         "iterate over values in row"
         (range 0 $len-r 1 $j)
         (tuple-index $r $j $v)
         (collect $v $values))))
     (not (is-tuple $element))
     (length $element $len)
     (match-all &self
       "iterate over element pairs"
       (range 0 $len 1 $i)
       (tuple-index $element $i $pair)
       (tuple-index $pair 0 $v)
       (collect $v $values)))
     (make-set $values $unique-values)
     (length $unique-values $unique-len)
     (match-all &self
       "find least common color"
       (range 0 $unique-len 1 $k)
       (tuple-index $unique-values $k $val)
       (count $values $val $count)
       (make-tuple ($count $val) $count-val)
       (collect $count-val $count-values))
     (min-by $count-values first $min-count-val)
     (tuple-index $min-count-val 1 $output)))
```

;; def height(piece: Piece) -> Integer:
;;     """ height of grid or patch """
;;     if len(piece) == 0:
;;         return 0
;;     if isinstance(piece, tuple):
;;         return len(piece)
;;     return lowermost(piece) - uppermost(piece) + 1
;; ```metta
;; (= (height $piece $output)
;;    (match-and &self
;;      "height of grid or patch"
;;      (length $piece 0)
;;      (var $output 0)))
;; 
;; (= (height $piece $output)
;;    (match-and &self
;;      "height of grid or patch"
;;      (is-tuple $piece)
;;      (length $piece $output)))
;; 
;; (= (height $piece $output)
;;    (match-and &self
;;      "height of grid or patch"
;;      (not (is-tuple $piece))
;;      (lowermost $piece $lowermost)
;;      (uppermost $piece $uppermost)
;;      (- $lowermost $uppermost $diff)
;;      (+ $diff 1 $output)))
;; ```
```metta
(= (height $piece $output)
   (match-and &self
     "height of grid or patch"
     (length $piece 0)
     (var $output 0)))

(= (height $piece $output)
   (match-and &self
     "height of grid or patch"
     (is-tuple $piece)
     (length $piece $output)))

(= (height $piece $output)
   (match-and &self
     "height of grid or patch"
     (not (is-tuple $piece))
     (lowermost $piece $lowermost)
     (uppermost $piece $uppermost)
     (- $lowermost $uppermost $diff)
     (+ $diff 1 $output)))
```

;; def width(piece: Piece) -> Integer:
;;     """ width of grid or patch """
;;     if len(piece) == 0:
;;         return 0
;;     if isinstance(piece, tuple):
;;         return len(piece[0])
;;     return rightmost(piece) - leftmost(piece) + 1
;; ```
;; (= (width $piece $output)
;;    (match-and &self
;;      "width of grid or patch"
;;      (length $piece 0)
;;      (== $output 0)))
;; 
;; (= (width $piece $output)
;;    (match-and &self
;;      "width of grid or patch"
;;      (not (length $piece 0))
;;      (is-tuple $piece)
;;      (tuple-index $piece 0 $first-row)
;;      (length $first-row $output)))
;; 
;; (= (width $piece $output)
;;    (match-and &self
;;      "width of grid or patch"
;;      (not (length $piece 0))
;;      (not (is-tuple $piece))
;;      (rightmost $piece $rightmost)
;;      (leftmost $piece $leftmost)
;;      (- $rightmost $leftmost $diff)
;;      (+ $diff 1 $output)))
;; ```
```metta
(= (width $piece $output)
   (match-and &self
     "width of grid or patch"
     (length $piece 0)
     (== $output 0)))

(= (width $piece $output)
   (match-and &self
     "width of grid or patch"
     (not (length $piece 0))
     (is-tuple $piece)
     (tuple-index $piece 0 $first-row)
     (length $first-row $output)))

(= (width $piece $output)
   (match-and &self
     "width of grid or patch"
     (not (length $piece 0))
     (not (is-tuple $piece))
     (rightmost $piece $rightmost)
     (leftmost $piece $leftmost)
     (- $rightmost $leftmost $diff)
     (+ $diff 1 $output)))
```

;; def shape(piece: Piece) -> IntegerTuple:
;;     """ height and width of grid or patch """
;;     return (height(piece), width(piece))
;; ```metta
;; (= (shape $piece $output)
;;    (match-and &self
;;      "height and width of grid or patch"
;;      (height $piece $height)
;;      (width $piece $width)
;;      (make-tuple ($height $width) $output)))
;; ```
```metta
(= (shape $piece $output)
   (match-and &self
     "height and width of grid or patch"
     (height $piece $height)
     (width $piece $width)
     (make-tuple $dimensions $output) ;; Use the extracted variable
     (make-tuple ($height $width) $dimensions))) ;; Extracted make-tuple into a separate statement
```

;; def portrait(piece: Piece) -> Boolean:
;;     """ whether height is greater than width """
;;     return height(piece) > width(piece)
;; ``` 
;; (= (portrait $piece $output)
;;    (match-and &self
;;      "whether height is greater than width"
;;      (height $piece $height)
;;      (width $piece $width)
;;      (> $height $width $output)))
;; ```
``` 
(= (portrait $piece $output)
   (match-and &self
     "whether height is greater than width"
     (height $piece $height)
     (width $piece $width)
     (> $height $width $is-greater) ;; Extracted the comparison into a separate statement
     (= $is-greater $output))) ;; Use the extracted variable
```

;; def colorcount(element: Element, value: Integer) -> Integer:
;;     """ number of cells with color """
;;     if isinstance(element, tuple):
;;         return sum((row.count(value) for row in element))
;;     return sum((v == value for v, _ in element))
;; ```
;; (= (colorcount $element $value $output)
;;    (match-and &self
;;      "number of cells with color"
;;      (is-tuple $element)
;;      (length $element $len)
;;      (match-all &self
;;        "iterate over rows"
;;        (range 0 $len 1 $i)
;;        (tuple-index $element $i $row)
;;        (count $row $value $count)
;;        (collect $count $counts))
;;      (sum $counts $output)))
;; 
;; (= (colorcount $element $value $output)
;;    (match-and &self
;;      "number of cells with color"
;;      (not (is-tuple $element))
;;      (length $element $len)
;;      (match-all &self
;;        "iterate over element pairs"
;;        (range 0 $len 1 $i)
;;        (tuple-index $element $i $pair)
;;        (tuple-index $pair 0 $v)
;;        (== $v $value $is-equal)
;;        (if $is-equal 1 0 $count)
;;        (collect $count $counts))
;;      (sum $counts $output)))
;; ```
```metta
(= (colorcount $element $value $output)
   (match-and &self
     "number of cells with color"
     (is-tuple $element)
     (length $element $len)
     (match-all &self
       "iterate over rows"
       (range 0 $len 1 $i)
       (tuple-index $element $i $row)
       (count $row $value $count)
       (collect $count $counts))
     (sum $counts $output)))

(= (colorcount $element $value $output)
   (match-and &self
     "number of cells with color"
     (not (is-tuple $element))
     (length $element $len)
     (match-all &self
       "iterate over element pairs"
       (range 0 $len 1 $i)
       (tuple-index $element $i $pair)
       (tuple-index $pair 0 $v)
       (== $v $value $is-equal)
       (if $is-equal 1 0 $count)
       (collect $count $counts))
     (sum $counts $output)))
```

;; def colorfilter(objs: Objects, value: Integer) -> Objects:
;;     """ filter objects by color """
;;     return frozenset((obj for obj in objs if next(iter(obj))[0] == value))
;; ```
;; (= (colorfilter $objs $value $output)
;;    (match-and &self
;;      "filter objects by color"
;;      (length $objs $len)
;;      (match-all &self
;;        "iterate over objects"
;;        (range 0 $len 1 $i)
;;        (tuple-index $objs $i $obj)
;;        (tuple-index $obj 0 $first-element)
;;        (tuple-index $first-element 0 $first-value)
;;        (== $first-value $value)
;;        (collect $obj $filtered-objs)))
;;      (make-frozenset $filtered-objs $output)))
;; ```
```metta
(= (colorfilter $objs $value $output)
   (match-and &self
     "filter objects by color"
     (length $objs $len)
     (match-all &self
       "iterate over objects"
       (range 0 $len 1 $i)
       (tuple-index $objs $i $obj)
       (tuple-index $obj 0 $first-element)
       (tuple-index $first-element 0 $first-value)
       (== $first-value $value)
       (collect $obj $filtered-objs)))
     (make-frozenset $filtered-objs $output)))
```

;; def sizefilter(container: Container, n: Integer) -> FrozenSet:
;;     """ filter items by size """
;;     return frozenset((item for item in container if len(item) == n))
;; ```  
;; (= (sizefilter $container $n $output)
;;    (match-and &self
;;      "filter items by size"
;;      (length $container $len)
;;      (match-all &self
;;        "iterate over container"
;;        (range 0 $len 1 $i)
;;        (tuple-index $container $i $item)
;;        (length $item $item-len)
;;        (== $item-len $n)
;;        (collect $item $filtered-items)))
;;      (make-frozenset $filtered-items $output)))
;; ```
```  
(= (sizefilter $container $n $output)
   (match-and &self
     "filter items by size"
     (length $container $len)
     (match-all &self
       "iterate over container"
       (range 0 $len 1 $i)
       (tuple-index $container $i $item)
       (length $item $item-len)
       (== $item-len $n)
       (collect $item $filtered-items)))
     (make-frozenset $filtered-items $output)))
```

;; def asindices(grid: Grid) -> Indices:
;;     """ indices of all grid cells """
;;     return frozenset(((i, j) for i in range(len(grid)) for j in range(len(grid[0]))))
;; ``` 
;; (= (asindices $grid $output)
;;    (match-and &self
;;      "indices of all grid cells"
;;      (length $grid $len)
;;      (tuple-index $grid 0 $first-row)
;;      (length $first-row $row-len)
;;      (match-all &self
;;        "iterate over rows"
;;        (range 0 $len 1 $i)
;;        (match-all &self
;;          "iterate over columns"
;;          (range 0 $row-len 1 $j)
;;          (make-tuple ($i $j) $index)
;;          (collect $index $indices)))
;;      (make-frozenset $indices $output)))
;; ```
```
(= (asindices $grid $output)
   (match-and &self
     "indices of all grid cells"
     (length $grid $len)
     (tuple-index $grid 0 $first-row)
     (length $first-row $row-len)
     (match-all &self
       "iterate over rows"
       (range 0 $len 1 $i)
       (match-all &self
         "iterate over columns"
         (range 0 $row-len 1 $j)
         (make-tuple ($i $j) $index)
         (collect $index $indices)))
     (make-frozenset $indices $output)))
```

;; def ofcolor(grid: Grid, value: Integer) -> Indices:
;;     """ indices of all grid cells with value """
;;     return frozenset(((i, j) for i, r in enumerate(grid) for j, v in enumerate(r) if v == value))
;; ```metta
;; (= (ofcolor $grid $value $output)
;;    (match-and &self
;;      "indices of all grid cells with value"
;;      (length $grid $len)
;;      (match-all &self
;;        "iterate over rows"
;;        (range 0 $len 1 $i)
;;        (tuple-index $grid $i $r)
;;        (length $r $len-r)
;;        (match-all &self
;;          "iterate over values in row"
;;          (range 0 $len-r 1 $j)
;;          (tuple-index $r $j $v)
;;          (== $v $value)
;;          (make-tuple ($i $j) $index)
;;          (collect $index $indices)))
;;      (make-frozenset $indices $output)))
;; ```
```metta
(= (ofcolor $grid $value $output)
   (match-and &self
     "indices of all grid cells with value"
     (length $grid $len)
     (match-all &self
       "iterate over rows"
       (range 0 $len 1 $i)
       (tuple-index $grid $i $r)
       (length $r $len-r)
       (match-all &self
         "iterate over values in row"
         (range 0 $len-r 1 $j)
         (tuple-index $r $j $v)
         (== $v $value)
         (make-tuple ($i $j) $index)
         (collect $index $indices)))
     (make-frozenset $indices $output)))
```

;; def ulcorner(patch: Patch) -> IntegerTuple:
;;     """ index of upper left corner """
;;     return tuple(map(min, zip(*toindices(patch))))
;; ```
;; (= (ulcorner $patch $output)
;;    (match-and &self
;;      "index of upper left corner"
;;      (toindices $patch $indices)
;;      (zip $indices $zipped)
;;      (map $zipped min-helper $mins)
;;      (make-tuple $mins $output)))
;; 
;; (= (min-helper $values $out)
;;    (match-and &self
;;      "find minimum value"
;;      (min $values $out)))
;; ```
```metta
(= (ulcorner $patch $output)
   (match-and &self
     "index of upper left corner"
     (toindices $patch $indices)
     (zip $indices $zipped)
     (map $zipped min-helper $mins)
     (make-tuple $mins $output)))

(= (min-helper $values $out)
   (match-and &self
     "find minimum value"
     (min $values $out)))
```

;; def urcorner(patch: Patch) -> IntegerTuple:
;;     """ index of upper right corner """
;;     return tuple(map(lambda ix: {0: min, 1: max}[ix[0]](ix[1]), enumerate(zip(*toindices(patch)))))
;; ```metta
;; (= (urcorner $patch $output)
;;    (match-and &self
;;      "index of upper right corner"
;;      (toindices $patch $indices)
;;      (transpose $indices $transposed)
;;      (enumerate $transposed $enumerated)
;;      (map $enumerated urcorner-helper $output)))
;; 
;; (= (urcorner-helper $ix $out)
;;    (match-and &self
;;      "helper for urcorner"
;;      (tuple-index $ix 0 $index)
;;      (tuple-index $ix 1 $values)
;;      (match-and &self
;;        "choose function based on index"
;;        (== $index 0)
;;        (min $values $out))
;;      (match-and &self
;;        "choose function based on index"
;;        (== $index 1)
;;        (max $values $out))))
;; ```
```metta
(= (urcorner $patch $output)
   (match-and &self
     "index of upper right corner"
     (toindices $patch $indices)
     (transpose $indices $transposed)
     (enumerate $transposed $enumerated)
     (map $enumerated urcorner-helper $output)))

(= (urcorner-helper $ix $out)
   (match-and &self
     "helper for urcorner"
     (tuple-index $ix 0 $index)
     (tuple-index $ix 1 $values)
     (match-and &self
       "choose function based on index"
       (== $index 0)
       (min $values $out))
     (match-and &self
       "choose function based on index"
       (== $index 1)
       (max $values $out))))
```

;; def llcorner(patch: Patch) -> IntegerTuple:
;;     """ index of lower left corner """
;;     return tuple(map(lambda ix: {0: max, 1: min}[ix[0]](ix[1]), enumerate(zip(*toindices(patch)))))
;; ```scheme
;; (= (llcorner $patch $output)
;;    (match-and &self
;;      "index of lower left corner"
;;      (toindices $patch $indices)
;;      (transpose $indices $transposed)
;;      (enumerate $transposed $enumerated)
;;      (map $enumerated llcorner-helper $output)))
;; 
;; (= (llcorner-helper $ix $out)
;;    (match-and &self
;;      "helper for lower left corner"
;;      (tuple-index $ix 0 $ix0)
;;      (tuple-index $ix 1 $ix1)
;;      (make-tuple (0 max) (1 min) $func-map)
;;      (tuple-index $func-map $ix0 $func)
;;      ($func $ix1 $out)))
;; ```
```scheme
(= (llcorner $patch $output)
   (match-and &self
     "index of lower left corner"
     (toindices $patch $indices)
     (transpose $indices $transposed)
     (enumerate $transposed $enumerated)
     (map $enumerated llcorner-helper $output)))

(= (llcorner-helper $ix $out)
   (match-and &self
     "helper for lower left corner"
     (tuple-index $ix 0 $ix0)
     (tuple-index $ix 1 $ix1)
     (make-tuple (0 max) (1 min) $func-map)
     (tuple-index $func-map $ix0 $func)
     ($func $ix1 $out)))
```

;; def lrcorner(patch: Patch) -> IntegerTuple:
;;     """ index of lower right corner """
;;     return tuple(map(max, zip(*toindices(patch))))
;; ```scheme
;; (= (lrcorner $patch $output)
;;    (match-and &self
;;      "index of lower right corner"
;;      (toindices $patch $indices)
;;      (transpose $indices $transposed)
;;      (map $transposed max $output)))
;; ```
```scheme
(= (lrcorner $patch $output)
   (match-and &self
     "index of lower right corner"
     (toindices $patch $indices)
     (transpose $indices $transposed)
     (map $transposed max $max-values) ;; Extracted map into a separate statement
     (collect $max-values $output))) ;; Use the extracted variable
```

;; def crop(grid: Grid, start: IntegerTuple, dims: IntegerTuple) -> Grid:
;;     """ subgrid specified by start and dimension """
;;     return tuple((r[start[1]:start[1] + dims[1]] for r in grid[start[0]:start[0] + dims[0]]))
;; ```metta
;; (= (crop $grid $start $dims $output)
;;    (match-and &self
;;      "subgrid specified by start and dimension"
;;      (tuple-index $start 0 $start-x)
;;      (tuple-index $start 1 $start-y)
;;      (tuple-index $dims 0 $dim-x)
;;      (tuple-index $dims 1 $dim-y)
;;      (+ $start-x $dim-x $end-x)
;;      (+ $start-y $dim-y $end-y)
;;      (match-all &self
;;        "iterate over rows in grid"
;;        (range $start-x $end-x 1 $i)
;;        (tuple-index $grid $i $r)
;;        (match-all &self
;;          "slice each row"
;;          (range $start-y $end-y 1 $j)
;;          (tuple-index $r $j $v)
;;          (collect $v $new-row))
;;        (make-tuple $new-row $sliced-row)
;;        (collect $sliced-row $sliced-rows))
;;      (make-tuple $sliced-rows $output)))
;; ```
```metta
(= (crop $grid $start $dims $output)
   (match-and &self
     "subgrid specified by start and dimension"
     (tuple-index $start 0 $start-x)
     (tuple-index $start 1 $start-y)
     (tuple-index $dims 0 $dim-x)
     (tuple-index $dims 1 $dim-y)
     (+ $start-x $dim-x $end-x)
     (+ $start-y $dim-y $end-y)
     (match-all &self
       "iterate over rows in grid"
       (range $start-x $end-x 1 $i)
       (tuple-index $grid $i $r)
       (match-all &self
         "slice each row"
         (range $start-y $end-y 1 $j)
         (tuple-index $r $j $v)
         (collect $v $new-row))
       (make-tuple $new-row $sliced-row)
       (collect $sliced-row $sliced-rows))
     (make-tuple $sliced-rows $output)))
```

;; def toindices(patch: Patch) -> Indices:
;;     """ indices of object cells """
;;     if len(patch) == 0:
;;         return frozenset()
;;     if isinstance(next(iter(patch))[1], tuple):
;;         return frozenset((index for value, index in patch))
;;     return patch
;; ```
;; (= (toindices $patch $output)
;;    (match-and &self
;;      "indices of object cells"
;;      (length $patch 0)
;;      (make-frozenset () $output)))
;; 
;; (= (toindices $patch $output)
;;    (match-and &self
;;      "indices of object cells"
;;      (not (length $patch 0))
;;      (next (iter $patch) $first)
;;      (tuple-index $first 1 $first-value)
;;      (is-tuple $first-value)
;;      (length $patch $len)
;;      (match-all &self
;;        "iterate over patch"
;;        (range 0 $len 1 $i)
;;        (tuple-index $patch $i $pair)
;;        (tuple-index $pair 0 $value)
;;        (tuple-index $pair 1 $index)
;;        (collect $index $indices))
;;      (make-frozenset $indices $output)))
;; 
;; (= (toindices $patch $output)
;;    (match-and &self
;;      "indices of object cells"
;;      (not (length $patch 0))
;;      (next (iter $patch) $first)
;;      (tuple-index $first 1 $first-value)
;;      (not (is-tuple $first-value))
;;      (var $output $patch)))
;; ```
```metta
(= (toindices $patch $output)
   (match-and &self
     "indices of object cells"
     (length $patch 0)
     (make-frozenset () $output)))

(= (toindices $patch $output)
   (match-and &self
     "indices of object cells"
     (not (length $patch 0))
     (iter $patch $iter-patch) ;; Extracted iter into a separate statement
     (next $iter-patch $first) ;; Use the extracted variable
     (tuple-index $first 1 $first-value)
     (is-tuple $first-value)
     (length $patch $len)
     (match-all &self
       "iterate over patch"
       (range 0 $len 1 $i)
       (tuple-index $patch $i $pair)
       (tuple-index $pair 0 $value)
       (tuple-index $pair 1 $index)
       (collect $index $indices))
     (make-frozenset $indices $output)))

(= (toindices $patch $output)
   (match-and &self
     "indices of object cells"
     (not (length $patch 0))
     (iter $patch $iter-patch) ;; Extracted iter into a separate statement
     (next $iter-patch $first) ;; Use the extracted variable
     (tuple-index $first 1 $first-value)
     (not (is-tuple $first-value))
     (var $output $patch)))
```

;; def recolor(value: Integer, patch: Patch) -> Object:
;;     """ recolor patch """
;;     return frozenset(((value, index) for index in toindices(patch)))
;; ```mettacode
;; (= (recolor $value $patch $output)
;;    (match-and &self
;;      "recolor patch"
;;      (toindices $patch $indices)
;;      (length $indices $len)
;;      (match-all &self
;;        "iterate over indices"
;;        (range 0 $len 1 $i)
;;        (tuple-index $indices $i $index)
;;        (make-tuple ($value $index) $pair)
;;        (collect $pair $pairs))
;;      (make-frozenset $pairs $output)))
;; ```
```mettacode
(= (recolor $value $patch $output)
   (match-and &self
     "recolor patch"
     (toindices $patch $indices)
     (length $indices $len)
     (match-all &self
       "iterate over indices"
       (range 0 $len 1 $i)
       (tuple-index $indices $i $index)
       (make-tuple $value $index $value-index) ;; Extracted $value $index into a separate statement
       (make-tuple ($value-index) $pair) ;; Use the extracted variable
       (collect $pair $pairs))
     (make-frozenset $pairs $output)))
```

;; def shift(patch: Patch, directions: IntegerTuple) -> Patch:
;;     """ shift patch """
;;     di, dj = directions
;;     if isinstance(next(iter(patch))[1], tuple):
;;         return frozenset(((value, (i + di, j + dj)) for value, (i, j) in patch))
;;     return frozenset(((i + di, j + dj) for i, j in patch))
;; ```
;; (= (shift $patch $directions $output)
;;    (match-and &self
;;      "shift patch"
;;      (tuple-index $directions 0 $di)
;;      (tuple-index $directions 1 $dj)
;;      (next-iter $patch $first)
;;      (tuple-index $first 1 $first-value)
;;      (is-tuple $first-value)
;;      (length $patch $len)
;;      (match-all &self
;;        "iterate over patch"
;;        (range 0 $len 1 $i)
;;        (tuple-index $patch $i $pair)
;;        (tuple-index $pair 0 $value)
;;        (tuple-index $pair 1 $coords)
;;        (tuple-index $coords 0 $i-coord)
;;        (tuple-index $coords 1 $j-coord)
;;        (+ $i-coord $di $new-i)
;;        (+ $j-coord $dj $new-j)
;;        (make-tuple ($value (make-tuple ($new-i $new-j))) $new-pair)
;;        (collect $new-pair $new-patch))
;;      (make-frozenset $new-patch $output)))
;; 
;; (= (shift $patch $directions $output)
;;    (match-and &self
;;      "shift patch"
;;      (tuple-index $directions 0 $di)
;;      (tuple-index $directions 1 $dj)
;;      (not (is-tuple (tuple-index (next-iter $patch) 1)))
;;      (length $patch $len)
;;      (match-all &self
;;        "iterate over patch"
;;        (range 0 $len 1 $i)
;;        (tuple-index $patch $i $coords)
;;        (tuple-index $coords 0 $i-coord)
;;        (tuple-index $coords 1 $j-coord)
;;        (+ $i-coord $di $new-i)
;;        (+ $j-coord $dj $new-j)
;;        (make-tuple ($new-i $new-j) $new-coords)
;;        (collect $new-coords $new-patch))
;;      (make-frozenset $new-patch $output)))
;; ```
```metta
(= (shift $patch $directions $output)
   (match-and &self
     "shift patch"
     (tuple-index $directions 0 $di)
     (tuple-index $directions 1 $dj)
     (next-iter $patch $first)
     (tuple-index $first 1 $first-value)
     (is-tuple $first-value)
     (length $patch $len)
     (match-all &self
       "iterate over patch"
       (range 0 $len 1 $i)
       (tuple-index $patch $i $pair)
       (tuple-index $pair 0 $value)
       (tuple-index $pair 1 $coords)
       (tuple-index $coords 0 $i-coord)
       (tuple-index $coords 1 $j-coord)
       (+ $i-coord $di $new-i)
       (+ $j-coord $dj $new-j)
       (make-tuple ($new-i $new-j) $new-coords)
       (make-tuple ($value $new-coords) $new-pair)
       (collect $new-pair $new-patch))
     (make-frozenset $new-patch $output)))

(= (shift $patch $directions $output)
   (match-and &self
     "shift patch"
     (tuple-index $directions 0 $di)
     (tuple-index $directions 1 $dj)
     (next-iter $patch $first)
     (tuple-index $first 1 $first-value)
     (not (is-tuple $first-value))
     (length $patch $len)
     (match-all &self
       "iterate over patch"
       (range 0 $len 1 $i)
       (tuple-index $patch $i $coords)
       (tuple-index $coords 0 $i-coord)
       (tuple-index $coords 1 $j-coord)
       (+ $i-coord $di $new-i)
       (+ $j-coord $dj $new-j)
       (make-tuple ($new-i $new-j) $new-coords)
       (collect $new-coords $new-patch))
     (make-frozenset $new-patch $output)))
```

;; def normalize(patch: Patch) -> Patch:
;;     """ moves upper left corner to origin """
;;     return shift(patch, (-uppermost(patch), -leftmost(patch)))
;; ```metta
;; (= (normalize $patch $output)
;;    (match-and &self
;;      "moves upper left corner to origin"
;;      (uppermost $patch $uppermost-val)
;;      (leftmost $patch $leftmost-val)
;;      (- 0 $uppermost-val $neg-uppermost)
;;      (- 0 $leftmost-val $neg-leftmost)
;;      (make-tuple ($neg-uppermost $neg-leftmost) $shift-tuple)
;;      (shift $patch $shift-tuple $output)))
;; ```
```metta
(= (normalize $patch $output)
   (match-and &self
     "moves upper left corner to origin"
     (uppermost $patch $uppermost-val)
     (leftmost $patch $leftmost-val)
     (- 0 $uppermost-val $neg-uppermost)
     (- 0 $leftmost-val $neg-leftmost)
     (make-tuple ($neg-uppermost $neg-leftmost) $shift-tuple)
     (shift $patch $shift-tuple $output)))
```

;; def dneighbors(loc: IntegerTuple) -> Indices:
;;     """ directly adjacent indices """
;;     return frozenset({(loc[0] - 1, loc[1]), (loc[0] + 1, loc[1]), (loc[0], loc[1] - 1), (loc[0], loc[1] + 1)})
;; ```
;; (= (dneighbors $loc $indices)
;;    (match-and &self
;;      "directly adjacent indices"
;;      (tuple-index $loc 0 $x)
;;      (tuple-index $loc 1 $y)
;;      (- $x 1 $x1)
;;      (+ $x 1 $x2)
;;      (- $y 1 $y1)
;;      (+ $y 1 $y2)
;;      (make-tuple ($x1 $y) $t1)
;;      (make-tuple ($x2 $y) $t2)
;;      (make-tuple ($x $y1) $t3)
;;      (make-tuple ($x $y2) $t4)
;;      (make-frozenset ($t1 $t2 $t3 $t4) $indices)))
;; ```
```metta
(= (dneighbors $loc $indices)
   (match-and &self
     "directly adjacent indices"
     (tuple-index $loc 0 $x)
     (tuple-index $loc 1 $y)
     (- $x 1 $x1)
     (+ $x 1 $x2)
     (- $y 1 $y1)
     (+ $y 1 $y2)
     (make-tuple $x1 $y $t1) ;; Extracted make-tuple into separate statements
     (make-tuple $x2 $y $t2)
     (make-tuple $x $y1 $t3)
     (make-tuple $x $y2 $t4)
     (make-frozenset ($t1 $t2 $t3 $t4) $indices)))
```

;; def ineighbors(loc: IntegerTuple) -> Indices:
;;     """ diagonally adjacent indices """
;;     return frozenset({(loc[0] - 1, loc[1] - 1), (loc[0] - 1, loc[1] + 1), (loc[0] + 1, loc[1] - 1), (loc[0] + 1, loc[1] + 1)})
;; ```
;; (= (ineighbors $loc $indices)
;;    (match-and &self
;;      "diagonally adjacent indices"
;;      (tuple-index $loc 0 $x)
;;      (tuple-index $loc 1 $y)
;;      (- $x 1 $x1)
;;      (- $y 1 $y1)
;;      (+ $y 1 $y2)
;;      (+ $x 1 $x2)
;;      (make-tuple ($x1 $y1) $t1)
;;      (make-tuple ($x1 $y2) $t2)  
;;      (make-tuple ($x2 $y1) $t3)
;;      (make-tuple ($x2 $y2) $t4)
;;      (make-frozenset ($t1 $t2 $t3 $t4) $indices)))
;; ```
```
(= (ineighbors $loc $indices)
   (match-and &self
     "diagonally adjacent indices"
     (tuple-index $loc 0 $x)
     (tuple-index $loc 1 $y)
     (- $x 1 $x1)
     (- $y 1 $y1)
     (+ $y 1 $y2)
     (+ $x 1 $x2)
     (make-tuple ($x1 $y1) $t1)
     (make-tuple ($x1 $y2) $t2)
     (make-tuple ($x2 $y1) $t3)
     (make-tuple ($x2 $y2) $t4)
     (make-frozenset ($t1 $t2 $t3 $t4) $indices)))
```

;; def neighbors(loc: IntegerTuple) -> Indices:
;;     """ adjacent indices """
;;     return dneighbors(loc) | ineighbors(loc)
;; ```metta
;; (= (neighbors $loc $output)
;;    (match-and &self
;;      "adjacent indices"
;;      (dneighbors $loc $dneighbors-output)
;;      (ineighbors $loc $ineighbors-output)
;;      (union $dneighbors-output $ineighbors-output $output)))
;; ```
```metta
(= (neighbors $loc $output)
   (match-and &self
     "adjacent indices"
     (dneighbors $loc $dneighbors-output)
     (ineighbors $loc $ineighbors-output)
     (union $dneighbors-output $ineighbors-output $union-output)
     (assign $union-output $output)))
```

;; def objects(grid: Grid, univalued: Boolean, diagonal: Boolean, without_bg: Boolean) -> Objects:
;;     """ objects occurring on the grid """
;;     bg = mostcolor(grid) if without_bg else None
;;     objs = set()
;;     occupied = set()
;;     h, w = (len(grid), len(grid[0]))
;;     unvisited = asindices(grid)
;;     diagfun = neighbors if diagonal else dneighbors
;;     for loc in unvisited:
;;         if loc in occupied:
;;             continue
;;         val = grid[loc[0]][loc[1]]
;;         if val == bg:
;;             continue
;;         obj = {(val, loc)}
;;         cands = {loc}
;;         while len(cands) > 0:
;;             neighborhood = set()
;;             for cand in cands:
;;                 v = grid[cand[0]][cand[1]]
;;                 if val == v if univalued else v != bg:
;;                     obj.add((v, cand))
;;                     occupied.add(cand)
;;                     neighborhood |= {(i, j) for i, j in diagfun(cand) if 0 <= i < h and 0 <= j < w}
;;             cands = neighborhood - occupied
;;         objs.add(frozenset(obj))
;;     return frozenset(objs)
;; ```metta
;; (= (objects $grid $univalued $diagonal $without-bg $output)
;;    (match-and &self
;;      "objects occurring on the grid"
;;      (if $without-bg
;;          (mostcolor $grid $bg)
;;          (var $bg nil))
;;      (make-set () $objs)
;;      (make-set () $occupied)
;;      (length $grid $h)
;;      (tuple-index $grid 0 $first-row)
;;      (length $first-row $w)
;;      (asindices $grid $unvisited)
;;      (if $diagonal
;;          (var $diagfun neighbors)
;;          (var $diagfun dneighbors))
;;      (length $unvisited $len-unvisited)
;;      (match-all &self
;;        "iterate over unvisited locations"
;;        (range 0 $len-unvisited 1 $i)
;;        (tuple-index $unvisited $i $loc)
;;        (not (contains $occupied $loc))
;;        (tuple-index $loc 0 $loc-x)
;;        (tuple-index $loc 1 $loc-y)
;;        (tuple-index $grid $loc-x $row)
;;        (tuple-index $row $loc-y $val)
;;        (not (== $val $bg))
;;        (make-set ((make-tuple ($val $loc))) $obj)
;;        (make-set ($loc) $cands)
;;        (objects-helper $grid $univalued $bg $diagfun $h $w $val $obj $cands $occupied $new-obj $new-occupied)
;;        (add-to-set $objs (make-frozenset $new-obj) $objs-updated))
;;      (make-frozenset $objs-updated $output)))
;; 
;; (= (objects-helper $grid $univalued $bg $diagfun $h $w $val $obj $cands $occupied $new-obj $new-occupied)
;;    (match-and &self
;;      "process candidates"
;;      (length $cands $len-cands)
;;      (if (> $len-cands 0)
;;          (make-set () $neighborhood)
;;          (var $neighborhood nil))
;;      (match-all &self
;;        "iterate over candidates"
;;        (range 0 $len-cands 1 $j)
;;        (tuple-index $cands $j $cand)
;;        (tuple-index $cand 0 $cand-x)
;;        (tuple-index $cand 1 $cand-y)
;;        (tuple-index $grid $cand-x $cand-row)
;;        (tuple-index $cand-row $cand-y $v)
;;        (if $univalued
;;            (== $val $v)
;;            (not (== $v $bg)))
;;        (add-to-set $obj (make-tuple ($v $cand)) $obj-updated)
;;        (add-to-set $occupied $cand $occupied-updated)
;;        (diagfun $cand $neighbors)
;;        (length $neighbors $len-neighbors)
;;        (match-all &self
;;          "iterate over neighbors"
;;          (range 0 $len-neighbors 1 $k)
;;          (tuple-index $neighbors $k $neighbor)
;;          (tuple-index $neighbor 0 $i)
;;          (tuple-index $neighbor 1 $j)
;;          (and (>= $i 0) (< $i $h) (>= $j 0) (< $j $w))
;;          (add-to-set $neighborhood $neighbor $neighborhood-updated)))
;;      (set-difference $neighborhood-updated $occupied-updated $new-cands)
;;      (objects-helper $grid $univalued $bg $diagfun $h $w $val $obj-updated $new-cands $occupied-updated $new-obj $new-occupied)))
;; ```
```metta
(= (objects $grid $univalued $diagonal $without-bg $output)
   (match-and &self
     "objects occurring on the grid"
     (if $without-bg
         (mostcolor $grid $bg)
         (var $bg nil))
     (make-set () $objs)
     (make-set () $occupied)
     (length $grid $h)
     (tuple-index $grid 0 $first-row)
     (length $first-row $w)
     (asindices $grid $unvisited)
     (if $diagonal
         (var $diagfun neighbors)
         (var $diagfun dneighbors))
     (length $unvisited $len-unvisited)
     (match-all &self
       "iterate over unvisited locations"
       (range 0 $len-unvisited 1 $i)
       (tuple-index $unvisited $i $loc)
       (not (contains $occupied $loc))
       (tuple-index $loc 0 $loc-x)
       (tuple-index $loc 1 $loc-y)
       (tuple-index $grid $loc-x $row)
       (tuple-index $row $loc-y $val)
       (not (== $val $bg))
       (make-tuple ($val $loc) $tuple-val-loc)
       (make-set ($tuple-val-loc) $obj)
       (make-set ($loc) $cands)
       (objects-helper $grid $univalued $bg $diagfun $h $w $val $obj $cands $occupied $new-obj $new-occupied)
       (make-frozenset $new-obj $frozenset-new-obj)
       (add-to-set $objs $frozenset-new-obj $objs-updated))
     (make-frozenset $objs-updated $output)))

(= (objects-helper $grid $univalued $bg $diagfun $h $w $val $obj $cands $occupied $new-obj $new-occupied)
   (match-and &self
     "process candidates"
     (length $cands $len-cands)
     (if (> $len-cands 0)
         (make-set () $neighborhood)
         (var $neighborhood nil))
     (match-all &self
       "iterate over candidates"
       (range 0 $len-cands 1 $j)
       (tuple-index $cands $j $cand)
       (tuple-index $cand 0 $cand-x)
       (tuple-index $cand 1 $cand-y)
       (tuple-index $grid $cand-x $cand-row)
       (tuple-index $cand-row $cand-y $v)
       (if $univalued
           (== $val $v)
           (not (== $v $bg)))
       (make-tuple ($v $cand) $tuple-v-cand)
       (add-to-set $obj $tuple-v-cand $obj-updated)
       (add-to-set $occupied $cand $occupied-updated)
       (diagfun $cand $neighbors)
       (length $neighbors $len-neighbors)
       (match-all &self
         "iterate over neighbors"
         (range 0 $len-neighbors 1 $k)
         (tuple-index $neighbors $k $neighbor)
         (tuple-index $neighbor 0 $i)
         (tuple-index $neighbor 1 $j)
         (and (>= $i 0) (< $i $h) (>= $j 0) (< $j $w))
         (add-to-set $neighborhood $neighbor $neighborhood-updated)))
     (set-difference $neighborhood-updated $occupied-updated $new-cands)
     (objects-helper $grid $univalued $bg $diagfun $h $w $val $obj-updated $new-cands $occupied-updated $new-obj $new-occupied)))
```

;; def partition(grid: Grid) -> Objects:
;;     """ each cell with the same value part of the same object """
;;     return frozenset((frozenset(((v, (i, j)) for i, r in enumerate(grid) for j, v in enumerate(r) if v == value)) for value in palette(grid)))
;; ```metta
;; (= (partition $grid $output)
;;    (match-and &self
;;      "each cell with the same value part of the same object"
;;      (palette $grid $palette)
;;      (length $palette $palette-len)
;;      (match-all &self
;;        "iterate over palette values"
;;        (range 0 $palette-len 1 $k)
;;        (tuple-index $palette $k $value)
;;        (length $grid $grid-len)
;;        (match-all &self
;;          "iterate over grid rows"
;;          (range 0 $grid-len 1 $i)
;;          (tuple-index $grid $i $r)
;;          (length $r $row-len)
;;          (match-all &self
;;            "iterate over values in row"
;;            (range 0 $row-len 1 $j)
;;            (tuple-index $r $j $v)
;;            (== $v $value)
;;            (make-tuple ($v (make-tuple $i $j)) $cell)
;;            (collect $cell $cells)))
;;        (make-frozenset $cells $object)
;;        (collect $object $objects)))
;;      (make-frozenset $objects $output)))
;; ```
```metta
(= (partition $grid $output)
   (match-and &self
     "each cell with the same value part of the same object"
     (palette $grid $palette)
     (length $palette $palette-len)
     (match-all &self
       "iterate over palette values"
       (range 0 $palette-len 1 $k)
       (tuple-index $palette $k $value)
       (length $grid $grid-len)
       (match-all &self
         "iterate over grid rows"
         (range 0 $grid-len 1 $i)
         (tuple-index $grid $i $r)
         (length $r $row-len)
         (match-all &self
           "iterate over values in row"
           (range 0 $row-len 1 $j)
           (tuple-index $r $j $v)
           (== $v $value)
           (make-tuple $i $j $index) ;; Extracted make-tuple into a separate statement
           (make-tuple ($v $index) $cell) ;; Use the extracted variable
           (collect $cell $cells)))
       (make-frozenset $cells $object)
       (collect $object $objects)))
     (make-frozenset $objects $output)))
```

;; def fgpartition(grid: Grid) -> Objects:
;;     """ each cell with the same value part of the same object without background """
;;     return frozenset((frozenset(((v, (i, j)) for i, r in enumerate(grid) for j, v in enumerate(r) if v == value)) for value in palette(grid) - {mostcolor(grid)}))
;; ```metta
;; (= (fgpartition $grid $output)
;;    (match-and &self
;;      "each cell with the same value part of the same object without background"
;;      (palette $grid $palette)
;;      (mostcolor $grid $most-color)
;;      (difference $palette (make-set ($most-color)) $filtered-palette)
;;      (length $filtered-palette $len)
;;      (match-all &self
;;        "iterate over unique values in palette"
;;        (range 0 $len 1 $k)
;;        (tuple-index $filtered-palette $k $value)
;;        (length $grid $grid-len)
;;        (match-all &self
;;          "iterate over rows"
;;          (range 0 $grid-len 1 $i)
;;          (tuple-index $grid $i $r)
;;          (length $r $row-len)
;;          (match-all &self
;;            "iterate over values in row"
;;            (range 0 $row-len 1 $j)
;;            (tuple-index $r $j $v)
;;            (== $v $value)
;;            (make-tuple ($v (make-tuple ($i $j))) $cell)
;;            (collect $cell $cells)))
;;        (make-frozenset $cells $object)
;;        (collect $object $objects))
;;      (make-frozenset $objects $output)))
;; ```
```metta
(= (fgpartition $grid $output)
   (match-and &self
     "each cell with the same value part of the same object without background"
     (palette $grid $palette)
     (mostcolor $grid $most-color)
     (make-set ($most-color) $most-color-set) ;; Extracted make-set into a separate statement
     (difference $palette $most-color-set $filtered-palette) ;; Use the extracted variable
     (length $filtered-palette $len)
     (match-all &self
       "iterate over unique values in palette"
       (range 0 $len 1 $k)
       (tuple-index $filtered-palette $k $value)
       (length $grid $grid-len)
       (match-all &self
         "iterate over rows"
         (range 0 $grid-len 1 $i)
         (tuple-index $grid $i $r)
         (length $r $row-len)
         (match-all &self
           "iterate over values in row"
           (range 0 $row-len 1 $j)
           (tuple-index $r $j $v)
           (== $v $value)
           (make-tuple ($i $j) $position) ;; Extracted make-tuple into a separate statement
           (make-tuple ($v $position) $cell) ;; Use the extracted variable
           (collect $cell $cells)))
       (make-frozenset $cells $object)
       (collect $object $objects))
     (make-frozenset $objects $output)))
```

;; def uppermost(patch: Patch) -> Integer:
;;     """ row index of uppermost occupied cell """
;;     return min((i for i, j in toindices(patch)))
;; ```
;; (= (uppermost $patch $output)
;;    (match-and &self
;;      "row index of uppermost occupied cell"
;;      (toindices $patch $indices)
;;      (length $indices $len)
;;      (match-all &self
;;        "iterate over indices"
;;        (range 0 $len 1 $i)
;;        (tuple-index $indices $i $pair)
;;        (tuple-index $pair 0 $row-index)
;;        (collect $row-index $row-indices))
;;      (min $row-indices $output)))
;; ```
```metta
(= (uppermost $patch $output)
   (match-and &self
     "row index of uppermost occupied cell"
     (toindices $patch $indices)
     (length $indices $len)
     (match-all &self
       "iterate over indices"
       (range 0 $len 1 $i)
       (tuple-index $indices $i $pair)
       (tuple-index $pair 0 $row-index)
       (collect $row-index $row-indices))
     (min $row-indices $min-output)
     (assign $min-output $output)))
```

;; def lowermost(patch: Patch) -> Integer:
;;     """ row index of lowermost occupied cell """
;;     return max((i for i, j in toindices(patch)))
;; ``` 
;; (= (lowermost $patch $output)
;;    (match-and &self
;;      "row index of lowermost occupied cell"
;;      (toindices $patch $indices)
;;      (length $indices $len)
;;      (match-all &self
;;        "iterate over indices"
;;        (range 0 $len 1 $i)
;;        (tuple-index $indices $i $pair)
;;        (tuple-index $pair 0 $row-index)
;;        (collect $row-index $row-indices))
;;      (max $row-indices $output)))
;; ```
``` 
(= (lowermost $patch $output)
   (match-and &self
     "row index of lowermost occupied cell"
     (toindices $patch $indices)
     (length $indices $len)
     (match-all &self
       "iterate over indices"
       (range 0 $len 1 $i)
       (tuple-index $indices $i $pair)
       (tuple-index $pair 0 $row-index)
       (collect $row-index $row-indices))
     (max $row-indices $output)))
```

;; def leftmost(patch: Patch) -> Integer:
;;     """ column index of leftmost occupied cell """
;;     return min((j for i, j in toindices(patch)))
;; ```
;; (= (leftmost $patch $output)
;;    (match-and &self
;;      "column index of leftmost occupied cell"
;;      (toindices $patch $indices)
;;      (length $indices $len)
;;      (match-all &self
;;        "iterate over indices"
;;        (range 0 $len 1 $i)
;;        (tuple-index $indices $i $pair)
;;        (tuple-index $pair 1 $j)
;;        (collect $j $columns))
;;      (min $columns $output)))
;; ```
```metta
(= (leftmost $patch $output)
   (match-and &self
     "column index of leftmost occupied cell"
     (toindices $patch $indices)
     (length $indices $len)
     (match-all &self
       "iterate over indices"
       (range 0 $len 1 $i)
       (tuple-index $indices $i $pair)
       (tuple-index $pair 1 $j)
       (collect $j $columns))
     (min $columns $output)))
```

;; def rightmost(patch: Patch) -> Integer:
;;     """ column index of rightmost occupied cell """
;;     return max((j for i, j in toindices(patch)))
;; ```metta
;; (= (rightmost $patch $output)
;;    (match-and &self
;;      "column index of rightmost occupied cell"
;;      (toindices $patch $indices)
;;      (length $indices $len)
;;      (match-all &self
;;        "iterate over indices"
;;        (range 0 $len 1 $i)
;;        (tuple-index $indices $i $pair)
;;        (tuple-index $pair 1 $j)
;;        (collect $j $columns))
;;      (max $columns $output)))
;; ```
```metta
(= (rightmost $patch $output)
   (match-and &self
     "column index of rightmost occupied cell"
     (toindices $patch $indices)
     (length $indices $len)
     (match-all &self
       "iterate over indices"
       (range 0 $len 1 $i)
       (tuple-index $indices $i $pair)
       (tuple-index $pair 1 $j)
       (collect $j $columns))
     (max $columns $output)))
```

;; def square(piece: Piece) -> Boolean:
;;     """ whether the piece forms a square """
;;     return len(piece) == len(piece[0]) if isinstance(piece, tuple) else height(piece) * width(piece) == len(piece) and height(piece) == width(piece)
;; ```
;; (= (square $piece $output)
;;    (match-and &self
;;      "whether the piece forms a square"
;;      (is-tuple $piece)
;;      (length $piece $len)
;;      (tuple-index $piece 0 $first-row)
;;      (length $first-row $first-row-len)
;;      (== $len $first-row-len $output)))
;; 
;; (= (square $piece $output)
;;    (match-and &self
;;      "whether the piece forms a square"
;;      (not (is-tuple $piece))
;;      (height $piece $height)
;;      (width $piece $width)
;;      (* $height $width $area)
;;      (length $piece $len)
;;      (== $area $len)
;;      (== $height $width $output)))
;; ```
```
(= (square $piece $output)
   (match-and &self
     "whether the piece forms a square"
     (is-tuple $piece)
     (length $piece $len)
     (tuple-index $piece 0 $first-row)
     (length $first-row $first-row-len)
     (== $len $first-row-len $output)))

(= (square $piece $output)
   (match-and &self
     "whether the piece forms a square"
     (not (is-tuple $piece))
     (height $piece $height)
     (width $piece $width)
     (* $height $width $area)
     (length $piece $len)
     (== $area $len)
     (== $height $width $output)))
```

;; def vline(patch: Patch) -> Boolean:
;;     """ whether the piece forms a vertical line """
;;     return height(patch) == len(patch) and width(patch) == 1
;; ```
;; (= (vline $patch $output)
;;    (match-and &self
;;      "whether the piece forms a vertical line"
;;      (height $patch $height)
;;      (length $patch $len)
;;      (== $height $len)
;;      (width $patch 1)
;;      (var $output true)))
;; ```
```metta
(= (vline $patch $output)
   (match-and &self
     "whether the piece forms a vertical line"
     (height $patch $height)
     (length $patch $len)
     (== $height $len)
     (width $patch $width) ;; Extracted width into a separate statement
     (== $width 1) ;; Use the extracted variable
     (var $output true)))
```

;; def hline(patch: Patch) -> Boolean:
;;     """ whether the piece forms a horizontal line """
;;     return width(patch) == len(patch) and height(patch) == 1
;; ```
;; (= (hline $patch $output)
;;    (match-and &self
;;      "whether the piece forms a horizontal line"
;;      (width $patch $width)
;;      (length $patch $len)
;;      (== $width $len)
;;      (height $patch 1)
;;      (var $output true)))
;; 
;; (= (hline $patch $output)
;;    (match-and &self
;;      "whether the piece forms a horizontal line"
;;      (not (width $patch $width))
;;      (not (length $patch $len))
;;      (not (== $width $len))
;;      (not (height $patch 1))
;;      (var $output false)))
;; ```
```metta
(= (hline $patch $output)
   (match-and &self
     "whether the piece forms a horizontal line"
     (width $patch $width)
     (length $patch $len)
     (== $width $len)
     (height $patch 1)
     (var $output true)))

(= (hline $patch $output)
   (match-and &self
     "whether the piece forms a horizontal line"
     (width $patch $width)
     (length $patch $len)
     (== $width $len $equal-width-len) ;; Extracted equality check into a separate statement
     (not $equal-width-len $not-equal-width-len) ;; Use the extracted variable
     (height $patch $height)
     (== $height 1 $height-check) ;; Extracted height check into a separate statement
     (not $height-check $not-height-check) ;; Use the extracted variable
     (or $not-equal-width-len $not-height-check $not-line) ;; Combine conditions
     (var $output $not-line)))
```

;; def hmatching(a: Patch, b: Patch) -> Boolean:
;;     """ whether there exists a row for which both patches have cells """
;;     return len(set((i for i, j in toindices(a))) & set((i for i, j in toindices(b)))) > 0
;; ```
;; (= (hmatching $a $b $output)
;;    (match-and &self
;;      "whether there exists a row for which both patches have cells"
;;      (toindices $a $indices-a)
;;      (toindices $b $indices-b)
;;      (length $indices-a $len-a)
;;      (length $indices-b $len-b)
;;      (match-all &self
;;        "collect row indices from patch a"
;;        (range 0 $len-a 1 $i)
;;        (tuple-index $indices-a $i $index-a)
;;        (tuple-index $index-a 0 $row-a)
;;        (collect $row-a $rows-a))
;;      (match-all &self
;;        "collect row indices from patch b"
;;        (range 0 $len-b 1 $j)
;;        (tuple-index $indices-b $j $index-b)
;;        (tuple-index $index-b 0 $row-b)
;;        (collect $row-b $rows-b))
;;      (make-set $rows-a $set-a)
;;      (make-set $rows-b $set-b)
;;      (intersection $set-a $set-b $common-rows)
;;      (length $common-rows $common-len)
;;      (> $common-len 0 $output)))
;; ```
```metta
(= (hmatching $a $b $output)
   (match-and &self
     "whether there exists a row for which both patches have cells"
     (toindices $a $indices-a)
     (toindices $b $indices-b)
     (length $indices-a $len-a)
     (length $indices-b $len-b)
     (match-all &self
       "collect row indices from patch a"
       (range 0 $len-a 1 $i)
       (tuple-index $indices-a $i $index-a)
       (tuple-index $index-a 0 $row-a)
       (collect $row-a $rows-a))
     (match-all &self
       "collect row indices from patch b"
       (range 0 $len-b 1 $j)
       (tuple-index $indices-b $j $index-b)
       (tuple-index $index-b 0 $row-b)
       (collect $row-b $rows-b))
     (make-set $rows-a $set-a)
     (make-set $rows-b $set-b)
     (intersection $set-a $set-b $common-rows)
     (length $common-rows $common-len)
     (> $common-len 0 $output)))
```

;; def vmatching(a: Patch, b: Patch) -> Boolean:
;;     """ whether there exists a column for which both patches have cells """
;;     return len(set((j for i, j in toindices(a))) & set((j for i, j in toindices(b)))) > 0
;; ```metta
;; (= (vmatching $a $b $output)
;;    (match-and &self
;;      "whether there exists a column for which both patches have cells"
;;      (toindices $a $indices-a)
;;      (toindices $b $indices-b)
;;      (length $indices-a $len-a)
;;      (match-all &self
;;        "iterate over indices in a"
;;        (range 0 $len-a 1 $i)
;;        (tuple-index $indices-a $i $pair-a)
;;        (tuple-index $pair-a 1 $j-a)
;;        (collect $j-a $columns-a))
;;      (length $indices-b $len-b)
;;      (match-all &self
;;        "iterate over indices in b"
;;        (range 0 $len-b 1 $i)
;;        (tuple-index $indices-b $i $pair-b)
;;        (tuple-index $pair-b 1 $j-b)
;;        (collect $j-b $columns-b))
;;      (make-set $columns-a $set-a)
;;      (make-set $columns-b $set-b)
;;      (intersection $set-a $set-b $intersection)
;;      (length $intersection $intersection-len)
;;      (> $intersection-len 0 $output)))
;; ```
```metta
(= (vmatching $a $b $output)
   (match-and &self
     "whether there exists a column for which both patches have cells"
     (toindices $a $indices-a)
     (toindices $b $indices-b)
     (length $indices-a $len-a)
     (match-all &self
       "iterate over indices in a"
       (range 0 $len-a 1 $i)
       (tuple-index $indices-a $i $pair-a)
       (tuple-index $pair-a 1 $j-a)
       (collect $j-a $columns-a))
     (length $indices-b $len-b)
     (match-all &self
       "iterate over indices in b"
       (range 0 $len-b 1 $i)
       (tuple-index $indices-b $i $pair-b)
       (tuple-index $pair-b 1 $j-b)
       (collect $j-b $columns-b))
     (make-set $columns-a $set-a)
     (make-set $columns-b $set-b)
     (intersection $set-a $set-b $intersection)
     (length $intersection $intersection-len)
     (> $intersection-len 0 $output)))
```

;; def manhattan(a: Patch, b: Patch) -> Integer:
;;     """ closest manhattan distance between two patches """
;;     return min((abs(ai - bi) + abs(aj - bj) for ai, aj in toindices(a) for bi, bj in toindices(b)))
;; ```metta
;; (= (manhattan $a $b $output)
;;    (match-and &self
;;      "closest manhattan distance between two patches"
;;      (toindices $a $a-indices)
;;      (toindices $b $b-indices)
;;      (length $a-indices $len-a)
;;      (length $b-indices $len-b)
;;      (match-all &self
;;        "iterate over indices of a"
;;        (range 0 $len-a 1 $i)
;;        (tuple-index $a-indices $i $a-index)
;;        (tuple-index $a-index 0 $ai)
;;        (tuple-index $a-index 1 $aj)
;;        (match-all &self
;;          "iterate over indices of b"
;;          (range 0 $len-b 1 $j)
;;          (tuple-index $b-indices $j $b-index)
;;          (tuple-index $b-index 0 $bi)
;;          (tuple-index $b-index 1 $bj)
;;          (- $ai $bi $diff-i)
;;          (abs $diff-i $abs-i)
;;          (- $aj $bj $diff-j)
;;          (abs $diff-j $abs-j)
;;          (+ $abs-i $abs-j $distance)
;;          (collect $distance $distances)))
;;      (min $distances $output)))
;; ```
```metta
(= (manhattan $a $b $output)
   (match-and &self
     "closest manhattan distance between two patches"
     (toindices $a $a-indices)
     (toindices $b $b-indices)
     (length $a-indices $len-a)
     (length $b-indices $len-b)
     (match-all &self
       "iterate over indices of a"
       (range 0 $len-a 1 $i)
       (tuple-index $a-indices $i $a-index)
       (tuple-index $a-index 0 $ai)
       (tuple-index $a-index 1 $aj)
       (match-all &self
         "iterate over indices of b"
         (range 0 $len-b 1 $j)
         (tuple-index $b-indices $j $b-index)
         (tuple-index $b-index 0 $bi)
         (tuple-index $b-index 1 $bj)
         (- $ai $bi $diff-i)
         (abs $diff-i $abs-i)
         (- $aj $bj $diff-j)
         (abs $diff-j $abs-j)
         (+ $abs-i $abs-j $distance)
         (collect $distance $distances)))
     (min $distances $output)))
```

;; def adjacent(a: Patch, b: Patch) -> Boolean:
;;     """ whether two patches are adjacent """
;;     return manhattan(a, b) == 1
;; ```
;; (= (adjacent $a $b $output)
;;    (match-and &self
;;      "whether two patches are adjacent"
;;      (manhattan $a $b $distance)
;;      (== $distance 1 $output)))
;; ```
```metta
(= (adjacent $a $b $output)
   (match-and &self
     "whether two patches are adjacent"
     (manhattan $a $b $distance)
     (== $distance 1 $output)))
```

;; def bordering(patch: Patch, grid: Grid) -> Boolean:
;;     """ whether a patch is adjacent to a grid border """
;;     return uppermost(patch) == 0 or leftmost(patch) == 0 or lowermost(patch) == len(grid) - 1 or (rightmost(patch) == len(grid[0]) - 1)
;; ```metta
;; (= (bordering $patch $grid $output)
;;    (match-and &self
;;      "whether a patch is adjacent to a grid border"
;;      (uppermost $patch $uppermost)
;;      (leftmost $patch $leftmost)
;;      (lowermost $patch $lowermost)
;;      (rightmost $patch $rightmost)
;;      (length $grid $grid-len)
;;      (- $grid-len 1 $grid-len-1)
;;      (tuple-index $grid 0 $first-row)
;;      (length $first-row $first-row-len)
;;      (- $first-row-len 1 $first-row-len-1)
;;      (or (== $uppermost 0)
;;          (== $leftmost 0)
;;          (== $lowermost $grid-len-1)
;;          (== $rightmost $first-row-len-1))
;;      (var $output true)))
;; ```
```metta
(= (bordering $patch $grid $output)
   (match-and &self
     "whether a patch is adjacent to a grid border"
     (uppermost $patch $uppermost)
     (leftmost $patch $leftmost)
     (lowermost $patch $lowermost)
     (rightmost $patch $rightmost)
     (length $grid $grid-len)
     (- $grid-len 1 $grid-len-1)
     (tuple-index $grid 0 $first-row)
     (length $first-row $first-row-len)
     (- $first-row-len 1 $first-row-len-1)
     (== $lowermost $grid-len-1 $lowermost-equals)
     (== $rightmost $first-row-len-1 $rightmost-equals)
     (or (== $uppermost 0)
         (== $leftmost 0)
         $lowermost-equals
         $rightmost-equals)
     (var $output true)))
```

;; def centerofmass(patch: Patch) -> IntegerTuple:
;;     """ center of mass """
;;     return tuple(map(lambda x: sum(x) // len(patch), zip(*toindices(patch))))
;; ```
;; (= (centerofmass $patch $output)
;;    (match-and &self
;;      "center of mass"
;;      (toindices $patch $indices)
;;      (zip $indices $zipped)
;;      (map $zipped sum-helper $sums)
;;      (length $patch $len)
;;      (map $sums (divide-by-len $len) $averages)
;;      (make-tuple $averages $output)))
;; 
;; (= (sum-helper $x $out)
;;    (match-and &self
;;      "sum each item"
;;      (sum $x $out)))
;; 
;; (= (divide-by-len $len $x $out)
;;    (match-and &self
;;      "divide by length"
;;      (// $x $len $out)))
;; ```
```metta
(= (centerofmass $patch $output)
   (match-and &self
     "center of mass"
     (toindices $patch $indices)
     (zip $indices $zipped)
     (map $zipped sum-helper $sums)
     (length $patch $len)
     (divide-by-len $len $sums $divided-sums) ;; Extracted divide-by-len into a separate statement
     (map $divided-sums identity $averages) ;; Use the extracted variable
     (make-tuple $averages $output)))

(= (sum-helper $x $out)
   (match-and &self
     "sum each item"
     (sum $x $out)))

(= (divide-by-len $len $x $out)
   (match-and &self
     "divide by length"
     (// $x $len $out)))
```

;; def palette(element: Element) -> IntegerSet:
;;     """ colors occurring in object or grid """
;;     if isinstance(element, tuple):
;;         return frozenset({v for r in element for v in r})
;;     return frozenset({v for v, _ in element})
;; ```metta
;; (= (palette $element $output)
;;    (match-and &self
;;      "colors occurring in object or grid"
;;      (is-tuple $element)
;;      (length $element $len)
;;      (match-all &self
;;        "iterate over rows"
;;        (range 0 $len 1 $i)
;;        (tuple-index $element $i $r)
;;        (length $r $len-r)
;;        (match-all &self
;;          "iterate over values in row"
;;          (range 0 $len-r 1 $j)
;;          (tuple-index $r $j $v)
;;          (collect $v $values))))
;;      (not (is-tuple $element))
;;      (length $element $len)
;;      (match-all &self
;;        "iterate over element pairs"
;;        (range 0 $len 1 $i)
;;        (tuple-index $element $i $pair)
;;        (tuple-index $pair 0 $v)
;;        (collect $v $values)))
;;      (make-frozenset $values $output)))
;; ```
```metta
(= (palette $element $output)
   (match-and &self
     "colors occurring in object or grid"
     (is-tuple $element)
     (length $element $len)
     (match-all &self
       "iterate over rows"
       (range 0 $len 1 $i)
       (tuple-index $element $i $r)
       (length $r $len-r)
       (match-all &self
         "iterate over values in row"
         (range 0 $len-r 1 $j)
         (tuple-index $r $j $v)
         (collect $v $values))))
     (not (is-tuple $element))
     (length $element $len)
     (match-all &self
       "iterate over element pairs"
       (range 0 $len 1 $i)
       (tuple-index $element $i $pair)
       (tuple-index $pair 0 $v)
       (collect $v $values)))
     (make-frozenset $values $output)))
```

;; def numcolors(element: Element) -> IntegerSet:
;;     """ number of colors occurring in object or grid """
;;     return len(palette(element))
;; ```
;; (= (numcolors $element $output)
;;    (match-and &self
;;      "number of colors occurring in object or grid"
;;      (palette $element $palette)
;;      (length $palette $output)))
;; ```
```metta
(= (numcolors $element $output)
   (match-and &self
     "number of colors occurring in object or grid"
     (palette $element $palette)
     (length $palette $palette-length) ;; Extracted length into a separate statement
     (= $palette-length $output))) ;; Use the extracted variable
```

;; def color(obj: Object) -> Integer:
;;     """ color of object """
;;     return next(iter(obj))[0]
;; ``` 
;; (= (color $obj $output)
;;    (match-and &self
;;      "color of object"
;;      (next-iter $obj $iter)
;;      (tuple-index $iter 0 $output)))
;; ```
``` 
(= (color $obj $output)
   (match-and &self
     "color of object"
     (next-iter $obj $iter)
     (tuple-index $iter 0 $first-element) ;; Extracted tuple-index into a separate statement
     (assign $first-element $output))) ;; Use the extracted variable
```

;; def toobject(patch: Patch, grid: Grid) -> Object:
;;     """ object from patch and grid """
;;     h, w = (len(grid), len(grid[0]))
;;     return frozenset(((grid[i][j], (i, j)) for i, j in toindices(patch) if 0 <= i < h and 0 <= j < w))
;; ``` 
;; (= (toobject $patch $grid $output)
;;    (match-and &self
;;      "object from patch and grid"
;;      (length $grid $h)
;;      (tuple-index $grid 0 $first-row)
;;      (length $first-row $w)
;;      (toindices $patch $indices)
;;      (length $indices $len)
;;      (match-all &self
;;        "iterate over indices"
;;        (range 0 $len 1 $k)
;;        (tuple-index $indices $k $index)
;;        (tuple-index $index 0 $i)
;;        (tuple-index $index 1 $j)
;;        (>= $i 0)
;;        (< $i $h)
;;        (>= $j 0)
;;        (< $j $w)
;;        (tuple-index $grid $i $row)
;;        (tuple-index $row $j $value)
;;        (make-tuple ($value $index) $pair)
;;        (collect $pair $pairs))
;;      (make-frozenset $pairs $output)))
;; ```
```
(= (toobject $patch $grid $output)
   (match-and &self
     "object from patch and grid"
     (length $grid $h)
     (tuple-index $grid 0 $first-row)
     (length $first-row $w)
     (toindices $patch $indices)
     (length $indices $len)
     (match-all &self
       "iterate over indices"
       (range 0 $len 1 $k)
       (tuple-index $indices $k $index)
       (tuple-index $index 0 $i)
       (tuple-index $index 1 $j)
       (>= $i 0)
       (< $i $h)
       (>= $j 0)
       (< $j $w)
       (tuple-index $grid $i $row)
       (tuple-index $row $j $value)
       (make-tuple ($value $index) $pair)
       (collect $pair $pairs))
     (make-frozenset $pairs $output)))
```

;; def asobject(grid: Grid) -> Object:
;;     """ conversion of grid to object """
;;     return frozenset(((v, (i, j)) for i, r in enumerate(grid) for j, v in enumerate(r)))
;; ```
;; (= (asobject $grid $output)
;;    (match-and &self
;;      "conversion of grid to object"
;;      (length $grid $len)
;;      (match-all &self
;;        "iterate over rows"
;;        (range 0 $len 1 $i)
;;        (tuple-index $grid $i $r)
;;        (length $r $len-r)
;;        (match-all &self
;;          "iterate over values in row"
;;          (range 0 $len-r 1 $j)
;;          (tuple-index $r $j $v)
;;          (make-tuple ($v (make-tuple ($i $j))) $pair)
;;          (collect $pair $pairs)))
;;      (make-frozenset $pairs $output)))
;; ```
```metta
(= (asobject $grid $output)
   (match-and &self
     "conversion of grid to object"
     (length $grid $len)
     (match-all &self
       "iterate over rows"
       (range 0 $len 1 $i)
       (tuple-index $grid $i $r)
       (length $r $len-r)
       (match-all &self
         "iterate over values in row"
         (range 0 $len-r 1 $j)
         (tuple-index $r $j $v)
         (make-tuple ($i $j) $index-tuple) ;; Extracted make-tuple into a separate statement
         (make-tuple ($v $index-tuple) $pair) ;; Use the extracted variable
         (collect $pair $pairs)))
     (make-frozenset $pairs $output)))
```

;; def rot90(grid: Grid) -> Grid:
;;     """ quarter clockwise rotation """
;;     return tuple((row for row in zip(*grid[::-1])))
;; ```metta
;; (= (rot90 $grid $output)
;;    (match-and &self
;;      "quarter clockwise rotation"
;;      (reverse $grid $reversed-grid)
;;      (transpose $reversed-grid $transposed-grid)
;;      (make-tuple $transposed-grid $output)))
;; 
;; (= (reverse $grid $reversed-grid)
;;    (match-and &self
;;      "reverse grid"
;;      (length $grid $len)
;;      (- $len 1 $len-1)
;;      (match-all &self
;;        "iterate over indices in reverse"
;;        (range $len-1 -1 -1 $i)
;;        (tuple-index $grid $i $row)
;;        (collect $row $reversed-grid))))
;; 
;; (= (transpose $grid $transposed-grid)
;;    (match-and &self
;;      "transpose grid"
;;      (length $grid $len)
;;      (tuple-index $grid 0 $first-row)
;;      (length $first-row $row-len)
;;      (match-all &self
;;        "iterate over columns"
;;        (range 0 $row-len 1 $j)
;;        (match-all &self
;;          "iterate over rows"
;;          (range 0 $len 1 $i)
;;          (tuple-index $grid $i $row)
;;          (tuple-index $row $j $val)
;;          (collect $val $column))
;;        (make-tuple $column $transposed-row)
;;        (collect $transposed-row $transposed-grid))))
;; ```
```metta
(= (rot90 $grid $output)
   (match-and &self
     "quarter clockwise rotation"
     (reverse $grid $reversed-grid)
     (transpose $reversed-grid $transposed-grid)
     (make-tuple $transposed-grid $output)))

(= (reverse $grid $reversed-grid)
   (match-and &self
     "reverse grid"
     (length $grid $len)
     (- $len 1 $len-1)
     (match-all &self
       "iterate over indices in reverse"
       (range $len-1 -1 -1 $i)
       (tuple-index $grid $i $row)
       (collect $row $reversed-grid))))

(= (transpose $grid $transposed-grid)
   (match-and &self
     "transpose grid"
     (length $grid $len)
     (tuple-index $grid 0 $first-row)
     (length $first-row $row-len)
     (match-all &self
       "iterate over columns"
       (range 0 $row-len 1 $j)
       (match-all &self
         "iterate over rows"
         (range 0 $len 1 $i)
         (tuple-index $grid $i $row)
         (tuple-index $row $j $val)
         (collect $val $column))
       (make-tuple $column $transposed-row)
       (collect $transposed-row $transposed-grid))))
```

;; def rot180(grid: Grid) -> Grid:
;;     """ half rotation """
;;     return tuple((tuple(row[::-1]) for row in grid[::-1]))
;; ```metta
;; (= (rot180 $grid $output)
;;    (match-and &self
;;      "half rotation"
;;      (length $grid $len)
;;      (match-all &self
;;        "iterate over rows in reverse"
;;        (range (- $len 1) -1 -1 $i)
;;        (tuple-index $grid $i $row)
;;        (length $row $len-row)
;;        (match-all &self
;;          "reverse each row"
;;          (range (- $len-row 1) -1 -1 $j)
;;          (tuple-index $row $j $val)
;;          (collect $val $new-row))
;;        (make-tuple $new-row $new-tuple-row)
;;        (collect $new-tuple-row $new-grid))
;;      (make-tuple $new-grid $output)))
;; ```
```metta
(= (rot180 $grid $output)
   (match-and &self
     "half rotation"
     (length $grid $len)
     (match-all &self
       "iterate over rows in reverse"
       (- $len 1 $len-minus-one)
       (range $len-minus-one -1 -1 $i)
       (tuple-index $grid $i $row)
       (length $row $len-row)
       (- $len-row 1 $len-row-minus-one)
       (match-all &self
         "reverse each row"
         (range $len-row-minus-one -1 -1 $j)
         (tuple-index $row $j $val)
         (collect $val $new-row))
       (make-tuple $new-row $new-tuple-row)
       (collect $new-tuple-row $new-grid))
     (make-tuple $new-grid $output)))
```

;; def rot270(grid: Grid) -> Grid:
;;     """ quarter anticlockwise rotation """
;;     return tuple((tuple(row[::-1]) for row in zip(*grid[::-1])))[::-1]
;; ```
;; (= (rot270 $grid $output)
;;    (match-and &self
;;      "quarter anticlockwise rotation"
;;      (length $grid $len)
;;      (- $len 1 $len-1)
;;      (match-all &self
;;        "reverse rows in grid"
;;        (range 0 $len 1 $i)
;;        (tuple-index $grid $i $row)
;;        (reverse $row $reversed-row)
;;        (collect $reversed-row $reversed-grid))
;;      (transpose $reversed-grid $transposed-grid)
;;      (length $transposed-grid $transposed-len)
;;      (match-all &self
;;        "reverse rows in transposed grid"
;;        (range 0 $transposed-len 1 $j)
;;        (tuple-index $transposed-grid $j $transposed-row)
;;        (reverse $transposed-row $final-row)
;;        (collect $final-row $final-grid))
;;      (reverse $final-grid $output)))
;; ```
```metta
(= (rot270 $grid $output)
   (match-and &self
     "quarter anticlockwise rotation"
     (length $grid $len)
     (- $len 1 $len-1)
     (match-all &self
       "reverse rows in grid"
       (range 0 $len 1 $i)
       (tuple-index $grid $i $row)
       (reverse $row $reversed-row)
       (collect $reversed-row $reversed-grid))
     (transpose $reversed-grid $transposed-grid)
     (length $transposed-grid $transposed-len)
     (match-all &self
       "reverse rows in transposed grid"
       (range 0 $transposed-len 1 $j)
       (tuple-index $transposed-grid $j $transposed-row)
       (reverse $transposed-row $final-row)
       (collect $final-row $final-grid))
     (reverse $final-grid $output)))
```

;; def hmirror(piece: Piece) -> Piece:
;;     """ mirroring along horizontal """
;;     if isinstance(piece, tuple):
;;         return piece[::-1]
;;     d = ulcorner(piece)[0] + lrcorner(piece)[0]
;;     if isinstance(next(iter(piece))[1], tuple):
;;         return frozenset(((v, (d - i, j)) for v, (i, j) in piece))
;;     return frozenset(((d - i, j) for i, j in piece))
;; ```  
;; (= (hmirror $piece $output)
;;    (match-and &self
;;      "mirroring along horizontal"
;;      (is-tuple $piece)
;;      (reverse $piece $output)))
;; 
;; (= (hmirror $piece $output)
;;    (match-and &self
;;      "mirroring along horizontal"
;;      (not (is-tuple $piece))
;;      (ulcorner $piece $ulcorner)
;;      (lrcorner $piece $lrcorner)
;;      (tuple-index $ulcorner 0 $ulcorner-x)
;;      (tuple-index $lrcorner 0 $lrcorner-x)
;;      (+ $ulcorner-x $lrcorner-x $d)
;;      (next $piece $first-element)
;;      (tuple-index $first-element 1 $first-element-second)
;;      (is-tuple $first-element-second)
;;      (make-frozenset $piece hmirror-helper $output)))
;; 
;; (= (hmirror-helper $element $out)
;;    (match-and &self
;;      "helper for mirroring with tuple"
;;      (tuple-index $element 0 $v)
;;      (tuple-index $element 1 $coords)
;;      (tuple-index $coords 0 $i)
;;      (tuple-index $coords 1 $j)
;;      (- $d $i $new-i)
;;      (make-tuple ($v (make-tuple ($new-i $j))) $out)))
;; 
;; (= (hmirror $piece $output)
;;    (match-and &self
;;      "mirroring along horizontal"
;;      (not (is-tuple $piece))
;;      (ulcorner $piece $ulcorner)
;;      (lrcorner $piece $lrcorner)
;;      (tuple-index $ulcorner 0 $ulcorner-x)
;;      (tuple-index $lrcorner 0 $lrcorner-x)
;;      (+ $ulcorner-x $lrcorner-x $d)
;;      (not (is-tuple (tuple-index (next $piece) 1)))
;;      (make-frozenset $piece hmirror-helper-simple $output)))
;; 
;; (= (hmirror-helper-simple $coords $out)
;;    (match-and &self
;;      "helper for mirroring without tuple"
;;      (tuple-index $coords 0 $i)
;;      (tuple-index $coords 1 $j)
;;      (- $d $i $new-i)
;;      (make-tuple ($new-i $j) $out)))
;; ```
```  
(= (hmirror $piece $output)
   (match-and &self
     "mirroring along horizontal"
     (is-tuple $piece)
     (reverse $piece $output)))

(= (hmirror $piece $output)
   (match-and &self
     "mirroring along horizontal"
     (not (is-tuple $piece))
     (ulcorner $piece $ulcorner)
     (lrcorner $piece $lrcorner)
     (tuple-index $ulcorner 0 $ulcorner-x)
     (tuple-index $lrcorner 0 $lrcorner-x)
     (+ $ulcorner-x $lrcorner-x $d)
     (next $piece $first-element)
     (tuple-index $first-element 1 $first-element-second)
     (is-tuple $first-element-second)
     (make-frozenset $piece hmirror-helper $output)))

(= (hmirror-helper $element $out)
   (match-and &self
     "helper for mirroring with tuple"
     (tuple-index $element 0 $v)
     (tuple-index $element 1 $coords)
     (tuple-index $coords 0 $i)
     (tuple-index $coords 1 $j)
     (- $d $i $new-i)
     (make-tuple ($v (make-tuple ($new-i $j))) $out)))

(= (hmirror $piece $output)
   (match-and &self
     "mirroring along horizontal"
     (not (is-tuple $piece))
     (ulcorner $piece $ulcorner)
     (lrcorner $piece $lrcorner)
     (tuple-index $ulcorner 0 $ulcorner-x)
     (tuple-index $lrcorner 0 $lrcorner-x)
     (+ $ulcorner-x $lrcorner-x $d)
     (next $piece $next-piece)
     (tuple-index $next-piece 1 $next-piece-second)
     (not (is-tuple $next-piece-second))
     (make-frozenset $piece hmirror-helper-simple $output)))

(= (hmirror-helper-simple $coords $out)
   (match-and &self
     "helper for mirroring without tuple"
     (tuple-index $coords 0 $i)
     (tuple-index $coords 1 $j)
     (- $d $i $new-i)
     (make-tuple ($new-i $j) $out)))
```

;; def vmirror(piece: Piece) -> Piece:
;;     """ mirroring along vertical """
;;     if isinstance(piece, tuple):
;;         return tuple((row[::-1] for row in piece))
;;     d = ulcorner(piece)[1] + lrcorner(piece)[1]
;;     if isinstance(next(iter(piece))[1], tuple):
;;         return frozenset(((v, (i, d - j)) for v, (i, j) in piece))
;;     return frozenset(((i, d - j) for i, j in piece))
;; ```metta
;; (= (vmirror $piece $output)
;;    (match-and &self
;;      "mirroring along vertical"
;;      (is-tuple $piece)
;;      (length $piece $len)
;;      (match-all &self
;;        "iterate over rows"
;;        (range 0 $len 1 $i)
;;        (tuple-index $piece $i $row)
;;        (reverse $row $reversed-row)
;;        (collect $reversed-row $reversed-piece))
;;      (make-tuple $reversed-piece $output)))
;; 
;; (= (vmirror $piece $output)
;;    (match-and &self
;;      "mirroring along vertical"
;;      (not (is-tuple $piece))
;;      (ulcorner $piece $ulcorner)
;;      (lrcorner $piece $lrcorner)
;;      (tuple-index $ulcorner 1 $ul-y)
;;      (tuple-index $lrcorner 1 $lr-y)
;;      (+ $ul-y $lr-y $d)
;;      (tuple-index (next (iter $piece)) 1 $first-element)
;;      (is-tuple $first-element)
;;      (length $piece $len)
;;      (match-all &self
;;        "iterate over elements with tuple"
;;        (range 0 $len 1 $i)
;;        (tuple-index $piece $i $element)
;;        (tuple-index $element 0 $v)
;;        (tuple-index $element 1 $coords)
;;        (tuple-index $coords 0 $i)
;;        (tuple-index $coords 1 $j)
;;        (- $d $j $new-j)
;;        (make-tuple ($v (make-tuple ($i $new-j))) $new-element)
;;        (collect $new-element $new-piece))
;;      (make-frozenset $new-piece $output)))
;; 
;; (= (vmirror $piece $output)
;;    (match-and &self
;;      "mirroring along vertical"
;;      (not (is-tuple $piece))
;;      (ulcorner $piece $ulcorner)
;;      (lrcorner $piece $lrcorner)
;;      (tuple-index $ulcorner 1 $ul-y)
;;      (tuple-index $lrcorner 1 $lr-y)
;;      (+ $ul-y $lr-y $d)
;;      (length $piece $len)
;;      (match-all &self
;;        "iterate over elements without tuple"
;;        (range 0 $len 1 $i)
;;        (tuple-index $piece $i $element)
;;        (tuple-index $element 0 $i)
;;        (tuple-index $element 1 $j)
;;        (- $d $j $new-j)
;;        (make-tuple ($i $new-j) $new-element)
;;        (collect $new-element $new-piece))
;;      (make-frozenset $new-piece $output)))
;; ```
```metta
(= (vmirror $piece $output)
   (match-and &self
     "mirroring along vertical"
     (is-tuple $piece)
     (length $piece $len)
     (match-all &self
       "iterate over rows"
       (range 0 $len 1 $i)
       (tuple-index $piece $i $row)
       (reverse $row $reversed-row)
       (collect $reversed-row $reversed-piece))
     (make-tuple $reversed-piece $output)))

(= (vmirror $piece $output)
   (match-and &self
     "mirroring along vertical"
     (not (is-tuple $piece))
     (ulcorner $piece $ulcorner)
     (lrcorner $piece $lrcorner)
     (tuple-index $ulcorner 1 $ul-y)
     (tuple-index $lrcorner 1 $lr-y)
     (+ $ul-y $lr-y $d)
     (next (iter $piece) $next-iter) ;; Extracted next and iter into a separate statement
     (tuple-index $next-iter 1 $first-element) ;; Use the extracted variable
     (is-tuple $first-element)
     (length $piece $len)
     (match-all &self
       "iterate over elements with tuple"
       (range 0 $len 1 $i)
       (tuple-index $piece $i $element)
       (tuple-index $element 0 $v)
       (tuple-index $element 1 $coords)
       (tuple-index $coords 0 $i)
       (tuple-index $coords 1 $j)
       (- $d $j $new-j)
       (make-tuple ($v (make-tuple ($i $new-j))) $new-element)
       (collect $new-element $new-piece))
     (make-frozenset $new-piece $output)))

(= (vmirror $piece $output)
   (match-and &self
     "mirroring along vertical"
     (not (is-tuple $piece))
     (ulcorner $piece $ulcorner)
     (lrcorner $piece $lrcorner)
     (tuple-index $ulcorner 1 $ul-y)
     (tuple-index $lrcorner 1 $lr-y)
     (+ $ul-y $lr-y $d)
     (length $piece $len)
     (match-all &self
       "iterate over elements without tuple"
       (range 0 $len 1 $i)
       (tuple-index $piece $i $element)
       (tuple-index $element 0 $i)
       (tuple-index $element 1 $j)
       (- $d $j $new-j)
       (make-tuple ($i $new-j) $new-element)
       (collect $new-element $new-piece))
     (make-frozenset $new-piece $output)))
```

;; def dmirror(piece: Piece) -> Piece:
;;     """ mirroring along diagonal """
;;     if isinstance(piece, tuple):
;;         return tuple(zip(*piece))
;;     a, b = ulcorner(piece)
;;     if isinstance(next(iter(piece))[1], tuple):
;;         return frozenset(((v, (j - b + a, i - a + b)) for v, (i, j) in piece))
;;     return frozenset(((j - b + a, i - a + b) for i, j in piece))
;; ```scheme
;; (= (dmirror $piece $output)
;;    (match-and &self
;;      "mirroring along diagonal"
;;      (is-tuple $piece)
;;      (zip $piece $zipped)
;;      (make-tuple $zipped $output)))
;; 
;; (= (dmirror $piece $output)
;;    (match-and &self
;;      "mirroring along diagonal"
;;      (not (is-tuple $piece))
;;      (ulcorner $piece $a $b)
;;      (first $piece $first-elem)
;;      (tuple-index $first-elem 1 $first-elem-second)
;;      (is-tuple $first-elem-second)
;;      (length $piece $len)
;;      (match-all &self
;;        "iterate over piece"
;;        (range 0 $len 1 $i)
;;        (tuple-index $piece $i $pair)
;;        (tuple-index $pair 0 $v)
;;        (tuple-index $pair 1 $coords)
;;        (tuple-index $coords 0 $i)
;;        (tuple-index $coords 1 $j)
;;        (- $j $b $j-b)
;;        (+ $j-b $a $new-j)
;;        (- $i $a $i-a)
;;        (+ $i-a $b $new-i)
;;        (make-tuple ($v (make-tuple ($new-j $new-i))) $new-pair)
;;        (collect $new-pair $new-piece))
;;      (make-frozenset $new-piece $output)))
;; 
;; (= (dmirror $piece $output)
;;    (match-and &self
;;      "mirroring along diagonal"
;;      (not (is-tuple $piece))
;;      (ulcorner $piece $a $b)
;;      (length $piece $len)
;;      (match-all &self
;;        "iterate over piece"
;;        (range 0 $len 1 $i)
;;        (tuple-index $piece $i $coords)
;;        (tuple-index $coords 0 $i)
;;        (tuple-index $coords 1 $j)
;;        (- $j $b $j-b)
;;        (+ $j-b $a $new-j)
;;        (- $i $a $i-a)
;;        (+ $i-a $b $new-i)
;;        (make-tuple ($new-j $new-i) $new-coord)
;;        (collect $new-coord $new-piece))
;;      (make-frozenset $new-piece $output)))
;; ```
```scheme
(= (dmirror $piece $output)
   (match-and &self
     "mirroring along diagonal"
     (is-tuple $piece)
     (zip $piece $zipped)
     (make-tuple $zipped $output)))

(= (dmirror $piece $output)
   (match-and &self
     "mirroring along diagonal"
     (not (is-tuple $piece))
     (ulcorner $piece $a $b)
     (first $piece $first-elem)
     (tuple-index $first-elem 1 $first-elem-second)
     (is-tuple $first-elem-second)
     (length $piece $len)
     (match-all &self
       "iterate over piece"
       (range 0 $len 1 $i)
       (tuple-index $piece $i $pair)
       (tuple-index $pair 0 $v)
       (tuple-index $pair 1 $coords)
       (tuple-index $coords 0 $i-coord) ;; Extracted tuple-index into a separate statement
       (tuple-index $coords 1 $j) ;; Extracted tuple-index into a separate statement
       (- $j $b $j-b)
       (+ $j-b $a $new-j)
       (- $i-coord $a $i-a) ;; Use the extracted variable
       (+ $i-a $b $new-i)
       (make-tuple ($v (make-tuple ($new-j $new-i))) $new-pair)
       (collect $new-pair $new-piece))
     (make-frozenset $new-piece $output)))

(= (dmirror $piece $output)
   (match-and &self
     "mirroring along diagonal"
     (not (is-tuple $piece))
     (ulcorner $piece $a $b)
     (length $piece $len)
     (match-all &self
       "iterate over piece"
       (range 0 $len 1 $i)
       (tuple-index $piece $i $coords)
       (tuple-index $coords 0 $i-coord) ;; Extracted tuple-index into a separate statement
       (tuple-index $coords 1 $j) ;; Extracted tuple-index into a separate statement
       (- $j $b $j-b)
       (+ $j-b $a $new-j)
       (- $i-coord $a $i-a) ;; Use the extracted variable
       (+ $i-a $b $new-i)
       (make-tuple ($new-j $new-i) $new-coord)
       (collect $new-coord $new-piece))
     (make-frozenset $new-piece $output)))
```

;; def cmirror(piece: Piece) -> Piece:
;;     """ mirroring along counterdiagonal """
;;     if isinstance(piece, tuple):
;;         return tuple(zip(*(r[::-1] for r in piece[::-1])))
;;     return vmirror(dmirror(vmirror(piece)))
;; ```metta
;; (= (cmirror $piece $output)
;;    (match-and &self
;;      "mirroring along counterdiagonal"
;;      (is-tuple $piece)
;;      (length $piece $len)
;;      (match-all &self
;;        "reverse rows and collect"
;;        (range 0 $len 1 $i)
;;        (tuple-index $piece $i $r)
;;        (reverse $r $reversed-r)
;;        (collect $reversed-r $reversed-rows))
;;      (reverse $reversed-rows $reversed-rows-reversed)
;;      (transpose $reversed-rows-reversed $transposed)
;;      (make-tuple $transposed $output)))
;; 
;; (= (cmirror $piece $output)
;;    (match-and &self
;;      "mirroring along counterdiagonal"
;;      (not (is-tuple $piece))
;;      (vmirror $piece $vmirrored1)
;;      (dmirror $vmirrored1 $dmirrored)
;;      (vmirror $dmirrored $output)))
;; ```
```metta
(= (cmirror $piece $output)
   (match-and &self
     "mirroring along counterdiagonal"
     (is-tuple $piece)
     (length $piece $len)
     (match-all &self
       "reverse rows and collect"
       (range 0 $len 1 $i)
       (tuple-index $piece $i $r)
       (reverse $r $reversed-r)
       (collect $reversed-r $reversed-rows))
     (reverse $reversed-rows $reversed-rows-reversed)
     (transpose $reversed-rows-reversed $transposed)
     (make-tuple $transposed $output)))

(= (cmirror $piece $output)
   (match-and &self
     "mirroring along counterdiagonal"
     (not (is-tuple $piece))
     (vmirror $piece $vmirrored1)
     (dmirror $vmirrored1 $dmirrored)
     (vmirror $dmirrored $output)))
```

;; def fill(grid: Grid, value: Integer, patch: Patch) -> Grid:
;;     """ fill value at indices """
;;     h, w = (len(grid), len(grid[0]))
;;     grid_filled = list((list(row) for row in grid))
;;     for i, j in toindices(patch):
;;         if 0 <= i < h and 0 <= j < w:
;;             grid_filled[i][j] = value
;;     return tuple((tuple(row) for row in grid_filled))
;; ```
;; (= (fill $grid $value $patch $output)
;;    (match-and &self
;;      "fill value at indices"
;;      (length $grid $h)
;;      (tuple-index $grid 0 $first-row)
;;      (length $first-row $w)
;;      (map $grid list-helper $grid-filled)
;;      (toindices $patch $indices)
;;      (length $indices $len-indices)
;;      (match-all &self
;;        "iterate over indices"
;;        (range 0 $len-indices 1 $k)
;;        (tuple-index $indices $k $index)
;;        (tuple-index $index 0 $i)
;;        (tuple-index $index 1 $j)
;;        (>= $i 0)
;;        (< $i $h)
;;        (>= $j 0)
;;        (< $j $w)
;;        (tuple-index $grid-filled $i $row)
;;        (tuple-set $row $j $value $new-row)
;;        (tuple-set $grid-filled $i $new-row $grid-filled)))
;;      (map $grid-filled tuple-helper $output)))
;; 
;; (= (list-helper $row $out)
;;    (match-and &self
;;      "convert row to list"
;;      (tuple-to-list $row $out)))
;; 
;; (= (tuple-helper $row $out)
;;    (match-and &self
;;      "convert row to tuple"
;;      (list-to-tuple $row $out)))
;; ```
```metta
(= (fill $grid $value $patch $output)
   (match-and &self
     "fill value at indices"
     (length $grid $h)
     (tuple-index $grid 0 $first-row)
     (length $first-row $w)
     (map $grid list-helper $grid-filled)
     (toindices $patch $indices)
     (length $indices $len-indices)
     (match-all &self
       "iterate over indices"
       (range 0 $len-indices 1 $k)
       (tuple-index $indices $k $index)
       (tuple-index $index 0 $i)
       (tuple-index $index 1 $j)
       (>= $i 0)
       (< $i $h)
       (>= $j 0)
       (< $j $w)
       (tuple-index $grid-filled $i $row)
       (tuple-set $row $j $value $new-row)
       (tuple-set $grid-filled $i $new-row $grid-filled)))
     (map $grid-filled tuple-helper $output)))

(= (list-helper $row $out)
   (match-and &self
     "convert row to list"
     (tuple-to-list $row $out)))

(= (tuple-helper $row $out)
   (match-and &self
     "convert row to tuple"
     (list-to-tuple $row $out)))
```

;; def paint(grid: Grid, obj: Object) -> Grid:
;;     """ paint object to grid """
;;     h, w = (len(grid), len(grid[0]))
;;     grid_painted = list((list(row) for row in grid))
;;     for value, (i, j) in obj:
;;         if 0 <= i < h and 0 <= j < w:
;;             grid_painted[i][j] = value
;;     return tuple((tuple(row) for row in grid_painted))
;; ```
;; (= (paint $grid $obj $output)
;;    (match-and &self
;;      "paint object to grid"
;;      (length $grid $h)
;;      (tuple-index $grid 0 $first-row)
;;      (length $first-row $w)
;;      (map $grid list-helper $grid-painted)
;;      
;;      (= (list-helper $row $out-row)
;;         (match-and &self
;;           "convert row to list"
;;           (make-list $row $out-row)))
;; 
;;      (length $obj $len-obj)
;;      (match-all &self
;;        "iterate over object elements"
;;        (range 0 $len-obj 1 $k)
;;        (tuple-index $obj $k $pair)
;;        (tuple-index $pair 0 $value)
;;        (tuple-index $pair 1 $indices)
;;        (tuple-index $indices 0 $i)
;;        (tuple-index $indices 1 $j)
;;        (>= $i 0)
;;        (< $i $h)
;;        (>= $j 0)
;;        (< $j $w)
;;        (tuple-index $grid-painted $i $row)
;;        (list-index $row $j $value)
;;        (collect $row $new-grid-painted))
;;      
;;      (map $new-grid-painted tuple-helper $output)
;;      
;;      (= (tuple-helper $row $out-row)
;;         (match-and &self
;;           "convert row to tuple"
;;           (make-tuple $row $out-row)))))
;; ```
```metta
(= (paint $grid $obj $output)
   (match-and &self
     "paint object to grid"
     (length $grid $h)
     (tuple-index $grid 0 $first-row)
     (length $first-row $w)
     (map $grid list-helper $grid-painted)
     
     (= (list-helper $row $out-row)
        (match-and &self
          "convert row to list"
          (make-list $row $out-row)))

     (length $obj $len-obj)
     (match-all &self
       "iterate over object elements"
       (range 0 $len-obj 1 $k)
       (tuple-index $obj $k $pair)
       (tuple-index $pair 0 $value)
       (tuple-index $pair 1 $indices)
       (tuple-index $indices 0 $i)
       (tuple-index $indices 1 $j)
       (>= $i 0)
       (< $i $h)
       (>= $j 0)
       (< $j $w)
       (tuple-index $grid-painted $i $row)
       (list-index $row $j $value)
       (collect $row $new-grid-painted))
     
     (map $new-grid-painted tuple-helper $output)
     
     (= (tuple-helper $row $out-row)
        (match-and &self
          "convert row to tuple"
          (make-tuple $row $out-row)))))
```

;; def underfill(grid: Grid, value: Integer, patch: Patch) -> Grid:
;;     """ fill value at indices that are background """
;;     h, w = (len(grid), len(grid[0]))
;;     bg = mostcolor(grid)
;;     g = list((list(r) for r in grid))
;;     for i, j in toindices(patch):
;;         if 0 <= i < h and 0 <= j < w:
;;             if g[i][j] == bg:
;;                 g[i][j] = value
;;     return tuple((tuple(r) for r in g))
;; ```metta
;; (= (underfill $grid $value $patch $output)
;;    (match-and &self
;;      "fill value at indices that are background"
;;      (length $grid $h)
;;      (tuple-index $grid 0 $first-row)
;;      (length $first-row $w)
;;      (mostcolor $grid $bg)
;;      (map $grid list-helper $g)
;;      (match-all &self
;;        "iterate over patch indices"
;;        (toindices $patch $indices)
;;        (length $indices $len-indices)
;;        (range 0 $len-indices 1 $k)
;;        (tuple-index $indices $k $index)
;;        (tuple-index $index 0 $i)
;;        (tuple-index $index 1 $j)
;;        (>= $i 0)
;;        (< $i $h)
;;        (>= $j 0)
;;        (< $j $w)
;;        (tuple-index $g $i $row)
;;        (tuple-index $row $j $cell)
;;        (== $cell $bg)
;;        (set-tuple-index $row $j $value $new-row)
;;        (set-tuple-index $g $i $new-row $new-g)))
;;      (map $new-g tuple-helper $output)))
;; 
;; (= (list-helper $r $out)
;;    (match-and &self
;;      "convert row to list"
;;      (make-list $r $out)))
;; 
;; (= (tuple-helper $r $out)
;;    (match-and &self
;;      "convert row to tuple"
;;      (make-tuple $r $out)))
;; ```
```metta
(= (underfill $grid $value $patch $output)
   (match-and &self
     "fill value at indices that are background"
     (length $grid $h)
     (tuple-index $grid 0 $first-row)
     (length $first-row $w)
     (mostcolor $grid $bg)
     (map $grid list-helper $g)
     (toindices $patch $indices) ;; Extracted toindices into a separate statement
     (match-all &self
       "iterate over patch indices"
       (length $indices $len-indices)
       (range 0 $len-indices 1 $k)
       (tuple-index $indices $k $index)
       (tuple-index $index 0 $i)
       (tuple-index $index 1 $j)
       (>= $i 0)
       (< $i $h)
       (>= $j 0)
       (< $j $w)
       (tuple-index $g $i $row)
       (tuple-index $row $j $cell)
       (== $cell $bg)
       (set-tuple-index $row $j $value $new-row)
       (set-tuple-index $g $i $new-row $new-g)))
     (map $new-g tuple-helper $output))) ;; Extracted map into a separate statement

(= (list-helper $r $out)
   (match-and &self
     "convert row to list"
     (make-list $r $out)))

(= (tuple-helper $r $out)
   (match-and &self
     "convert row to tuple"
     (make-tuple $r $out)))
```

;; def underpaint(grid: Grid, obj: Object) -> Grid:
;;     """ paint object to grid where there is background """
;;     h, w = (len(grid), len(grid[0]))
;;     bg = mostcolor(grid)
;;     g = list((list(r) for r in grid))
;;     for value, (i, j) in obj:
;;         if 0 <= i < h and 0 <= j < w:
;;             if g[i][j] == bg:
;;                 g[i][j] = value
;;     return tuple((tuple(r) for r in g))
;; ```
;; (= (underpaint $grid $obj $output)
;;    (match-and &self
;;      "paint object to grid where there is background"
;;      (length $grid $h)
;;      (tuple-index $grid 0 $first-row)
;;      (length $first-row $w)
;;      (mostcolor $grid $bg)
;;      (map $grid list-helper $g)
;;      (match-all &self
;;        "iterate over object"
;;        (range 0 (length $obj) 1 $k)
;;        (tuple-index $obj $k $pair)
;;        (tuple-index $pair 0 $value)
;;        (tuple-index $pair 1 $coords)
;;        (tuple-index $coords 0 $i)
;;        (tuple-index $coords 1 $j)
;;        (>= $i 0)
;;        (< $i $h)
;;        (>= $j 0)
;;        (< $j $w)
;;        (tuple-index $g $i $row)
;;        (tuple-index $row $j $cell)
;;        (== $cell $bg)
;;        (set-tuple-index $row $j $value $new-row)
;;        (set-tuple-index $g $i $new-row $new-g)))
;;      (map $new-g tuple-helper $output)))
;; 
;; (= (list-helper $row $out)
;;    (match-and &self
;;      "convert row to list"
;;      (tuple-to-list $row $out)))
;; 
;; (= (tuple-helper $row $out)
;;    (match-and &self
;;      "convert row to tuple"
;;      (list-to-tuple $row $out)))
;; ```
```metta
(= (underpaint $grid $obj $output)
   (match-and &self
     "paint object to grid where there is background"
     (length $grid $h)
     (tuple-index $grid 0 $first-row)
     (length $first-row $w)
     (mostcolor $grid $bg)
     (map $grid list-helper $g)
     (match-all &self
       "iterate over object"
       (length $obj $obj-length) ;; Extracted length into a separate statement
       (range 0 $obj-length 1 $k) ;; Use the extracted variable
       (tuple-index $obj $k $pair)
       (tuple-index $pair 0 $value)
       (tuple-index $pair 1 $coords)
       (tuple-index $coords 0 $i)
       (tuple-index $coords 1 $j)
       (>= $i 0)
       (< $i $h)
       (>= $j 0)
       (< $j $w)
       (tuple-index $g $i $row)
       (tuple-index $row $j $cell)
       (== $cell $bg)
       (set-tuple-index $row $j $value $new-row)
       (set-tuple-index $g $i $new-row $new-g)))
     (map $new-g tuple-helper $output)))

(= (list-helper $row $out)
   (match-and &self
     "convert row to list"
     (tuple-to-list $row $out)))

(= (tuple-helper $row $out)
   (match-and &self
     "convert row to tuple"
     (list-to-tuple $row $out)))
```

;; def hupscale(grid: Grid, factor: Integer) -> Grid:
;;     """ upscale grid horizontally """
;;     g = tuple()
;;     for row in grid:
;;         r = tuple()
;;         for value in row:
;;             r = r + tuple((value for num in range(factor)))
;;         g = g + (r,)
;;     return g
;; ```
;; (= (hupscale $grid $factor $output)
;;    (match-and &self
;;      "upscale grid horizontally"
;;      (make-tuple () $g)
;;      (length $grid $len)
;;      (match-all &self
;;        "iterate over rows"
;;        (range 0 $len 1 $i)
;;        (tuple-index $grid $i $row)
;;        (make-tuple () $r)
;;        (length $row $len-row)
;;        (match-all &self
;;          "iterate over values in row"
;;          (range 0 $len-row 1 $j)
;;          (tuple-index $row $j $value)
;;          (match-all &self
;;            "repeat value factor times"
;;            (range 0 $factor 1 $num)
;;            (collect $value $repeated-values))
;;          (make-tuple $repeated-values $repeated-tuple)
;;          (append $r $repeated-tuple $r)))
;;        (append $g $r $g))
;;      (var $output $g)))
;; ```
```metta
(= (hupscale $grid $factor $output)
   (match-and &self
     "upscale grid horizontally"
     (make-tuple () $g)
     (length $grid $len)
     (match-all &self
       "iterate over rows"
       (range 0 $len 1 $i)
       (tuple-index $grid $i $row)
       (make-tuple () $r)
       (length $row $len-row)
       (match-all &self
         "iterate over values in row"
         (range 0 $len-row 1 $j)
         (tuple-index $row $j $value)
         (match-all &self
           "repeat value factor times"
           (range 0 $factor 1 $num)
           (collect $value $repeated-values))
         (make-tuple $repeated-values $repeated-tuple)
         (append $r $repeated-tuple $new-r)) ;; Extracted append result into $new-r
       (append $g $new-r $new-g)) ;; Extracted append result into $new-g
     (var $output $new-g))) ;; Use the extracted variable $new-g
```

;; def vupscale(grid: Grid, factor: Integer) -> Grid:
;;     """ upscale grid vertically """
;;     g = tuple()
;;     for row in grid:
;;         g = g + tuple((row for num in range(factor)))
;;     return g
;; ```
;; (= (vupscale $grid $factor $output)
;;    (match-and &self
;;      "upscale grid vertically"
;;      (make-tuple () $g)
;;      (length $grid $len)
;;      (match-all &self
;;        "iterate over rows"
;;        (range 0 $len 1 $i)
;;        (tuple-index $grid $i $row)
;;        (match-all &self
;;          "repeat row factor times"
;;          (range 0 $factor 1 $num)
;;          (collect $row $repeated-rows)))
;;      (make-tuple $repeated-rows $repeated-tuple)
;;      (concat $g $repeated-tuple $output))))
;; ```
```metta
(= (vupscale $grid $factor $output)
   (match-and &self
     "upscale grid vertically"
     (make-tuple () $g)
     (length $grid $len)
     (match-all &self
       "iterate over rows"
       (range 0 $len 1 $i)
       (tuple-index $grid $i $row)
       (match-all &self
         "repeat row factor times"
         (range 0 $factor 1 $num)
         (collect $row $repeated-rows)))
     (make-tuple $repeated-rows $repeated-tuple)
     (concat $g $repeated-tuple $output))))
```

;; def upscale(element: Element, factor: Integer) -> Element:
;;     """ upscale object or grid """
;;     if isinstance(element, tuple):
;;         g = tuple()
;;         for row in element:
;;             upscaled_row = tuple()
;;             for value in row:
;;                 upscaled_row = upscaled_row + tuple((value for num in range(factor)))
;;             g = g + tuple((upscaled_row for num in range(factor)))
;;         return g
;;     else:
;;         if len(element) == 0:
;;             return frozenset()
;;         di_inv, dj_inv = ulcorner(element)
;;         di, dj = (-di_inv, -dj_inv)
;;         normed_obj = shift(element, (di, dj))
;;         o = set()
;;         for value, (i, j) in normed_obj:
;;             for io in range(factor):
;;                 for jo in range(factor):
;;                     o.add((value, (i * factor + io, j * factor + jo)))
;;         return shift(frozenset(o), (di_inv, dj_inv))
;; ```scheme
;; (= (upscale $element $factor $output)
;;    (match-and &self
;;      "upscale object or grid"
;;      (is-tuple $element)
;;      (make-tuple () $g)
;;      (length $element $len)
;;      (match-all &self
;;        "iterate over rows"
;;        (range 0 $len 1 $i)
;;        (tuple-index $element $i $row)
;;        (make-tuple () $upscaled-row)
;;        (length $row $len-row)
;;        (match-all &self
;;          "iterate over values in row"
;;          (range 0 $len-row 1 $j)
;;          (tuple-index $row $j $value)
;;          (match-all &self
;;            "upscale value"
;;            (range 0 $factor 1 $num)
;;            (collect $value $upscaled-row)))
;;        (match-all &self
;;          "upscale row"
;;          (range 0 $factor 1 $num)
;;          (collect $upscaled-row $g)))
;;      (make-tuple $g $output)))
;; 
;; (= (upscale $element $factor $output)
;;    (match-and &self
;;      "upscale object or grid"
;;      (not (is-tuple $element))
;;      (length $element $len-elem)
;;      (== $len-elem 0)
;;      (make-frozenset () $output)))
;; 
;; (= (upscale $element $factor $output)
;;    (match-and &self
;;      "upscale object or grid"
;;      (not (is-tuple $element))
;;      (length $element $len-elem)
;;      (not (== $len-elem 0))
;;      (ulcorner $element $di-inv $dj-inv)
;;      (- 0 $di-inv $di)
;;      (- 0 $dj-inv $dj)
;;      (shift $element (make-tuple ($di $dj)) $normed-obj)
;;      (make-set () $o)
;;      (length $normed-obj $len-normed)
;;      (match-all &self
;;        "iterate over normed object"
;;        (range 0 $len-normed 1 $k)
;;        (tuple-index $normed-obj $k $pair)
;;        (tuple-index $pair 0 $value)
;;        (tuple-index $pair 1 $coords)
;;        (tuple-index $coords 0 $i)
;;        (tuple-index $coords 1 $j)
;;        (match-all &self
;;          "upscale normed object"
;;          (range 0 $factor 1 $io)
;;          (range 0 $factor 1 $jo)
;;          (* $i $factor $i-factor)
;;          (+ $i-factor $io $new-i)
;;          (* $j $factor $j-factor)
;;          (+ $j-factor $jo $new-j)
;;          (make-tuple ($value (make-tuple ($new-i $new-j))) $new-pair)
;;          (collect $new-pair $o)))
;;      (make-frozenset $o $frozenset-o)
;;      (shift $frozenset-o (make-tuple ($di-inv $dj-inv)) $output)))
;; ```
```scheme
(= (upscale $element $factor $output)
   (match-and &self
     "upscale object or grid"
     (is-tuple $element)
     (make-tuple () $g)
     (length $element $len)
     (match-all &self
       "iterate over rows"
       (range 0 $len 1 $i)
       (tuple-index $element $i $row)
       (make-tuple () $upscaled-row)
       (length $row $len-row)
       (match-all &self
         "iterate over values in row"
         (range 0 $len-row 1 $j)
         (tuple-index $row $j $value)
         (match-all &self
           "upscale value"
           (range 0 $factor 1 $num)
           (collect $value $upscaled-row)))
       (match-all &self
         "upscale row"
         (range 0 $factor 1 $num)
         (collect $upscaled-row $g)))
     (make-tuple $g $output)))

(= (upscale $element $factor $output)
   (match-and &self
     "upscale object or grid"
     (not (is-tuple $element))
     (length $element $len-elem)
     (== $len-elem 0)
     (make-frozenset () $output)))

(= (upscale $element $factor $output)
   (match-and &self
     "upscale object or grid"
     (not (is-tuple $element))
     (length $element $len-elem)
     (not (== $len-elem 0))
     (ulcorner $element $di-inv $dj-inv)
     (- 0 $di-inv $di)
     (- 0 $dj-inv $dj)
     (make-tuple ($di $dj) $shift-tuple)
     (shift $element $shift-tuple $normed-obj)
     (make-set () $o)
     (length $normed-obj $len-normed)
     (match-all &self
       "iterate over normed object"
       (range 0 $len-normed 1 $k)
       (tuple-index $normed-obj $k $pair)
       (tuple-index $pair 0 $value)
       (tuple-index $pair 1 $coords)
       (tuple-index $coords 0 $i)
       (tuple-index $coords 1 $j)
       (match-all &self
         "upscale normed object"
         (range 0 $factor 1 $io)
         (range 0 $factor 1 $jo)
         (* $i $factor $i-factor)
         (+ $i-factor $io $new-i)
         (* $j $factor $j-factor)
         (+ $j-factor $jo $new-j)
         (make-tuple ($new-i $new-j) $new-coords)
         (make-tuple ($value $new-coords) $new-pair)
         (collect $new-pair $o)))
     (make-frozenset $o $frozenset-o)
     (make-tuple ($di-inv $dj-inv) $shift-back-tuple)
     (shift $frozenset-o $shift-back-tuple $output)))
```

;; def downscale(grid: Grid, factor: Integer) -> Grid:
;;     """ downscale grid """
;;     h, w = (len(grid), len(grid[0]))
;;     g = tuple()
;;     for i in range(h):
;;         r = tuple()
;;         for j in range(w):
;;             if j % factor == 0:
;;                 r = r + (grid[i][j],)
;;         g = g + (r,)
;;     h = len(g)
;;     dsg = tuple()
;;     for i in range(h):
;;         if i % factor == 0:
;;             dsg = dsg + (g[i],)
;;     return dsg
;; ```metta
;; (= (downscale $grid $factor $output)
;;    (match-and &self
;;      "downscale grid"
;;      (length $grid $h)
;;      (tuple-index $grid 0 $first-row)
;;      (length $first-row $w)
;;      (make-tuple () $empty-tuple)
;;      (match-all &self
;;        "iterate over rows"
;;        (range 0 $h 1 $i)
;;        (tuple-index $grid $i $row)
;;        (make-tuple () $empty-row)
;;        (match-all &self
;;          "iterate over columns"
;;          (range 0 $w 1 $j)
;;          (tuple-index $row $j $value)
;;          (mod $j $factor $mod-j)
;;          (== $mod-j 0)
;;          (append $empty-row $value $new-row))
;;        (append $empty-tuple $new-row $g))
;;      (length $g $new-h)
;;      (make-tuple () $empty-dsg)
;;      (match-all &self
;;        "filter rows by factor"
;;        (range 0 $new-h 1 $i)
;;        (tuple-index $g $i $row)
;;        (mod $i $factor $mod-i)
;;        (== $mod-i 0)
;;        (append $empty-dsg $row $dsg))
;;      (var $output $dsg)))
;; ```
```metta
(= (downscale $grid $factor $output)
   (match-and &self
     "downscale grid"
     (length $grid $h)
     (tuple-index $grid 0 $first-row)
     (length $first-row $w)
     (make-tuple () $empty-tuple)
     (match-all &self
       "iterate over rows"
       (range 0 $h 1 $i)
       (tuple-index $grid $i $row)
       (make-tuple () $empty-row)
       (match-all &self
         "iterate over columns"
         (range 0 $w 1 $j)
         (tuple-index $row $j $value)
         (mod $j $factor $mod-j)
         (== $mod-j 0)
         (append $empty-row $value $new-row))
       (append $empty-tuple $new-row $g))
     (length $g $new-h)
     (make-tuple () $empty-dsg)
     (match-all &self
       "filter rows by factor"
       (range 0 $new-h 1 $i)
       (tuple-index $g $i $row)
       (mod $i $factor $mod-i)
       (== $mod-i 0)
       (append $empty-dsg $row $dsg))
     (var $output $dsg)))
```

;; def hconcat(a: Grid, b: Grid) -> Grid:
;;     """ concatenate two grids horizontally """
;;     return tuple((i + j for i, j in zip(a, b)))
;; ```metta
;; (= (hconcat $a $b $output)
;;    (match-and &self
;;      "concatenate two grids horizontally"
;;      (length $a $len)
;;      (match-all &self
;;        "iterate over rows"
;;        (range 0 $len 1 $i)
;;        (tuple-index $a $i $row-a)
;;        (tuple-index $b $i $row-b)
;;        (concat $row-a $row-b $new-row)
;;        (collect $new-row $new-rows))
;;      (make-tuple $new-rows $output)))
;; ```
```metta
(= (hconcat $a $b $output)
   (match-and &self
     "concatenate two grids horizontally"
     (length $a $len)
     (match-all &self
       "iterate over rows"
       (range 0 $len 1 $i)
       (tuple-index $a $i $row-a)
       (tuple-index $b $i $row-b)
       (concat $row-a $row-b $new-row)
       (collect $new-row $new-rows))
     (make-tuple $new-rows $output)))
```

;; def vconcat(a: Grid, b: Grid) -> Grid:
;;     """ concatenate two grids vertically """
;;     return a + b
;; ```
;; (= (vconcat $a $b $output)
;;    (match-and &self
;;      "concatenate two grids vertically"
;;      (make-tuple ($a $b) $combined)
;;      (flatten $combined $output)))
;; ```
```metta
(= (vconcat $a $b $output)
   (match-and &self
     "concatenate two grids vertically"
     (make-tuple ($a $b) $combined)
     (flatten $combined $flattened-output) ;; Extracted flatten into a separate statement
     (assign $flattened-output $output))) ;; Use the extracted variable
```

;; def subgrid(patch: Patch, grid: Grid) -> Grid:
;;     """ smallest subgrid containing object """
;;     return crop(grid, ulcorner(patch), shape(patch))
;; ```metta
;; (= (subgrid $patch $grid $output)
;;    (match-and &self
;;      "smallest subgrid containing object"
;;      (ulcorner $patch $ulcorner)
;;      (shape $patch $shape)
;;      (crop $grid $ulcorner $shape $output)))
;; ```
```metta
(= (subgrid $patch $grid $output)
   (match-and &self
     "smallest subgrid containing object"
     (ulcorner $patch $ulcorner)
     (shape $patch $shape)
     (crop $grid $ulcorner $shape $output)))
```

;; def hsplit(grid: Grid, n: Integer) -> Tuple:
;;     """ split grid horizontally """
;;     h, w = (len(grid), len(grid[0]) // n)
;;     offset = len(grid[0]) % n != 0
;;     return tuple((crop(grid, (0, w * i + i * offset), (h, w)) for i in range(n)))
;; ```metta
;; (= (hsplit $grid $n $output)
;;    (match-and &self
;;      "split grid horizontally"
;;      (length $grid $h)
;;      (tuple-index $grid 0 $first-row)
;;      (length $first-row $total-width)
;;      (/ $total-width $n $w)
;;      (% $total-width $n $remainder)
;;      (not (== $remainder 0) $offset)
;;      (length $grid $len)
;;      (match-all &self
;;        "iterate over parts"
;;        (range 0 $n 1 $i)
;;        (* $w $i $wi)
;;        (* $offset $i $oi)
;;        (+ $wi $oi $start)
;;        (make-tuple (0 $start) $start-tuple)
;;        (make-tuple ($h $w) $size-tuple)
;;        (crop $grid $start-tuple $size-tuple $part)
;;        (collect $part $parts))
;;      (make-tuple $parts $output)))
;; ```
```metta
(= (hsplit $grid $n $output)
   (match-and &self
     "split grid horizontally"
     (length $grid $h)
     (tuple-index $grid 0 $first-row)
     (length $first-row $total-width)
     (/ $total-width $n $w)
     (% $total-width $n $remainder)
     (not (== $remainder 0) $offset)
     (length $grid $len)
     (match-all &self
       "iterate over parts"
       (range 0 $n 1 $i)
       (* $w $i $wi)
       (* $offset $i $oi)
       (+ $wi $oi $start)
       (make-tuple (0 $start) $start-tuple)
       (make-tuple ($h $w) $size-tuple)
       (crop $grid $start-tuple $size-tuple $part)
       (collect $part $parts))
     (make-tuple $parts $output)))
```

;; def vsplit(grid: Grid, n: Integer) -> Tuple:
;;     """ split grid vertically """
;;     h, w = (len(grid) // n, len(grid[0]))
;;     offset = len(grid) % n != 0
;;     hs = (h * i + i * offset,)
;;     g = (crop(grid, (hs, 0), (h, w)),)
;;     return tuple((g for i in range(n)))
;; ```
;; (= (vsplit $grid $n $output)
;;    (match-and &self
;;      "split grid vertically"
;;      (length $grid $len-grid)
;;      (tuple-index $grid 0 $first-row)
;;      (length $first-row $w)
;;      (div $len-grid $n $h)
;;      (mod $len-grid $n $mod)
;;      (not (== $mod 0) $offset)
;;      (match-all &self
;;        "iterate over parts"
;;        (range 0 $n 1 $i)
;;        (* $h $i $h-mul-i)
;;        (* $i $offset $i-offset)
;;        (+ $h-mul-i $i-offset $hs)
;;        (make-tuple ($hs 0) $start)
;;        (make-tuple ($h $w) $size)
;;        (crop $grid $start $size $g)
;;        (collect $g $parts))
;;      (make-tuple $parts $output)))
;; ```
```metta
(= (vsplit $grid $n $output)
   (match-and &self
     "split grid vertically"
     (length $grid $len-grid)
     (tuple-index $grid 0 $first-row)
     (length $first-row $w)
     (div $len-grid $n $h)
     (mod $len-grid $n $mod)
     (not (== $mod 0) $offset)
     (match-all &self
       "iterate over parts"
       (range 0 $n 1 $i)
       (* $h $i $h-mul-i)
       (* $i $offset $i-offset)
       (+ $h-mul-i $i-offset $hs)
       (make-tuple ($hs 0) $start)
       (make-tuple ($h $w) $size)
       (crop $grid $start $size $g)
       (collect $g $parts))
     (make-tuple $parts $output)))
```

;; def cellwise(a: Grid, b: Grid, fallback: Integer) -> Grid:
;;     """ cellwise match of two grids """
;;     h, w = (len(a), len(a[0]))
;;     resulting_grid = tuple()
;;     for i in range(h):
;;         row = tuple()
;;         for j in range(w):
;;             a_value = a[i][j]
;;             value = a_value if a_value == b[i][j] else fallback
;;             row = row + (value,)
;;         resulting_grid = resulting_grid + (row,)
;;     return resulting_grid
;; ```metta
;; (= (cellwise $a $b $fallback $output)
;;    (match-and &self
;;      "cellwise match of two grids"
;;      (length $a $h)
;;      (tuple-index $a 0 $first-row)
;;      (length $first-row $w)
;;      (match-all &self
;;        "iterate over rows"
;;        (range 0 $h 1 $i)
;;        (tuple-index $a $i $a-row)
;;        (tuple-index $b $i $b-row)
;;        (length $a-row $len-row)
;;        (match-all &self
;;          "iterate over values in row"
;;          (range 0 $len-row 1 $j)
;;          (tuple-index $a-row $j $a-value)
;;          (tuple-index $b-row $j $b-value)
;;          (match-and &self
;;            "compare values"
;;            (== $a-value $b-value $value)
;;            (not $value)
;;            (collect $fallback $row))
;;          (match-and &self
;;            "use a-value"
;;            (== $a-value $b-value)
;;            (collect $a-value $row)))
;;        (make-tuple $row $new-row)
;;        (collect $new-row $resulting-grid))
;;      (make-tuple $resulting-grid $output)))
;; ```
```metta
(= (cellwise $a $b $fallback $output)
   (match-and &self
     "cellwise match of two grids"
     (length $a $h)
     (tuple-index $a 0 $first-row)
     (length $first-row $w)
     (match-all &self
       "iterate over rows"
       (range 0 $h 1 $i)
       (tuple-index $a $i $a-row)
       (tuple-index $b $i $b-row)
       (length $a-row $len-row)
       (match-all &self
         "iterate over values in row"
         (range 0 $len-row 1 $j)
         (tuple-index $a-row $j $a-value)
         (tuple-index $b-row $j $b-value)
         (match-and &self
           "compare values"
           (== $a-value $b-value $value)
           (not $value)
           (collect $fallback $row))
         (match-and &self
           "use a-value"
           (== $a-value $b-value)
           (collect $a-value $row)))
       (make-tuple $row $new-row)
       (collect $new-row $resulting-grid))
     (make-tuple $resulting-grid $output)))
```

;; def replace(grid: Grid, replacee: Integer, replacer: Integer) -> Grid:
;;     """ color substitution """
;;     return tuple((tuple((replacer if v == replacee else v for v in r)) for r in grid))
;; ```
;; (= (replace $grid $replacee $replacer $output)
;;    (match-and &self
;;      "color substitution"
;;      (length $grid $len)
;;      (match-all &self
;;        "iterate over rows"
;;        (range 0 $len 1 $i)
;;        (tuple-index $grid $i $r)
;;        (length $r $len-r)
;;        (match-all &self
;;          "iterate over values in row"
;;          (range 0 $len-r 1 $j)
;;          (tuple-index $r $j $v)
;;          (match-and &self
;;            "replace value"
;;            (== $v $replacee)
;;            (collect $replacer $new-row))
;;          (match-and &self
;;            "keep value"
;;            (not (== $v $replacee))
;;            (collect $v $new-row)))
;;        (make-tuple $new-row $new-r))
;;      (make-tuple $new-r $output)))
;; ```
```metta
(= (replace $grid $replacee $replacer $output)
   (match-and &self
     "color substitution"
     (length $grid $len)
     (match-all &self
       "iterate over rows"
       (range 0 $len 1 $i)
       (tuple-index $grid $i $r)
       (length $r $len-r)
       (match-all &self
         "iterate over values in row"
         (range 0 $len-r 1 $j)
         (tuple-index $r $j $v)
         (match-and &self
           "replace value"
           (== $v $replacee)
           (collect $replacer $new-row))
         (match-and &self
           "keep value"
           (not (== $v $replacee))
           (collect $v $new-row)))
       (make-tuple $new-row $new-r))
     (make-tuple $new-r $output)))
```

;; def switch(grid: Grid, a: Integer, b: Integer) -> Grid:
;;     """ color switching """
;;     return tuple((tuple((v if v != a and v != b else {a: b, b: a}[v] for v in r)) for r in grid))
;; ```
;; (= (switch $grid $a $b $output)
;;    (match-and &self
;;      "color switching"
;;      (length $grid $len)
;;      (match-all &self
;;        "iterate over rows"
;;        (range 0 $len 1 $i)
;;        (tuple-index $grid $i $r)
;;        (length $r $len-r)
;;        (match-all &self
;;          "iterate over values in row"
;;          (range 0 $len-r 1 $j)
;;          (tuple-index $r $j $v)
;;          (match-and &self
;;            "switch value"
;;            (or (== $v $a) (== $v $b))
;;            (make-tuple ($a $b) ($b $a) $switch-map)
;;            (tuple-index $switch-map $v $new-v)
;;            (collect $new-v $new-row))
;;          (match-and &self
;;            "keep value"
;;            (not (or (== $v $a) (== $v $b)))
;;            (collect $v $new-row)))
;;        (make-tuple $new-row $new-r))
;;      (make-tuple $new-r $output)))
;; ```
```metta
(= (switch $grid $a $b $output)
   (match-and &self
     "color switching"
     (length $grid $len)
     (match-all &self
       "iterate over rows"
       (range 0 $len 1 $i)
       (tuple-index $grid $i $r)
       (length $r $len-r)
       (match-all &self
         "iterate over values in row"
         (range 0 $len-r 1 $j)
         (tuple-index $r $j $v)
         (or (== $v $a) (== $v $b) $switch-condition)
         (match-and &self
           "switch value"
           $switch-condition
           (make-tuple ($a $b) ($b $a) $switch-map)
           (tuple-index $switch-map $v $new-v)
           (collect $new-v $new-row))
         (not (or (== $v $a) (== $v $b)) $keep-condition)
         (match-and &self
           "keep value"
           $keep-condition
           (collect $v $new-row)))
       (make-tuple $new-row $new-r))
     (make-tuple $new-r $output)))
```

;; def center(patch: Patch) -> IntegerTuple:
;;     """ center of the patch """
;;     return (uppermost(patch) + height(patch) // 2, leftmost(patch) + width(patch) // 2)
;; ``` 
;; (= (center $patch $output)
;;    (match-and &self
;;      "center of the patch"
;;      (uppermost $patch $uppermost)
;;      (height $patch $height)
;;      (// $height 2 $half-height)
;;      (+ $uppermost $half-height $center-y)
;;      (leftmost $patch $leftmost)
;;      (width $patch $width)
;;      (// $width 2 $half-width)
;;      (+ $leftmost $half-width $center-x)
;;      (make-tuple ($center-x $center-y) $output)))
;; ```
``` 
(= (center $patch $output)
   (match-and &self
     "center of the patch"
     (uppermost $patch $uppermost)
     (height $patch $height)
     (// $height 2 $half-height)
     (+ $uppermost $half-height $center-y)
     (leftmost $patch $leftmost)
     (width $patch $width)
     (// $width 2 $half-width)
     (+ $leftmost $half-width $center-x)
     (make-tuple ($center-x $center-y) $output)))
```

;; def position(a: Patch, b: Patch) -> IntegerTuple:
;;     """ relative position between two patches """
;;     ia, ja = center(toindices(a))
;;     ib, jb = center(toindices(b))
;;     if ia == ib:
;;         return (0, 1 if ja < jb else -1)
;;     elif ja == jb:
;;         return (1 if ia < ib else -1, 0)
;;     elif ia < ib:
;;         return (1, 1 if ja < jb else -1)
;;     elif ia > ib:
;;         return (-1, 1 if ja < jb else -1)
;; ```metta
;; (= (position $a $b $output)
;;    (match-and &self
;;      "relative position between two patches"
;;      (toindices $a $indices-a)
;;      (toindices $b $indices-b)
;;      (center $indices-a $center-a)
;;      (center $indices-b $center-b)
;;      (tuple-index $center-a 0 $ia)
;;      (tuple-index $center-a 1 $ja)
;;      (tuple-index $center-b 0 $ib)
;;      (tuple-index $center-b 1 $jb)
;;      (== $ia $ib)
;;      (if (< $ja $jb)
;;        (make-tuple (0 1) $output)
;;        (make-tuple (0 -1) $output))))
;; 
;; (= (position $a $b $output)
;;    (match-and &self
;;      "relative position between two patches"
;;      (toindices $a $indices-a)
;;      (toindices $b $indices-b)
;;      (center $indices-a $center-a)
;;      (center $indices-b $center-b)
;;      (tuple-index $center-a 0 $ia)
;;      (tuple-index $center-a 1 $ja)
;;      (tuple-index $center-b 0 $ib)
;;      (tuple-index $center-b 1 $jb)
;;      (== $ja $jb)
;;      (if (< $ia $ib)
;;        (make-tuple (1 0) $output)
;;        (make-tuple (-1 0) $output))))
;; 
;; (= (position $a $b $output)
;;    (match-and &self
;;      "relative position between two patches"
;;      (toindices $a $indices-a)
;;      (toindices $b $indices-b)
;;      (center $indices-a $center-a)
;;      (center $indices-b $center-b)
;;      (tuple-index $center-a 0 $ia)
;;      (tuple-index $center-a 1 $ja)
;;      (tuple-index $center-b 0 $ib)
;;      (tuple-index $center-b 1 $jb)
;;      (< $ia $ib)
;;      (if (< $ja $jb)
;;        (make-tuple (1 1) $output)
;;        (make-tuple (1 -1) $output))))
;; 
;; (= (position $a $b $output)
;;    (match-and &self
;;      "relative position between two patches"
;;      (toindices $a $indices-a)
;;      (toindices $b $indices-b)
;;      (center $indices-a $center-a)
;;      (center $indices-b $center-b)
;;      (tuple-index $center-a 0 $ia)
;;      (tuple-index $center-a 1 $ja)
;;      (tuple-index $center-b 0 $ib)
;;      (tuple-index $center-b 1 $jb)
;;      (> $ia $ib)
;;      (if (< $ja $jb)
;;        (make-tuple (-1 1) $output)
;;        (make-tuple (-1 -1) $output))))
;; ```
```metta
(= (position $a $b $output)
   (match-and &self
     "relative position between two patches"
     (toindices $a $indices-a)
     (toindices $b $indices-b)
     (center $indices-a $center-a)
     (center $indices-b $center-b)
     (tuple-index $center-a 0 $ia)
     (tuple-index $center-a 1 $ja)
     (tuple-index $center-b 0 $ib)
     (tuple-index $center-b 1 $jb)
     (== $ia $ib)
     (< $ja $jb) ;; Extracted condition
     (make-tuple (0 1) $output) ;; Use the extracted condition
     (make-tuple (0 -1) $output))) ;; Use the extracted condition

(= (position $a $b $output)
   (match-and &self
     "relative position between two patches"
     (toindices $a $indices-a)
     (toindices $b $indices-b)
     (center $indices-a $center-a)
     (center $indices-b $center-b)
     (tuple-index $center-a 0 $ia)
     (tuple-index $center-a 1 $ja)
     (tuple-index $center-b 0 $ib)
     (tuple-index $center-b 1 $jb)
     (== $ja $jb)
     (< $ia $ib) ;; Extracted condition
     (make-tuple (1 0) $output) ;; Use the extracted condition
     (make-tuple (-1 0) $output))) ;; Use the extracted condition

(= (position $a $b $output)
   (match-and &self
     "relative position between two patches"
     (toindices $a $indices-a)
     (toindices $b $indices-b)
     (center $indices-a $center-a)
     (center $indices-b $center-b)
     (tuple-index $center-a 0 $ia)
     (tuple-index $center-a 1 $ja)
     (tuple-index $center-b 0 $ib)
     (tuple-index $center-b 1 $jb)
     (< $ia $ib)
     (< $ja $jb) ;; Extracted condition
     (make-tuple (1 1) $output) ;; Use the extracted condition
     (make-tuple (1 -1) $output))) ;; Use the extracted condition

(= (position $a $b $output)
   (match-and &self
     "relative position between two patches"
     (toindices $a $indices-a)
     (toindices $b $indices-b)
     (center $indices-a $center-a)
     (center $indices-b $center-b)
     (tuple-index $center-a 0 $ia)
     (tuple-index $center-a 1 $ja)
     (tuple-index $center-b 0 $ib)
     (tuple-index $center-b 1 $jb)
     (> $ia $ib)
     (< $ja $jb) ;; Extracted condition
     (make-tuple (-1 1) $output) ;; Use the extracted condition
     (make-tuple (-1 -1) $output))) ;; Use the extracted condition
```

;; def index(grid: Grid, loc: IntegerTuple) -> Integer:
;;     """ color at location """
;;     i, j = loc
;;     h, w = (len(grid), len(grid[0]))
;;     if not (0 <= i < h and 0 <= j < w):
;;         return None
;;     return grid[loc[0]][loc[1]]
;; ```
;; (= (index $grid $loc $output)
;;    (match-and &self
;;      "color at location"
;;      (tuple-index $loc 0 $i)
;;      (tuple-index $loc 1 $j)
;;      (length $grid $h)
;;      (tuple-index $grid 0 $first-row)
;;      (length $first-row $w)
;;      (<= 0 $i $i-in-range)
;;      (< $i $h $i-in-range)
;;      (<= 0 $j $j-in-range)
;;      (< $j $w $j-in-range)
;;      (and $i-in-range $j-in-range)
;;      (tuple-index $grid $i $row)
;;      (tuple-index $row $j $output)))
;; 
;; (= (index $grid $loc $output)
;;    (match-and &self
;;      "color at location"
;;      (tuple-index $loc 0 $i)
;;      (tuple-index $loc 1 $j)
;;      (length $grid $h)
;;      (tuple-index $grid 0 $first-row)
;;      (length $first-row $w)
;;      (or (not (<= 0 $i))
;;          (not (< $i $h))
;;          (not (<= 0 $j))
;;          (not (< $j $w)))
;;      (var $output None)))
;; ```
```metta
(= (index $grid $loc $output)
   (match-and &self
     "color at location"
     (tuple-index $loc 0 $i)
     (tuple-index $loc 1 $j)
     (length $grid $h)
     (tuple-index $grid 0 $first-row)
     (length $first-row $w)
     (<= 0 $i $i-in-range)
     (< $i $h $i-in-range)
     (<= 0 $j $j-in-range)
     (< $j $w $j-in-range)
     (and $i-in-range $j-in-range)
     (tuple-index $grid $i $row)
     (tuple-index $row $j $output)))

(= (index $grid $loc $output)
   (match-and &self
     "color at location"
     (tuple-index $loc 0 $i)
     (tuple-index $loc 1 $j)
     (length $grid $h)
     (tuple-index $grid 0 $first-row)
     (length $first-row $w)
     (not (<= 0 $i) $not-i-range)
     (not (< $i $h) $not-i-range)
     (not (<= 0 $j) $not-j-range)
     (not (< $j $w) $not-j-range)
     (or $not-i-range $not-j-range)
     (var $output None)))
```

;; def canvas(value: Integer, dimensions: IntegerTuple) -> Grid:
;;     """ grid construction """
;;     return tuple((tuple((value for j in range(dimensions[1]))) for i in range(dimensions[0])))
;; ```
;; (= (canvas $value $dimensions $output)
;;    (match-and &self
;;      "grid construction"
;;      (tuple-index $dimensions 0 $dim0)
;;      (tuple-index $dimensions 1 $dim1)
;;      (- $dim0 1 $dim0-1)
;;      (match-all &self
;;        "iterate over rows"
;;        (range 0 $dim0-1 1 $i)
;;        (- $dim1 1 $dim1-1)
;;        (match-all &self
;;          "iterate over columns"
;;          (range 0 $dim1-1 1 $j)
;;          (collect $value $row))
;;        (make-tuple $row $new-row)
;;        (collect $new-row $grid))
;;      (make-tuple $grid $output)))
;; ```
```metta
(= (canvas $value $dimensions $output)
   (match-and &self
     "grid construction"
     (tuple-index $dimensions 0 $dim0)
     (tuple-index $dimensions 1 $dim1)
     (- $dim0 1 $dim0-1)
     (match-all &self
       "iterate over rows"
       (range 0 $dim0-1 1 $i)
       (- $dim1 1 $dim1-1)
       (match-all &self
         "iterate over columns"
         (range 0 $dim1-1 1 $j)
         (collect $value $row))
       (make-tuple $row $new-row)
       (collect $new-row $grid))
     (make-tuple $grid $output)))
```

;; def corners(patch: Patch) -> Indices:
;;     """ indices of corners """
;;     return frozenset({ulcorner(patch), urcorner(patch), llcorner(patch), lrcorner(patch)})
;; ```
;; (= (corners $patch $output)
;;    (match-and &self
;;      "indices of corners"
;;      (ulcorner $patch $ul)
;;      (urcorner $patch $ur)
;;      (llcorner $patch $ll)
;;      (lrcorner $patch $lr)
;;      (make-frozenset ($ul $ur $ll $lr) $output)))
;; ```
```metta
(= (corners $patch $output)
   (match-and &self
     "indices of corners"
     (ulcorner $patch $ul)
     (urcorner $patch $ur)
     (llcorner $patch $ll)
     (lrcorner $patch $lr)
     (make-frozenset $corners-set $output)
     (make-tuple ($ul $ur $ll $lr) $corners-set)))
```

;; def connect(a: IntegerTuple, b: IntegerTuple) -> Indices:
;;     """ line between two points """
;;     ai, aj = a
;;     bi, bj = b
;;     si = min(ai, bi)
;;     ei = max(ai, bi) + 1
;;     sj = min(aj, bj)
;;     ej = max(aj, bj) + 1
;;     if ai == bi:
;;         return frozenset(((ai, j) for j in range(sj, ej)))
;;     elif aj == bj:
;;         return frozenset(((i, aj) for i in range(si, ei)))
;;     elif bi - ai == bj - aj:
;;         return frozenset(((i, j) for i, j in zip(range(si, ei), range(sj, ej))))
;;     elif bi - ai == aj - bj:
;;         return frozenset(((i, j) for i, j in zip(range(si, ei), range(ej - 1, sj - 1, -1))))
;;     return frozenset()
;; ```
;; (= (connect $a $b $output)
;;    (match-and &self
;;      "line between two points"
;;      (tuple-index $a 0 $ai)
;;      (tuple-index $a 1 $aj)
;;      (tuple-index $b 0 $bi)
;;      (tuple-index $b 1 $bj)
;;      (min $ai $bi $si)
;;      (max $ai $bi $max-ai-bi)
;;      (+ $max-ai-bi 1 $ei)
;;      (min $aj $bj $sj)
;;      (max $aj $bj $max-aj-bj)
;;      (+ $max-aj-bj 1 $ej)
;;      (match-and &self
;;        "vertical line"
;;        (== $ai $bi)
;;        (match-all &self
;;          "iterate over j"
;;          (range $sj $ej 1 $j)
;;          (make-tuple ($ai $j) $point)
;;          (collect $point $points)))
;;      (make-frozenset $points $output))
;;    (match-and &self
;;      "horizontal line"
;;      (== $aj $bj)
;;      (match-all &self
;;        "iterate over i"
;;        (range $si $ei 1 $i)
;;        (make-tuple ($i $aj) $point)
;;        (collect $point $points)))
;;    (make-frozenset $points $output))
;;    (match-and &self
;;      "diagonal line 1"
;;      (== (- $bi $ai) (- $bj $aj))
;;      (match-all &self
;;        "iterate over i, j"
;;        (range $si $ei 1 $i)
;;        (range $sj $ej 1 $j)
;;        (make-tuple ($i $j) $point)
;;        (collect $point $points)))
;;    (make-frozenset $points $output))
;;    (match-and &self
;;      "diagonal line 2"
;;      (== (- $bi $ai) (- $aj $bj))
;;      (match-all &self
;;        "iterate over i, j"
;;        (range $si $ei 1 $i)
;;        (range (- $ej 1) (- $sj 1) -1 $j)
;;        (make-tuple ($i $j) $point)
;;        (collect $point $points)))
;;    (make-frozenset $points $output))
;;    (match-and &self
;;      "no line"
;;      (make-frozenset () $output)))
;; ```
```metta
(= (connect $a $b $output)
   (match-and &self
     "line between two points"
     (tuple-index $a 0 $ai)
     (tuple-index $a 1 $aj)
     (tuple-index $b 0 $bi)
     (tuple-index $b 1 $bj)
     (min $ai $bi $si)
     (max $ai $bi $max-ai-bi)
     (+ $max-ai-bi 1 $ei)
     (min $aj $bj $sj)
     (max $aj $bj $max-aj-bj)
     (+ $max-aj-bj 1 $ej)
     (match-and &self
       "vertical line"
       (== $ai $bi)
       (match-all &self
         "iterate over j"
         (range $sj $ej 1 $j)
         (make-tuple ($ai $j) $point)
         (collect $point $points)))
     (make-frozenset $points $output))
   (match-and &self
     "horizontal line"
     (== $aj $bj)
     (match-all &self
       "iterate over i"
       (range $si $ei 1 $i)
       (make-tuple ($i $aj) $point)
       (collect $point $points)))
   (make-frozenset $points $output))
   (match-and &self
     "diagonal line 1"
     (let (- $bi $ai $diff1))
     (let (- $bj $aj $diff2))
     (== $diff1 $diff2)
     (match-all &self
       "iterate over i, j"
       (range $si $ei 1 $i)
       (range $sj $ej 1 $j)
       (make-tuple ($i $j) $point)
       (collect $point $points)))
   (make-frozenset $points $output))
   (match-and &self
     "diagonal line 2"
     (let (- $bi $ai $diff3))
     (let (- $aj $bj $diff4))
     (== $diff3 $diff4)
     (match-all &self
       "iterate over i, j"
       (range $si $ei 1 $i)
       (let (- $ej 1 $ej-1))
       (let (- $sj 1 $sj-1))
       (range $ej-1 $sj-1 -1 $j)
       (make-tuple ($i $j) $point)
       (collect $point $points)))
   (make-frozenset $points $output))
   (match-and &self
     "no line"
     (make-frozenset () $output)))
```

;; def cover(grid: Grid, patch: Patch) -> Grid:
;;     """ remove object from grid """
;;     return fill(grid, mostcolor(grid), toindices(patch))
;; ```
;; (= (cover $grid $patch $output)
;;    (match-and &self
;;      "remove object from grid"
;;      (mostcolor $grid $most-color)
;;      (toindices $patch $indices)
;;      (fill $grid $most-color $indices $output)))
;; ```
```metta
(= (cover $grid $patch $output)
   (match-and &self
     "remove object from grid"
     (mostcolor $grid $most-color)
     (toindices $patch $indices)
     (fill $grid $most-color $indices $output)))
```

;; def trim(grid: Grid) -> Grid:
;;     """ trim border of grid """
;;     return tuple((r[1:-1] for r in grid[1:-1]))
;; ```
;; (= (trim $grid $output)
;;    (match-and &self
;;      "trim border of grid"
;;      (length $grid $len)
;;      (- $len 1 $len-1)
;;      (match-all &self
;;        "iterate over rows excluding borders"
;;        (range 1 $len-1 1 $i)
;;        (tuple-index $grid $i $r)
;;        (length $r $len-r)
;;        (- $len-r 1 $len-r-1)
;;        (slice $r 1 $len-r-1 $trimmed-r)
;;        (collect $trimmed-r $trimmed-rows))
;;      (make-tuple $trimmed-rows $output)))
;; ```
```metta
(= (trim $grid $output)
   (match-and &self
     "trim border of grid"
     (length $grid $len)
     (- $len 1 $len-1)
     (match-all &self
       "iterate over rows excluding borders"
       (range 1 $len-1 1 $i)
       (tuple-index $grid $i $r)
       (length $r $len-r)
       (- $len-r 1 $len-r-1)
       (slice $r 1 $len-r-1 $trimmed-r)
       (collect $trimmed-r $trimmed-rows))
     (make-tuple $trimmed-rows $output)))
```

;; def move(grid: Grid, obj: Object, offset: IntegerTuple) -> Grid:
;;     """ move object on grid """
;;     return paint(cover(grid, obj), shift(obj, offset))
;; ```
;; (= (move $grid $obj $offset $output)
;;    (match-and &self
;;      "move object on grid"
;;      (cover $grid $obj $covered-grid)
;;      (shift $obj $offset $shifted-obj)
;;      (paint $covered-grid $shifted-obj $output)))
;; ```
```metta
(= (move $grid $obj $offset $output)
   (match-and &self
     "move object on grid"
     (cover $grid $obj $covered-grid)
     (shift $obj $offset $shifted-obj)
     (paint $covered-grid $shifted-obj $output)))
```

;; def tophalf(grid: Grid) -> Grid:
;;     """ upper half of grid """
;;     return grid[:len(grid) // 2]
;; ```metta
;; (= (tophalf $grid $output)
;;    (match-and &self
;;      "upper half of grid"
;;      (length $grid $len)
;;      (/ $len 2 $half-len)
;;      (range 0 $half-len 1 $i)
;;      (tuple-index $grid $i $row)
;;      (collect $row $half-grid)
;;      (make-tuple $half-grid $output)))
;; ```
```metta
(= (tophalf $grid $output)
   (match-and &self
     "upper half of grid"
     (length $grid $len)
     (/ $len 2 $half-len)
     (range 0 $half-len 1 $i)
     (tuple-index $grid $i $row)
     (collect $row $half-grid)
     (make-tuple $half-grid $output)))
```

;; def bottomhalf(grid: Grid) -> Grid:
;;     """ lower half of grid """
;;     return grid[len(grid) // 2 + len(grid) % 2:]
;; ```  
;; (= (bottomhalf $grid $output)
;;    (match-and &self
;;      "lower half of grid"
;;      (length $grid $len)
;;      (div $len 2 $half-len)
;;      (mod $len 2 $mod-len)
;;      (+ $half-len $mod-len $start-index)
;;      (slice $grid $start-index $len $output)))
;; ```
```  
(= (bottomhalf $grid $output)
   (match-and &self
     "lower half of grid"
     (length $grid $len)
     (div $len 2 $half-len)
     (mod $len 2 $mod-len)
     (+ $half-len $mod-len $start-index)
     (slice $grid $start-index $len $output)))
```

;; def lefthalf(grid: Grid) -> Grid:
;;     """ left half of grid """
;;     return rot270(tophalf(rot90(grid)))
;; ```metta
;; (= (lefthalf $grid $output)
;;    (match-and &self
;;      "left half of grid"
;;      (rot90 $grid $rotated)
;;      (tophalf $rotated $top)
;;      (rot270 $top $output)))
;; ```
```metta
(= (lefthalf $grid $output)
   (match-and &self
     "left half of grid"
     (rot90 $grid $rotated)
     (tophalf $rotated $top)
     (rot270 $top $output)))
```

;; def righthalf(grid: Grid) -> Grid:
;;     """ right half of grid """
;;     return rot270(bottomhalf(rot90(grid)))
;; ```
;; (= (righthalf $grid $output)
;;    (match-and &self
;;      "right half of grid"
;;      (rot90 $grid $rotated-grid)
;;      (bottomhalf $rotated-grid $bottom-half)
;;      (rot270 $bottom-half $output)))
;; ```
```metta
(= (righthalf $grid $output)
   (match-and &self
     "right half of grid"
     (rot90 $grid $rotated-grid)
     (bottomhalf $rotated-grid $bottom-half)
     (rot270 $bottom-half $rotated-bottom-half)
     (assign $rotated-bottom-half $output)))
```

;; def vfrontier(location: IntegerTuple) -> Indices:
;;     """ vertical frontier """
;;     return frozenset(((i, location[1]) for i in range(30)))
;; ``` 
;; (= (vfrontier $location $output)
;;    (match-and &self
;;      "vertical frontier"
;;      (tuple-index $location 1 $y)
;;      (range 0 29 1 $i)
;;      (make-tuple ($i $y) $tuple)
;;      (collect $tuple $tuples)
;;      (make-frozenset $tuples $output)))
;; ```
``` 
(= (vfrontier $location $output)
   (match-and &self
     "vertical frontier"
     (tuple-index $location 1 $y)
     (range 0 29 1 $i)
     (make-tuple ($i $y) $tuple)
     (collect $tuple $tuples)
     (make-frozenset $tuples $output)))
```

;; def hfrontier(location: IntegerTuple) -> Indices:
;;     """ horizontal frontier """
;;     return frozenset(((location[0], j) for j in range(30)))
;; ``` 
;; (= (hfrontier $location $output)
;;    (match-and &self
;;      "horizontal frontier"
;;      (tuple-index $location 0 $x)
;;      (make-frozenset $indices $output)
;;      (match-all &self
;;        "iterate over range"
;;        (range 0 29 1 $j)
;;        (make-tuple ($x $j) $tuple)
;;        (collect $tuple $indices))))
;; ```
``` 
(= (hfrontier $location $output)
   (match-and &self
     "horizontal frontier"
     (tuple-index $location 0 $x)
     (make-frozenset $indices $output)
     (match-all &self
       "iterate over range"
       (range 0 29 1 $j)
       (make-tuple ($x $j) $tuple)
       (collect $tuple $indices))))
```

;; def backdrop(patch: Patch) -> Indices:
;;     """ indices in bounding box of patch """
;;     indices = toindices(patch)
;;     si, sj = ulcorner(indices)
;;     ei, ej = lrcorner(patch)
;;     return frozenset(((i, j) for i in range(si, ei + 1) for j in range(sj, ej + 1)))
;; ```
;; (= (backdrop $patch $output)
;;    (match-and &self
;;      "indices in bounding box of patch"
;;      (toindices $patch $indices)
;;      (ulcorner $indices $ulcorner)
;;      (tuple-index $ulcorner 0 $si)
;;      (tuple-index $ulcorner 1 $sj)
;;      (lrcorner $patch $lrcorner)
;;      (tuple-index $lrcorner 0 $ei)
;;      (tuple-index $lrcorner 1 $ej)
;;      (+ $ei 1 $ei1)
;;      (+ $ej 1 $ej1)
;;      (match-all &self
;;        "iterate over i and j"
;;        (range $si $ei1 1 $i)
;;        (range $sj $ej1 1 $j)
;;        (make-tuple ($i $j) $index)
;;        (collect $index $indices-set))
;;      (make-frozenset $indices-set $output)))
;; ```
```metta
(= (backdrop $patch $output)
   (match-and &self
     "indices in bounding box of patch"
     (toindices $patch $indices)
     (ulcorner $indices $ulcorner)
     (tuple-index $ulcorner 0 $si)
     (tuple-index $ulcorner 1 $sj)
     (lrcorner $patch $lrcorner)
     (tuple-index $lrcorner 0 $ei)
     (tuple-index $lrcorner 1 $ej)
     (+ $ei 1 $ei1)
     (+ $ej 1 $ej1)
     (match-all &self
       "iterate over i and j"
       (range $si $ei1 1 $i)
       (range $sj $ej1 1 $j)
       (make-tuple ($i $j) $index)
       (collect $index $indices-set))
     (make-frozenset $indices-set $output)))
```

;; def delta(patch: Patch) -> Indices:
;;     """ indices in bounding box but not part of patch """
;;     return backdrop(patch) - toindices(patch)
;; ```scheme
;; (= (delta $patch $output)
;;    (match-and &self
;;      "indices in bounding box but not part of patch"
;;      (backdrop $patch $backdrop-indices)
;;      (toindices $patch $patch-indices)
;;      (- $backdrop-indices $patch-indices $output)))
;; ```
```scheme
(= (delta $patch $output)
   (match-and &self
     "indices in bounding box but not part of patch"
     (backdrop $patch $backdrop-indices)
     (toindices $patch $patch-indices)
     (- $backdrop-indices $patch-indices $difference) ;; Extracted - operation into a separate statement
     (assign $difference $output))) ;; Use the extracted variable
```

;; def gravitate(source: Patch, destination: Patch) -> IntegerTuple:
;;     """ direction to move source until adjacent to destination """
;;     si, sj = center(source)
;;     di, dj = center(destination)
;;     i, j = (0, 0)
;;     if vmatching(source, destination):
;;         i = 1 if si < di else -1
;;     else:
;;         j = 1 if sj < dj else -1
;;     gi, gj = (i, j)
;;     c = 0
;;     while not adjacent(source, destination) and c < 42:
;;         c += 1
;;         gi += i
;;         gj += j
;;         source = shift(source, (i, j))
;;     return (gi - i, gj - j)
;; ```metta
;; (= (gravitate $source $destination $output)
;;    (match-and &self
;;      "direction to move source until adjacent to destination"
;;      (center $source $si-sj)
;;      (tuple-index $si-sj 0 $si)
;;      (tuple-index $si-sj 1 $sj)
;;      (center $destination $di-dj)
;;      (tuple-index $di-dj 0 $di)
;;      (tuple-index $di-dj 1 $dj)
;;      (make-tuple (0 0) $i-j)
;;      (tuple-index $i-j 0 $i)
;;      (tuple-index $i-j 1 $j)
;;      (vmatching $source $destination)
;;      (match-and &self
;;        "determine i"
;;        (< $si $di)
;;        (assign 1 $i))
;;      (match-and &self
;;        "determine i"
;;        (not (< $si $di))
;;        (assign -1 $i))
;;      (not (vmatching $source $destination))
;;      (match-and &self
;;        "determine j"
;;        (< $sj $dj)
;;        (assign 1 $j))
;;      (match-and &self
;;        "determine j"
;;        (not (< $sj $dj))
;;        (assign -1 $j))
;;      (make-tuple ($i $j) $gi-gj)
;;      (tuple-index $gi-gj 0 $gi)
;;      (tuple-index $gi-gj 1 $gj)
;;      (assign 0 $c)
;;      (gravitate-helper $source $destination $i $j $gi $gj $c $output)))
;; 
;; (= (gravitate-helper $source $destination $i $j $gi $gj $c $output)
;;    (match-and &self
;;      "recursive gravitate helper"
;;      (not (adjacent $source $destination))
;;      (< $c 42)
;;      (+ $c 1 $new-c)
;;      (+ $gi $i $new-gi)
;;      (+ $gj $j $new-gj)
;;      (shift $source (make-tuple ($i $j)) $new-source)
;;      (gravitate-helper $new-source $destination $i $j $new-gi $new-gj $new-c $output)))
;; 
;; (= (gravitate-helper $source $destination $i $j $gi $gj $c $output)
;;    (match-and &self
;;      "base case for gravitate helper"
;;      (adjacent $source $destination)
;;      (- $gi $i $final-gi)
;;      (- $gj $j $final-gj)
;;      (make-tuple ($final-gi $final-gj) $output)))
;; ```
```metta
(= (gravitate $source $destination $output)
   (match-and &self
     "direction to move source until adjacent to destination"
     (center $source $si-sj)
     (tuple-index $si-sj 0 $si)
     (tuple-index $si-sj 1 $sj)
     (center $destination $di-dj)
     (tuple-index $di-dj 0 $di)
     (tuple-index $di-dj 1 $dj)
     (make-tuple (0 0) $i-j)
     (tuple-index $i-j 0 $i)
     (tuple-index $i-j 1 $j)
     (vmatching $source $destination)
     (match-and &self
       "determine i"
       (< $si $di)
       (assign 1 $i))
     (match-and &self
       "determine i"
       (not (< $si $di))
       (assign -1 $i))
     (not (vmatching $source $destination))
     (match-and &self
       "determine j"
       (< $sj $dj)
       (assign 1 $j))
     (match-and &self
       "determine j"
       (not (< $sj $dj))
       (assign -1 $j))
     (make-tuple ($i $j) $gi-gj)
     (tuple-index $gi-gj 0 $gi)
     (tuple-index $gi-gj 1 $gj)
     (assign 0 $c)
     (gravitate-helper $source $destination $i $j $gi $gj $c $output)))

(= (gravitate-helper $source $destination $i $j $gi $gj $c $output)
   (match-and &self
     "recursive gravitate helper"
     (not (adjacent $source $destination))
     (< $c 42)
     (+ $c 1 $new-c)
     (make-tuple ($i $j) $shift-tuple)
     (shift $source $shift-tuple $new-source)
     (+ $gi $i $new-gi)
     (+ $gj $j $new-gj)
     (gravitate-helper $new-source $destination $i $j $new-gi $new-gj $new-c $output)))

(= (gravitate-helper $source $destination $i $j $gi $gj $c $output)
   (match-and &self
     "base case for gravitate helper"
     (adjacent $source $destination)
     (- $gi $i $final-gi)
     (- $gj $j $final-gj)
     (make-tuple ($final-gi $final-gj) $output)))
```

;; def inbox(patch: Patch) -> Indices:
;;     """ inbox for patch """
;;     ai, aj = (uppermost(patch) + 1, leftmost(patch) + 1)
;;     bi, bj = (lowermost(patch) - 1, rightmost(patch) - 1)
;;     si, sj = (min(ai, bi), min(aj, bj))
;;     ei, ej = (max(ai, bi), max(aj, bj))
;;     vlines = {(i, sj) for i in range(si, ei + 1)} | {(i, ej) for i in range(si, ei + 1)}
;;     hlines = {(si, j) for j in range(sj, ej + 1)} | {(ei, j) for j in range(sj, ej + 1)}
;;     return frozenset(vlines | hlines)
;; ```
;; (= (inbox $patch $output)
;;    (match-and &self
;;      "inbox for patch"
;;      (uppermost $patch $uppermost)
;;      (+ $uppermost 1 $ai)
;;      (leftmost $patch $leftmost)
;;      (+ $leftmost 1 $aj)
;;      (lowermost $patch $lowermost)
;;      (- $lowermost 1 $bi)
;;      (rightmost $patch $rightmost)
;;      (- $rightmost 1 $bj)
;;      (min $ai $bi $si)
;;      (min $aj $bj $sj)
;;      (max $ai $bi $ei)
;;      (max $aj $bj $ej)
;;      (match-all &self
;;        "vertical lines"
;;        (+ $ei 1 $ei+1)
;;        (range $si $ei+1 1 $i)
;;        (make-tuple ($i $sj) $vline1)
;;        (make-tuple ($i $ej) $vline2)
;;        (collect $vline1 $vlines)
;;        (collect $vline2 $vlines))
;;      (match-all &self
;;        "horizontal lines"
;;        (+ $ej 1 $ej+1)
;;        (range $sj $ej+1 1 $j)
;;        (make-tuple ($si $j) $hline1)
;;        (make-tuple ($ei $j) $hline2)
;;        (collect $hline1 $hlines)
;;        (collect $hline2 $hlines))
;;      (union $vlines $hlines $lines)
;;      (make-frozenset $lines $output)))
;; ```
```metta
(= (inbox $patch $output)
   (match-and &self
     "inbox for patch"
     (uppermost $patch $uppermost)
     (+ $uppermost 1 $ai)
     (leftmost $patch $leftmost)
     (+ $leftmost 1 $aj)
     (lowermost $patch $lowermost)
     (- $lowermost 1 $bi)
     (rightmost $patch $rightmost)
     (- $rightmost 1 $bj)
     (min $ai $bi $si)
     (min $aj $bj $sj)
     (max $ai $bi $ei)
     (max $aj $bj $ej)
     (match-all &self
       "vertical lines"
       (+ $ei 1 $ei+1)
       (range $si $ei+1 1 $i)
       (make-tuple ($i $sj) $vline1)
       (make-tuple ($i $ej) $vline2)
       (collect $vline1 $vlines-temp1)
       (collect $vline2 $vlines-temp2))
     (union $vlines-temp1 $vlines-temp2 $vlines)
     (match-all &self
       "horizontal lines"
       (+ $ej 1 $ej+1)
       (range $sj $ej+1 1 $j)
       (make-tuple ($si $j) $hline1)
       (make-tuple ($ei $j) $hline2)
       (collect $hline1 $hlines-temp1)
       (collect $hline2 $hlines-temp2))
     (union $hlines-temp1 $hlines-temp2 $hlines)
     (union $vlines $hlines $lines)
     (make-frozenset $lines $output)))
```

;; def outbox(patch: Patch) -> Indices:
;;     """ outbox for patch """
;;     ai, aj = (uppermost(patch) - 1, leftmost(patch) - 1)
;;     bi, bj = (lowermost(patch) + 1, rightmost(patch) + 1)
;;     si, sj = (min(ai, bi), min(aj, bj))
;;     ei, ej = (max(ai, bi), max(aj, bj))
;;     vlines = {(i, sj) for i in range(si, ei + 1)} | {(i, ej) for i in range(si, ei + 1)}
;;     hlines = {(si, j) for j in range(sj, ej + 1)} | {(ei, j) for j in range(sj, ej + 1)}
;;     return frozenset(vlines | hlines)
;; ```metta
;; (= (outbox $patch $output)
;;    (match-and &self
;;      "outbox for patch"
;;      (uppermost $patch $uppermost)
;;      (leftmost $patch $leftmost)
;;      (- $uppermost 1 $ai)
;;      (- $leftmost 1 $aj)
;;      (lowermost $patch $lowermost)
;;      (rightmost $patch $rightmost)
;;      (+ $lowermost 1 $bi)
;;      (+ $rightmost 1 $bj)
;;      (min $ai $bi $si)
;;      (min $aj $bj $sj)
;;      (max $ai $bi $ei)
;;      (max $aj $bj $ej)
;;      (match-all &self
;;        "vertical lines"
;;        (+ $ei 1 $ei+1)
;;        (range $si $ei+1 1 $i)
;;        (make-tuple ($i $sj) $vline1)
;;        (make-tuple ($i $ej) $vline2)
;;        (collect $vline1 $vlines)
;;        (collect $vline2 $vlines))
;;      (match-all &self
;;        "horizontal lines"
;;        (+ $ej 1 $ej+1)
;;        (range $sj $ej+1 1 $j)
;;        (make-tuple ($si $j) $hline1)
;;        (make-tuple ($ei $j) $hline2)
;;        (collect $hline1 $hlines)
;;        (collect $hline2 $hlines))
;;      (union $vlines $hlines $all-lines)
;;      (make-frozenset $all-lines $output)))
;; ```
```metta
(= (outbox $patch $output)
   (match-and &self
     "outbox for patch"
     (uppermost $patch $uppermost)
     (leftmost $patch $leftmost)
     (- $uppermost 1 $ai)
     (- $leftmost 1 $aj)
     (lowermost $patch $lowermost)
     (rightmost $patch $rightmost)
     (+ $lowermost 1 $bi)
     (+ $rightmost 1 $bj)
     (min $ai $bi $si)
     (min $aj $bj $sj)
     (max $ai $bi $ei)
     (max $aj $bj $ej)
     (match-all &self
       "vertical lines"
       (+ $ei 1 $ei+1)
       (range $si $ei+1 1 $i)
       (make-tuple ($i $sj) $vline1)
       (make-tuple ($i $ej) $vline2)
       (collect $vline1 $vlines)
       (collect $vline2 $vlines))
     (match-all &self
       "horizontal lines"
       (+ $ej 1 $ej+1)
       (range $sj $ej+1 1 $j)
       (make-tuple ($si $j) $hline1)
       (make-tuple ($ei $j) $hline2)
       (collect $hline1 $hlines)
       (collect $hline2 $hlines))
     (union $vlines $hlines $all-lines)
     (make-frozenset $all-lines $output)))
```

;; def box(patch: Patch) -> Indices:
;;     """ outline of patch """
;;     ai, aj = ulcorner(patch)
;;     bi, bj = lrcorner(patch)
;;     si, sj = (min(ai, bi), min(aj, bj))
;;     ei, ej = (max(ai, bi), max(aj, bj))
;;     vlines = {(i, sj) for i in range(si, ei + 1)} | {(i, ej) for i in range(si, ei + 1)}
;;     hlines = {(si, j) for j in range(sj, ej + 1)} | {(ei, j) for j in range(sj, ej + 1)}
;;     return frozenset(vlines | hlines)
;; ```
;; (= (box $patch $output)
;;    (match-and &self
;;      "outline of patch"
;;      (ulcorner $patch $ulcorner)
;;      (tuple-index $ulcorner 0 $ai)
;;      (tuple-index $ulcorner 1 $aj)
;;      (lrcorner $patch $lrcorner)
;;      (tuple-index $lrcorner 0 $bi)
;;      (tuple-index $lrcorner 1 $bj)
;;      (min $ai $bi $si)
;;      (min $aj $bj $sj)
;;      (max $ai $bi $ei)
;;      (max $aj $bj $ej)
;;      (match-all &self
;;        "vertical lines"
;;        (range $si (+ $ei 1) 1 $i)
;;        (make-tuple ($i $sj) $vline1)
;;        (make-tuple ($i $ej) $vline2)
;;        (collect $vline1 $vlines)
;;        (collect $vline2 $vlines))
;;      (match-all &self
;;        "horizontal lines"
;;        (range $sj (+ $ej 1) 1 $j)
;;        (make-tuple ($si $j) $hline1)
;;        (make-tuple ($ei $j) $hline2)
;;        (collect $hline1 $hlines)
;;        (collect $hline2 $hlines))
;;      (union $vlines $hlines $lines)
;;      (make-frozenset $lines $output)))
;; ```
```metta
(= (box $patch $output)
   (match-and &self
     "outline of patch"
     (ulcorner $patch $ulcorner)
     (tuple-index $ulcorner 0 $ai)
     (tuple-index $ulcorner 1 $aj)
     (lrcorner $patch $lrcorner)
     (tuple-index $lrcorner 0 $bi)
     (tuple-index $lrcorner 1 $bj)
     (min $ai $bi $si)
     (min $aj $bj $sj)
     (max $ai $bi $ei)
     (max $aj $bj $ej)
     (match-all &self
       "vertical lines"
       (+ $ei 1 $ei-plus-1) ;; Extracted + into a separate statement
       (range $si $ei-plus-1 1 $i)
       (make-tuple ($i $sj) $vline1)
       (make-tuple ($i $ej) $vline2)
       (collect $vline1 $vlines)
       (collect $vline2 $vlines))
     (match-all &self
       "horizontal lines"
       (+ $ej 1 $ej-plus-1) ;; Extracted + into a separate statement
       (range $sj $ej-plus-1 1 $j)
       (make-tuple ($si $j) $hline1)
       (make-tuple ($ei $j) $hline2)
       (collect $hline1 $hlines)
       (collect $hline2 $hlines))
     (union $vlines $hlines $lines)
     (make-frozenset $lines $output)))
```

;; def shoot(start: IntegerTuple, direction: IntegerTuple) -> Indices:
;;     """ line from starting point and direction """
;;     return connect(start, (start[0] + 42 * direction[0], start[1] + 42 * direction[1]))
;; ```scheme
;; (= (shoot $start $direction $output)
;;    (match-and &self
;;      "line from starting point and direction"
;;      (tuple-index $start 0 $start-x)
;;      (tuple-index $start 1 $start-y)
;;      (tuple-index $direction 0 $dir-x)
;;      (tuple-index $direction 1 $dir-y)
;;      (* 42 $dir-x $scaled-dir-x)
;;      (* 42 $dir-y $scaled-dir-y)
;;      (+ $start-x $scaled-dir-x $end-x)
;;      (+ $start-y $scaled-dir-y $end-y)
;;      (make-tuple ($end-x $end-y) $end)
;;      (connect $start $end $output)))
;; ```
```scheme
(= (shoot $start $direction $output)
   (match-and &self
     "line from starting point and direction"
     (tuple-index $start 0 $start-x)
     (tuple-index $start 1 $start-y)
     (tuple-index $direction 0 $dir-x)
     (tuple-index $direction 1 $dir-y)
     (* 42 $dir-x $scaled-dir-x)
     (* 42 $dir-y $scaled-dir-y)
     (+ $start-x $scaled-dir-x $end-x)
     (+ $start-y $scaled-dir-y $end-y)
     (make-tuple ($end-x $end-y) $end)
     (connect $start $end $output)))
```

;; def occurrences(grid: Grid, obj: Object) -> Indices:
;;     """ locations of occurrences of object in grid """
;;     occs = set()
;;     normed = normalize(obj)
;;     h, w = (len(grid), len(grid[0]))
;;     oh, ow = shape(obj)
;;     h2, w2 = (h - oh + 1, w - ow + 1)
;;     for i in range(h2):
;;         for j in range(w2):
;;             occurs = True
;;             for v, (a, b) in shift(normed, (i, j)):
;;                 if not (0 <= a < h and 0 <= b < w and (grid[a][b] == v)):
;;                     occurs = False
;;                     break
;;             if occurs:
;;                 occs.add((i, j))
;;     return frozenset(occs)
;; ```metta
;; (= (occurrences $grid $obj $output)
;;    (match-and &self
;;      "locations of occurrences of object in grid"
;;      (normalize $obj $normed)
;;      (length $grid $h)
;;      (tuple-index $grid 0 $first-row)
;;      (length $first-row $w)
;;      (shape $obj ($oh $ow))
;;      (- $h $oh $h-diff)
;;      (+ $h-diff 1 $h2)
;;      (- $w $ow $w-diff)
;;      (+ $w-diff 1 $w2)
;;      (match-all &self
;;        "iterate over possible starting positions"
;;        (range 0 $h2 1 $i)
;;        (range 0 $w2 1 $j)
;;        (shift $normed ($i $j) $shifted)
;;        (occurs-helper $grid $shifted $h $w $occurs)
;;        (match-and &self
;;          "check occurrence"
;;          (== $occurs true)
;;          (make-tuple ($i $j) $occ-pos)
;;          (collect $occ-pos $occs)))
;;      (make-frozenset $occs $output)))
;; 
;; (= (occurs-helper $grid $shifted $h $w $occurs)
;;    (match-and &self
;;      "check if object occurs at position"
;;      (set $occurs true)
;;      (length $shifted $len)
;;      (match-all &self
;;        "iterate over shifted elements"
;;        (range 0 $len 1 $k)
;;        (tuple-index $shifted $k ($v ($a $b)))
;;        (match-and &self
;;          "check bounds and value"
;;          (not (and (>= $a 0) (< $a $h) (>= $b 0) (< $b $w)))
;;          (set $occurs false))
;;        (match-and &self
;;          "check grid value"
;;          (and (>= $a 0) (< $a $h) (>= $b 0) (< $b $w))
;;          (tuple-index $grid $a $row)
;;          (tuple-index $row $b $grid-val)
;;          (not (== $grid-val $v))
;;          (set $occurs false)))))
;; ```
```metta
(= (occurrences $grid $obj $output)
   (match-and &self
     "locations of occurrences of object in grid"
     (normalize $obj $normed)
     (length $grid $h)
     (tuple-index $grid 0 $first-row)
     (length $first-row $w)
     (shape $obj ($oh $ow))
     (- $h $oh $h-diff)
     (+ $h-diff 1 $h2)
     (- $w $ow $w-diff)
     (+ $w-diff 1 $w2)
     (match-all &self
       "iterate over possible starting positions"
       (range 0 $h2 1 $i)
       (range 0 $w2 1 $j)
       (shift $normed ($i $j) $shifted)
       (occurs-helper $grid $shifted $h $w $occurs)
       (match-and &self
         "check occurrence"
         (== $occurs true)
         (make-tuple ($i $j) $occ-pos)
         (collect $occ-pos $occs)))
     (make-frozenset $occs $output)))

(= (occurs-helper $grid $shifted $h $w $occurs)
   (match-and &self
     "check if object occurs at position"
     (set $occurs true)
     (length $shifted $len)
     (match-all &self
       "iterate over shifted elements"
       (range 0 $len 1 $k)
       (tuple-index $shifted $k ($v ($a $b)))
       (match-and &self
         "check bounds and value"
         (not (and (>= $a 0) (< $a $h) (>= $b 0) (< $b $w)))
         (set $occurs false))
       (match-and &self
         "check grid value"
         (and (>= $a 0) (< $a $h) (>= $b 0) (< $b $w))
         (tuple-index $grid $a $row)
         (tuple-index $row $b $grid-val)
         (not (== $grid-val $v))
         (set $occurs false)))))
```

;; def frontiers(grid: Grid) -> Objects:
;;     """ set of frontiers """
;;     h, w = (len(grid), len(grid[0]))
;;     row_indices = tuple((i for i, r in enumerate(grid) if len(set(r)) == 1))
;;     column_indices = tuple((j for j, c in enumerate(dmirror(grid)) if len(set(c)) == 1))
;;     hfrontiers = frozenset({frozenset({(grid[i][j], (i, j)) for j in range(w)}) for i in row_indices})
;;     vfrontiers = frozenset({frozenset({(grid[i][j], (i, j)) for i in range(h)}) for j in column_indices})
;;     return hfrontiers | vfrontiers
;; ```
;; (= (frontiers $grid $output)
;;    (match-and &self
;;      "set of frontiers"
;;      (length $grid $h)
;;      (tuple-index $grid 0 $first-row)
;;      (length $first-row $w)
;;      (match-all &self
;;        "find row indices with uniform values"
;;        (range 0 $h 1 $i)
;;        (tuple-index $grid $i $r)
;;        (make-set $r $unique-r)
;;        (length $unique-r 1)
;;        (collect $i $row-indices))
;;      (dmirror $grid $mirrored-grid)
;;      (length $mirrored-grid $h-mirror)
;;      (match-all &self
;;        "find column indices with uniform values"
;;        (range 0 $h-mirror 1 $j)
;;        (tuple-index $mirrored-grid $j $c)
;;        (make-set $c $unique-c)
;;        (length $unique-c 1)
;;        (collect $j $column-indices))
;;      (match-all &self
;;        "horizontal frontiers"
;;        (range 0 (length $row-indices) 1 $k)
;;        (tuple-index $row-indices $k $i)
;;        (match-all &self
;;          "collect horizontal frontier"
;;          (range 0 $w 1 $j)
;;          (tuple-index $grid $i $row)
;;          (tuple-index $row $j $value)
;;          (make-tuple ($value (make-tuple $i $j)) $pair)
;;          (collect $pair $hfrontier))
;;        (make-frozenset $hfrontier $hfrontier-set)
;;        (collect $hfrontier-set $hfrontiers))
;;      (match-all &self
;;        "vertical frontiers"
;;        (range 0 (length $column-indices) 1 $l)
;;        (tuple-index $column-indices $l $j)
;;        (match-all &self
;;          "collect vertical frontier"
;;          (range 0 $h 1 $i)
;;          (tuple-index $grid $i $row)
;;          (tuple-index $row $j $value)
;;          (make-tuple ($value (make-tuple $i $j)) $pair)
;;          (collect $pair $vfrontier))
;;        (make-frozenset $vfrontier $vfrontier-set)
;;        (collect $vfrontier-set $vfrontiers))
;;      (union $hfrontiers $vfrontiers $output)))
;; ```
```metta
(= (frontiers $grid $output)
   (match-and &self
     "set of frontiers"
     (length $grid $h)
     (tuple-index $grid 0 $first-row)
     (length $first-row $w)
     (match-all &self
       "find row indices with uniform values"
       (range 0 $h 1 $i)
       (tuple-index $grid $i $r)
       (make-set $r $unique-r)
       (length $unique-r 1)
       (collect $i $row-indices))
     (dmirror $grid $mirrored-grid)
     (length $mirrored-grid $h-mirror)
     (match-all &self
       "find column indices with uniform values"
       (range 0 $h-mirror 1 $j)
       (tuple-index $mirrored-grid $j $c)
       (make-set $c $unique-c)
       (length $unique-c 1)
       (collect $j $column-indices))
     (length $row-indices $row-indices-length)
     (match-all &self
       "horizontal frontiers"
       (range 0 $row-indices-length 1 $k)
       (tuple-index $row-indices $k $i)
       (match-all &self
         "collect horizontal frontier"
         (range 0 $w 1 $j)
         (tuple-index $grid $i $row)
         (tuple-index $row $j $value)
         (make-tuple ($value (make-tuple $i $j)) $pair)
         (collect $pair $hfrontier))
       (make-frozenset $hfrontier $hfrontier-set)
       (collect $hfrontier-set $hfrontiers))
     (length $column-indices $column-indices-length)
     (match-all &self
       "vertical frontiers"
       (range 0 $column-indices-length 1 $l)
       (tuple-index $column-indices $l $j)
       (match-all &self
         "collect vertical frontier"
         (range 0 $h 1 $i)
         (tuple-index $grid $i $row)
         (tuple-index $row $j $value)
         (make-tuple ($value (make-tuple $i $j)) $pair)
         (collect $pair $vfrontier))
       (make-frozenset $vfrontier $vfrontier-set)
       (collect $vfrontier-set $vfrontiers))
     (union $hfrontiers $vfrontiers $output)))
```

;; def compress(grid: Grid) -> Grid:
;;     """ removes frontiers from grid """
;;     ri = tuple((i for i, r in enumerate(grid) if len(set(r)) == 1))
;;     ci = tuple((j for j, c in enumerate(dmirror(grid)) if len(set(c)) == 1))
;;     return tuple((tuple((v for j, v in enumerate(r) if j not in ci)) for i, r in enumerate(grid) if i not in ri))
;; ```metta
;; (= (compress $grid $output)
;;    (match-and &self
;;      "removes frontiers from grid"
;;      (length $grid $len)
;;      (match-all &self
;;        "find row indices with uniform values"
;;        (range 0 $len 1 $i)
;;        (tuple-index $grid $i $r)
;;        (make-set $r $unique-r)
;;        (length $unique-r 1)
;;        (collect $i $ri)))
;;      (dmirror $grid $dm-grid)
;;      (length $dm-grid $dm-len)
;;      (match-all &self
;;        "find column indices with uniform values"
;;        (range 0 $dm-len 1 $j)
;;        (tuple-index $dm-grid $j $c)
;;        (make-set $c $unique-c)
;;        (length $unique-c 1)
;;        (collect $j $ci)))
;;      (length $grid $len)
;;      (match-all &self
;;        "filter rows and columns"
;;        (range 0 $len 1 $i)
;;        (tuple-index $grid $i $r)
;;        (not (member $i $ri))
;;        (length $r $r-len)
;;        (match-all &self
;;          "filter columns"
;;          (range 0 $r-len 1 $j)
;;          (tuple-index $r $j $v)
;;          (not (member $j $ci))
;;          (collect $v $new-r))
;;        (make-tuple $new-r $filtered-r)
;;        (collect $filtered-r $filtered-grid))
;;      (make-tuple $filtered-grid $output)))
;; ```
```metta
(= (compress $grid $output)
   (match-and &self
     "removes frontiers from grid"
     (length $grid $len)
     (match-all &self
       "find row indices with uniform values"
       (range 0 $len 1 $i)
       (tuple-index $grid $i $r)
       (make-set $r $unique-r)
       (length $unique-r 1)
       (collect $i $ri)))
     (dmirror $grid $dm-grid)
     (length $dm-grid $dm-len)
     (match-all &self
       "find column indices with uniform values"
       (range 0 $dm-len 1 $j)
       (tuple-index $dm-grid $j $c)
       (make-set $c $unique-c)
       (length $unique-c 1)
       (collect $j $ci)))
     (length $grid $len)
     (match-all &self
       "filter rows and columns"
       (range 0 $len 1 $i)
       (tuple-index $grid $i $r)
       (not (member $i $ri))
       (length $r $r-len)
       (match-all &self
         "filter columns"
         (range 0 $r-len 1 $j)
         (tuple-index $r $j $v)
         (member $j $ci $is-member-j-ci)
         (not $is-member-j-ci)
         (collect $v $new-r))
       (make-tuple $new-r $filtered-r)
       (collect $filtered-r $filtered-grid))
     (make-tuple $filtered-grid $output)))
```

;; def hperiod(obj: Object) -> Integer:
;;     """ horizontal periodicity """
;;     normalized = normalize(obj)
;;     w = width(normalized)
;;     for p in range(1, w):
;;         offsetted = shift(normalized, (0, -p))
;;         pruned = frozenset({(c, (i, j)) for c, (i, j) in offsetted if j >= 0})
;;         if pruned.issubset(normalized):
;;             return p
;;     return w
;; ```metta
;; (= (hperiod $obj $output)
;;    (match-and &self
;;      "horizontal periodicity"
;;      (normalize $obj $normalized)
;;      (width $normalized $w)
;;      (- $w 1 $w-1)
;;      (match-all &self
;;        "iterate over possible periods"
;;        (range 1 $w-1 1 $p)
;;        (shift $normalized (make-tuple 0 (- $p)) $offsetted)
;;        (length $offsetted $len-offsetted)
;;        (match-all &self
;;          "prune offsetted set"
;;          (range 0 $len-offsetted 1 $i)
;;          (tuple-index $offsetted $i $pair)
;;          (tuple-index $pair 0 $c)
;;          (tuple-index $pair 1 $coords)
;;          (tuple-index $coords 0 $i)
;;          (tuple-index $coords 1 $j)
;;          (>= $j 0)
;;          (make-tuple $c (make-tuple $i $j) $pruned-item)
;;          (collect $pruned-item $pruned))
;;        (issubset $pruned $normalized)
;;        (var $output $p)))
;;    (var $output $w))
;; ```
```metta
(= (hperiod $obj $output)
   (match-and &self
     "horizontal periodicity"
     (normalize $obj $normalized)
     (width $normalized $w)
     (- $w 1 $w-1)
     (match-all &self
       "iterate over possible periods"
       (range 1 $w-1 1 $p)
       (shift $normalized (make-tuple 0 (- $p)) $offsetted)
       (length $offsetted $len-offsetted)
       (match-all &self
         "prune offsetted set"
         (range 0 $len-offsetted 1 $i)
         (tuple-index $offsetted $i $pair)
         (tuple-index $pair 0 $c)
         (tuple-index $pair 1 $coords)
         (tuple-index $coords 0 $i-extracted)
         (tuple-index $coords 1 $j)
         (>= $j 0)
         (make-tuple $c (make-tuple $i-extracted $j) $pruned-item)
         (collect $pruned-item $pruned))
       (issubset $pruned $normalized)
       (var $output $p)))
   (var $output $w))
```

;; def vperiod(obj: Object) -> Integer:
;;     """ vertical periodicity """
;;     normalized = normalize(obj)
;;     h = height(normalized)
;;     for p in range(1, h):
;;         offsetted = shift(normalized, (-p, 0))
;;         pruned = frozenset({(c, (i, j)) for c, (i, j) in offsetted if i >= 0})
;;         if pruned.issubset(normalized):
;;             return p
;;     return h
;; ```
;; (= (vperiod $obj $output)
;;    (match-and &self
;;      "vertical periodicity"
;;      (normalize $obj $normalized)
;;      (height $normalized $h)
;;      (- $h 1 $h-1)
;;      (match-all &self
;;        "iterate over possible periods"
;;        (range 1 $h-1 1 $p)
;;        (shift $normalized (- $p 0) $offsetted)
;;        (length $offsetted $len-offsetted)
;;        (match-all &self
;;          "prune offsetted set"
;;          (range 0 $len-offsetted 1 $i)
;;          (tuple-index $offsetted $i $pair)
;;          (tuple-index $pair 0 $c)
;;          (tuple-index $pair 1 $coords)
;;          (tuple-index $coords 0 $i-coord)
;;          (tuple-index $coords 1 $j-coord)
;;          (>= $i-coord 0)
;;          (make-tuple ($c $coords) $pruned-item)
;;          (collect $pruned-item $pruned-set))
;;        (make-frozenset $pruned-set $pruned)
;;        (issubset $pruned $normalized)
;;        (var $output $p)))
;;    (var $output $h))
;; ```
```metta
(= (vperiod $obj $output)
   (match-and &self
     "vertical periodicity"
     (normalize $obj $normalized)
     (height $normalized $h)
     (- $h 1 $h-1)
     (match-all &self
       "iterate over possible periods"
       (range 1 $h-1 1 $p)
       (shift $normalized (- $p 0) $offsetted)
       (length $offsetted $len-offsetted)
       (match-all &self
         "prune offsetted set"
         (range 0 $len-offsetted 1 $i)
         (tuple-index $offsetted $i $pair)
         (tuple-index $pair 0 $c)
         (tuple-index $pair 1 $coords)
         (tuple-index $coords 0 $i-coord)
         (tuple-index $coords 1 $j-coord)
         (>= $i-coord 0)
         (make-tuple ($c $coords) $pruned-item)
         (collect $pruned-item $pruned-set))
       (make-frozenset $pruned-set $pruned)
       (issubset $pruned $normalized)
       (var $output $p)))
   (var $output $h))
```

