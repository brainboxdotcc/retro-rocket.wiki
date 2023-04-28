# Using the Retro Rocket Operating System

The Retro Rocket operating system is built of a collection of programs running a dialect of BASIC called Retro Rocket BASIC. This dialect is similar to BBC BASIC. At the top level, once the kernel has mounted the boot file system (usually a CD ROM or a SATA hard drive) it will spawn an instance of `/programs/init` which contains the statements needed to get any other file systems mounted, and to start `rocketsh` which accepts user input.

`rocketsh` allows running of arbitrary BASIC programs, and will search initially under the `/programs` directory for programs it can run directly.

## Included Programs
All included programs below are packaged with the operating system and can be found under the `/programs` directory.

[charmap](charmap)
Displays all ASCII characters between 33 and 127.

![image](https://user-images.githubusercontent.com/1556794/232543409-5ba33ff4-7a89-46cd-8328-1c8d297e7a5c.png)

### delete [full pathname]
Removes a file from the filesystem

### dir [full pathname]
Displays the files within a directory in the filesystem

### eval [basic code]
Evaluates some BASIC code

![image](https://user-images.githubusercontent.com/1556794/232543678-e31fe14c-6625-4477-8791-587ee841b0d7.png)

### fstest
A test program to demonstrate file I/O. Opens itself and dumps out the ASCII values of each character as it reads it.

![image](https://user-images.githubusercontent.com/1556794/232543787-0757cee6-5e45-4121-a852-065fc00805f0.png)

### graphicstest
Demonstrates graphics statements by drawing rectangles, triangles and circles on the screen.

![image](https://user-images.githubusercontent.com/1556794/232546522-b739adbd-79fb-4618-84b0-0c8db41cbadf.png)

### host [hostname]
Resolves a hostname

![image](https://user-images.githubusercontent.com/1556794/232543942-04ca0169-f1e6-45a4-8d08-2cc89858246c.png)

### init
The initialisation script ran on bootup, mounts filesystems and launches `rocketsh`

![image](https://user-images.githubusercontent.com/1556794/232544168-b1dab801-832b-42ff-88ec-807e27ca0ee5.png)

### ip
Returns IP address information for any online network interfaces

![image](https://user-images.githubusercontent.com/1556794/232544246-5687d16e-c247-4591-81ed-9b4cebe9a528.png)

### list [full pathname]
Outputs the ASCII contents of a file, mainly useful for BASIC programs.

![image](https://user-images.githubusercontent.com/1556794/232544451-7efb5b5c-0693-4a93-9576-2a9730fd9443.png)

### mkdir [full pathname]
Create a new directory in the filesystem

### proclist
List active processes and their information

![image](https://user-images.githubusercontent.com/1556794/233813683-490422df-594b-4078-8735-9a4b3167e132.png)

### rmdir [full pathname]
Remove a directory from the filesystem

### rocketsh
The interactive shell used to execute commands and run programs. Launched by `init`.

![image](https://user-images.githubusercontent.com/1556794/232544878-7dc6d1a7-358c-400e-9aaa-3346aaa7bbb5.png)

### sine
A graphics demonstration program which displays a gradient filled sine wave on screen

![image](https://user-images.githubusercontent.com/1556794/232545023-9d8ab05d-77bc-4d5e-93e9-4143f6c43bc9.png)

### edit
A WYSIWYG editor, similar to GNU `nano` or MS-DOS `edit`. The editor can edit and save text files onto the file system.

![image](https://user-images.githubusercontent.com/1556794/234732885-d989113b-5a7b-46f3-a50c-eed3e5f87614.png)

### irc
The Satellite IRC client. This is a simple IRC client specifically made for Retro Rocket OS. It is still in development, and command line parameters will follow soon.

![image](https://user-images.githubusercontent.com/1556794/234732819-96e9b26a-0a1a-4ef4-b50f-4e52e828e6d9.png)

### socktest
A socket demonstration program which connects to a remote server and outputs the contents of a HTTP request

![image](https://user-images.githubusercontent.com/1556794/232545129-76e066c7-ea8c-493e-921d-282a42f163e3.png)

### test
A generic test program which demonstrates some trivial functionality of the Retro Rocket BASIC language such as procedures, functions, and loops.

## Creating BASIC programs

Programs in Retro Rocket are simialar in strucuture to a BBC BASIC program. Each line is numbered, and each number must be greater than the line number before it. It is possible to have gaps in the numbering.

The program will execute moving from one line to the next, and each line must have at least one statement, and any parameters required for that statement (see the statements section of this page).

Variables may be declared, of the three types listed below. For each of these variables, they may remain local to the current program or be inherited by other programs ran by the current program.

For an example of programs in the operating system see the [/os/programs](https://github.com/brainboxdotcc/retro-rocket/tree/master/os/programs) directory.

### Automatic line numbering

Line numbering in Retro Rocket BASIC is an all-or-nothing affair. Retro Rocket will examine your program when it loads it, and if the first character is a digit, the program is assumed to be line numbered. The line numbers you specify will be used without any adjustment, this will effectively enable use of `GOTO` and `GOSUB` in your program.

If the first character of your program is not a digit, the program is assumed to not have line numbers, and the interpreter will automatically number the lines for you starting at 10 with increments of 10. It is important to note that in this case, although you could still use `GOTO` and `GOSUB` it would be much more difficult in this scenario as you have to figure out the line numbers using your editor. As `GOTO` and `GOSUB` are discouraged anyway, and there are better alternatives such as `FOR`, `REPEAT`, `PROC` and `FN`, there are very few situations where `GOTO` or `GOSUB` are required in your program.


## Variable Types

Data within a program you wish to work with should be declared and stored as variables. Retro Rocket BASIC supports three types of scalar variable, plus array types:

### Integer
Integer variables are represented by any variable without a suffix, e.g. `A` or `MYVAR`. Integer variables are 64 bit signed values.

### Real
Real variables are represented by a variable with the suffix `#`, e.g. `B#` or `MYVAR#`. Real variables are 64 bit double precision IEEE floating point values.

### String
String variables are represented by a variable with the suffix `$`, e.g. `C$` or `MYVAR$`. String variables are null-terminated C style sequences of 8 bit ASCII characters.

### Array
Arrays of variables are represented by a variable (with a valid suffix or no suffix, as above) and suffixed further by an array *subscript*, e.g. an index into the array, zero based, and surrounded by brackets. For example to access array element 50 from an array of strings you would access it in the form `myarray$(50)`. Arrays must be allocated by the `DIM` statement, and can be dynamically extended using `REDIM`.

As a special case, it is possible to initialise all elements in an array to the same value by not specifying the subscript. For example `arrayname=0` will initialised all array elements to zero and `array$="foo"` will set all elements in a string array to "foo".

## Builtin Variables

* `TRUE` - Always contains the numeric value `1`
* `FALSE` - Always contains the numeric value `0`
* `PID` - Contains the process ID of the current process
* `ARG$` - Contains the command line passed to the current process
* `PROGRAM$` - Contains the fully qualified pathname to the current process
* `PI#` - Contains the constant π, e.g. `3.141592653589793238`

## Statements

### Parameter types
In the documentation below, the following parameter types are used:
* `statement` Another single statement, and its parameters where applicable.
* `integer-expression` A mathematical expression or simple value that evaluates to an integer value, e.g. `7` or `A + 6`.
* `real-expression` A mathematical expression or simple value that evaluates to a real value, e.g. `7.5` or `A# + 2.8 + B`.
* `string-expression` A string expression or simple constant value that evaluates to a string value, e.g. `"hello"` or `"hi " + A$`
* `expression` Any of the three parameter types above, where the value should match whatever is applicable, e.g. string-expression for a string variable, etc.
* `string-variable` A string variable name, e.g. `mystr$`
* `integer-variable` An integer variable name, e.g. `val`
* `real-varaible` A real varaible name, e.g. `radius#`
* `variable-name` Any valid variable name from the types shown above
* `printable` A list of **one or more of all of the above choices**, separated by `,` or `;`, and optionally terminated by a `;`. If the list is not terminated by a `;` symbol, a line feed is added to the end of the output created. When separating values, a `,` causes the values to be separated by tabulation, otherwise there is no spacing between the values.

#### LET
```basic
LET variable-name = expression
```
```basic
variable-name = expression
```
Declares a new variable. This keyword is completely optional, and a variable may be declared or modified with or without it.

#### PRINT
```basic
PRINT printable
```
Outputs text to the screen at the current cursor position.

#### IF
```basic
IF expression THEN statement ELSE statement
```
Executes statements if an expression evaluates to true

#### DIM
```basic
DIM variable-name,integer-expression
```
Declare an array of variables of size defined by the expression. The type of variables stored in the array is determined by the type of variable-name. Arrays are zero-indexed and range checked, so the lowest value you may store in an array is 0 and the highest is integer-expression - 1.

#### REDIM
```basic
REDIM variable-name,integer-expression
```
Extend or reduce the size of an array of variables to the new size defined by the expression. If you shrink the array to a size less than it's current size, any elements between the old maximum and new maximum are permanently lost. The type of variables stored in the array is determined by the type of variable-name. Arrays are zero-indexed and range checked, so the lowest value you may store in an array is 0 and the highest is integer-expression - 1. Calling REDIM with the existing size (e.g. not changing it's capacity) is an non-op.

#### PUSH
```basic
PUSH variable-name,integer-expression
```
Given an array named by variable-name, insert an entry which is an empty string (for string arrays) or zero (for integer and real arrays) at the position indicated by integer-expression and move all other elements down the array to make space. Note that PUSH does not extend the actual array size, the last item will therefore be pushed "off the end of the array" and lost. To actually resize the array (if you want to) call `REDIM` first.


#### POP
```basic
POP variable-name,integer-expression
```
Given an array named by variable-name, remove the entry at the position indicated by integer-expression and move all other elements up the array to fill the space. The final element in the array is then filled with an empty string (for string arrays) or zero (for integer and real arrays) Note that POP does not reduce the actual array size. To actually resize the array (if you want to) call `REDIM` first.

#### CHAIN
```basic
CHAIN string-expression
```
Starts a new program, pausing the current program until the new program has finished. Any variables marked as `GLOBAL` will be passed to the child program. Once the new program has finished, the current program will continue from the line below the `CHAIN` statement.

#### BACKGROUND
```basic
BACKGROUND integer-expression
```
Sets the current text background colour to the matching integer-expression. The background colours are VGA colours, set via ANSI escape codes.

![image](https://user-images.githubusercontent.com/1556794/234695104-af3fd095-a0fe-4a69-85e9-9db698466caa.png)

#### FOR
```basic
FOR numeric-variable = numeric-expression TO numeric-expression
NEXT 

FOR numeric-variable = numeric-expression TO numeric-expression STEP numeric-expression
NEXT
```
Loop until the variable reaches the end condition. If the `STEP` expression evaluates to a negative value, then the variable will decrement to the lower value.

#### NEXT
```basic
FOR numeric-variable = numeric-expression TO numeric-expression
NEXT 

FOR numeric-variable = numeric-expression TO numeric-expression STEP numeric-expression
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

#### COLOR
```basic
COLOUR 14
```
Change the foreground colour to a VGA colour code. The default colour of the terminal is 7, e.g. white.

![image](https://user-images.githubusercontent.com/1556794/234695075-9097ef8c-6d94-4736-ab62-bfdbc7696f0c.png)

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
```basic
DEF FN name(variable-name,...)
DEF PROC name(variable-name,...)
```
Define a new function or procedure. The parameter list is optional. A function is ended by starting a line with an `=` symbol, to indicate the return value, whereas a procedure returns no value, and its end is indicated by the `RETURN` statement.

#### PROC
```basic
PROCname(varaible-name,...)
```
Call a procedure. The variables passed must match the type and number specified where the procedure was defined. When complete, the procedure will return to the statement after where it was called.

#### FN
```basic
FNname(varaible-name,...) (as part of an expression)
```
Call a function. The variables passed, and the return type must match the type and number specified where the procedure was defined. To define a function that returns a real number, the name must end with `#`, and to return a string, the function name must end with `$`. When complete, the function will return the value into the expression where it was called.

#### END
```basic
END
```
End execution of the current program, returning control to whichever program started it.

#### REM
```basic
REM any-text
```
Add a remark (comment) to a program. The entire line after the `REM` statement is ignored.

#### GLOBAL
```basic
GLOBAL variable-name = expression
```
Declare or modify a variable, but mark it as `GLOBAL`, meaning its value is copied (not referenced) to any programs this program creates. This is used to pass command line parameters to your program by `rocketsh`.

#### LOCAL
```basic
LOCAL variable-name = expression
```
Declare or modify a variable, but mark it as `LOCAL`, meaning its value is accesible only within the scope of the current `PROC`, `FN` or `GOSUB` context. Once the current procedure, function or subroutine is returned from, any variables marked `LOCAL` are lost.

**NOTE: Any variables which are set via the parameters to a function or procedure are automatically `LOCAL`. You can read them just as any other variable, within the current scope, but must use `LOCAL` to change their value. If you set their value without `LOCAL` you will simply create a copy of the local variable in the global scope instead. Most of the time, this is not what you intended to do.**

#### SOCKREAD
```basic
SOCKREAD integer-variable, variable
```
Read data from an open TCP socket represented by the integer variable, into the second variable which may be a string, integer or real value. The scemantics of this statement operate identically to `INPUT`, as in this call blocks your program until enough data is read from the socket to satisfy a valid value.

#### SOCKWRITE
```basic
SOCKWRITE integer-variable, printable
```
Write data to an open TCP socket represented by the integer variable, from the printable content specified by printable. The scemantics are identical to the PRINT function.

#### CONNECT
```basic
CONNECT integer-variable, string-expression, integer-expression
```
Connect to a TCP socket. The first parameter is an integer variable (if it does not exist, it will be created) to receive a handle to the connection for use with `SOCKREAD`, `SOCKWRITE` and `SOCKCLOSE`.  The second parameter is a string representation of the IP address, to resolve a hostname to an IP address string use the `DNS$` function. The final parameter is the port number to connect to.

On failure to connect, the integer variable will be less than zero.

#### SOCKCLOSE
``basic
SOCKCLOSE integer-variable
```
Close a TCP socket. The parameter should be an integer variable containing the handle allocated by the `CONNECT` statement.

#### CLS
```basic
CLS
```
Clear the screen and home the cursor to the top left of the screen.

#### GCOL
```basic
GCOL integer-expression
```
Change the current graphics colour. The graphics colour is represented as a 32 bit value where each 8 bit segment refers to one of alpha, red, green or blue in that order. You can use the `RGB()` function to define these values in a user friendly way from three integer values.

#### LINE
```basic
LINE integer-expression, integer-expression, integer-expression, integer-expression
```
Draw a line from the first two X,Y coordinates to the last two X,Y coordinates using the current graphics colour (`GCOL`).

#### TRIANGLE
```basic
TRIANGLE integer-expression, integer-expression, integer-expression, integer-expression, integer-expression, integer-expression
```
Draw a filled triangle between the three sets of X,Y coordinates using the current graphics colour (`GCOL`).

#### RECTANGLE
```basic
RECTANGLE integer-expression, integer-expression, integer-expression, integer-expression
```
Draw a filled horizonally aligned rectangle between the two sets of X,Y coordinates using the current graphics colour (`GCOL`).

#### CIRCLE
```basic
CIRCLE integer-expression, integer-expression, integer-expression
```
Draw a filled circle with its centre at the X,Y coordinates of the first two paramters with radius of the final parameter using the current graphics colour (`GCOL`).

#### POINT
```basic
POINT integer-expression, integer-expression
```
Draw a single pixel point at thee X,Y coordinates of the two paramters using the current graphics colour (`GCOL`).

#### CURSOR
```basic
CURSOR integer-expression,integer-expression
```
Move the text cursor to the coordinates provided by the given integer values.

#### REPEAT
```basic
REPEAT
...
UNTIL expression
```
Repeats a block of code until the expression evaluates to true. The `REPEAT` must match up with an `UNTIL`.

#### UNTIL
```basic
REPEAT
...
UNTIL expression
```
Repeats a block of code until the expression evaluates to true. The `UNTIL` must match up with a `REPEAT`.

#### WRITE
```basic
WRITE integer-variable, printable
```
Write data to an open file represented by the integer variable, from the printable content specified by printable. The scemantics are identical to the PRINT function.

## Builtin Functions

### Integer Functions

#### ABS
```basic
ABS(numeric-expression)
```
Return the absolute value of a numeric expression, e.g. negative values are made positive.

#### LEN
```basic
LEN(string-expression)
```
Returns the length in ASCII characters of a string expression 

#### OPENIN
```BASIC
OPENIN(string-expression)
```
Opens a file for input (reading), returning an integer file handle used for `READ` and `CLOSE`.

#### OPENOUT
```BASIC
OPENOUT(string-expression)
```
Opens a file for output (writing), returning an integer file handle used for `WRITE` and `CLOSE`.

#### OPENUP
```BASIC
OPENUP(string-expression)
```
Opens a file for input and output (reading and writing), returning an integer file handle used for `READ`, `WRITE` and `CLOSE`.

#### EOF
```basic
EOF(integer-variable)
```
Returns true if the end of the file has been reached, false if otherwise.

#### READ
```basic
READ(integer-variable)
```
Returns a single byte value read from a file.

#### SOCKSTATUS
```basic
SOCKSTATUS(numeric-expression)
```
Returns `TRUE` if the socket which is represented by the numeric-expression is connected or `FALSE` if it is not. Note that a socket which is still connecting may return `FALSE`.

#### INSTR
```basic
INSTR(string-expression, string-expression)
```
Returns `TRUE` if the first expression is contained in the second expression.

#### ASC
```basic
ASC(string-expression)
```
Returns the ASCII value of the first character of the string expression.

#### GETNAMECOUNT
```basic
GETNAMECOUNT(string-expression)
```
Returns the number of files in the directory represented by the string expression.

#### GETSIZE
```basic
GETSIZE(string-expression, integer-expression)
```
Returns the size of a file in a directory. The string expression is a directory path, and the integer expression is an index between 0 and `GETNAMECOUNT() - 1` for the same directory.

#### GETPROCCOUNT
```basic
GETPROCCOUNT
```
Returns the number of running processes.

#### GETPROCID
```basic
GETPROCID(integer-expression)
```
Returns the process ID for a running process, the integer expression is an index between 0 and `GETPROCCOUNT - 1`

#### GETPROCPARENT
```basic
GETPROCPARENT(integer-expression)
```
Returns the parent process ID for a running process, the integer expression is an index between 0 and `GETPROCCOUNT - 1`

#### GETPROCCPUID
```basic
GETPROCCPUID(integer-expression)
```
Returns the process CPU ID for a running process, the integer expression is an index between 0 and `GETPROCCOUNT - 1`

#### RGB
```basic
RGB(integer-expression, integer-expression, integer-expression)
```
Returns an RGB value from three integer values between 0 and 255.

#### TERMWIDTH
```basic
TERMWIDTH
```
Returns the width of the current terminal in characters

#### TERMHEIGHT
```basic
TERMHEIGHT
```
Returns the height of the current terminal in characters

#### CURRENTX
```basic
CURRENTX
```
Returns the current X text cursor position on the terminal in character cells

#### CURRENTY
```basic
CURRENTY
```
Returns the current Y text cursor position on the terminal in character cells

#### MEMORY
```basic
MEMORY
```
Returns the total memory, used and free, for all BASIC programs and the operating system in bytes

![image](https://user-images.githubusercontent.com/1556794/233864760-cc8f157a-af38-474d-bdb6-d0b97b818860.png)

#### MEMUSED
```basic
MEMUSED
```
Returns the total memory used by all BASIC programs and the operating system in bytes

![image](https://user-images.githubusercontent.com/1556794/233864721-82be9012-b6f4-4026-bfeb-c0afa7d97263.png)

#### MEMFREE
```
MEMFREE
```
Returns the total free memory for all BASIC programs and the operating system in bytes

### Real Functions

#### SIN
```basic
SIN(real-expression)
```
Returns the sine of the provided expression

#### COS
```basic
COS(real-expression)
```
Returns the cosine of the provided expression

#### TAN
```basic
TAN(real-expression)
```
Returns the tangent of the provided expression

#### POW
```basic
POW(real-expression, real-expression)
```
Raises the first expression to the power of the second expression and returns the result

### String Functions

#### UPPER$
```basic
UPPER$(string-expression)
```
Convert a string expression to upper case, using ASCII case folding rules.

#### LOWER$
```basic
LOWER$(string-expression)
```
Convert a string expression to lower case, using ASCII case folding rules.

#### INKEY$
```basic
INKEY$
```
Returns the key which has been pressed, or if no key has been pressed, an empty string. Note that this function will use the keyboard buffer, so if multiple keys have been pressed between this call and the last call to `INKEY$` (or an `INPUT` statement) it will require multiple calls to the function to receive all of the keypresses.

The following keys on the keyboard are designated as 'extended keys' and will return the following character codes from `INKEY$`:

<table>
<tr><th>Key</th><th>INKEY$ value</th></tr>
<tr><td>PAGEUP</td><td>245</td></tr>
<tr><td>PAGEDOWN</td><td>246</td></tr>
<tr><td>DEL</td><td>47</td></tr>
<tr><td>INS</td><td>48</td></tr>
<tr><td>END</td><td>49</td></tr>
<tr><td>UP</td><td>250</td></tr>
<tr><td>DOWN</td><td>251</td></tr>
<tr><td>LEFT</td><td>252</td></tr>
<tr><td>RIGHT</td><td>253</td></tr>
<tr><td>HOME</td><td>254</td></tr>
</table>

#### INSOCKET$
```basic
INSOCKET$(integer-expression)
```
Returns the a character from the socket whos file descriptor is equal to the integer-expression. If there is no data to read, then the function returns an empty string, and if the socket has closed, the function throws an error describing the socket error which occurred.

#### NETINFO$
```basic
NETINFO$(string-expression)
```
Returns network confdiguration settings. The string-expression should be one of:
* `ip` - Returns the current IP address
* `gw` - Returns the gateway address
* `mask` - Returns the network mask
* `dns` - Returns the DNS server address

![image](https://user-images.githubusercontent.com/1556794/233865101-f9c39694-5a63-4163-921b-c2b5a23cb4ce.png)

#### DNS$
```basic
DNS$(string-expression)
```
Resolves a hostname, returning the resolved version as an IP string.

#### LEFT$
```basic
LEFT$(string-expression, integer-expression)
```
Returns the leftmost integer-expression characters of string-expression.

#### MID$
```basic
MID$(string-expression, integer-expression, integer-expression)
```
Returns a substring of string-expression, starting at the first integer parameter offset and extending for a length of the second parameter.

#### CHR$
```basic
CHR$(integer-expression)
```
Returns the ASCII character represented by the integer expression

#### READ$
```basic
READ$(integer-expression)
```
Read a full line from a file until the next carriage return or end of file, using the file handle specified by the integer-expression.

#### GETNAME$
```basic
GETNAME$(string-expression, integer-expression)
```
Returns the file name for an entry in a directory, the integer expression is an index between 0 and `GETNAMECOUNT - 1`

#### GETPROCNAME$
```basic
GETPROCNAME$(integer-expression)
```
Returns the process name for a running process, the integer expression is an index between 0 and `GETPROCCOUNT - 1`

#### RAMDISK$
```basic
RAMDISK$(string-expression)
```
Create a ramdisk device with the content of a separate block device who's name is in the string-expression. Returns the name of the new block device.

#### RAMDISK
```basic
RAMDISK(integer-expression, integer-expression)
```
Create a ramdisk device of X blocks each block being Y bytes, where X and Y are the two integer-expression values. Note that the block device will be unformatted, and cannot be immediately mounted to a mountpoint. Returns the name of the new block device.
