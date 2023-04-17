# Welcome to the retro-rocket wiki!

## Variable Types

### Integer
Integer variables are represented by any variable without a suffix, e.g. `A` or `MYVAR`. Integer variables are 64 bit signed values.

### Real
Real variables are represented by a variable with the suffix `#`, e.g. `B#` or `MYVAR#`. Real variables are 64 bit double precision IEEE floating point values.

### String
String variables are represented by a variable with the suffix `$`, e.g. `C$` or `MYVAR$`. String variables are null-terminated C style sequences of 8 bit ASCII characters.

## Builtin Variables

* `TRUE` - Always contains the numeric value `1`
* `FALSE` - Always contains the numeric value `0`
* `PID` - Contains the process ID of the current process
* `ARG$` - Contains the command line passed to the current process
* `PROGRAM$` - Contains the fully qualified pathname to the current process
* `PI#` - Contains the constant π, e.g. `3.141592653589793238`

## Statements

#### LET
```basic
LET varname = value
```
Declares a new variable. This keyword is completely optional.

#### PRINT
```basic
PRINT expression
```
Outputs text to the screen at the current cursor position.

#### IF
```basic
IF expression THEN statement ELSE statement
```
Executes statements if an expression evaluates to true

#### CHAIN
```basic
CHAIN string-expression
```
Starts a new program, pausing the current program until the new program has finished. Any variables marked as `GLOBAL` will be passed to the child program. Once the new program has finished, the current program will continue from the line below the `CHAIN` statement.

#### FOR
```basic
FOR numeric-variable = numeric-expression TO numeric-expression
NEXT
```
Loop until the variable reaches the end condition.

#### NEXT
```basic
FOR numeric-variable = numeric-expression TO numeric-expression
NEXT
```
Loop until the variable reaches the end condition.

#### GOTO
```basic
GOTO numeric-constant
```
Jump to the specified line number. Only constant numeric values are supported for `GOTO`.

#### GOSUB
```basic
GOSUB numeric-constant
```
Jump to the specified line number, returning to the statement below the `GOSUB` when `RETURN` is encountered. Only constant numeric values are supported for `GOSUB`.

#### RETURN
```basic
RETURN
```
Whilst in a `PROC` or `GOSUB`, this will return back to where the procedure or subroutine was called. Outside of this context, executing a `RETURN` is an error condition.

#### CALL
```basic
CALL numeric-address
```
Not currently implemented. Will call a native routine at the given memory address.

#### INPUT
```basic
INPUT variable
```
Pause the program waiting for user input, which will be echoed to the terminal. The input will then be placed in a variable. String, integer and real variables are accepted. Invalid input (e.g. text when expecting a number) will cause the input value to be zero.

#### COLOUR/COLOR
```basic
COLOR 14
```
Change the foreground colour to a VGA colour code. The default colour of the terminal is 7, e.g. white.

#### EVAL
```basic
EVAL string-expression
```
Evaluate a BASIC expression in the context of the current program. On error, `ERROR$` is set to the last error message, `ERROR` is set to `1` and the error is displayed in red on the terminal.

#### CLOSE
```basic
CLOSE numeric-variable
```
Close a currently open file handle and flush any pending writes.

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
#### RAMDISK$
#### RAMDISK
