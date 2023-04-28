### rocketsh
The interactive shell used to execute commands and run programs. Launched by `init`.

![image](https://user-images.githubusercontent.com/1556794/232544878-7dc6d1a7-358c-400e-9aaa-3346aaa7bbb5.png)

#### Rocket Shell Commands

The `rocketsh` shell supports two forms of input; firstly any command you type is searched for as a program under the `/programs` directory. If it can be found it is executed.

If no matching program can be found, the line is passed to [eval](https://github.com/brainboxdotcc/retro-rocket/wiki/eval-basic-code) instead and any changes to the program state will be inherited by `rocketsh`, e.g. you can type

```basic
PROMPT$=">"
```

and this will set the shell prompt to a single `>` symbol.