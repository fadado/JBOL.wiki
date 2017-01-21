```
ABORT :: CURSOR| -> CURSOR
ANY($s) :: CURSOR|(string) -> CURSOR
ARB :: CURSOR| -> <CURSOR>
ARBNO(pattern) :: CURSOR|(CURSOR|->CURSOR) -> <CURSOR>
A :: string| -> CURSOR
A($subject) :: (string) -> CURSOR
AT :: CURSOR| -> number
BAL :: CURSOR| -> <CURSOR>
BREAK($s) :: CURSOR|(string) -> CURSOR
BREAKX($s) :: CURSOR|(string) -> <CURSOR>
CHAR($n) :: (number) -> string
DIFFER($s) :: (string;string) -> boolean
DIFFER($s; $t) :: (string;string) -> boolean
DUPL($s; $n) :: (string;number) -> string
EQ($m; $n) :: (number;number) -> boolean
FAIL :: CURSOR| -> CURSOR
FENCE :: CURSOR| -> CURSOR
GE($m; $n) :: (number;number) -> boolean
G(pattern) :: CURSOR|(CURSOR|->CURSOR) -> CURSOR
GT($m; $n) :: (number;number) -> boolean
IDENT($s) :: (string;string) -> boolean
IDENT($s; $t) :: (string;string) -> boolean
IF(pattern) ::CURSOR|(CURSOR|->CURSOR) -> CURSOR
INTEGER($a) :: (α) -> boolean
LE($m; $n) :: (number;number) -> boolean
LEN($n) :: CURSOR|(number) -> CURSOR
LEQ($s; $t) :: (string;string) -> boolean
LGE($s; $t) :: (string;string) -> boolean
LGT($s; $t) :: (string;string) -> boolean
LLE($s; $t) :: (string;string) -> boolean
L($literal) :: CURSOR|(string) -> CURSOR
LLT($s; $t) :: (string;string) -> boolean
LNE($s; $t) :: (string;string) -> boolean
LPAD($s; $n) :: (string;number) -> string
LPAD($s; $n; $t) :: (string;number;string) -> string
LT($m; $n) :: (number;number) -> boolean
M :: CURSOR| -> string
N :: CURSOR| -> string
NE($m; $n) :: (number;number) -> boolean
NOTANY($s) :: CURSOR|(string) -> CURSOR
NOT(pattern) ::CURSOR|(CURSOR|->CURSOR) -> CURSOR
NULL :: CURSOR -> CURSOR
ORD($s) :: (string) -> number
P :: CURSOR| -> string
POS($n) :: CURSOR|(number) -> CURSOR
REM :: CURSOR| -> CURSOR
REPLACE($s; $t; $u) :: (string;string;string) -> string
REVERSE($s) :: (string) -> string
RPAD($s; $n) :: (string;number) -> string
RPAD($s; $n; $t) :: (string;number;string) -> string
RPOS($n) :: CURSOR|(number) -> CURSOR
RTAB($n) :: CURSOR|(number) -> CURSOR
S :: CURSOR| -> string
SIZE($s) :: (string) -> number
SPAN($s) :: CURSOR|(string) -> CURSOR
SUBSTR($s; $n; $m) :: (string;number;number) -> string
SUBSTR($s; $n) :: (string;number) -> string
SUCCEED ::CURSOR| -> <CURSOR>
TAB($n) :: CURSOR|(number) -> CURSOR
TRIM($s) :: (string) -> string
U :: string| -> <CURSOR>
U($subject) :: (string) -> <CURSOR>
```
