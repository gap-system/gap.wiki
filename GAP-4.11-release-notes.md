This is a page to collect most important changes planned to appear in GAP 4.11 release series. 

To check if there are new pull requests that have to be added to these release notes, use the following queries:

- [`is:pr -label:"release notes: not needed" -label:"release notes: added" is:closed merged:2018-09-10..2019-09-10 base:master is:merged`](
https://github.com/gap-system/gap/pulls?utf8=✓&q=is%3Apr+-label%3A%22release+notes%3A+not+needed%22+-label%3A%22release+notes%3A+added%22+is%3Aclosed+merged%3A2018-09-10..2019-09-10+base%3Amaster+is%3Amerged)

For each pull request there, decide what to do with it: if it should be mentioned in these release notes, then add it in the appropriate place below, and afterwards give it the "added to release notes" label. Otherwise, add the "not for release notes" label. In either case, it will be removed from the list shown by the query.

# GAP 4.11.0

## New features and major changes

### Removed ability to return objects from many error break loops

Many error break loops in GAP used to allow replacing an object in a
computation by another one. This ability was very tricky to use, and leads to
computation results that are difficult to reproduce. At the same time,
supporting this adds complexity to the GAP kernel. We therefore decided to
remove this feature. Right now, this is not yet fully done, but we removed
about 3/4 of these, and will remove the rest in a future GAP release. (See
e.g. PR [#2966](https://github.com/gap-system/gap/pull/2966)).

### GAP now contains some C++ code

Therefore, in order to compile it, you need a C++ compiler. See [#2667](https://github.com/gap-system/gap/pull/2667) for the rationale.

### HPC-GAP

The `ward` tool has been decommissioned in PR [#2870](https://github.com/gap-system/gap/pull/2870). In the future, guard checks will be performed in a different way; however, this code is not yet complete (see PR [#2845](https://github.com/gap-system/gap/pull/2845)). In the meantime, guard checking is broken. If you are interested in using HPC-GAP, please consider helping us to fix this and other issues with it.


## Improved and extended functionality

- [#1633](https://github.com/gap-system/gap/pull/1633) Allow local variables in test files via `#@local <list of variables to be local>`, and conditional execution of tests via `#@if`, `#@else`, `#@endif`

- [#2946](https://github.com/gap-system/gap/pull/2946),
  [#2955](https://github.com/gap-system/gap/pull/2955),
- [#2974](https://github.com/gap-system/gap/pull/2974),
  [#3372](https://github.com/gap-system/gap/pull/3372) Improved many error messages

- [#2960](https://github.com/gap-system/gap/pull/2960) Add `List` method accepting an iterator and a function

- [#2998](https://github.com/gap-system/gap/pull/2998),
  [#2999](https://github.com/gap-system/gap/pull/2999),
  [#3007](https://github.com/gap-system/gap/pull/3007) Expose additional functionality related to chars, floats and integers via the libgap API

- [#3247](https://github.com/gap-system/gap/pull/3247) `CloseMutableBasis` now returns `true` if the basis was extended and `false` otherwise
- [#3365](https://github.com/gap-system/gap/pull/3365) Add `First(list)`, `Last(list)` and `Last(list,func)`
- [#3053](https://github.com/gap-system/gap/pull/3053) More properties can now be preserved when constructing direct products of semigroups
- [#2876](https://github.com/gap-system/gap/pull/2876) `IsomorphismTransformationSemigroup` now returns an `IdentityMapping` for a transformation semigroup
- [#2830](https://github.com/gap-system/gap/pull/2830) Undocumented functionality has now been extended and documented that allows one to construct the Green's classes of a semigroup that are contained in another Green's class (e.g. constructing the H-classes contained in an R-class)
- [#2873](https://github.com/gap-system/gap/pull/2873) The GAP kernel version is now available in the configure script
- [#3483](https://github.com/gap-system/gap/pull/3483) Changed the pre-set memory limit default from 2GB to 3/4 of physical memory. Use the `-o` option if you want to change this limit.
- [#3579](https://github.com/gap-system/gap/pull/3579) Speed up writing to global variables
- [#3566](https://github.com/gap-system/gap/pull/3566) Operations involving identity permutations optimised and improved printing of permutations
- [#3564](https://github.com/gap-system/gap/pull/3564) Add `WhereWithVars`, an extended version of `Where` which prints the values of all arguments and locals.
- [#3604](https://github.com/gap-system/gap/pull/3604) Adds `EuclideanDegree` and `QuotientRemainder` for Z/nZ
- [#3592](https://github.com/gap-system/gap/pull/3592) The values of computed Attributes will no longer be stored automatically in mutable attribute-storing
    objects, since they may become out of date as the object mutates. If you wish to store such a value and know that it is safe to do so, then you can address this by calling 
    the corresponding attribute setter directly.
- [#3551](https://github.com/gap-system/gap/pull/3551) Add new kernel operations `ELM_MAT`, `ASS_MAT`
- [#3543](https://github.com/gap-system/gap/pull/3543) Add  `PositionSortedBy`
- [#3529](https://github.com/gap-system/gap/pull/3529) `CharacteristicSubgroup` is now in the Reference manual
- [#3522](https://github.com/gap-system/gap/pull/3522) Adds `IsNonabelianSimpleGroup`
- [#3520](https://github.com/gap-system/gap/pull/3520) Clarify when *nonabelian* simple groups are meant in the documentation
- [#3504](https://github.com/gap-system/gap/pull/3504) `make bootstrap` now uses `curl` if `wget` is unavailable under MacOs`
- [#3501](https://github.com/gap-system/gap/pull/3501) `MaximalSubgroups` now works even if `tomlib` is not available
- [#3459](https://github.com/gap-system/gap/pull/3459) Add `ShowDeclarationsOfOperation` helper
- [#3455](https://github.com/gap-system/gap/pull/3455) New function `DirectProductFamily`
- [#3454](https://github.com/gap-system/gap/pull/3454) Improved error handling for `Image`, `Images`, `PreImage` and `PreImages`
- [#3430](https://github.com/gap-system/gap/pull/3430) `NameFunction` now is an attribute so that custom function objects can implement support for it
- [#3420](https://github.com/gap-system/gap/pull/3420) Give more library methods human-readable names. These are used when profiling
- [#3399](https://github.com/gap-system/gap/pull/3399) Support floating point numbers when specifying how much memory GAP should use, for example "-o 2.5G"
- [#3394](https://github.com/gap-system/gap/pull/3394) `TNUMS` now have more human-readable names
- [#3387](https://github.com/gap-system/gap/pull/3387) Adds `ShowUsedInfoClasses`
- [#3384](https://github.com/gap-system/gap/pull/3384) Performance updates for subgroup calculations
- [#2952](https://github.com/gap-system/gap/pull/2952) Add command line option --bare to start GAP without even needed packages (developer tool) 
- [#3383](https://github.com/gap-system/gap/pull/3383) Implement 2-cohomology and module computations for arbitrary finite groups, not just solvable ones, via `TwoCohomologyGeneric`
- [#3370](https://github.com/gap-system/gap/pull/3370) Pragmas are now available



## Changed documentation

- [#2946](https://github.com/gap-system/gap/pull/2946) Document what a "small integer" resp. "immediate integer" is
- [#2953](https://github.com/gap-system/gap/pull/2953) Document that PermutationGModule works not just for finite fields
- [#3363](https://github.com/gap-system/gap/pull/3363) Add some information in the documentation of `IsPrimitive`.
- [#3358](https://github.com/gap-system/gap/pull/3358) Document the two-argument version of `Set`
- [#3591](https://github.com/gap-system/gap/pull/3591) Improved parts of the documentation in Chapter 41.
- [#3348](https://github.com/gap-system/gap/pull/3348) Add explanation for a workaround regarding the ^-key on OSX to `INSTALL.md`
- [#3472](https://github.com/gap-system/gap/pull/3472) `IsRangeRep` is not documented and the documentation of `ConvertToRangeRep`, `IsRange`, and the section `Ranges`
    was improved
- [#3469](https://github.com/gap-system/gap/pull/3469) `DeclareCategoryCollections`, `constructors` are now documented and parts of the reference manual are refactored
- [#3468](https://github.com/gap-system/gap/pull/3468) New `PrintObj` method for general domains which know their `GeneratorsOfDomain`
- [#3453](https://github.com/gap-system/gap/pull/3453) Improved documentation of `GeneratorsOfDomain`
- [#3449](https://github.com/gap-system/gap/pull/3449) Clarifies and corrects documentation of `CompositionMapping`
- [#3374](https://github.com/gap-system/gap/pull/3374) Document that InputTextFile should not be used for binary files
- [#3360](https://github.com/gap-system/gap/pull/3360) Improve discoverability of `rewriteToFile` option in `Test`

## Fixed bugs that could lead to crashes

- [#3221](https://github.com/gap-system/gap/pull/3221) Handle infinite recursion in attribute methods
- [#3491](https://github.com/gap-system/gap/pull/3491) Fix crashes when passing invalid arguments to functions for records: `\.`, `IsBound\.`, `Unbind\.` and `\.\:\=`

## Fixed bugs that could lead to incorrect results

- [#3392](https://github.com/gap-system/gap/pull/3392) Prevent blist functions that modify an argument in-place (such as `UniteBlist`) from modifying immutable blists
- [#3603](https://github.com/gap-system/gap/pull/3603) Fix bug where the result of `StandardAssociateUnit` could be not a unit.
- [#2938](https://github.com/gap-system/gap/pull/2938) Fix bug related to `ImaginaryPart` for quaternion algebras
- [#3575](https://github.com/gap-system/gap/pull/3575) Fix bug in calculating x/p for an integer x and permutation p, if p has been 'trimmed'.
- [#3522](https://github.com/gap-system/gap/pull/3522) `IsSimpleGroup` does not implie `IsAlmostSimpleGroup` anymore

## Fixed bugs that could lead to break loops

- [#3142](https://github.com/gap-system/gap/pull/3142) Fix `Int` and `Rat` for float values `nan`, `inf`, `-inf`
- [#3052](https://github.com/gap-system/gap/pull/3052) Fix the viewing of empty transformation semigroups
- [#3038](https://github.com/gap-system/gap/pull/3038) Fix `RankOfPartialPermSemigroup` for partial perm groups with empty `GeneratorsOfGroup`
- [#3571] (https://github.com/gap-system/gap/pull/3571) Fix `NrCols` and `NumberColumns` for empty matrices in `IsMatrix`
- [#3559] (https://github.com/gap-system/gap/pull/3559) Fix `IsUpperTriangularMat` for non-square matrices
- [#3437](https://github.com/gap-system/gap/pull/3437) Fix a bug with in calculating `SubdirectProducts` which could sometimes fail on valid input.
- [#3401](https://github.com/gap-system/gap/pull/3401) `SSortedLists` is not required to be homogeneous anymore
- [#3375](https://github.com/gap-system/gap/pull/3375) Improved warnings when using tabs in continuations
- [#3331](https://github.com/gap-system/gap/pull/3331) Fixes an issue with `IsomorphismGroups` if one group is finite and the other is infinite. 

## Other fixed bugs

- [#2756](https://github.com/gap-system/gap/pull/2756) Reject invalid AND-filters such as `Center and IsAssociative`
- [#3189](https://github.com/gap-system/gap/pull/3189) Ensure `IsHomogeneousList("")` return `true`
- [#3325](https://github.com/gap-system/gap/pull/3325) Fix libgap's `GAP_ENTER_DEBUG` macro (using it previously lead to a linker error) 
- [#2595](https://github.com/gap-system/gap/pull/2595) Fix missing syntax warning for using undefined global variable
- [#3481](https://github.com/gap-system/gap/pull/3481) Fix bug which caused Code which calls PrintCSV many times with a filename to fail eventually
- [#3580](https://github.com/gap-system/gap/pull/3580) Fix potential infinite loop or recursion when computing the size of infinite cyclic groups
- [#3444](https://github.com/gap-system/gap/pull/3444) Remove obsolete '-a' command line option
- [#3400](https://github.com/gap-system/gap/pull/3440) Fixed the line breaking hints in the `ViewString` method for finite lists.
- [#3395](https://github.com/gap-system/gap/pull/3395) `PrintObj(1.)` now correcly prints `1.` 
- [#3390](https://github.com/gap-system/gap/pull/3390) Corrects input limnit on 64Bit `SetCyclotomicsLimit`


## Removed or obsolete functionality

- [#2237](https://github.com/gap-system/gap/pull/2237) The undocumented (!) functions `InfoRead1` and `InfoRead2` are obsolete
- [#2237](https://github.com/gap-system/gap/pull/2237),
  [#2961](https://github.com/gap-system/gap/pull/2961) Removed the obsolete synonyms `MutableIdentityMat` (for `IdentityMat`), `MutableNullMat` (for `NullMat`) and `SHALLOW_SIZE` (for `SIZE_OBJ`), `DEBUG_LOADING` (for `GAPInfo.CommandLineOptions.D`)
- [#2919](https://github.com/gap-system/gap/pull/2919) The undocumented (!) function `SetFeatureObj` is obsolete; use `SetFilterObj` resp. `ResetFilterObj` instead.
- [#3409](https://github.com/gap-system/gap/pull/3409) Removed `BANNER`, `QUIET`

## Packages


## Other changes

- [#3010](https://github.com/gap-system/gap/pull/3010) The file `lib/transatl.g` is now read before any `gap.ini` file, when GAP is loaded
- [#3480](https://github.com/gap-system/gap/pull/3480) `BuildPackages.sh` not exectues `make clean` before full build
- [#3406](https://github.com/gap-system/gap/pull/3406) `RXVT`-shell support for Windows is removed