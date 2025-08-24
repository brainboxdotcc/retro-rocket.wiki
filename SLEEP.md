#### SLEEP

```basic
SLEEP expression
```

Suspends execution of the current program for the specified number of seconds.
The expression must evaluate to a positive integer. Fractions are ignored; resolution is to the nearest whole second only.

During a `SLEEP` the process is suspended and does not consume CPU time. Other programs continue to run.

---

#### Example

```basic
PRINT "START"
SLEEP 2
PRINT "AFTER 2 SECONDS"
```

Output:

```
START
AFTER 2 SECONDS
```

---

#### Notes

* Only whole seconds are supported. `SLEEP 2.5` is treated as `SLEEP 2`.
* A `SLEEP 0` has no effect.
* Long sleeps (hundreds or thousands of seconds) are possible, but the process will remain suspended until the time has passed.
* You can cancel a long sleep (causing termination of a program with no error handler, or calling the error handler on a program with one) by pressing `CTRL+ESC` at any time.