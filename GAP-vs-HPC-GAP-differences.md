I went through the source and kept some notes. Feel free to add/remove/comment. This list doesn't claim to be complete or correct.

* gvars.c is very different. We are considering porting the HPC-GAP code to GAP. If it has no adverse effects on performance this is the best way of reducing differences here.
* `MakeBagTypePublic`?
* (More general API note?) There are many instances of Stacks of things that are realised as lists/arrays with a "StackPointer", having a proper implementation of these will benefit the codebase.
* iostream.c (and other places) has `HashLock` strewn about and some additional functions that do not look HPC-GAP specific
* `MakeImmutable` vs `CheckedMakeImmutable` (for example in `listoper.c`)
* `objects.c` and `objects.h` has much HPC-GAP specific stuff, even though nothing looks too horrible
* `NEW_WORD` and `NEW_WORD_READ_WRITE`?
* plist.c `IS_TESTING`?
*   
| File | Differences | Notes |
| ---- | ----------- | ------|
|  