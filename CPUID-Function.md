#### CPUID
```basic
CPUID(integer-expression, integer-expression)
```
Returns the register value from CPUID. The three parameters are the leaf, subleaf and register value:

| Value | Register |
|-------|----------|
| 0     | EAX      |
| 1     | EBX      |
| 2     | ECX      |
| 3     | EDX      |