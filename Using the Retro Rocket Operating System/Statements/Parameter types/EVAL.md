#### EVAL
```basic
EVAL string-expression
```

Executes a **single complete line of BASIC** taken from `string-expression` in the **current program’s context**.

- The string must form **one valid statement line** (e.g. `PRINT "Hi"`, `A = 10`, `PROCdemo`, `IF X>0 THEN PRINT "OK" ELSE PRINT "NO"`).
- On **error**, `ERR$` is set to the error message and `ERR` is set to `1`. Control returns to the statement after `EVAL`.
- **Recursive EVALs are not permitted** (code running under `EVAL` cannot call `EVAL` again).

> [!NOTE]
> `EVAL` runs in your current scope: it can **read and write variables**, and it can **call** `PROC...` procedures and `FN...` functions.
> Multi-line definitions (e.g. `DEF PROC...` / `DEF FN...`) cannot be created via `EVAL`.

---

##### Examples

**Print from a generated line**
```basic
EVAL "PRINT ""Hello from EVAL!"""
```

**Set a variable dynamically**
```basic
NAME$ = "COUNT"
EVAL NAME$ + " = 42"
PRINT COUNT           ' prints 42
```

**Call a procedure**
```basic
DEF PROCgreet
    PRINT "Greetings"
ENDPROC

EVAL "PROCgreet"
```

**Error handling (ERR/ERR$ set, program continues)**
```basic
ERR = 0 : ERR$ = ""
EVAL "A = 1/0"        ' division by zero inside EVAL

IF ERR <> 0 THEN
    PRINT "EVAL failed: "; ERR$
ENDIF
```

---

##### Notes
- Provide **exactly one** statement; statement separators (`:`) are not supported.
- Use `EVAL` for small, dynamic actions. For larger logic, write normal procedures/functions and call them.
- Errors raised inside `EVAL` **do not terminate** the program; `ERR`/`ERR$` are set instead.

**See also:** [`DEF`](https://github.com/brainboxdotcc/retro-rocket/wiki/DEF), [`PROC`](https://github.com/brainboxdotcc/retro-rocket/wiki/PROC), [`FN`](https://github.com/brainboxdotcc/retro-rocket/wiki/FN), [`ERR`/`ERR$`](https://github.com/brainboxdotcc/retro-rocket/wiki/Builtin-Variables)
