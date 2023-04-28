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
