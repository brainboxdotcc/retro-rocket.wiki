#### SOCKCLOSE
```basic
SOCKCLOSE integer-variable
```

Closes a TCP socket.

- The parameter must be an **integer variable** that contains a **socket handle** previously returned by [`CONNECT`](https://github.com/brainboxdotcc/retro-rocket/wiki/CONNECT).  
- Do not pass a literal or expression.

> [!IMPORTANT]
> Closing an **invalid** handle will raise a runtime error (catch with [`ON ERROR`](https://github.com/brainboxdotcc/retro-rocket/wiki/ONERROR) if needed).

---

### Examples

**Connect, use, and close**
```basic
CONNECT S, "93.184.216.34", 80      REM example.com
SOCKWRITE S, "GET / HTTP/1.0" + CHR$(13) + CHR$(10) + CHR$(13) + CHR$(10)
REM read a little, then close
SOCKREAD S, LINE$
PRINT LINE$
SOCKCLOSE S
```

**Defensive close**
```basic
IF S >= 0 THEN
    SOCKCLOSE S
ENDIF
```

**With error handling**
```basic
ON ERROR PROCnet_err

CONNECT S, "192.0.2.1", 1234
IF S >= 0 THEN
    REM ... do socket I/O ...
    SOCKCLOSE S
ENDIF
END

DEF PROCnet_err
    PRINT "Network error: "; ERR$
    REM reinstall for subsequent errors
    ON ERROR PROCnet_err
ENDPROC
```

---

### Notes

- After closing, the handle is no longer valid for `SOCKREAD` or `SOCKWRITE`.  
- If `CONNECT` failed and set your variable **negative**, do not call `SOCKCLOSE` on it.  
- It is good practice to adopt a sentinel value in your program (for example set your variable to `-1` after closing) to avoid accidental reuse.

**See also:**  
[`CONNECT`](https://github.com/brainboxdotcc/retro-rocket/wiki/CONNECT) ·
[`SOCKREAD`](https://github.com/brainboxdotcc/retro-rocket/wiki/SOCKREAD) ·
[`SOCKWRITE`](https://github.com/brainboxdotcc/retro-rocket/wiki/SOCKWRITE)
