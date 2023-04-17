# Welcome to the retro-rocket wiki!

## Variable Types

### Integer
Integer variables are represented by any variable without a suffix, e.g. `A` or `MYVAR`. Integer variables are 64 bit signed values.

### Real
Real variables are represented by a variable with the suffix `#`, e.g. `B#` or `MYVAR#`. Real variables are 64 bit double precision IEEE floating point values.

### String
String variables are represented by a variable with the suffix `$`, e.g. `C$` or `MYVAR$`. String variables are null-terminated C style sequences of 8 bit ASCII characters.

## Builtin Variables

* `TRUE`
* `FALSE`
* `PID`
* `ARG$`
* `PROGRAM$`
* `PI#`

## Statements

#### LET
#### PRINT
#### IF
#### CHAIN
#### FOR
#### NEXT
#### GOTO
#### GOSUB
#### RETURN
#### CALL
#### INPUT
#### COLOUR/COLOR
#### EVAL
#### CLOSE
#### DEF
#### PROC
#### FN
#### END
#### REM
#### GLOBAL
#### SOCKREAD
#### SOCKWRITE
#### CONNECT
#### SOCKCLOSE
#### CLS
#### GCOL
#### LINE
#### TRIANGLE
#### RECTANGLE
#### CIRCLE
#### POINT
#### GOTOXY
#### WRITE

## Builtin Functions

### Integer Functions

#### ABS
#### LEN
#### OPENIN
#### OPENOUT
#### OPENUP
#### EOF
#### READ
#### INSTR
#### ASC
#### GETNAMECOUNT
#### GETSIZE
#### GETPROCCOUNT
#### GETPROCID
#### RGB
#### TERMWIDTH
#### TERMHEIGHT

### Real Functions

#### SIN
#### COS
#### TAN
#### POW

### String Functions

#### NETINFO$
#### DNS$
#### LEFT$
#### MID$
#### CHR$
#### READ$
#### GETNAME$
#### GETPROCNAME$
