SPACE -> _""_

CARRIAGE_RETURN -> _\n_

EQUALLY -> _=_

COMMA -> _,_

DOT -> _._

SEMICOLON -> _;_

COLON -> _:_

TAB -> _" "_

TYPE -> _void_ **|** _int_ **|** _bool_ **|** _float_ **|** _double_

MODIFIER -> _short_ **|** _long_ **|** _unsigned_

FUNCNAME -> _main_ **|** _subtraction_ **|** _addition_ **|** _multiply_ **|** _div_ **|** _mod_

ARITHMETIC_OPERATIONS -> _+_ **|** _-_ **|** _/_ **|** _%_

LOGICAL_OPERATIONS -> _!_ **|** _&&_ **|** _||_

RELATIONAL_OPERATIONS -> _<_ **|** _>_ **|** _<=_ **|** _>=_ **|** _==_ **|** _!=_

SPECIAL_OPERATIONS -> _++_ **|** _--_

IDENTIFIER -> _a_ **|** _b_ **|** _c_

LIBRARY -> _stdio.h_

INCLUDE -> _#include <_ **|** _>_

BRACKETS -> _(_ **|** _)_ **|** _{_ **|** _}_ **|** _[_ **|** _]_

Include -> INCLUDE LIBRARY INCLUDE CARRIAGE_RETURN ( _/eps_ **|** Include )

![](https://pp.userapi.com/c846419/v846419472/108986/LxUcbr_hcR0.jpg)

Arguments -> TYPE IDENTIFIER ( _/eps_ **|** COMMA Arguments )

![](https://pp.userapi.com/c846419/v846419472/108977/rqPMI-ukn0s.jpg)

ArithmeticExpression -> IDENTIFIER EQUALLY IDENTIFIER ( _/eps_ **|** ARITHMETIC_OPERATIONS IDENTIFIER ) SEMICOLON CARRIAGE_RETURN

![](https://pp.userapi.com/c846419/v846419472/10897f/zm3K2uOym5c.jpg)

Code -> ArithmeticExpression ( _/eps_ **|** Code )

![](https://pp.userapi.com/c846419/v846419472/108970/0jYiDE_cgNU.jpg)

Function -> TYPE FUNCNAME BRACKETS Arguments BRACKETS BRACKETS CARRIAGE_RETURN Code CARRIAGE_RETURN BRACKETS

![](https://pp.userapi.com/c846419/v846419472/108969/cY7fXgEui_g.jpg)
