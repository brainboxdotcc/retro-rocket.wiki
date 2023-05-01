#### RND
```basic
RND(integer-expression, integer-expression)
```
Returns a pseudo-random number between the two integer expressions (inclusive). The pseudo-random number generator uses a mersenne twister mt19937 algorithm to produce random results, with entropy seeded from the operating system kernel via various inputs which are not directly under user control.