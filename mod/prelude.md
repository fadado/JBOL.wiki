```
assert($predicate; $location; $message) :: (boolean;object;string) -> α
assert($predicate; $message) :: (boolean;string) -> α
every(generator) :: (<boolean> -> boolean)
failure(generator) :: (<α>) -> boolean
iterate(filter) :: α|(α|->α) -> <α>
keep_if(predicate; item) :: (boolean;α) -> α
keep_if(predicate) :: α|(boolean) -> α
loop(filter) :: α|(α|->α) -> <α>
once(generator) :: (<α>) -> α
some(generator) :: (<boolean> -> boolean)
success(generator) :: (<α>) -> boolean
tabulate(filter) :: (number|->α) -> <α>
tabulate($start; filter) :: (number;number|->α) -> <α>
unfold(filter; $seed) :: (α|->[β,α];α) -> <β>
unfold(filter) :: α|(α|->[β,α]) -> <β>
unless(predicate; action) :: α|(boolean;β) -> αβ
when(predicate; action) :: α|(boolean;β) -> αβ
```
