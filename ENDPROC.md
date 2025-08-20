#### ENDPROC
```basic
ENDPROC
```

The `ENDPROC` statement is used to return from a procedure defined with `DEF PROCname`.  

Execution continues at the line following the call to the procedure.

Example:
```basic
DEF PROCgreet
    PRINT "Hello from a procedure!"
ENDPROC

PROCgreet
```
