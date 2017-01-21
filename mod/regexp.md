```
gsub($regex; template; $flags) :: string|(string;string;string) -> string
gsub($regex; template) :: string|(string;string) -> string
like($regex; $flags) :: string|(string;string) -> boolean
like($regex) :: string|(string) -> boolean
search($regex; $flags) :: string|(string;string) -> <MATCH>
search($regex) :: string|(string) -> <MATCH>
split($regex; $a) :: string|(string;α) -> <string>
split($regex; $flags; $limit) :: string|(string;string;number) -> <string>
split($regex) :: string|(string) -> <string>
split :: string| -> <string>
sub($regex; template; $flags) :: string|(string;string;string) -> string
sub($regex; template) :: string|(string;string) -> string
tolist :: MATCH -> [string]
tomap :: MATCH -> object
tostr :: MATCH -> string
```
