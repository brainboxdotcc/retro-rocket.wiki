#### INPUT
```basic
INPUT variable
```
Pause the program waiting for user input, which will be echoed to the terminal. The input will then be placed in a variable. String, integer and real variables are accepted. Invalid input (e.g. text when expecting a number) will cause the input value to be zero.

The `INPUT` statement is somewhat primitive. If you wish to handle text input (not numeric) and want full editing facilities with cursor keys and history, you should consider using the [ansi](https://github.com/brainboxdotcc/retro-rocket/wiki/ansi) library instead which gives these features plus full control over the IO loop so you can do other things whilst waiting for a line to be entered.

> [!TIP]
> Press `CTRL+ESC` at any time to cancel waiting for input.
> Without an error handler, the program terminates.
> With an `ON ERROR` handler, control passes there instead.
