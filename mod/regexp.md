```
gsub($regex; template; $flags) :: string|(string;string;string) -> string
gsub($regex; template) :: string|(string;string) -> string
match($regex; $flags) :: string|(string;string) -> <MATCH>
match($regex) :: string|(string) -> <MATCH>
split($regex; $a) :: string|(string;α) -> <string>
split($regex; $flags; $limit) :: string|(string;string;number) -> <string>
split($regex) :: string|(string) -> <string>
split :: string| -> <string>
sub($regex; template; $flags) :: string|(string;string;string) -> string
sub($regex; template) :: string|(string;string) -> string
test($regex; $flags) :: string|(string;string) -> boolean
test($regex) :: string|(string) -> boolean
tolist :: MATCH -> [string]
tomap :: MATCH -> object
tostr :: MATCH -> string
```
