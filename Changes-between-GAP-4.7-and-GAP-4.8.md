This page contains an overview of the most important changes planned in GAP 4.8.0 release (the beta release of GAP 4.8, [see its announcement and downloads here](https://mail.gap-system.org/pipermail/gap/2015-November/000245.html)). Later it will also contain information about subsequent update releases for GAP 4.8. 

First of all, the GAP development repository is now hosted on GitHub at https://github.com/gap-system/gap, and GAP 4.8 is the first major GAP release made from this repository. The public issue tracker for the core GAP system is located at https://github.com/gap-system/gap/issues, and you may use appropriate milestones from https://github.com/gap-system/gap/milestones to see all changes that were introduced in corresponding GAP releases. An overview of the most significant ones is provided below.

# GAP 4.8.0 (November 2015)

## Changes in the core GAP system introduced in GAP 4.8

### New features:

* Added support for profiling which tracks how much time in spent on each line of GAP code. This can be used to show where code is spending a long time and also check which lines of code are even executed. See the documentation for `ProfileLineByLine` and `CoverageLineByLine` for details on generating profiles, and the `Profiling` package for transforming these profiles into a human-readable form.

* Added support for accessing lists using multiple indices and indexing into lists using indices other than positive small integers. This allows library or packages to install methods supporting expressions like
```
m[1,2];
m[1,2,3] := x;
IsBound(m["a","b",Z(7)]);
Unbind(m[1][2,3])
```
* Added support for partially variadic functions to allow function expressions like `function(a,b,c,arg) ... end;` which would require at least three arguments and assign the first three to `a`, `b` and `c` and then a list containing any remaining ones to `arg`. This may break an existing code when `arg` is used as a name of the argument which is not the only one. In the 4.8 beta releases only a warning is given when the new syntax is parsed (in case you were using `arg` as the last argument of two or more and not expecting the new behaviour). After the beta releases, this warning will be removed.  Also for the beta releases only, a warning is given when `arg` is used as an argument in other than last place. After the beta releases this will become a syntax error. So if you get either of these warnings you will need to update your code for GAP 4.8.

* GAP now displays the filename and line numbers of statements in backtraces when entering the break loop.

### Improved and extended functionality:

* Method tracing shows the filename and line of function during tracing.

* `TraceAllMethods` allows tracing all methods in GAP.

* `GModuleByMats` and some related functions now work for infinite fields, in particular in characteristic 0. However, this only applies for functions that do not need the MeatAxe, as that is still tied to finite fields.

* The most common cases of `AddDictionary` on three arguments now bypass method selection, avoiding the cost of determining homogeneity for plain lists of mutable objects.

* Package authors may optionally specify the source code repository, issue tracker and support email address for their package using new components in the `PackageInfo.g` file, which will be used to create hyperlinks from the package overview page (see [`PackageInfo.g` from the Example package](https://github.com/gap-packages/example/blob/master/PackageInfo.g) which you may use as a template).

### Changed functionality:

* As a preparation for the future migration to the multithreaded GAP 5, some language extensions from the HPC-GAP project were backported to the GAP library to help to unify the codebase of both GAP 4 and GAP 5. The only change which is not backwards compatible is that `atomic`, `readonly` and `readwrite` are now keywords, and thus are no longer valid identifiers. So if you have any variables or functions using that name, you will have to change it in GAP 4.8.

### Fixed bugs:

* A combination of two bugs could lead to a segfault. First off, `NullMat` (and various other GAP functions), when asked to produce matrix over a small field, called `ConvertToMatrixRep`. After this, if the user tried to change one of the entries to a value from a larger extension field, this resulted in an error. (This is now fixed). Unfortunately, the C code catching this error had a bug and allowed users to type "return" to continue while ignoring the conversion error. This was a bad idea, as the C code would be in an inconsistent state at this point, subsequently leading to a crash. This, too, has been fixed, by not allowing the user to ignore the error by entering "return".

* `PowerMod` produced wrong results for univariate Laurent polynomials when the two polynomial arguments are stored with the same non-zero shift.

## New and updated packages since GAP 4.7.8

At the time of the release of GAP 4.7.8 there were 119 packages redistributed with GAP. New packages that have been added to the redistribution since the release of GAP 4.7.8 are:
* [FinInG](http://cage.ugent.be/fining/) package by John Bamberg, Anton Betten, Philippe Cara, Jan De Beule, Michel Lavrauw and Max Neunhöffer for computation in Finite Incidence Geometry.
* [matgrp](http://www.math.colostate.edu/~hulpke/matgrp) package by Alexander Hulpke, which provides an interface to the solvable radical functionality for matrix groups, building on constructive recognition.
* [profiling](https://gap-packages.github.io/profiling/) package by Christopher Jefferson for
transforming profiles produced by `ProfileLineByLine` and `CoverageLineByLine` into a human-readable form.