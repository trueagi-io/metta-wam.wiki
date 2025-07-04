;; def identity(x: Any) -> Any:
;;     """ identity function """
;;     return x

(= (identity $x $output)
   (do-match &self
     "identity function "
     (isinstance $x int)
     (var $output $x)))

(= (identity $x $output)
   (do-match &self
     "identity function "
     (isinstance $x tuple)
     (var $output $x)))

(= (identity $x $output)
   (do-match &self
     "identity function "
     (var $output $x)))


;; def add(a: Numerical, b: Numerical) -> Numerical:
;;     """ addition """
;;     if isinstance(a, int) and isinstance(b, int):
;;         return a + b
;;     elif isinstance(a, tuple) and isinstance(b, tuple):
;;         return (a[0] + b[0], a[1] + b[1])
;;     elif isinstance(a, int) and isinstance(b, tuple):
;;         return (a + b[0], a + b[1])
;;     return (a[0] + b, a[1] + b)

(= (add $a $b $output)
   (do-match &self
     "addition "
     (if (and (isinstance $a int) (isinstance $b int))
         (var $output (+ $a $b)))))

(= (add $a $b $output)
   (do-match &self
     "addition "
     (if (and (isinstance $a tuple) (isinstance $b tuple))
         (var $output (tuple (+ (tuple-get $a 0) (tuple-get $b 0))
                             (+ (tuple-get $a 1) (tuple-get $b 1)))))))

(= (add $a $b $output)
   (do-match &self
     "addition "
     (if (and (isinstance $a int) (isinstance $b tuple))
         (var $output (tuple (+ $a (tuple-get $b 0))
                             (+ $a (tuple-get $b 1)))))))

(= (add $a $b $output)
   (do-match &self
     "addition "
     (var $output (tuple (+ (tuple-get $a 0) $b)
                         (+ (tuple-get $a 1) $b)))))


;; def subtract(a: Numerical, b: Numerical) -> Numerical:
;;     """ subtraction """
;;     if isinstance(a, int) and isinstance(b, int):
;;         return a - b
;;     elif isinstance(a, tuple) and isinstance(b, tuple):
;;         return (a[0] - b[0], a[1] - b[1])
;;     elif isinstance(a, int) and isinstance(b, tuple):
;;         return (a - b[0], a - b[1])
;;     return (a[0] - b, a[1] - b)

(= (subtract $a $b $output)
   (do-match &self
     "subtraction "
     (and (isinstance $a int) (isinstance $b int))
     (var $output (- $a $b))))

(= (subtract $a $b $output)
   (do-match &self
     "subtraction "
     (and (isinstance $a tuple) (isinstance $b tuple))
     (var $output (tuple (- (get $a 0) (get $b 0)) (- (get $a 1) (get $b 1))))))

(= (subtract $a $b $output)
   (do-match &self
     "subtraction "
     (and (isinstance $a int) (isinstance $b tuple))
     (var $output (tuple (- $a (get $b 0)) (- $a (get $b 1))))))

(= (subtract $a $b $output)
   (do-match &self
     "subtraction "
     (and (isinstance $a tuple) (isinstance $b int))
     (var $output (tuple (- (get $a 0) $b) (- (get $a 1) $b)))))


;; def multiply(a: Numerical, b: Numerical) -> Numerical:
;;     """ multiplication """
;;     if isinstance(a, int) and isinstance(b, int):
;;         return a * b
;;     elif isinstance(a, tuple) and isinstance(b, tuple):
;;         return (a[0] * b[0], a[1] * b[1])
;;     elif isinstance(a, int) and isinstance(b, tuple):
;;         return (a * b[0], a * b[1])
;;     return (a[0] * b, a[1] * b)

(= (multiply $a $b $output)
   (do-match &self
     "multiplication "
     (and (isinstance $a int) (isinstance $b int))
     (var $output (* $a $b))))

(= (multiply $a $b $output)
   (do-match &self
     "multiplication "
     (and (isinstance $a tuple) (isinstance $b tuple))
     (var $output (tuple (* (tuple-get $a 0) (tuple-get $b 0)) (* (tuple-get $a 1) (tuple-get $b 1))))))

(= (multiply $a $b $output)
   (do-match &self
     "multiplication "
     (and (isinstance $a int) (isinstance $b tuple))
     (var $output (tuple (* $a (tuple-get $b 0)) (* $a (tuple-get $b 1))))))

(= (multiply $a $b $output)
   (do-match &self
     "multiplication "
     (var $output (tuple (* (tuple-get $a 0) $b) (* (tuple-get $a 1) $b)))))


;; def divide(a: Numerical, b: Numerical) -> Numerical:
;;     """ floor division """
;;     if isinstance(a, int) and isinstance(b, int):
;;         return a // b
;;     elif isinstance(a, tuple) and isinstance(b, tuple):
;;         return (a[0] // b[0], a[1] // b[1])
;;     elif isinstance(a, int) and isinstance(b, tuple):
;;         return (a // b[0], a // b[1])
;;     return (a[0] // b, a[1] // b)

(= (divide $a $b $output)
   (do-match &self
     "floor division "
     (and (isinstance $a int) (isinstance $b int))
     (var $output (// $a $b))))

(= (divide $a $b $output)
   (do-match &self
     "floor division "
     (and (isinstance $a tuple) (isinstance $b tuple))
     (var $output (tuple (// (tuple-get $a 0) (tuple-get $b 0)) (// (tuple-get $a 1) (tuple-get $b 1))))))

(= (divide $a $b $output)
   (do-match &self
     "floor division "
     (and (isinstance $a int) (isinstance $b tuple))
     (var $output (tuple (// $a (tuple-get $b 0)) (// $a (tuple-get $b 1))))))

(= (divide $a $b $output)
   (do-match &self
     "floor division "
     (var $output (tuple (// (tuple-get $a 0) $b) (// (tuple-get $a 1) $b)))))


;; def invert(n: Numerical) -> Numerical:
;;     """ inversion with respect to addition """
;;     return -n if isinstance(n, int) else (-n[0], -n[1])

(= (invert $n $output)
   (do-match &self
     "inversion with respect to addition "
     (if (isinstance $n int)
         (var $output (- $n)))
     (if (isinstance $n tuple)
         (var $output (tuple (- (tuple-get $n 0)) (- (tuple-get $n 1)))))))


;; def even(n: Integer) -> Boolean:
;;     """ evenness """
;;     return n % 2 == 0

(= (even $n $output)
   (do-match &self
     "evenness "
     ((isinstance $n int)
      (= $remainder (% $n 2))
      (= $final (== $remainder 0))
      (var $output $final))))


;; def double(n: Numerical) -> Numerical:
;;     """ scaling by two """
;;     return n * 2 if isinstance(n, int) else (n[0] * 2, n[1] * 2)

(= (double $n $output)
   (do-match &self
     "scaling by two "
     (isinstance $n int)
     (var $output (* $n 2))))

(= (double $n $output)
   (do-match &self
     "scaling by two "
     (isinstance $n tuple)
     (var $output (tuple (* (tuple-get $n 0) 2) (* (tuple-get $n 1) 2)))))


;; def halve(n: Numerical) -> Numerical:
;;     """ scaling by one half """
;;     return n // 2 if isinstance(n, int) else (n[0] // 2, n[1] // 2)

(= (halve $n $output)
   (do-match &self
     "scaling by one half "
     (isinstance $n int)
     (var $output (// $n 2))))

(= (halve $n $output)
   (do-match &self
     "scaling by one half "
     (isinstance $n tuple)
     (var $output (tuple (// (tuple-get $n 0) 2) (// (tuple-get $n 1) 2)))))


;; def flip(b: Boolean) -> Boolean:
;;     """ logical not """
;;     return not b

(= (flip $b $output)
   (do-match &self
     "logical not "
     (isinstance $b bool)
     (var $output (not $b))))


;; def equality(a: Any, b: Any) -> Boolean:
;;     """ equality """
;;     return a == b

(= (equality $a $b $output)
   (do-match &self
     "equality "
     (if (and (isinstance $a int) (isinstance $b int))
         (var $output (= $a $b)))
     (if (and (isinstance $a tuple) (isinstance $b tuple))
         (var $output (= $a $b)))
     (if (and (not (isinstance $a int)) (not (isinstance $a tuple))
              (not (isinstance $b int)) (not (isinstance $b tuple)))
         (var $output (= $a $b)))))


;; def contained(value: Any, container: Container) -> Boolean:
;;     """ element of """
;;     return value in container

(= (contained $value $container $output)
   (do-match &self
     "element of "
     (isinstance $container list)
     (var $output (in $value $container))))

(= (contained $value $container $output)
   (do-match &self
     "element of "
     (isinstance $container set)
     (var $output (in $value $container))))

(= (contained $value $container $output)
   (do-match &self
     "element of "
     (isinstance $container dict)
     (var $output (in $value (keys $container)))))

(= (contained $value $container $output)
   (do-match &self
     "element of "
     (isinstance $container str)
     (var $output (in $value $container))))


;; def combine(a: Container, b: Container) -> Container:
;;     """ union """
;;     return type(a)((*a, *b))

(= (combine $a $b $output)
   (do-match &self
     "union "
     (if (and (isinstance $a int) (isinstance $b int))
         (var $output (type $a) ($a $b)))
     (if (and (isinstance $a tuple) (isinstance $b tuple))
         (var $output (type $a) (* $a * $b)))))


;; def intersection(a: FrozenSet, b: FrozenSet) -> FrozenSet:
;;     """ returns the intersection of two containers """
;;     return a & b

(= (intersection $arg1 $arg2 $output)
   (do-match &self
     "returns the intersection of two containers"
     (and (isinstance $arg1 frozenset) (isinstance $arg2 frozenset))
     (var $output (intersection $arg1 $arg2))))


;; def difference(a: FrozenSet, b: FrozenSet) -> FrozenSet:
;;     """ set difference """
;;     return a - b

(= (difference $arg1 $arg2 $output)
   (do-match &self
     "set difference "
     (and (isinstance $arg1 frozenset) (isinstance $arg2 frozenset))
     (var $output (frozenset.difference $arg1 $arg2))))


;; def dedupe(tup: Tuple) -> Tuple:
;;     """ remove duplicates """
;;     return tuple((e for i, e in enumerate(tup) if tup.index(e) == i))

(= (dedupe (isinstance $tup tuple) $output)
   (do-match &self
     "remove duplicates "
     (var $seen (set))
     (var $result (list))
     (for-each (lambda $i $e
                (if (not (in $e $seen))
                    (do
                      (add $e $result)
                      (add $e $seen))))
               (enumerate $tup))
     (var $output (tuple $result))))


;; def order(container: Container, compfunc: Callable) -> Tuple:
;;     """ order container by custom key """
;;     return tuple(sorted(container, key=compfunc))

(= (order $container $compfunc $output)
   (do-match &self
     "order container by custom key "
     (isinstance $container tuple)
     (var $output (tuple (sorted $container :key $compfunc)))))


;; def repeat(item: Any, num: Integer) -> Tuple:
;;     """ repetition of item within vector """
;;     return tuple((item for i in range(num)))
scheme
(= (repeat $item $num $output)
   (do-match &self
     "repetition of item within vector "
     (and (isinstance $num int))
     (var $output (tuple (for $i (range $num) $item)))))


;; def greater(a: Integer, b: Integer) -> Boolean:
;;     """ greater """
;;     return a > b

(= (greater $arg1 $arg2 $output)
   (do-match &self
     "greater "
     (and (isinstance $arg1 int) (isinstance $arg2 int))
     (var $output (> $arg1 $arg2))))


;; def size(container: Container) -> Integer:
;;     """ cardinality """
;;     return len(container)

(= (size $container $output)
   (do-match &self
     "cardinality "
     (isinstance $container int)
     (var $output 1)))

(= (size $container $output)
   (do-match &self
     "cardinality "
     (isinstance $container tuple)
     (var $output (len $container))))


;; def merge(containers: ContainerContainer) -> Container:
;;     """ merging """
;;     return type(containers)((e for c in containers for e in c))

(= (merge $containers $output)
   (do-match &self
     "merging "
     (if (isinstance $containers tuple)
       (var $output (type $containers)((e for c in $containers for e in c))))
     (if (isinstance $containers list)
       (var $output (type $containers)((e for c in $containers for e in c))))))


;; def maximum(container: IntegerSet) -> Integer:
;;     """ maximum """
;;     return max(container, default=0)

(= (maximum $container $output)
   (do-match &self
     "maximum "
     (isinstance $container int)
     (var $output $container)
     (isinstance $container tuple)
     (var $output (max $container default 0))))


;; def minimum(container: IntegerSet) -> Integer:
;;     """ minimum """
;;     return min(container, default=0)

(= (minimum $container $output)
   (do-match &self
     "minimum "
     (isinstance $container int)
     (var $output $container)))

(= (minimum $container $output)
   (do-match &self
     "minimum "
     (isinstance $container tuple)
     (if (empty? $container)
         (var $output 0)
         (var $output (apply min $container)))))


;; def valmax(container: Container, compfunc: Callable) -> Integer:
;;     """ maximum by custom function """
;;     return compfunc(max(container, key=compfunc, default=0))

(= (valmax $container $compfunc $output)
   (do-match &self
     "maximum by custom function "
     (isinstance $container tuple)
     (let $max-value (max $container (key $compfunc) (default 0))
       (let $result ($compfunc $max-value)
         (var $output $result)))))


;; def valmin(container: Container, compfunc: Callable) -> Integer:
;;     """ minimum by custom function """
;;     return compfunc(min(container, key=compfunc, default=0))

(= (valmin $container $compfunc $output)
   (do-match &self
     "minimum by custom function "
     (isinstance $container int)
     (var $output ($compfunc $container)))

   (do-match &self
     "minimum by custom function "
     (isinstance $container tuple)
     (var $output ($compfunc (min $container :key $compfunc :default 0)))))


;; def argmax(container: Container, compfunc: Callable) -> Any:
;;     """ largest item by custom order """
;;     return max(container, key=compfunc)

(= (argmax $container $compfunc $output)
   (do-match &self
     "largest item by custom order "
     (isinstance $container list)
     (var $output (max $container (key $compfunc)))
     (isinstance $container tuple)
     (var $output (max $container (key $compfunc)))
     (isinstance $container set)
     (var $output (max $container (key $compfunc)))
     (isinstance $container dict)
     (var $output (max (keys $container) (key $compfunc)))
     (isinstance $container str)
     (var $output (max $container (key $compfunc)))))


;; def argmin(container: Container, compfunc: Callable) -> Any:
;;     """ smallest item by custom order """
;;     return min(container, key=compfunc)

(= (argmin $container $compfunc $output)
   (do-match &self
     "smallest item by custom order "
     (isinstance $container list)
     (var $output (min $container (key $compfunc)))
     (isinstance $container tuple)
     (var $output (min $container (key $compfunc)))
     (isinstance $container set)
     (var $output (min $container (key $compfunc)))))


;; def mostcommon(container: Container) -> Any:
;;     """ most common item """
;;     return max(set(container), key=container.count)

(= (mostcommon $container $output)
   (do-match &self
     "most common item "
     (isinstance $container tuple)
     (var $output (max (set $container) (key (lambda $x (container.count $x)))))
     (isinstance $container list)
     (var $output (max (set $container) (key (lambda $x (container.count $x)))))
     (isinstance $container str)
     (var $output (max (set $container) (key (lambda $x (container.count $x)))))
     (isinstance $container set)
     (var $output (max $container (key (lambda $x (container.count $x)))))
     (isinstance $container dict)
     (var $output (max (set (container.keys)) (key (lambda $x (container.count $x))))))


;; def leastcommon(container: Container) -> Any:
;;     """ least common item """
;;     return min(set(container), key=container.count)

(= (leastcommon $container $output)
   (do-match &self
     "least common item "
     (isinstance $container tuple)
     (var $output (min (set $container) (key (lambda $x (container.count $x)))))))


;; def initset(value: Any) -> FrozenSet:
;;     """ initialize container """
;;     return frozenset({value})

(= (initset $value $output)
   (do-match &self
     "initialize container "
     (var $output (frozenset ({} $value)))))


;; def both(a: Boolean, b: Boolean) -> Boolean:
;;     """ logical and """
;;     return a and b

(= (both $arg1 $arg2 $output)
   (do-match &self
     "logical and "
     (and (isinstance $arg1 bool) (isinstance $arg2 bool))
     (var $output (and $arg1 $arg2))))


;; def either(a: Boolean, b: Boolean) -> Boolean:
;;     """ logical or """
;;     return a or b

(= (either $arg1 $arg2 $output)
   (do-match &self
     "logical or "
     (and (isinstance $arg1 bool) (isinstance $arg2 bool))
     (var $output (or $arg1 $arg2))))


;; def increment(x: Numerical) -> Numerical:
;;     """ incrementing """
;;     return x + 1 if isinstance(x, int) else (x[0] + 1, x[1] + 1)

(= (increment $x $output)
   (do-match &self
     "incrementing "
     (if (isinstance $x int)
         (var $output (+ $x 1)))
     (if (isinstance $x tuple)
         (var $output (tuple (+ (tuple-get $x 0) 1) (+ (tuple-get $x 1) 1))))))


;; def decrement(x: Numerical) -> Numerical:
;;     """ decrementing """
;;     return x - 1 if isinstance(x, int) else (x[0] - 1, x[1] - 1)

(= (decrement $x $output)
   (do-match &self
     "decrementing "
     (if (isinstance $x int)
         (var $output (- $x 1)))
     (if (isinstance $x tuple)
         (var $output (tuple (- (tuple-get $x 0) 1) (- (tuple-get $x 1) 1))))))


;; def crement(x: Numerical) -> Numerical:
;;     """ incrementing positive and decrementing negative """
;;     if isinstance(x, int):
;;         return 0 if x == 0 else x + 1 if x > 0 else x - 1
;;     return (0 if x[0] == 0 else x[0] + 1 if x[0] > 0 else x[0] - 1, 0 if x[1] == 0 else x[1] + 1 if x[1] > 0 else x[1] - 1)
scheme
(= (crement $x $output)
   (do-match &self
     "incrementing positive and decrementing negative "
     (isinstance $x int)
     (if (= $x 0)
         (var $output 0)
         (if (> $x 0)
             (var $output (+ $x 1))
             (var $output (- $x 1)))))
   (do-match &self
     "incrementing positive and decrementing negative "
     (isinstance $x tuple)
     (var $output (tuple 
                   (if (= (tuple-get $x 0) 0)
                       0
                       (if (> (tuple-get $x 0) 0)
                           (+ (tuple-get $x 0) 1)
                           (- (tuple-get $x 0) 1)))
                   (if (= (tuple-get $x 1) 0)
                       0
                       (if (> (tuple-get $x 1) 0)
                           (+ (tuple-get $x 1) 1)
                           (- (tuple-get $x 1) 1))))))


;; def sign(x: Numerical) -> Numerical:
;;     """ sign """
;;     if isinstance(x, int):
;;         return 0 if x == 0 else 1 if x > 0 else -1
;;     return (0 if x[0] == 0 else 1 if x[0] > 0 else -1, 0 if x[1] == 0 else 1 if x[1] > 0 else -1)

(= (sign $x $output)
   (do-match &self
     "sign "
     (isinstance $x int)
     (if (= $x 0)
         (var $output 0)
         (if (> $x 0)
             (var $output 1)
             (var $output -1)))))

(= (sign $x $output)
   (do-match &self
     "sign "
     (isinstance $x tuple)
     (var $output (tuple
                   (if (= (nth $x 0) 0)
                       0
                       (if (> (nth $x 0) 0)
                           1
                           -1))
                   (if (= (nth $x 1) 0)
                       0
                       (if (> (nth $x 1) 0)
                           1
                           -1))))))


;; def positive(x: Integer) -> Boolean:
;;     """ positive """
;;     return x > 0
scheme
(= (positive $x $output)
   (do-match &self
     "positive "
     (isinstance $x int)
     (if (> $x 0)
         (var $output true)
         (var $output false))))


;; def toivec(i: Integer) -> IntegerTuple:
;;     """ vector pointing vertically """
;;     return (i, 0)

(= (toivec $i $output)
   (do-match &self
     "vector pointing vertically "
     (isinstance $i int)
     (var $output (tuple $i 0))))


;; def tojvec(j: Integer) -> IntegerTuple:
;;     """ vector pointing horizontally """
;;     return (0, j)

(= (tojvec $j $output)
   (do-match &self
     "vector pointing horizontally "
     (isinstance $j int)
     (var $output (tuple 0 $j))))


;; def sfilter(container: Container, condition: Callable) -> Container:
;;     """ keep elements in container that satisfy condition """
;;     return type(container)((e for e in container if condition(e)))
scheme
(= (sfilter $container $condition $output)
   (do-match &self
     "keep elements in container that satisfy condition "
     (and (isinstance $container list) (var $result (list)))
     (for-each $e $container
       (if ($condition $e)
           (push $result $e)))
     (var $output (list-to-type $result (type $container)))))

(= (sfilter $container $condition $output)
   (do-match &self
     "keep elements in container that satisfy condition "
     (and (isinstance $container tuple) (var $result (list)))
     (for-each $e $container
       (if ($condition $e)
           (push $result $e)))
     (var $output (list-to-type $result (type $container)))))


;; def mfilter(container: Container, function: Callable) -> FrozenSet:
;;     """ filter and merge """
;;     return merge(sfilter(container, function))

(= (mfilter $container $function $output)
   (do-match &self
     "filter and merge "
     (isinstance $container int)
     (var $output (merge (sfilter $container $function)))

     (isinstance $container tuple)
     (var $output (merge (sfilter $container $function)))))


;; def extract(container: Container, condition: Callable) -> Any:
;;     """ first element of container that satisfies condition """
;;     return next((e for e in container if condition(e)))

(= (extract $container $condition $output)
   (do-match &self
     "first element of container that satisfies condition "
     (isinstance $container list)
     (let $result (next (filter $condition $container)))
     (var $output $result)))

(= (extract $container $condition $output)
   (do-match &self
     "first element of container that satisfies condition "
     (isinstance $container tuple)
     (let $result (next (filter $condition $container)))
     (var $output $result)))

(= (extract $container $condition $output)
   (do-match &self
     "first element of container that satisfies condition "
     (isinstance $container set)
     (let $result (next (filter $condition $container)))
     (var $output $result)))

(= (extract $container $condition $output)
   (do-match &self
     "first element of container that satisfies condition "
     (isinstance $container dict)
     (let $result (next (filter $condition (keys $container))))
     (var $output $result)))


;; def totuple(container: FrozenSet) -> Tuple:
;;     """ conversion to tuple """
;;     return tuple(container)

(= (totuple $container $output)
   (do-match &self
     "conversion to tuple "
     (var $output (tuple $container))))


;; def first(container: Container) -> Any:
;;     """ first item of container """
;;     return next(iter(container))

(= (first $container $output)
   (do-match &self
     "first item of container "
     (isinstance $container list)
     (var $output (first $container))))

(= (first $container $output)
   (do-match &self
     "first item of container "
     (isinstance $container tuple)
     (var $output (first $container))))

(= (first $container $output)
   (do-match &self
     "first item of container "
     (isinstance $container set)
     (var $output (first (to-list $container)))))

(= (first $container $output)
   (do-match &self
     "first item of container "
     (isinstance $container dict)
     (var $output (first (keys $container)))))


;; def last(container: Container) -> Any:
;;     """ last item of container """
;;     return max(enumerate(container))[1]

(= (last $container $output)
   (do-match &self
     "last item of container "
     (isinstance $container list)
     (var $output (last-item-list $container))))

(= (last-item-list $container $output)
   (do-match &self
     "last item of list "
     (var $output (get $container (subtract (len $container) 1)))))


;; def insert(value: Any, container: FrozenSet) -> FrozenSet:
;;     """ insert item into container """
;;     return container.union(frozenset({value}))

(= (insert $value $container $output)
   (do-match &self
     "insert item into container "
     (isinstance $container frozenset)
     (var $output (union $container (frozenset (set $value))))))


;; def remove(value: Any, container: Container) -> Container:
;;     """ remove item from container """
;;     return type(container)((e for e in container if e != value))

(= (remove $value $container $output)
   (do-match &self
     "remove item from container "
     (if (isinstance $container list)
         (var $output (list (for-each $e $container (if (not (= $e $value)) $e)))))
     (if (isinstance $container tuple)
         (var $output (tuple (for-each $e $container (if (not (= $e $value)) $e)))))
     (if (isinstance $container set)
         (var $output (set (for-each $e $container (if (not (= $e $value)) $e)))))
     (if (isinstance $container frozenset)
         (var $output (frozenset (for-each $e $container (if (not (= $e $value)) $e)))))))


;; def other(container: Container, value: Any) -> Any:
;;     """ other value in the container """
;;     return first(remove(value, container))
scheme
(= (other $container $value $output)
   (do-match &self
     "other value in the container "
     (isinstance $container Container)
     (var $output (first (remove $value $container)))))


;; def interval(start: Integer, stop: Integer, step: Integer) -> Tuple:
;;     """ range """
;;     return tuple(range(start, stop, step))

(= (interval $start $stop $step $output)
   (do-match &self
     "range "
     (and (isinstance $start int) (isinstance $stop int) (isinstance $step int))
     (var $output (tuple (range $start $stop $step)))))


;; def astuple(a: Integer, b: Integer) -> IntegerTuple:
;;     """ constructs a tuple """
;;     return (a, b)

(= (astuple $a $b $output)
   (do-match &self
     "constructs a tuple "
     (and (isinstance $a int) (isinstance $b int))
     (var $output (tuple $a $b))))


;; def product(a: Container, b: Container) -> FrozenSet:
;;     """ cartesian product """
;;     return frozenset(((i, j) for j in b for i in a))

(= (product $a $b $output)
   (do-match &self
     "cartesian product "
     (isinstance $a int)
     (isinstance $b int)
     (var $output (frozenset (((var $i $a) (var $j $b)))))

     (isinstance $a int)
     (isinstance $b tuple)
     (var $output (frozenset ((var $i $a) (var $j $b))))

     (isinstance $a tuple)
     (isinstance $b int)
     (var $output (frozenset ((var $i $a) (var $j $b))))

     (isinstance $a tuple)
     (isinstance $b tuple)
     (var $output (frozenset ((var $i $a) (var $j $b))))))


;; def pair(a: Tuple, b: Tuple) -> TupleTuple:
;;     """ zipping of two tuples """
;;     return tuple(zip(a, b))

(= (pair $a $b $output)
   (do-match &self
     "zipping of two tuples"
     (and (isinstance $a tuple) (isinstance $b tuple))
     (var $output (tuple (zip $a $b)))))


;; def branch(condition: Boolean, a: Any, b: Any) -> Any:
;;     """ if else branching """
;;     return a if condition else b

(= (branch $condition $a $b $output)
   (do-match &self
     "if else branching"
     (and (isinstance $condition bool) (== $condition True))
     (var $output $a))
   (do-match &self
     "if else branching"
     (and (isinstance $condition bool) (== $condition False))
     (var $output $b)))


;; def compose(outer: Callable, inner: Callable) -> Callable:
;;     """ function composition """
;;     return lambda x: outer(inner(x))

(= (compose $outer $inner $output)
   (do-match &self
     "function composition "
     (isinstance $x int)
     (var $output (lambda $x (outer (inner $x))))
     (isinstance $x tuple)
     (var $output (lambda $x (outer (inner $x))))))


;; def chain(h: Callable, g: Callable, f: Callable) -> Callable:
;;     """ function composition with three functions """
;;     return lambda x: h(g(f(x)))

(= (chain $h $g $f $output)
   (do-match &self
     "function composition with three functions "
     (isinstance $x int)
     (var $output (lambda $x (h (g (f $x)))))
     (isinstance $x tuple)
     (var $output (lambda $x (h (g (f $x))))))


;; def matcher(function: Callable, target: Any) -> Callable:
;;     """ construction of equality function """
;;     return lambda x: function(x) == target

(= (matcher $function $target $output)
   (do-match &self
     "construction of equality function "
     (if (isinstance $function Callable)
       (var $output (lambda $x (== ($function $x) $target))))
     (if (isinstance $target Any)
       (var $output (lambda $x (== ($function $x) $target))))))


;; def rbind(function: Callable, fixed: Any) -> Callable:
;;     """ fix the rightmost argument """
;;     n = function.__code__.co_argcount
;;     if n == 2:
;;         return lambda x: function(x, fixed)
;;     elif n == 3:
;;         return lambda x, y: function(x, y, fixed)
;;     else:
;;         return lambda x, y, z: function(x, y, z, fixed)

(= (rbind $function $fixed $output)
   (do-match &self
     "fix the rightmost argument "
     (isinstance $function Callable)
     (let $n (function.__code__.co_argcount)
       (if (= $n 2)
           (var $output (lambda $x (function $x $fixed)))
           (if (= $n 3)
               (var $output (lambda $x $y (function $x $y $fixed)))
               (var $output (lambda $x $y $z (function $x $y $z $fixed))))))))


;; def lbind(function: Callable, fixed: Any) -> Callable:
;;     """ fix the leftmost argument """
;;     n = function.__code__.co_argcount
;;     if n == 2:
;;         return lambda y: function(fixed, y)
;;     elif n == 3:
;;         return lambda y, z: function(fixed, y, z)
;;     else:
;;         return lambda y, z, a: function(fixed, y, z, a)

(= (lbind $function $fixed $output)
   (do-match &self
     "fix the leftmost argument "
     (isinstance $function Callable)
     (let $n (getattr (getattr $function __code__) co_argcount))
     (if (= $n 2)
         (var $output (lambda $y (call $function $fixed $y))))
     (if (= $n 3)
         (var $output (lambda $y $z (call $function $fixed $y $z))))
     (var $output (lambda $y $z $a (call $function $fixed $y $z $a)))))


;; def power(function: Callable, n: Integer) -> Callable:
;;     """ power of function """
;;     if n == 1:
;;         return function
;;     return compose(function, power(function, n - 1))

(= (power $function $n $output)
   (do-match &self
     "power of function "
     (and (isinstance $n int) (= $n 1))
     (var $output $function)))

(= (power $function $n $output)
   (do-match &self
     "power of function "
     (and (isinstance $n int) (> $n 1))
     (var $temp (power $function (- $n 1)))
     (var $output (compose $function $temp))))


;; def fork(outer: Callable, a: Callable, b: Callable) -> Callable:
;;     """ creates a wrapper function """
;;     return lambda x: outer(a(x), b(x))

(= (fork $outer $a $b $output)
   (do-match &self
     "creates a wrapper function "
     (var $output (lambda $x (outer (a $x) (b $x)))))
)


;; def apply(function: Callable, container: Container) -> Container:
;;     """ apply function to each item in container """
;;     return type(container)((function(e) for e in container))
scheme
(= (apply $function $container $output)
   (do-match &self
     "apply function to each item in container "
     (isinstance $container list)
     (var $output (list (map $function $container))))
   (do-match &self
     "apply function to each item in container "
     (isinstance $container tuple)
     (var $output (tuple (map $function $container))))
   (do-match &self
     "apply function to each item in container "
     (isinstance $container set)
     (var $output (set (map $function $container))))
   (do-match &self
     "apply function to each item in container "
     (isinstance $container dict)
     (var $output (dict (map (lambda (key value) (tuple (key) ($function value))) $container)))))


;; def rapply(functions: Container, value: Any) -> Container:
;;     """ apply each function in container to value """
;;     return type(functions)((function(value) for function in functions))

(= (rapply $functions $value $output)
   (do-match &self
     "apply each function in container to value "
     (isinstance $functions list)
     (var $output (list (map (lambda $f (f $value)) $functions)))
     
     (isinstance $functions tuple)
     (var $output (tuple (map (lambda $f (f $value)) $functions)))
     
     (isinstance $functions set)
     (var $output (set (map (lambda $f (f $value)) $functions)))
     
     (isinstance $functions frozenset)
     (var $output (frozenset (map (lambda $f (f $value)) $functions)))))



;; def mapply(function: Callable, container: ContainerContainer) -> FrozenSet:
;;     """ apply and merge """
;;     return merge(apply(function, container))

(= (mapply $function $container $output)
   (do-match &self
     "apply and merge"
     (var $applied (apply $function $container))
     (var $output (merge $applied))))


;; def papply(function: Callable, a: Tuple, b: Tuple) -> Tuple:
;;     """ apply function on two vectors """
;;     return tuple((function(i, j) for i, j in zip(a, b)))

(= (papply $function $a $b $output)
   (do-match &self
     "apply function on two vectors "
     (and (isinstance $function callable) (isinstance $a tuple) (isinstance $b tuple))
     (var $output (tuple (map (lambda (tuple $i $j) ($function $i $j)) (zip $a $b))))))


;; def mpapply(function: Callable, a: Tuple, b: Tuple) -> Tuple:
;;     """ apply function on two vectors and merge """
;;     return merge(papply(function, a, b))

(= (mpapply $function $a $b $output)
   (do-match &self
     "apply function on two vectors and merge "
     (isinstance $function callable)
     (isinstance $a tuple)
     (isinstance $b tuple)
     (var $output (merge (papply $function $a $b)))))


;; def prapply(function, a: Container, b: Container) -> FrozenSet:
;;     """ apply function on cartesian product """
;;     return frozenset((function(i, j) for j in b for i in a))

(= (prapply $function $a $b $output)
   (do-match &self
     "apply function on cartesian product "
     (isinstance $a tuple)
     (isinstance $b tuple)
     (var $output (frozenset (map (lambda (tuple $i $j) ($function $i $j)) (cartesian-product $a $b)))))
   (do-match &self
     "apply function on cartesian product "
     (isinstance $a tuple)
     (isinstance $b set)
     (var $output (frozenset (map (lambda (tuple $i $j) ($function $i $j)) (cartesian-product $a (list $b))))))
   (do-match &self
     "apply function on cartesian product "
     (isinstance $a set)
     (isinstance $b tuple)
     (var $output (frozenset (map (lambda (tuple $i $j) ($function $i $j)) (cartesian-product (list $a) $b)))))
   (do-match &self
     "apply function on cartesian product "
     (isinstance $a set)
     (isinstance $b set)
     (var $output (frozenset (map (lambda (tuple $i $j) ($function $i $j)) (cartesian-product (list $a) (list $b)))))))


;; def mostcolor(element: Element) -> Integer:
;;     """ most common color """
;;     values = [v for r in element for v in r] if isinstance(element, tuple) else [v for v, _ in element]
;;     return max(set(values), key=values.count)

(= (mostcolor $element $output)
   (do-match &self
     "most common color "
     (isinstance $element tuple)
     (let $values (map (lambda $r (map (lambda $v $v) $r)) $element))
     (let $flat-values (flatten $values))
     (let $unique-values (set $flat-values))
     (let $result (max $unique-values (lambda $x (count $flat-values $x))))
     (var $output $result)))

(= (mostcolor $element $output)
   (do-match &self
     "most common color "
     (not (isinstance $element tuple))
     (let $values (map (lambda $v $v) $element))
     (let $unique-values (set $values))
     (let $result (max $unique-values (lambda $x (count $values $x))))
     (var $output $result)))


;; def leastcolor(element: Element) -> Integer:
;;     """ least common color """
;;     values = [v for r in element for v in r] if isinstance(element, tuple) else [v for v, _ in element]
;;     return min(set(values), key=values.count)

(= (leastcolor $element $output)
   (do-match &self
     "least common color "
     (isinstance $element tuple)
     (var $values (map $element (lambda $r (map $r (lambda $v $v)))))
     (var $flat-values (flatten $values))
     (var $unique-values (set $flat-values))
     (var $result (min $unique-values (lambda $x (count $flat-values $x))))
     (var $output $result)))

(= (leastcolor $element $output)
   (do-match &self
     "least common color "
     (not (isinstance $element tuple))
     (var $values (map $element (lambda $pair (first $pair))))
     (var $unique-values (set $values))
     (var $result (min $unique-values (lambda $x (count $values $x))))
     (var $output $result)))


;; def height(piece: Piece) -> Integer:
;;     """ height of grid or patch """
;;     if len(piece) == 0:
;;         return 0
;;     if isinstance(piece, tuple):
;;         return len(piece)
;;     return lowermost(piece) - uppermost(piece) + 1

(= (height $piece $output)
   (do-match &self
     "height of grid or patch"
     ((= (len $piece) 0))
     (var $output 0)))

(= (height $piece $output)
   (do-match &self
     "height of grid or patch"
     ((isinstance $piece tuple))
     (var $output (len $piece))))

(= (height $piece $output)
   (do-match &self
     "height of grid or patch"
     (var $output (- (lowermost $piece) (uppermost $piece) -1))))


;; def width(piece: Piece) -> Integer:
;;     """ width of grid or patch """
;;     if len(piece) == 0:
;;         return 0
;;     if isinstance(piece, tuple):
;;         return len(piece[0])
;;     return rightmost(piece) - leftmost(piece) + 1

(= (width $piece $output)
   (do-match &self
     "width of grid or patch "
     (and (isinstance $piece tuple) (= (len $piece) 0))
     (var $output 0)))

(= (width $piece $output)
   (do-match &self
     "width of grid or patch "
     (isinstance $piece tuple)
     (var $output (len (get $piece 0)))))

(= (width $piece $output)
   (do-match &self
     "width of grid or patch "
     (var $output (+ (- (rightmost $piece) (leftmost $piece)) 1))))


;; def shape(piece: Piece) -> IntegerTuple:
;;     """ height and width of grid or patch """
;;     return (height(piece), width(piece))
scheme
(= (shape $piece $output)
   (do-match &self
     "height and width of grid or patch "
     (isinstance $piece int)
     (var $output (tuple (height $piece) (width $piece)))
     
     (isinstance $piece tuple)
     (var $output (tuple (height $piece) (width $piece)))))


;; def portrait(piece: Piece) -> Boolean:
;;     """ whether height is greater than width """
;;     return height(piece) > width(piece)

(= (portrait $piece $output)
   (do-match &self
     "whether height is greater than width "
     (isinstance $piece Piece)
     (> (height $piece) (width $piece))
     (var $output true)))

(= (portrait $piece $output)
   (do-match &self
     "whether height is greater than width "
     (isinstance $piece Piece)
     (<= (height $piece) (width $piece))
     (var $output false)))


;; def colorcount(element: Element, value: Integer) -> Integer:
;;     """ number of cells with color """
;;     if isinstance(element, tuple):
;;         return sum((row.count(value) for row in element))
;;     return sum((v == value for v, _ in element))

(= (colorcount $element $value $output)
   (do-match &self
     "number of cells with color "
     (isinstance $element tuple)
     (var $output (sum (map (lambda $row (count $row $value)) $element))))

   (do-match &self
     "number of cells with color "
     (not (isinstance $element tuple))
     (var $output (sum (map (lambda $pair (== (first $pair) $value)) $element)))))


;; def colorfilter(objs: Objects, value: Integer) -> Objects:
;;     """ filter objects by color """
;;     return frozenset((obj for obj in objs if next(iter(obj))[0] == value))

(= (colorfilter $objs $value $output)
   (do-match &self
     "filter objects by color "
     (isinstance $objs frozenset)
     (isinstance $value int)
     (var $output (frozenset (for $obj in $objs 
                               (if (== (first (first $obj)) $value) 
                                   $obj 
                                   (skip)))))))


;; def sizefilter(container: Container, n: Integer) -> FrozenSet:
;;     """ filter items by size """
;;     return frozenset((item for item in container if len(item) == n))

(= (sizefilter $container $n $output)
   (do-match &self
     "filter items by size "
     (and (isinstance $container tuple) (isinstance $n int))
     (let $result (frozenset (filter (lambda $item (== (len $item) $n)) $container)))
     (var $output $result)))


;; def asindices(grid: Grid) -> Indices:
;;     """ indices of all grid cells """
;;     return frozenset(((i, j) for i in range(len(grid)) for j in range(len(grid[0]))))
scheme
(= (asindices $grid $output)
   (do-match &self
     "indices of all grid cells"
     (isinstance $grid list)
     (let $result (frozenset
                    (for $i (range (len $grid))
                      (for $j (range (len (get $grid 0)))
                        (tuple $i $j))))
       (var $output $result))))


;; def ofcolor(grid: Grid, value: Integer) -> Indices:
;;     """ indices of all grid cells with value """
;;     return frozenset(((i, j) for i, r in enumerate(grid) for j, v in enumerate(r) if v == value))

(= (ofcolor $grid $value $output)
   (do-match &self
     "indices of all grid cells with value "
     (isinstance $grid list)
     (isinstance $value int)
     (let $result (foldl (lambda $acc $r
                           (let $i (index $grid $r)
                             (foldl (lambda $acc_inner $v
                                      (let $j (index $r $v)
                                        (if (= $v $value)
                                            (insert $acc_inner (tuple $i $j))
                                            $acc_inner)))
                                    $acc
                                    $r)))
                         (frozenset)
                         $grid))
     (var $output $result)))


;; def ulcorner(patch: Patch) -> IntegerTuple:
;;     """ index of upper left corner """
;;     return tuple(map(min, zip(*toindices(patch))))

(= (ulcorner $patch $output)
   (do-match &self
     "index of upper left corner "
     (isinstance $patch Patch)
     (var $indices (toindices $patch))
     (var $zipped (zip* $indices))
     (var $mapped (map min $zipped))
     (var $result (tuple $mapped))
     (var $output $result)))


;; def urcorner(patch: Patch) -> IntegerTuple:
;;     """ index of upper right corner """
;;     return tuple(map(lambda ix: {0: min, 1: max}[ix[0]](ix[1]), enumerate(zip(*toindices(patch)))))

(= (urcorner $patch $output)
   (do-match &self
     "index of upper right corner "
     (isinstance $patch Patch)
     (let $indices (toindices $patch)
       (let $zipped (zip* $indices)
         (let $enumerated (enumerate $zipped)
           (let $result (map (lambda $ix
                               (let $func (if (= (first $ix) 0) min max)
                                 ($func (second $ix))))
                             $enumerated)
             (var $output (tuple $result))))))))


;; def llcorner(patch: Patch) -> IntegerTuple:
;;     """ index of lower left corner """
;;     return tuple(map(lambda ix: {0: max, 1: min}[ix[0]](ix[1]), enumerate(zip(*toindices(patch)))))

(= (llcorner $patch $output)
   (do-match &self
     "index of lower left corner "
     (isinstance $patch Patch)
     (let $indices (toindices $patch)
       (let $zipped (zip* $indices)
         (let $enumerated (enumerate $zipped)
           (let $mapped (map (lambda $ix (let $func (if (= (first $ix) 0) max min) 
                                           ($func (second $ix)))) $enumerated)
             (var $output (tuple $mapped))))))))


;; def lrcorner(patch: Patch) -> IntegerTuple:
;;     """ index of lower right corner """
;;     return tuple(map(max, zip(*toindices(patch))))

(= (lrcorner $patch $output)
   (do-match &self
     "index of lower right corner "
     (isinstance $patch Patch)
     (var $indices (toindices $patch))
     (var $zipped (zip* $indices))
     (var $max_values (map max $zipped))
     (var $output (tuple $max_values))))


;; def crop(grid: Grid, start: IntegerTuple, dims: IntegerTuple) -> Grid:
;;     """ subgrid specified by start and dimension """
;;     return tuple((r[start[1]:start[1] + dims[1]] for r in grid[start[0]:start[0] + dims[0]]))

(= (crop $grid $start $dims $output)
   (do-match &self
     "subgrid specified by start and dimension "
     (and (isinstance $grid tuple) (isinstance $start tuple) (isinstance $dims tuple))
     (let $subgrid (map (lambda $r (slice $r (get $start 1) (+ (get $start 1) (get $dims 1))))
                        (slice $grid (get $start 0) (+ (get $start 0) (get $dims 0)))))
     (var $output $subgrid)))


;; def toindices(patch: Patch) -> Indices:
;;     """ indices of object cells """
;;     if len(patch) == 0:
;;         return frozenset()
;;     if isinstance(next(iter(patch))[1], tuple):
;;         return frozenset((index for value, index in patch))
;;     return patch

(= (toindices $patch $output)
   (do-match &self
     "indices of object cells "
     ((= (len $patch) 0)
      (var $output (frozenset)))
     ((and (not (= (len $patch) 0))
           (isinstance (next (iter $patch) 1) tuple))
      (var $output (frozenset (for $value $index in $patch $index))))
     ((and (not (= (len $patch) 0))
           (not (isinstance (next (iter $patch) 1) tuple)))
      (var $output $patch))))


;; def recolor(value: Integer, patch: Patch) -> Object:
;;     """ recolor patch """
;;     return frozenset(((value, index) for index in toindices(patch)))

(= (recolor $value $patch $output)
   (do-match &self
     "recolor patch "
     (isinstance $value int)
     (isinstance $patch Patch)
     (var $indices (toindices $patch))
     (var $result (frozenset (map (lambda $index (tuple $value $index)) $indices)))
     (var $output $result)))


;; def shift(patch: Patch, directions: IntegerTuple) -> Patch:
;;     """ shift patch """
;;     di, dj = directions
;;     if isinstance(next(iter(patch))[1], tuple):
;;         return frozenset(((value, (i + di, j + dj)) for value, (i, j) in patch))
;;     return frozenset(((i + di, j + dj) for i, j in patch))

(= (shift $patch $directions $output)
   (do-match &self
     "shift patch "
     (and (isinstance (next (iter $patch)) (tuple 2))
          (isinstance (second (next (iter $patch))) tuple))
     (let $di (first $directions)
       $dj (second $directions)
       $result (frozenset (map (lambda $pair
                                 (let $value (first $pair)
                                   $coords (second $pair)
                                   $i (first $coords)
                                   $j (second $coords)
                                   (tuple $value (tuple (+ $i $di) (+ $j $dj)))))
                               $patch)))
     (var $output $result)))

(= (shift $patch $directions $output)
   (do-match &self
     "shift patch "
     (and (isinstance (next (iter $patch)) (tuple 2))
          (not (isinstance (second (next (iter $patch))) tuple)))
     (let $di (first $directions)
       $dj (second $directions)
       $result (frozenset (map (lambda $coords
                                 (let $i (first $coords)
                                   $j (second $coords)
                                   (tuple (+ $i $di) (+ $j $dj))))
                               $patch)))
     (var $output $result)))


;; def normalize(patch: Patch) -> Patch:
;;     """ moves upper left corner to origin """
;;     return shift(patch, (-uppermost(patch), -leftmost(patch)))

(= (normalize $patch $output)
   (do-match &self
     "moves upper left corner to origin "
     (isinstance $patch Patch)
     (var $output (shift $patch (tuple (negate (uppermost $patch)) (negate (leftmost $patch))))))
)


;; def dneighbors(loc: IntegerTuple) -> Indices:
;;     """ directly adjacent indices """
;;     return frozenset({(loc[0] - 1, loc[1]), (loc[0] + 1, loc[1]), (loc[0], loc[1] - 1), (loc[0], loc[1] + 1)})

(= (dneighbors $loc $output)
   (do-match &self
     "directly adjacent indices "
     (and (isinstance $loc tuple) (isinstance (at $loc 0) int) (isinstance (at $loc 1) int))
     (let $result (frozenset (set (tuple (- (at $loc 0) 1) (at $loc 1))
                                   (tuple (+ (at $loc 0) 1) (at $loc 1))
                                   (tuple (at $loc 0) (- (at $loc 1) 1))
                                   (tuple (at $loc 0) (+ (at $loc 1) 1)))))
     (var $output $result)))


;; def ineighbors(loc: IntegerTuple) -> Indices:
;;     """ diagonally adjacent indices """
;;     return frozenset({(loc[0] - 1, loc[1] - 1), (loc[0] - 1, loc[1] + 1), (loc[0] + 1, loc[1] - 1), (loc[0] + 1, loc[1] + 1)})

(= (ineighbors $loc $output)
   (do-match &self
     "diagonally adjacent indices "
     (isinstance $loc tuple)
     (var $output (frozenset (set (tuple (- (get $loc 0) 1) (- (get $loc 1) 1))
                                  (tuple (- (get $loc 0) 1) (+ (get $loc 1) 1))
                                  (tuple (+ (get $loc 0) 1) (- (get $loc 1) 1))
                                  (tuple (+ (get $loc 0) 1) (+ (get $loc 1) 1))))))


;; def neighbors(loc: IntegerTuple) -> Indices:
;;     """ adjacent indices """
;;     return dneighbors(loc) | ineighbors(loc)

(= (neighbors $loc $output)
   (do-match &self
     "adjacent indices "
     (isinstance $loc tuple)
     (var $output (| (dneighbors $loc) (ineighbors $loc)))))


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

(= (objects $grid $univalued $diagonal $without_bg $output)
   (do-match &self
     "objects occurring on the grid "
     (var $bg (if $without_bg (mostcolor $grid) None))
     (var $objs (set))
     (var $occupied (set))
     (var $h (len $grid))
     (var $w (len (getitem $grid 0)))
     (var $unvisited (asindices $grid))
     (var $diagfun (if $diagonal neighbors dneighbors))
     (for-each $loc $unvisited
       (if (in $loc $occupied)
           (continue))
       (var $val (getitem (getitem $grid (getitem $loc 0)) (getitem $loc 1)))
       (if (== $val $bg)
           (continue))
       (var $obj (set (tuple $val $loc)))
       (var $cands (set $loc))
       (while (> (len $cands) 0)
         (var $neighborhood (set))
         (for-each $cand $cands
           (var $v (getitem (getitem $grid (getitem $cand 0)) (getitem $cand 1)))
           (if (if $univalued (== $val $v) (!= $v $bg))
               (do
                 (add $obj (tuple $v $cand))
                 (add $occupied $cand)
                 (var $neighborhood (union $neighborhood (set (for-each $i $j (diagfun $cand)
                                                               (if (and (>= $i 0) (< $i $h) (>= $j 0) (< $j $w))
                                                                   (tuple $i $j))))))))
         (var $cands (difference $neighborhood $occupied)))
       (add $objs (frozenset $obj)))
     (var $output (frozenset $objs))))


;; def partition(grid: Grid) -> Objects:
;;     """ each cell with the same value part of the same object """
;;     return frozenset((frozenset(((v, (i, j)) for i, r in enumerate(grid) for j, v in enumerate(r) if v == value)) for value in palette(grid)))

(= (partition $grid $output)
   (do-match &self
     "each cell with the same value part of the same object "
     (isinstance $grid list)
     (let $palette (palette $grid)
       (let $objects (map $palette
         (lambda $value
           (let $cells (filter (lambda $cell
             (let $v (first $cell)
               (let $coords (second $cell)
                 (eq $v $value))))
             (flatten (map (lambda $row $i
               (map (lambda $v $j
                 (tuple $v (tuple $i $j)))
                 $row (range (len $row))))
               $grid (range (len $grid)))))
             (frozenset $cells))))
         (frozenset $objects)))
     (var $output $result)))


;; def fgpartition(grid: Grid) -> Objects:
;;     """ each cell with the same value part of the same object without background """
;;     return frozenset((frozenset(((v, (i, j)) for i, r in enumerate(grid) for j, v in enumerate(r) if v == value)) for value in palette(grid) - {mostcolor(grid)}))

(= (fgpartition $grid $output)
   (do-match &self
     "each cell with the same value part of the same object without background "
     (if (isinstance $grid Grid)
       (var $output (frozenset 
         (frozenset 
           ((v, (i, j)) 
             (for i, r in enumerate $grid) 
             (for j, v in enumerate r) 
             (if (== v $value) 
               (var $output (v, (i, j)))))
         (for $value in (palette $grid) - {mostcolor $grid}))))
     (var $output $result)))


;; def uppermost(patch: Patch) -> Integer:
;;     """ row index of uppermost occupied cell """
;;     return min((i for i, j in toindices(patch)))

(= (uppermost $patch $output)
   (do-match &self
     "row index of uppermost occupied cell "
     (isinstance $patch Patch)
     (var $indices (toindices $patch))
     (var $rows (map $indices (lambda $pair (first $pair))))
     (var $result (min $rows))
     (var $output $result)))


;; def lowermost(patch: Patch) -> Integer:
;;     """ row index of lowermost occupied cell """
;;     return max((i for i, j in toindices(patch)))

(= (lowermost $patch $output)
   (do-match &self
     "row index of lowermost occupied cell "
     (isinstance $patch Patch)
     (var $output (max (map (lambda $index (first $index)) (toindices $patch))))))


;; def leftmost(patch: Patch) -> Integer:
;;     """ column index of leftmost occupied cell """
;;     return min((j for i, j in toindices(patch)))

(= (leftmost $patch $output)
   (do-match &self
     "column index of leftmost occupied cell "
     (isinstance $patch Patch)
     (var $indices (toindices $patch))
     (var $result (min (map (lambda (tuple $i $j) $j) $indices)))
     (var $output $result)))


;; def rightmost(patch: Patch) -> Integer:
;;     """ column index of rightmost occupied cell """
;;     return max((j for i, j in toindices(patch)))

(= (rightmost $patch $output)
   (do-match &self
     "column index of rightmost occupied cell "
     (isinstance $patch Patch)
     (var $indices (toindices $patch))
     (var $result (max (map (lambda $pair (second $pair)) $indices)))
     (var $output $result)))


;; def square(piece: Piece) -> Boolean:
;;     """ whether the piece forms a square """
;;     return len(piece) == len(piece[0]) if isinstance(piece, tuple) else height(piece) * width(piece) == len(piece) and height(piece) == width(piece)

(= (square $piece $output)
   (do-match &self
     "whether the piece forms a square "
     (isinstance $piece tuple)
     (var $output (== (len $piece) (len (get $piece 0)))))

   (do-match &self
     "whether the piece forms a square "
     (not (isinstance $piece tuple))
     (var $output (and (== (* (height $piece) (width $piece)) (len $piece)) 
                       (== (height $piece) (width $piece))))))


;; def vline(patch: Patch) -> Boolean:
;;     """ whether the piece forms a vertical line """
;;     return height(patch) == len(patch) and width(patch) == 1

(= (vline $patch $output)
   (do-match &self
     "whether the piece forms a vertical line "
     (and (isinstance $patch tuple) (isinstance (height $patch) int) (isinstance (width $patch) int))
     (var $output (and (== (height $patch) (len $patch)) (== (width $patch) 1)))))


;; def hline(patch: Patch) -> Boolean:
;;     """ whether the piece forms a horizontal line """
;;     return width(patch) == len(patch) and height(patch) == 1

(= (hline $patch $output)
   (do-match &self
     "whether the piece forms a horizontal line "
     (and (isinstance $patch tuple) (isinstance $output bool))
     (and (= (width $patch) (len $patch)) (= (height $patch) 1))
     (var $output true)))

   (do-match &self
     "whether the piece forms a horizontal line "
     (and (isinstance $patch tuple) (isinstance $output bool))
     (not (and (= (width $patch) (len $patch)) (= (height $patch) 1)))
     (var $output false)))


;; def hmatching(a: Patch, b: Patch) -> Boolean:
;;     """ whether there exists a row for which both patches have cells """
;;     return len(set((i for i, j in toindices(a))) & set((i for i, j in toindices(b)))) > 0

(= (hmatching $a $b $output)
   (do-match &self
     "whether there exists a row for which both patches have cells"
     (isinstance $a Patch)
     (isinstance $b Patch)
     (var $output (> (len (set (map (lambda $x (first $x)) (toindices $a))) 
                     & (set (map (lambda $x (first $x)) (toindices $b))))) 0))))


;; def vmatching(a: Patch, b: Patch) -> Boolean:
;;     """ whether there exists a column for which both patches have cells """
;;     return len(set((j for i, j in toindices(a))) & set((j for i, j in toindices(b)))) > 0

(= (vmatching $a $b $output)
   (do-match &self
     "whether there exists a column for which both patches have cells"
     (isinstance $a Patch)
     (isinstance $b Patch)
     (var $indices_a (toindices $a))
     (var $indices_b (toindices $b))
     (var $columns_a (set (map (lambda (tuple $i $j) $j) $indices_a)))
     (var $columns_b (set (map (lambda (tuple $i $j) $j) $indices_b)))
     (var $intersection (intersection $columns_a $columns_b))
     (var $result (> (len $intersection) 0))
     (var $output $result)))


;; def manhattan(a: Patch, b: Patch) -> Integer:
;;     """ closest manhattan distance between two patches """
;;     return min((abs(ai - bi) + abs(aj - bj) for ai, aj in toindices(a) for bi, bj in toindices(b)))

(= (manhattan $a $b $output)
   (do-match &self
     "closest manhattan distance between two patches "
     (isinstance $a Patch)
     (isinstance $b Patch)
     (var $output (min (map (lambda (tuple $ai $aj) 
                             (map (lambda (tuple $bi $bj) 
                                   (+ (abs (- $ai $bi)) (abs (- $aj $bj))))
                                  (toindices $b)))
                       (toindices $a)))))


;; def adjacent(a: Patch, b: Patch) -> Boolean:
;;     """ whether two patches are adjacent """
;;     return manhattan(a, b) == 1
scheme
(= (adjacent $a $b $output)
   (do-match &self
     "whether two patches are adjacent "
     (isinstance $a Patch)
     (isinstance $b Patch)
     (var $output (= (manhattan $a $b) 1))))


;; def bordering(patch: Patch, grid: Grid) -> Boolean:
;;     """ whether a patch is adjacent to a grid border """
;;     return uppermost(patch) == 0 or leftmost(patch) == 0 or lowermost(patch) == len(grid) - 1 or (rightmost(patch) == len(grid[0]) - 1)

(= (bordering $patch $grid $output)
   (do-match &self
     "whether a patch is adjacent to a grid border "
     (and (isinstance $patch Patch) (isinstance $grid Grid))
     (or (== (uppermost $patch) 0)
         (== (leftmost $patch) 0)
         (== (lowermost $patch) (- (len $grid) 1))
         (== (rightmost $patch) (- (len (get $grid 0)) 1)))
     (var $output true)))

(= (bordering $patch $grid $output)
   (do-match &self
     "whether a patch is adjacent to a grid border "
     (and (isinstance $patch Patch) (isinstance $grid Grid))
     (not (or (== (uppermost $patch) 0)
              (== (leftmost $patch) 0)
              (== (lowermost $patch) (- (len $grid) 1))
              (== (rightmost $patch) (- (len (get $grid 0)) 1))))
     (var $output false)))


;; def centerofmass(patch: Patch) -> IntegerTuple:
;;     """ center of mass """
;;     return tuple(map(lambda x: sum(x) // len(patch), zip(*toindices(patch))))

(= (centerofmass $patch $output)
   (do-match &self
     "center of mass "
     (isinstance $patch Patch)
     (var $output (tuple (map (lambda $x (// (sum $x) (len $patch))) (zip (* (toindices $patch))))))))


;; def palette(element: Element) -> IntegerSet:
;;     """ colors occurring in object or grid """
;;     if isinstance(element, tuple):
;;         return frozenset({v for r in element for v in r})
;;     return frozenset({v for v, _ in element})

(= (palette $element $output)
   (do-match &self
     "colors occurring in object or grid"
     (isinstance $element tuple)
     (var $output (frozenset (map (lambda $r (map (lambda $v $v) $r)) $element))))
     
     (isinstance $element int)
     (var $output (frozenset (map (lambda $v $v) $element)))))


;; def numcolors(element: Element) -> IntegerSet:
;;     """ number of colors occurring in object or grid """
;;     return len(palette(element))
scheme
(= (numcolors $element $output)
   (do-match &self
     "number of colors occurring in object or grid "
     (isinstance $element int)
     (var $output 1)))

(= (numcolors $element $output)
   (do-match &self
     "number of colors occurring in object or grid "
     (isinstance $element tuple)
     (var $output (len (palette $element)))))


;; def color(obj: Object) -> Integer:
;;     """ color of object """
;;     return next(iter(obj))[0]

(= (color $obj $output)
   (do-match &self
     "color of object "
     (isinstance $obj tuple)
     (var $output (next (iter $obj))[0])))


;; def toobject(patch: Patch, grid: Grid) -> Object:
;;     """ object from patch and grid """
;;     h, w = (len(grid), len(grid[0]))
;;     return frozenset(((grid[i][j], (i, j)) for i, j in toindices(patch) if 0 <= i < h and 0 <= j < w))
scheme
(= (toobject $patch $grid $output)
   (do-match &self
     "object from patch and grid "
     (and (isinstance $patch Patch) (isinstance $grid Grid))
     (let $h (len $grid))
     (let $w (len (get $grid 0)))
     (var $output (frozenset (filter (lambda $pair 
                                       (let $i (get $pair 0))
                                       (let $j (get $pair 1))
                                       (and (>= $i 0) (< $i $h) (>= $j 0) (< $j $w)))
                             (map (lambda $pair 
                                   (let $i (get $pair 0))
                                   (let $j (get $pair 1))
                                   (tuple (get (get $grid $i) $j) (tuple $i $j)))
                                 (toindices $patch))))))


;; def asobject(grid: Grid) -> Object:
;;     """ conversion of grid to object """
;;     return frozenset(((v, (i, j)) for i, r in enumerate(grid) for j, v in enumerate(r)))

(= (asobject $grid $output)
   (do-match &self
     "conversion of grid to object "
     (isinstance $grid list)
     (var $output (frozenset (map (lambda (i r) 
                                    (map (lambda (j v) (tuple v (tuple i j))) 
                                         (enumerate r))) 
                               (enumerate $grid)))))


;; def rot90(grid: Grid) -> Grid:
;;     """ quarter clockwise rotation """
;;     return tuple((row for row in zip(*grid[::-1])))

(= (rot90 $grid $output)
   (do-match &self
     "quarter clockwise rotation "
     (isinstance $grid tuple)
     (var $output (tuple (for $row (in (zip* (reverse $grid))) $row)))))


;; def rot180(grid: Grid) -> Grid:
;;     """ half rotation """
;;     return tuple((tuple(row[::-1]) for row in grid[::-1]))

(= (rot180 $grid $output)
   (do-match &self
     "half rotation "
     (isinstance $grid tuple)
     (var $output (tuple (tuple (row-reverse $row) for row in (tuple-reverse $grid))))))
     
(= (row-reverse $row $output)
   (do-match &self
     "reverse row"
     (isinstance $row tuple)
     (var $output (tuple-reverse $row))))

(= (tuple-reverse $tuple $output)
   (do-match &self
     "reverse tuple"
     (isinstance $tuple tuple)
     (var $output (reverse $tuple))))


;; def rot270(grid: Grid) -> Grid:
;;     """ quarter anticlockwise rotation """
;;     return tuple((tuple(row[::-1]) for row in zip(*grid[::-1])))[::-1]

(= (rot270 $grid $output)
   (do-match &self
     "quarter anticlockwise rotation "
     (isinstance $grid tuple)
     (var $reversed-grid (tuple-reverse $grid))
     (var $zipped (zip * $reversed-grid))
     (var $rotated (map (lambda $row (tuple-reverse $row)) $zipped))
     (var $output (tuple-reverse $rotated))))


;; def hmirror(piece: Piece) -> Piece:
;;     """ mirroring along horizontal """
;;     if isinstance(piece, tuple):
;;         return piece[::-1]
;;     d = ulcorner(piece)[0] + lrcorner(piece)[0]
;;     if isinstance(next(iter(piece))[1], tuple):
;;         return frozenset(((v, (d - i, j)) for v, (i, j) in piece))
;;     return frozenset(((d - i, j) for i, j in piece))

(= (hmirror $piece $output)
   (do-match &self
     "mirroring along horizontal "
     (if (isinstance $piece tuple)
         (var $output (reverse $piece)))
     (var $d (+ (ulcorner $piece 0) (lrcorner $piece 0)))
     (if (isinstance (next (iter $piece) 1) tuple)
         (var $output (frozenset (map (lambda $v $i $j (tuple $v (tuple (- $d $i) $j))) $piece))))
     (var $output (frozenset (map (lambda $i $j (tuple (- $d $i) $j)) $piece)))))


;; def vmirror(piece: Piece) -> Piece:
;;     """ mirroring along vertical """
;;     if isinstance(piece, tuple):
;;         return tuple((row[::-1] for row in piece))
;;     d = ulcorner(piece)[1] + lrcorner(piece)[1]
;;     if isinstance(next(iter(piece))[1], tuple):
;;         return frozenset(((v, (i, d - j)) for v, (i, j) in piece))
;;     return frozenset(((i, d - j) for i, j in piece))

(= (vmirror $piece $output)
   (do-match &self
     "mirroring along vertical "
     (isinstance $piece tuple)
     (var $output (tuple (for $row $piece (row[::-1])))))

   (do-match &self
     "mirroring along vertical "
     (not (isinstance $piece tuple))
     (isinstance (next (iter $piece) 1) tuple)
     (var $d (+ (ulcorner $piece 1) (lrcorner $piece 1)))
     (var $output (frozenset (for $v (for $i $j $piece) (v (i (- $d j)))))))

   (do-match &self
     "mirroring along vertical "
     (not (isinstance $piece tuple))
     (not (isinstance (next (iter $piece) 1) tuple))
     (var $d (+ (ulcorner $piece 1) (lrcorner $piece 1)))
     (var $output (frozenset (for $i $j $piece (i (- $d j)))))))


;; def dmirror(piece: Piece) -> Piece:
;;     """ mirroring along diagonal """
;;     if isinstance(piece, tuple):
;;         return tuple(zip(*piece))
;;     a, b = ulcorner(piece)
;;     if isinstance(next(iter(piece))[1], tuple):
;;         return frozenset(((v, (j - b + a, i - a + b)) for v, (i, j) in piece))
;;     return frozenset(((j - b + a, i - a + b) for i, j in piece))

(= (dmirror $piece $output)
   (do-match &self
     "mirroring along diagonal "
     (isinstance $piece tuple)
     (var $output (tuple (zip* $piece)))))

(= (dmirror $piece $output)
   (do-match &self
     "mirroring along diagonal "
     (not (isinstance $piece tuple))
     (let $a $b (ulcorner $piece))
     (isinstance (next (iter $piece) 1) tuple)
     (var $output (frozenset ((v (tuple (- j b a) (+ i a b))) (for v (tuple i j) in $piece))))))

(= (dmirror $piece $output)
   (do-match &self
     "mirroring along diagonal "
     (not (isinstance $piece tuple))
     (let $a $b (ulcorner $piece))
     (not (isinstance (next (iter $piece) 1) tuple))
     (var $output (frozenset ((tuple (- j b a) (+ i a b)) (for (tuple i j) in $piece))))))


;; def cmirror(piece: Piece) -> Piece:
;;     """ mirroring along counterdiagonal """
;;     if isinstance(piece, tuple):
;;         return tuple(zip(*(r[::-1] for r in piece[::-1])))
;;     return vmirror(dmirror(vmirror(piece)))
scheme
(= (cmirror $piece $output)
   (do-match &self
     "mirroring along counterdiagonal "
     (isinstance $piece tuple)
     (var $output (tuple (zip (unpack (map (lambda (r) (slice r -1 None -1)) (slice $piece -1 None -1))))))
     (var $output (vmirror (dmirror (vmirror $piece))))))


;; def fill(grid: Grid, value: Integer, patch: Patch) -> Grid:
;;     """ fill value at indices """
;;     h, w = (len(grid), len(grid[0]))
;;     grid_filled = list((list(row) for row in grid))
;;     for i, j in toindices(patch):
;;         if 0 <= i < h and 0 <= j < w:
;;             grid_filled[i][j] = value
;;     return tuple((tuple(row) for row in grid_filled))

(= (fill $grid $value $patch $output)
   (do-match &self
     "fill value at indices "
     (isinstance $grid tuple)
     (isinstance $value int)
     (isinstance $patch tuple)
     (let $h (len $grid))
     (let $w (len (get $grid 0)))
     (let $grid_filled (list (list (row) for $row in $grid)))
     (for $i $j (toindices $patch)
       (if (and (<= 0 $i) (< $i $h) (<= 0 $j) (< $j $w))
         (set (get (get $grid_filled $i) $j) $value)))
     (var $output (tuple (tuple (row) for $row in $grid_filled)))))


;; def paint(grid: Grid, obj: Object) -> Grid:
;;     """ paint object to grid """
;;     h, w = (len(grid), len(grid[0]))
;;     grid_painted = list((list(row) for row in grid))
;;     for value, (i, j) in obj:
;;         if 0 <= i < h and 0 <= j < w:
;;             grid_painted[i][j] = value
;;     return tuple((tuple(row) for row in grid_painted))

(= (paint $grid $obj $output)
   (do-match &self
     "paint object to grid "
     (isinstance $grid tuple)
     (isinstance $obj tuple)
     (let $h (len $grid))
     (let $w (len (get $grid 0)))
     (let $grid_painted (list (list (for $row $grid))))
     (for $pair $obj
       (let $value (get $pair 0))
       (let $coords (get $pair 1))
       (isinstance $coords tuple)
       (let $i (get $coords 0))
       (let $j (get $coords 1))
       (if (and (<= 0 $i) (< $i $h) (<= 0 $j) (< $j $w))
         (set (get (get $grid_painted $i) $j) $value)))
     (var $output (tuple (tuple (for $row $grid_painted))))))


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
scheme
(= (underfill $grid $value $patch $output)
   (do-match &self
     "fill value at indices that are background "
     (and (isinstance $grid tuple) (isinstance $value int) (isinstance $patch tuple))
     (let $h (len $grid)
       (let $w (len (get $grid 0))
         (let $bg (mostcolor $grid)
           (let $g (map (lambda $r (list (map (lambda $x $x) $r))) $grid)
             (let $indices (toindices $patch)
               (foreach $index $indices
                 (let $i (get $index 0)
                   (let $j (get $index 1)
                     (if (and (>= $i 0) (< $i $h) (>= $j 0) (< $j $w))
                         (if (= (get (get $g $i) $j) $bg)
                             (set (get (get $g $i) $j) $value)))))))
             (var $output (map (lambda $r (tuple (map (lambda $x $x) $r))) $g))))))))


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

(= (underpaint $grid $obj $output)
   (do-match &self
     "paint object to grid where there is background "
     (isinstance $grid tuple)
     (isinstance $obj tuple)
     (let $h (len $grid))
     (let $w (len (tuple-get $grid 0)))
     (let $bg (mostcolor $grid))
     (let $g (list (list (tuple-get $r)) (for $r $grid)))
     (for $value $coord $obj
       (isinstance $coord tuple)
       (let $i (tuple-get $coord 0))
       (let $j (tuple-get $coord 1))
       (if (and (>= $i 0) (< $i $h) (>= $j 0) (< $j $w))
           (if (== (list-get (list-get $g $i) $j) $bg)
               (set (list-get (list-get $g $i) $j) $value))))
     (var $output (tuple (tuple (list-get $r)) (for $r $g)))))


;; def hupscale(grid: Grid, factor: Integer) -> Grid:
;;     """ upscale grid horizontally """
;;     g = tuple()
;;     for row in grid:
;;         r = tuple()
;;         for value in row:
;;             r = r + tuple((value for num in range(factor)))
;;         g = g + (r,)
;;     return g

(= (hupscale $grid $factor $output)
   (do-match &self
     "upscale grid horizontally "
     (isinstance $grid tuple)
     (isinstance $factor int)
     (let $g (tuple))
     (for-each $row $grid
       (let $r (tuple))
       (for-each $value $row
         (let $r (concat $r (tuple (for-each $num (range $factor) $value))))
       )
       (let $g (concat $g (tuple $r)))
     )
     (var $output $g)))


;; def vupscale(grid: Grid, factor: Integer) -> Grid:
;;     """ upscale grid vertically """
;;     g = tuple()
;;     for row in grid:
;;         g = g + tuple((row for num in range(factor)))
;;     return g
scheme
(= (vupscale $grid $factor $output)
   (do-match &self
     "upscale grid vertically "
     (and (isinstance $grid tuple) (isinstance $factor int))
     (let $g (tuple)
       (foreach $row $grid
         (let $g (+ $g (tuple (foreach $num (range $factor) $row)))))
       (var $output $g))))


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

(= (upscale $element $factor $output)
   (do-match &self
     "upscale object or grid "
     (isinstance $element tuple)
     (let $g (tuple)
       (for $row $element
         (let $upscaled_row (tuple)
           (for $value $row
             (assign $upscaled_row (+ $upscaled_row (tuple (for $num (range $factor) $value)))))
           (assign $g (+ $g (tuple (for $num (range $factor) $upscaled_row)))))))
     (var $output $g)))

(= (upscale $element $factor $output)
   (do-match &self
     "upscale object or grid "
     (not (isinstance $element tuple))
     (if (== (len $element) 0)
       (var $output (frozenset))
       (let $di_inv $dj_inv (ulcorner $element)
         (let $di $dj (- $di_inv) (- $dj_inv)
           (let $normed_obj (shift $element (tuple $di $dj))
             (let $o (set)
               (for $value $i $j $normed_obj
                 (for $io (range $factor)
                   (for $jo (range $factor)
                     (assign $o (add $o (tuple $value (tuple (+ (* $i $factor) $io) (+ (* $j $factor) $jo))))))))
               (var $output (shift (frozenset $o) (tuple $di_inv $dj_inv))))))))))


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

(= (downscale $grid $factor $output)
   (do-match &self
     "downscale grid "
     (isinstance $grid tuple)
     (isinstance $factor int)
     (let $h (len $grid))
     (let $w (len (get $grid 0)))
     (let $g (tuple))
     (for $i (range $h)
       (let $r (tuple))
       (for $j (range $w)
         (if (== (% $j $factor) 0)
           (let $r (concat $r (tuple (get (get $grid $i) $j))))))
       (let $g (concat $g (tuple $r))))
     (let $h (len $g))
     (let $dsg (tuple))
     (for $i (range $h)
       (if (== (% $i $factor) 0)
         (let $dsg (concat $dsg (tuple (get $g $i))))))
     (var $output $dsg)))


;; def hconcat(a: Grid, b: Grid) -> Grid:
;;     """ concatenate two grids horizontally """
;;     return tuple((i + j for i, j in zip(a, b)))

(= (hconcat $a $b $output)
   (do-match &self
     "concatenate two grids horizontally "
     (and (isinstance $a tuple) (isinstance $b tuple))
     (var $output (tuple (map (lambda (pair) (add (first pair) (second pair))) (zip $a $b)))))
   (var $output $result))


;; def vconcat(a: Grid, b: Grid) -> Grid:
;;     """ concatenate two grids vertically """
;;     return a + b

(= (vconcat $a $b $output)
   (do-match &self
     "concatenate two grids vertically "
     (var $output (+ $a $b))))


;; def subgrid(patch: Patch, grid: Grid) -> Grid:
;;     """ smallest subgrid containing object """
;;     return crop(grid, ulcorner(patch), shape(patch))
scheme
(= (subgrid $patch $grid $output)
   (do-match &self
     "smallest subgrid containing object "
     (var $ulcorner (ulcorner $patch))
     (var $shape (shape $patch))
     (var $result (crop $grid $ulcorner $shape))
     (var $output $result)))


;; def hsplit(grid: Grid, n: Integer) -> Tuple:
;;     """ split grid horizontally """
;;     h, w = (len(grid), len(grid[0]) // n)
;;     offset = len(grid[0]) % n != 0
;;     return tuple((crop(grid, (0, w * i + i * offset), (h, w)) for i in range(n)))

(= (hsplit $grid $n $output)
   (do-match &self
     "split grid horizontally "
     (isinstance $grid tuple)
     (isinstance $n int)
     (var $h (len $grid))
     (var $w (// (len (get $grid 0)) $n))
     (var $offset (!= (% (len (get $grid 0)) $n) 0))
     (var $output (tuple (map (lambda $i (crop $grid (tuple 0 (+ (* $w $i) (* $i $offset))) (tuple $h $w))) (range $n))))))


;; def vsplit(grid: Grid, n: Integer) -> Tuple:
;;     """ split grid vertically """
;;     h, w = (len(grid) // n, len(grid[0]))
;;     offset = len(grid) % n != 0
;;     hs = (h * i + i * offset,)
;;     g = (crop(grid, (hs, 0), (h, w)),)
;;     return tuple((g for i in range(n)))

(= (vsplit $grid $n $output)
   (do-match &self
     "split grid vertically "
     (isinstance $grid list)
     (isinstance $n int)
     (var $h (div (len $grid) $n))
     (var $w (len (get $grid 0)))
     (var $offset (not= (mod (len $grid) $n) 0))
     (var $hs (tuple (mul $h $i) (mul $i $offset)))
     (var $g (tuple (crop $grid (tuple $hs 0) (tuple $h $w))))
     (var $output (tuple (for $i (range $n) $g)))))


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

(= (cellwise $a $b $fallback $output)
   (do-match &self
     "cellwise match of two grids "
     (and (isinstance $a tuple) (isinstance $b tuple) (isinstance $fallback int))
     (var $output (cellwise-helper $a $b $fallback (len $a) (len (at $a 0)) 0 (tuple)))))

(= (cellwise-helper $a $b $fallback $h $w $i $result)
   (do-match &self
     "helper function for cellwise"
     (and (== $i $h))
     (var $result $result)))

(= (cellwise-helper $a $b $fallback $h $w $i $result)
   (do-match &self
     "helper function for cellwise"
     (and (< $i $h))
     (var $result (cellwise-helper $a $b $fallback $h $w (+ $i 1) (append $result (tuple (cellwise-row $a $b $fallback $i $w 0 (tuple))))))))

(= (cellwise-row $a $b $fallback $i $w $j $row)
   (do-match &self
     "helper function for cellwise row"
     (and (== $j $w))
     (var $row $row)))

(= (cellwise-row $a $b $fallback $i $w $j $row)
   (do-match &self
     "helper function for cellwise row"
     (and (< $j $w))
     (var $row (cellwise-row $a $b $fallback $i $w (+ $j 1) (append $row (cellwise-value (at (at $a $i) $j) (at (at $b $i) $j) $fallback)))))))

(= (cellwise-value $a_value $b_value $fallback)
   (do-match &self
     "helper function for cellwise value"
     (and (== $a_value $b_value))
     (var $a_value $a_value)))

(= (cellwise-value $a_value $b_value $fallback)
   (do-match &self
     "helper function for cellwise value"
     (and (!= $a_value $b_value))
     (var $fallback $fallback)))


;; def replace(grid: Grid, replacee: Integer, replacer: Integer) -> Grid:
;;     """ color substitution """
;;     return tuple((tuple((replacer if v == replacee else v for v in r)) for r in grid))

(= (replace $grid $replacee $replacer $output)
   (do-match &self
     "color substitution "
     (isinstance $grid tuple)
     (var $output (tuple (map $grid (lambda $r (replace-row $r $replacee $replacer)))))))

(= (replace-row $row $replacee $replacer $output)
   (do-match &self
     (isinstance $row tuple)
     (var $output (tuple (map $row (lambda $v (replace-value $v $replacee $replacer)))))))

(= (replace-value $value $replacee $replacer $output)
   (do-match &self
     (== $value $replacee)
     (var $output $replacer))
   (do-match &self
     (not (== $value $replacee))
     (var $output $value)))


;; def switch(grid: Grid, a: Integer, b: Integer) -> Grid:
;;     """ color switching """
;;     return tuple((tuple((v if v != a and v != b else {a: b, b: a}[v] for v in r)) for r in grid))

(= (switch $grid $a $b $output)
   (do-match &self
     "color switching "
     (isinstance $grid tuple)
     (var $output (tuple (map (lambda $r (tuple (map (lambda $v (if (and (not (eq $v $a)) (not (eq $v $b))) $v (get {a: b, b: a} $v))) $r))) $grid)))))


;; def center(patch: Patch) -> IntegerTuple:
;;     """ center of the patch """
;;     return (uppermost(patch) + height(patch) // 2, leftmost(patch) + width(patch) // 2)
scheme
(= (center $patch $output)
   (do-match &self
     "center of the patch "
     (isinstance $patch Patch)
     (var $output (tuple (+ (uppermost $patch) (// (height $patch) 2))
                         (+ (leftmost $patch) (// (width $patch) 2))))))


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

(= (position $a $b $output)
   (do-match &self
     "relative position between two patches"
     (and (isinstance $a Patch) (isinstance $b Patch))
     (let $ia (center (toindices $a))
       $ja (center (toindices $a))
       $ib (center (toindices $b))
       $jb (center (toindices $b))
       (if (= $ia $ib)
           (var $output (tuple 0 (if (< $ja $jb) 1 -1)))
           (if (= $ja $jb)
               (var $output (tuple (if (< $ia $ib) 1 -1) 0))
               (if (< $ia $ib)
                   (var $output (tuple 1 (if (< $ja $jb) 1 -1)))
                   (var $output (tuple -1 (if (< $ja $jb) 1 -1)))))))))


;; def index(grid: Grid, loc: IntegerTuple) -> Integer:
;;     """ color at location """
;;     i, j = loc
;;     h, w = (len(grid), len(grid[0]))
;;     if not (0 <= i < h and 0 <= j < w):
;;         return None
;;     return grid[loc[0]][loc[1]]

(= (index $grid $loc $output)
   (do-match &self
     "color at location "
     (and (isinstance $grid list) (isinstance $loc tuple) (isinstance (len $loc) int) (= (len $loc) 2))
     (let $i (nth $loc 0)
          $j (nth $loc 1)
          $h (len $grid)
          $w (len (nth $grid 0)))
     (if (and (<= 0 $i) (< $i $h) (<= 0 $j) (< $j $w))
         (var $output (nth (nth $grid $i) $j))
         (var $output None))))


;; def canvas(value: Integer, dimensions: IntegerTuple) -> Grid:
;;     """ grid construction """
;;     return tuple((tuple((value for j in range(dimensions[1]))) for i in range(dimensions[0])))

(= (canvas $value $dimensions $output)
   (do-match &self
     "grid construction "
     (and (isinstance $value int) (isinstance $dimensions tuple))
     (var $output (tuple (tuple (tuple (value for j in range (dimensions 1))) for i in range (dimensions 0))))))


;; def corners(patch: Patch) -> Indices:
;;     """ indices of corners """
;;     return frozenset({ulcorner(patch), urcorner(patch), llcorner(patch), lrcorner(patch)})

(= (corners $patch $output)
   (do-match &self
     "indices of corners "
     (var $output (frozenset (set (ulcorner $patch) (urcorner $patch) (llcorner $patch) (lrcorner $patch))))))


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

(= (connect $a $b $output)
   (do-match &self
     "line between two points "
     (and (isinstance $a tuple) (isinstance $b tuple))
     (let ((var $ai (fst $a))
           (var $aj (snd $a))
           (var $bi (fst $b))
           (var $bj (snd $b))
           (var $si (min $ai $bi))
           (var $ei (+ (max $ai $bi) 1))
           (var $sj (min $aj $bj))
           (var $ej (+ (max $aj $bj) 1)))
       (if (= $ai $bi)
           (var $output (frozenset (map (lambda (var $j) (tuple $ai $j)) (range $sj $ej))))
           (if (= $aj $bj)
               (var $output (frozenset (map (lambda (var $i) (tuple $i $aj)) (range $si $ei))))
               (if (= (- $bi $ai) (- $bj $aj))
                   (var $output (frozenset (map (lambda (var $i $j) (tuple $i $j)) (zip (range $si $ei) (range $sj $ej)))))
                   (if (= (- $bi $ai) (- $aj $bj))
                       (var $output (frozenset (map (lambda (var $i $j) (tuple $i $j)) (zip (range $si $ei) (range (- $ej 1) (- $sj 1) -1)))))
                       (var $output (frozenset ())))))))))


;; def cover(grid: Grid, patch: Patch) -> Grid:
;;     """ remove object from grid """
;;     return fill(grid, mostcolor(grid), toindices(patch))

(= (cover $grid $patch $output)
   (do-match &self
     "remove object from grid "
     (isinstance $grid Grid)
     (isinstance $patch Patch)
     (var $indices (toindices $patch))
     (var $color (mostcolor $grid))
     (var $result (fill $grid $color $indices))
     (var $output $result)))


;; def trim(grid: Grid) -> Grid:
;;     """ trim border of grid """
;;     return tuple((r[1:-1] for r in grid[1:-1]))
scheme
(= (trim $grid $output)
   (do-match &self
     "trim border of grid "
     (isinstance $grid tuple)
     (var $output (tuple (map (lambda $r (slice $r 1 -1)) (slice $grid 1 -1))))))


;; def move(grid: Grid, obj: Object, offset: IntegerTuple) -> Grid:
;;     """ move object on grid """
;;     return paint(cover(grid, obj), shift(obj, offset))

(= (move $grid $obj $offset $output)
   (do-match &self
     "move object on grid "
     (isinstance $grid Grid)
     (isinstance $obj Object)
     (isinstance $offset tuple)
     (var $output (paint (cover $grid $obj) (shift $obj $offset)))))


;; def tophalf(grid: Grid) -> Grid:
;;     """ upper half of grid """
;;     return grid[:len(grid) // 2]
scheme
(= (tophalf $grid $output)
   (do-match &self
     "upper half of grid "
     (isinstance $grid list)
     (var $output (slice $grid 0 (// (len $grid) 2)))))


;; def bottomhalf(grid: Grid) -> Grid:
;;     """ lower half of grid """
;;     return grid[len(grid) // 2 + len(grid) % 2:]

(= (bottomhalf $grid $output)
   (do-match &self
     "lower half of grid "
     (isinstance $grid tuple)
     (var $output (slice $grid (add (div (len $grid) 2) (mod (len $grid) 2)) (len $grid)))))


;; def lefthalf(grid: Grid) -> Grid:
;;     """ left half of grid """
;;     return rot270(tophalf(rot90(grid)))

(= (lefthalf $grid $output)
   (do-match &self
     "left half of grid "
     (var $rotated (rot90 $grid))
     (var $top (tophalf $rotated))
     (var $result (rot270 $top))
     (var $output $result)))


;; def righthalf(grid: Grid) -> Grid:
;;     """ right half of grid """
;;     return rot270(bottomhalf(rot90(grid)))

(= (righthalf $grid $output)
   (do-match &self
     "right half of grid "
     (isinstance $grid Grid)
     (var $output (rot270 (bottomhalf (rot90 $grid))))))


;; def vfrontier(location: IntegerTuple) -> Indices:
;;     """ vertical frontier """
;;     return frozenset(((i, location[1]) for i in range(30)))

(= (vfrontier $location $output)
   (do-match &self
     "vertical frontier "
     (isinstance $location tuple)
     (isinstance (tuple-get $location 1) int)
     (var $output (frozenset (for $i (range 30) (tuple $i (tuple-get $location 1))))))
)


;; def hfrontier(location: IntegerTuple) -> Indices:
;;     """ horizontal frontier """
;;     return frozenset(((location[0], j) for j in range(30)))

(= (hfrontier $location $output)
   (do-match &self
     "horizontal frontier "
     (isinstance $location tuple)
     (isinstance (get $location 0) int)
     (var $output (frozenset (map (lambda (j) (tuple (get $location 0) j)) (range 30))))))


;; def backdrop(patch: Patch) -> Indices:
;;     """ indices in bounding box of patch """
;;     indices = toindices(patch)
;;     si, sj = ulcorner(indices)
;;     ei, ej = lrcorner(patch)
;;     return frozenset(((i, j) for i in range(si, ei + 1) for j in range(sj, ej + 1)))

(= (backdrop $patch $output)
   (do-match &self
     "indices in bounding box of patch "
     (var $indices (toindices $patch))
     (var $si $sj (ulcorner $indices))
     (var $ei $ej (lrcorner $patch))
     (var $result (frozenset (for $i (range $si (+ $ei 1))
                              (for $j (range $sj (+ $ej 1))
                                (tuple $i $j)))))
     (var $output $result)))


;; def delta(patch: Patch) -> Indices:
;;     """ indices in bounding box but not part of patch """
;;     return backdrop(patch) - toindices(patch)

(= (delta $patch $output)
   (do-match &self
     "indices in bounding box but not part of patch "
     (isinstance $patch Patch)
     (var $output (set-difference (backdrop $patch) (toindices $patch)))))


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

(= (gravitate $source $destination $output)
   (do-match &self
     "direction to move source until adjacent to destination "
     (and (isinstance $source Patch) (isinstance $destination Patch))
     (let $si (center $source)
       $sj (center $source)
       $di (center $destination)
       $dj (center $destination)
       $i 0
       $j 0
       (if (vmatching $source $destination)
           (if (< $si $di)
               (set! $i 1)
               (set! $i -1))
           (if (< $sj $dj)
               (set! $j 1)
               (set! $j -1)))
       $gi $i
       $gj $j
       $c 0
       (while (and (not (adjacent $source $destination)) (< $c 42))
         (set! $c (+ $c 1))
         (set! $gi (+ $gi $i))
         (set! $gj (+ $gj $j))
         (set! $source (shift $source (tuple $i $j))))
       (var $output (tuple (- $gi $i) (- $gj $j))))))


;; def inbox(patch: Patch) -> Indices:
;;     """ inbox for patch """
;;     ai, aj = (uppermost(patch) + 1, leftmost(patch) + 1)
;;     bi, bj = (lowermost(patch) - 1, rightmost(patch) - 1)
;;     si, sj = (min(ai, bi), min(aj, bj))
;;     ei, ej = (max(ai, bi), max(aj, bj))
;;     vlines = {(i, sj) for i in range(si, ei + 1)} | {(i, ej) for i in range(si, ei + 1)}
;;     hlines = {(si, j) for j in range(sj, ej + 1)} | {(ei, j) for j in range(sj, ej + 1)}
;;     return frozenset(vlines | hlines)

(= (inbox $patch $output)
   (do-match &self
     "inbox for patch "
     (var $ai (+ (uppermost $patch) 1))
     (var $aj (+ (leftmost $patch) 1))
     (var $bi (- (lowermost $patch) 1))
     (var $bj (- (rightmost $patch) 1))
     (var $si (min $ai $bi))
     (var $sj (min $aj $bj))
     (var $ei (max $ai $bi))
     (var $ej (max $aj $bj))
     (var $vlines (| {(i $sj) (range $si (+ $ei 1))} {(i $ej) (range $si (+ $ei 1))}))
     (var $hlines (| {($si j) (range $sj (+ $ej 1))} {($ei j) (range $sj (+ $ej 1))}))
     (var $output (frozenset (| $vlines $hlines)))))


;; def outbox(patch: Patch) -> Indices:
;;     """ outbox for patch """
;;     ai, aj = (uppermost(patch) - 1, leftmost(patch) - 1)
;;     bi, bj = (lowermost(patch) + 1, rightmost(patch) + 1)
;;     si, sj = (min(ai, bi), min(aj, bj))
;;     ei, ej = (max(ai, bi), max(aj, bj))
;;     vlines = {(i, sj) for i in range(si, ei + 1)} | {(i, ej) for i in range(si, ei + 1)}
;;     hlines = {(si, j) for j in range(sj, ej + 1)} | {(ei, j) for j in range(sj, ej + 1)}
;;     return frozenset(vlines | hlines)

(= (outbox $patch $output)
   (do-match &self
     "outbox for patch "
     (isinstance $patch Patch)
     (var $ai (subtract (uppermost $patch) 1))
     (var $aj (subtract (leftmost $patch) 1))
     (var $bi (add (lowermost $patch) 1))
     (var $bj (add (rightmost $patch) 1))
     (var $si (min $ai $bi))
     (var $sj (min $aj $bj))
     (var $ei (max $ai $bi))
     (var $ej (max $aj $bj))
     (var $vlines (union (set (map (lambda $i (tuple $i $sj)) (range $si (add $ei 1))))
                         (set (map (lambda $i (tuple $i $ej)) (range $si (add $ei 1))))))
     (var $hlines (union (set (map (lambda $j (tuple $si $j)) (range $sj (add $ej 1))))
                         (set (map (lambda $j (tuple $ei $j)) (range $sj (add $ej 1))))))
     (var $output (frozenset (union $vlines $hlines)))))


;; def box(patch: Patch) -> Indices:
;;     """ outline of patch """
;;     ai, aj = ulcorner(patch)
;;     bi, bj = lrcorner(patch)
;;     si, sj = (min(ai, bi), min(aj, bj))
;;     ei, ej = (max(ai, bi), max(aj, bj))
;;     vlines = {(i, sj) for i in range(si, ei + 1)} | {(i, ej) for i in range(si, ei + 1)}
;;     hlines = {(si, j) for j in range(sj, ej + 1)} | {(ei, j) for j in range(sj, ej + 1)}
;;     return frozenset(vlines | hlines)

(= (box $patch $output)
   (do-match &self
     "outline of patch "
     (var $ai (ulcorner $patch 0))
     (var $aj (ulcorner $patch 1))
     (var $bi (lrcorner $patch 0))
     (var $bj (lrcorner $patch 1))
     (var $si (min $ai $bi))
     (var $sj (min $aj $bj))
     (var $ei (max $ai $bi))
     (var $ej (max $aj $bj))
     (var $vlines (union (set (for (range $si (+ $ei 1)) (tuple $i $sj)))
                         (set (for (range $si (+ $ei 1)) (tuple $i $ej)))))
     (var $hlines (union (set (for (range $sj (+ $ej 1)) (tuple $si $j)))
                         (set (for (range $sj (+ $ej 1)) (tuple $ei $j)))))
     (var $output (frozenset (union $vlines $hlines)))))


;; def shoot(start: IntegerTuple, direction: IntegerTuple) -> Indices:
;;     """ line from starting point and direction """
;;     return connect(start, (start[0] + 42 * direction[0], start[1] + 42 * direction[1]))

(= (shoot $start $direction $output)
   (do-match &self
     "line from starting point and direction "
     (and (isinstance $start tuple) (isinstance $direction tuple))
     (let $new_point (tuple (+ (tuple-get $start 0) (* 42 (tuple-get $direction 0)))
                            (+ (tuple-get $start 1) (* 42 (tuple-get $direction 1))))
       (var $output (connect $start $new_point)))))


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

(= (occurrences $grid $obj $output)
   (do-match &self
     "locations of occurrences of object in grid "
     (var $occs (set))
     (var $normed (normalize $obj))
     (var $h (len $grid))
     (var $w (len (getitem $grid 0)))
     (var $oh (shape $obj 0))
     (var $ow (shape $obj 1))
     (var $h2 (- $h $oh 1))
     (var $w2 (- $w $ow 1))
     (for $i (range $h2)
       (for $j (range $w2)
         (var $occurs True)
         (for $v (shift $normed (tuple $i $j))
           (let $a (getitem $v 1 0))
           (let $b (getitem $v 1 1))
           (if (not (and (<= 0 $a) (< $a $h) (<= 0 $b) (< $b $w) (== (getitem (getitem $grid $a) $b) (getitem $v 0))))
             (var $occurs False)
             (break)))
         (if $occurs
           (add $occs (tuple $i $j)))))
     (var $output (frozenset $occs))))


;; def frontiers(grid: Grid) -> Objects:
;;     """ set of frontiers """
;;     h, w = (len(grid), len(grid[0]))
;;     row_indices = tuple((i for i, r in enumerate(grid) if len(set(r)) == 1))
;;     column_indices = tuple((j for j, c in enumerate(dmirror(grid)) if len(set(c)) == 1))
;;     hfrontiers = frozenset({frozenset({(grid[i][j], (i, j)) for j in range(w)}) for i in row_indices})
;;     vfrontiers = frozenset({frozenset({(grid[i][j], (i, j)) for i in range(h)}) for j in column_indices})
;;     return hfrontiers | vfrontiers

(= (frontiers $grid $output)
   (do-match &self
     "set of frontiers "
     (isinstance $grid tuple)
     (let $h (len $grid))
     (let $w (len (get $grid 0)))
     (let $row_indices (tuple (for $i $r (enumerate $grid)
                                (if (== (len (set $r)) 1)
                                    $i))))
     (let $column_indices (tuple (for $j $c (enumerate (dmirror $grid))
                                   (if (== (len (set $c)) 1)
                                       $j))))
     (let $hfrontiers (frozenset (set (for $i $row_indices
                                        (frozenset (set (for $j (range $w)
                                                         (tuple (get (get $grid $i) $j) (tuple $i $j)))))))))
     (let $vfrontiers (frozenset (set (for $j $column_indices
                                        (frozenset (set (for $i (range $h)
                                                         (tuple (get (get $grid $i) $j) (tuple $i $j)))))))))
     (var $output (union $hfrontiers $vfrontiers))))


;; def compress(grid: Grid) -> Grid:
;;     """ removes frontiers from grid """
;;     ri = tuple((i for i, r in enumerate(grid) if len(set(r)) == 1))
;;     ci = tuple((j for j, c in enumerate(dmirror(grid)) if len(set(c)) == 1))
;;     return tuple((tuple((v for j, v in enumerate(r) if j not in ci)) for i, r in enumerate(grid) if i not in ri))

(= (compress $grid $output)
   (do-match &self
     "removes frontiers from grid "
     (isinstance $grid tuple)
     (let $ri (tuple (for (i r) (enumerate $grid) (if (== (len (set $r)) 1) $i)))
       (let $ci (tuple (for (j c) (enumerate (dmirror $grid)) (if (== (len (set $c)) 1) $j)))
         (let $result (tuple (for (i r) (enumerate $grid) (if (not (in $i $ri))
           (tuple (for (j v) (enumerate $r) (if (not (in $j $ci)) $v))))))
           (var $output $result))))))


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

(= (hperiod $obj $output)
   (do-match &self
     "horizontal periodicity "
     (isinstance $obj int)
     (var $output $obj)))

(= (hperiod $obj $output)
   (do-match &self
     "horizontal periodicity "
     (isinstance $obj tuple)
     (let $normalized (normalize $obj)
       (let $w (width $normalized)
         (let $p 1
           (while (<= $p (- $w 1))
             (let $offsetted (shift $normalized (tuple 0 (- $p)))
               (let $pruned (frozenset (set (map (lambda $c $i $j 
                                                   (if (>= $j 0) 
                                                       (tuple $c (tuple $i $j))))
                                               $offsetted)))
                 (if (issubset $pruned $normalized)
                     (var $output $p)
                     (set! $p (+ $p 1)))))))
         (var $output $w)))))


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

(= (vperiod $obj $output)
   (do-match &self
     "vertical periodicity "
     (isinstance $obj object)
     (let $normalized (normalize $obj)
       (let $h (height $normalized)
         (let $result $h
           (for $p (range 1 $h)
             (let $offsetted (shift $normalized (tuple (- $p) 0))
               (let $pruned (frozenset (set
                 (for $pair $offsetted
                   (let $c (fst $pair)
                     (let $coords (snd $pair)
                       (let $i (fst $coords)
                         (let $j (snd $coords)
                           (if (>= $i 0)
                             (tuple $c (tuple $i $j))))))))))
                 (if (issubset $pruned $normalized)
                   (let $result $p)))))))
           (var $output $result)))))

