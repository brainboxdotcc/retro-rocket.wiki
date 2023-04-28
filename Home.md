# Using the Retro Rocket Operating System

The Retro Rocket operating system is built of a collection of programs running a dialect of BASIC called Retro Rocket BASIC. This dialect is similar to BBC BASIC. At the top level, once the kernel has mounted the boot file system (usually a CD ROM or a SATA hard drive) it will spawn an instance of `/programs/init` which contains the statements needed to get any other file systems mounted, and to start `rocketsh` which accepts user input.

`rocketsh` allows running of arbitrary BASIC programs, and will search initially under the `/programs` directory for programs it can run directly.

