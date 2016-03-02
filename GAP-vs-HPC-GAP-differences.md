I went through the source and kept some notes. Feel free to add/remove/comment. This list doesn't claim to be complete or correct.

* gvars.c is very different. We are considering porting the HPC-GAP code to GAP. If it has no adverse effects on performance this is the best way of reducing differences here.
* `MakeBagTypePublic`?
* (More general API note?) There are many instances of Stacks of things that are realised as lists/arrays with a "StackPointer", having a proper implementation of these will benefit the codebase.
* iostream.c (and other places) has `HashLock` strewn about and some additional functions that do not look HPC-GAP specific
* `MakeImmutable` vs `CheckedMakeImmutable` (for example in `listoper.c`)
* `objects.c` and `objects.h` has much HPC-GAP specific stuff, even though nothing looks too horrible
* `NEW_WORD` and `NEW_WORD_READ_WRITE`?
* plist.c `IS_TESTING`?
* plist.c TESTING?
* records.c Locking, minor GC diffs
* scanner.c Input/Output files stack/diffs
* stats.c a couple of statements that are HPC-GAP specific. WE could make
 a separate file, or #ifdef it out
* streams.c minor differences to do with global variable handling
* sysfiles.c timers, readline difference, some utility functions that can be ported
* vars.c Global variable differences mainly
* vec8bit COPY_VEC8BIT, NewVec8Bit, FuncCOPY_VEC8BIT, probably just portable
* vecgf2 minor portable differences
* weakptr is probably going to just be GAP/HPC specific
