#### ERROR
```basic
ERROR "there are owls loose"
```
Emits a runtime error, which will set ERR$ to the error string and ERR to 1 if inside an `EVAL`, or if there is an error handler installed via `ON ERROR`, else will end the program.