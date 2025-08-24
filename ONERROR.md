#### ON ERROR
```basic
ON ERROR PROChandleError

ON ERROR OFF
```
Use `ON ERROR` with a PROCedure to redirect errors in your program to a procedure that handles the error. After the procedure, if the procedure does not `END`, execution will continue on the line immediately following the error.

Any error calling your error handling function will set ERR$ to the error string and ERR to 1, and ERRLINE to the line the error occurred on.

When your error handler is called, it is done so as a one-off to prevent recursion. If you wish for it to be called again for subsequent errors, you must explicitly reinstall it with `ON ERROR PROC`.

`ON ERROR OFF` explicitly removes any error handler which is installed, or is a non-operation if there is no error handler installed.

#### Example

```basic
ON ERROR PROCdead

FOR x = 0 TO 2
    PRINT "This is some code"
    ERROR "brown bread"
    PRINT "Continuing where we left off"
NEXT
END

DEF PROCdead
    PRINT "No brown bread here, but there was on line "; ERRLINE
    ON ERROR PROCdead
ENDPROC
```
