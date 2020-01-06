##  Digamma is a R7RS/R6RS Scheme Implementation derived from Ypsilon (fujita-y/ypsilon).

Digamma implements mostly concurrent garbage collector that achieves a remarkably short GC pause time and the best performance in parallel execution. Digamma virtual machine supports native thread to run arbitrary scheme program in parallel. Each program thread have own GC thread and they are also run simultaneously. For example, when applying parallel map to 4 elements with using maximum parallelism, digamma starts new 8 native thread (program x 4 + GC x 4).

### To run R7RS script from project root, try following:

``./digamma --r7rs --top-level-program --disable-acc --sitelib=./stdlib -- test/r7rs-sample.scm``

### Limitations and Notes

REPL start with '(import (core))' regardless what command line option is given.
Without '-top-level-program', the contents of the specified script file will be interpreted as if they had been entered into the REPL.