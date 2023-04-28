# Using the Retro Rocket Operating System

The Retro Rocket operating system is built of a collection of programs running a dialect of BASIC called Retro Rocket BASIC. This dialect is similar to BBC BASIC. At the top level, once the kernel has mounted the boot file system (usually a CD ROM or a SATA hard drive) it will spawn an instance of `/programs/init` which contains the statements needed to get any other file systems mounted, and to start `rocketsh` which accepts user input.

`rocketsh` allows running of arbitrary BASIC programs, and will search initially under the `/programs` directory for programs it can run directly.

[Included Programs](https://github.com/brainboxdotcc/retro-rocket/wiki/Included-Programs)

    [charmap](https://github.com/brainboxdotcc/retro-rocket/wiki/charmap)
    [delete](https://github.com/brainboxdotcc/retro-rocket/wiki/delete-full-pathname)
    [dir](https://github.com/brainboxdotcc/retro-rocket/wiki/dir-full-pathname)
    [edit](https://github.com/brainboxdotcc/retro-rocket/wiki/edit)
    [eval basic code](https://github.com/brainboxdotcc/retro-rocket/wiki/eval-basic-code)
    [fstest](https://github.com/brainboxdotcc/retro-rocket/wiki/fstest)
    [graphicstest](https://github.com/brainboxdotcc/retro-rocket/wiki/graphicstest)
    [host](https://github.com/brainboxdotcc/retro-rocket/wiki/host-hostname)
    [init](https://github.com/brainboxdotcc/retro-rocket/wiki/init)
    [ip](https://github.com/brainboxdotcc/retro-rocket/wiki/ip)
    [irc](https://github.com/brainboxdotcc/retro-rocket/wiki/irc)
    [list](https://github.com/brainboxdotcc/retro-rocket/wiki/list-full-pathname)
    [mkdir](https://github.com/brainboxdotcc/retro-rocket/wiki/mkdir-full-pathname)
    [proclist](https://github.com/brainboxdotcc/retro-rocket/wiki/proclist)
    [rmdir](https://github.com/brainboxdotcc/retro-rocket/wiki/rmdir-full-pathname)
    [rocketsh](https://github.com/brainboxdotcc/retro-rocket/wiki/rocketsh)
    [sine](https://github.com/brainboxdotcc/retro-rocket/wiki/sine)
    [socktest](https://github.com/brainboxdotcc/retro-rocket/wiki/socktest)
    [test](https://github.com/brainboxdotcc/retro-rocket/wiki/test)