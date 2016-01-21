Based on the discussion at [[Unifying GAP4 and HPC-GAP]], we now are planning concrete actions to achieve the unification. This page was started during the [First joint GAP-Sage Days](http://gapdays.de/gap-sage-days2016/) and should be updated with progress and new tasks as time progresses.

People currently involved in this:
  * Alexander Konovalov
  * Chris Jefferson
  * Max Horn
  * Markus Pfeiffer
  * Steve Linton
  * Reimer Behrends

If you would like to help, too, contact us (e.g. via the GAP mailing list).

## Next meeting

There will be a Skype meeting on monday, Februar 29, 2016, at 13:30 CET (12:30 in St Andrews) where we will discuss the progress made so far, and further actions.

We hope that at least the high and medium priority items of the original task list will be done by then.

## Relevant links

* [Related GitHub issus and pull requests](https://github.com/gap-system/gap/labels/HPC-GAP%20unification)
* [[Unifying GAP4 and HPC-GAP]]

## Tasks

* Move HPC-GAP specific files in `src` and `lib` to `src/hpc` respectively `src/hpc` subdirectories
  * Who: **Markus** already begun work on this and plans to finish it
  * Priority: High
  * Notes: A goal is to have these directories have identical content on `hpcgap-default` and `master`, with the help of the `HPCGAP` #define

* Refactor garbage collection code (GASMAN, weak pointers, etc.)
  * Who: **Chris**
  * Priority: Medium
  * Notes: The idea is to undo some of the already done "merging" in e.g. `gasman.c`, as that made the already difficult even harder to read. Instead, there probably will be two (or more) files for the different GC implementations

* Port the struct containing all globals from `hpcgap-default` to `master`
  * Who: **Markus**
  * Notes:
    * This could lead into refactoring the interpreter, so that its state is kept in a separate global struct, which then could be passed between the interpreter functions as an argument. That would be an important step towards the ability to have multiple interpreter running.
    * Constraint: If all globals are in a single struct, then all types they use need to be known before. This means we may end up having additional #include interdependencies... But well, so what.

* Identify and document remaining differences
  * Who: **Chris** (for the kernel), everybody
  * Priority: Medium
  * Notes: We need to know what differences there remain. Trivial ones can of course be unified immdiately, but by now, in the kernel at least there are mostl the "non-obvious" ones left. Once we know what they are, we can discuss for each how to get rid of it, and who will do it.

* Build system
  * Who: **Max**
  * Priority: Medium ?
  * Notes: The first step will be to properly document all our requirements for this. Also, various candidates for this can be evaluated in terms of these requirments (for now, Max will consider "autotools", "scons", autoconf + libtool + GNU make (no automake)", "autosetup + GNU make"). The next step then will be to implement this on both sides.

* Design and implementation of a "caching API"
  * Who: ... everbody???
  * Priority: High
  * Notes: This is part of the goal to avoid `atomic` in the library as much as possible.
    For some ideas on the new API, see [[Unifying GAP4 and HPC-GAP]]. We'll need to do roughly this: 
    1. implement a first draft of the caching API
    2. write tests cases for it
    3. select a few places in the kernel to use it,
    4. write test cases for each of these,
    5. convert the places to actually use the cache API (naturally, the tests should still pass).
    6. determine in how far this affects performance
    7. based on all the experience from the previous points, revise the caching API as needed
    8. convert more code to use it, repeat
    9. possibly implement a C version of the API for performance,
  * We do not want to be fancy here (so in particular, no attempts to convert things to use hash tables -- the new code should in each instance use the same caching strategy as it used before, just encapsulated in calls to `NewCache`/`LookupCache`. This means we may end up with multiple variants of these, one for each existing caching strategy. (Of course we can try to partially hide that away behind method dispatch, but we need to keep performance in mind).

* Immutable objects, backticks, `CopyVec...` vs `ConvertVec...` etc.
   * Some people dislike backtick; it also has the problem that it actually modifies its arguments. Originaly, it was mainly intended for literals. 
   * So, one idea was to restrict it to string literals, perhaps taking an idea from the Python / C++ / ... playbook, which allow string literaly prefixes. So, we could e.g. allow writing `i"blah"` to create an immutable string literal. This would then also open the door for future prefixes, e.g. `u"blah"` to designate a Unicode string (whatever that is supposed to be)
  * On a different matter: While it is helpful for HPC-GAP when things are immutable, and this in fact makes sense in many places (e.g. prevents users from accidentally shooting themselves in any number of feet), one needs to be careful not to inconvenience people by making otherwise legitimate changes harder.
    * of course nobody disagrees with this...
    * ... but also nobody knows about examples where this hypothetical problem occurs. That is not to say it doesn't happen.
    * If anybody finds problems here, they should be treated like any other issue.
  * Then there is the whole in-place conversion business, with `ConvertToVectorRep` etc., which needs to be rethought in HPC-GAP, and which causes considerable diffs...
  * We clearly need more thoughts and discussons on this

* Remove diffs in Conway data
  * Who: **Alex**
  * Notes: We can probably get rid of a most of these many diffs by refactoring the code (possible getting rid of PREPARE_CONWAY_DATA)

* Convert `demo` directory in `hpcgap-default` branch to proper tests
  * Who: **Alex**

## Completed tasks

None yet... 