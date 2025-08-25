#### YIELD
```basic
YIELD
```

Hints to the scheduler that your program is willing to **yield the CPU** so other processes can run.  
`YIELD` returns immediately; it does **not** sleep or wait.

> [!NOTE]
> In normal code you **should not need** to call `YIELD`.  
> Blocking operations such as `INPUT`, `SOCKREAD`, file I/O, and similar already give up the CPU while they wait.

---

### Behaviour

- **Non-blocking**: control returns to your program straight away.
- **No timing guarantee**: it does not pause for a specific duration or advance timers.
- **No side effects**: it does not flush output, present graphics, or change any program state.

> [!TIP]
> If you actually want a pause, use [`SLEEP`](https://github.com/brainboxdotcc/retro-rocket/wiki/SLEEP) (seconds resolution).  

---

### Examples

**Occasional yield inside a long compute loop**
```basic
COUNT = 0
N = 0
WHILE N < 2000000
    N = N + 1

    COUNT = COUNT + 1
    IF COUNT = 10000 THEN
        YIELD
        COUNT = 0
    ENDIF
ENDWHILE
PRINT "Done"
```

**Polling loop that avoids a hot spin**
```basic
READY = 0

REPEAT
    REM perform a small amount of work, then yield
    YIELD
UNTIL READY <> 0
PRINT "Ready"
```

---

### Notes
- Place `YIELD` at **natural checkpoints** in your loop body rather than every iteration.
- Do not expect `YIELD` to make time-based code accurate; it is a hint, not a delay.
- For user input, network I/O, and file reads/writes, prefer the normal blocking calls; they already avoid busy-waiting.

**See also:**  
[`SLEEP`](https://github.com/brainboxdotcc/retro-rocket/wiki/SLEEP) ·
[`INPUT`](https://github.com/brainboxdotcc/retro-rocket/wiki/INPUT) ·
[`SOCKREAD`](https://github.com/brainboxdotcc/retro-rocket/wiki/SOCKREAD)
