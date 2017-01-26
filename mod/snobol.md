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
DIFFER($s) :: (string;string) -> CURSOR
DIFFER($s; $t) :: (string;string) -> CURSOR
DUPL($s; $n) :: (string;number) -> string
EQ($m; $n) :: (number;number) -> CURSOR
FAIL :: CURSOR| -> CURSOR
FENCE :: CURSOR| -> CURSOR
FIND($s) ::CURSOR|(pattern) -> <CURSOR>
GE($m; $n) :: (number;number) -> CURSOR
G(pattern) :: CURSOR|(CURSOR|->CURSOR) -> CURSOR
GT($m; $n) :: (number;number) -> CURSOR
IDENT($s) :: (string;string) -> CURSOR
IDENT($s; $t) :: (string;string) -> CURSOR
INTEGER($a) :: (α) -> CURSOR
LE($m; $n) :: (number;number) -> CURSOR
LEN($n) :: CURSOR|(number) -> CURSOR
LEQ($s; $t) :: (string;string) -> CURSOR
LGE($s; $t) :: (string;string) -> CURSOR
LGT($s; $t) :: (string;string) -> CURSOR
LLE($s; $t) :: (string;string) -> CURSOR
L($literal) :: CURSOR|(string) -> CURSOR
LLT($s; $t) :: (string;string) -> CURSOR
LNE($s; $t) :: (string;string) -> CURSOR
LPAD($s; $n) :: (string;number) -> string
LPAD($s; $n; $t) :: (string;number;string) -> string
LT($m; $n) :: (number;number) -> CURSOR
M :: CURSOR| -> string
MOVE($n) :: CURSOR|(number) -> CURSOR
N :: CURSOR| -> string
NE($m; $n) :: (number;number) -> CURSOR
NO(pattern) ::CURSOR|(CURSOR|->CURSOR) -> CURSOR
NOTANY($s) :: CURSOR|(string) -> CURSOR
NULL :: CURSOR -> CURSOR
ORD($s) :: (string) -> number
P :: CURSOR| -> string
POS($n) :: CURSOR|(number) -> CURSOR
REM :: CURSOR| -> CURSOR
REMOVE($s) :: (string) -> string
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
YES(pattern) ::CURSOR|(CURSOR|->CURSOR) -> CURSOR
```
