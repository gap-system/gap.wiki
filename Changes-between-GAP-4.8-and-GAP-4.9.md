On this page we're collecting important changes which should be included in the release overview.

**THIS SECTION IS IN PROGRESS - PLEASE USE THE SAME STYLE AS IN THE RECENT RELEASES, LISTED [HERE](https://github.com/gap-system/gap/wiki/Changes-between-GAP-4.7-and-GAP-4.8)**

If you don't have time to polish formulations, or even to write several sentences, just put a number of an issue or a pull request under one of the following headings:

# GAP 4.9.0

https://github.com/gap-system/gap/wiki/Changes-between-GAP-4.8-and-GAP-4.9

## Changes in the core GAP system introduced in GAP 4.9

### New features:

* [[561](https://github.com/gap-system/gap/pull/561)] New attribute `NormalHallSubgroups`, returning a list of all normal Hall subgroups of a group. 
* [[1616](https://github.com/gap-system/gap/pull/1616)] New feature `Bitfields` provides efficient support for packing multiple data items into a single word for cache and memory efficiency.

### Improved and extended functionality:

* [[379](https://github.com/gap-system/gap/pull/379)] _Enhance DirectFactorsOfGroup by rewriting the core algorithm to work for infinite abelian groups, as well. Further, it became faster by quickly finding abelian direct factors and recognizing several cases where the group is direct indecomposable._
* [[535](https://github.com/gap-system/gap/pull/535)] Some small enhancements in Sylow and Hall subgroup computations, mostly for nilpotent groups.
* [[552](https://github.com/gap-system/gap/pull/552)] Enhanced `MaximalNormalSubgroups` for solvable groups by introducing new methods for `MaximalNormalSubgroup` for abelian and/or solvable groups, even if they are infinite. The new methods are only triggered if the group already knows that it is abelian and/or solvable.
* [[583](https://github.com/gap-system/gap/pull/583)] Added new method for `FrattiniSubgroup` for abelian and/or nilpotent groups, even if they are infinite. The new method is only triggered if the group already knows that it is abelian and/or nilpotent.
* [[606](https://github.com/gap-system/gap/pull/606)] Added new method for `MinimalNormalSubgroups` and `Socle` for nilpotent groups, even if they are infinite. The new methods are only triggered if the group already knows that it is nilpotent.

### Changed functionality:

* Withdrawn `CallWithTimeout` and `CallWithTimeoutList`

### Fixed bugs that could lead to crashes:

*

### Fixed bugs that could lead to incorrect results:

* 

### Fixed bugs that could lead to break loops:

* [[1716](https://github.com/gap-system/gap/pull/1716)] `RadicalOfAlgebra` could run into a break loop for some associative algebras

### Other fixed bugs:

* Multiple minor corrections and performance improvements that are too numerous to mention.