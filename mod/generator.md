```
all :: [boolean]| -> boolean
all(generator; predicate) :: (<α>;α->boolean) -> boolean
all(predicate) :: [α]|(α->boolean) -> boolean
any :: [boolean]| -> boolean
any(generator; predicate) :: (<α>;α->boolean) -> boolean
any(predicate) :: [α]|(α->boolean) -> boolean
count(generator) :: (<α>) -> number
drop($n; generator) :: (number;<α>) -> <α>
enum(generator) :: (<α>) -> <[number,α]>
first(generator) :: (<α>) ->α
isempty(generator) :: (<α>) -> boolean
last(generator) :: (<α>) ->α
nonempty(generator) :: (<α>) -> boolean
nth($n; generator) :: (number;<α>-> α
parallel(g1; g2; g3) :: (<α>,<β>...) -> <[α,β...]>
parallel(g1; g2) :: (<α>,<β>) -> <[α,β]>
repeat(generator) :: (<α>) -> <α>, (α) -> <α>
rest(generator) :: (<α>) -> <α>
slice($i; $j; generator) :: (number;number;<α>) -> <α>
take($n; generator) :: (number;<α>) -> <α>
takeWhile(predicate; generator) :: (α->boolean;<α>) -> <α>
zip(g1; g2; g3; g4; g5; g6; g7) :: (<α>,<β>...) -> <[α,β...]>
zip(g1; g2; g3; g4; g5; g6) :: (<α>,<β>...) -> <[α,β...]>
zip(g1; g2; g3; g4; g5) :: (<α>,<β>...) -> <[α,β...]>
zip(g1; g2; g3; g4) :: (<α>,<β>...) -> <[α,β...]>
zip(g1; g2; g3) :: (<α>,<β>...) -> <[α,β...]>
zip(g; h) :: (<α>;<β>) -> <[α,β]>
zip :: [[α],[β]...]| -> <[α,β...]>
```
