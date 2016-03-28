On this page we're collecting important changes which should be included in the release overview.

If you don't have time to polish formulations, or even to write several sentences, just put a number of an issue or a pull request under one of the following headings:

# GAP 4.9.0

## Changes in the core GAP system introduced in GAP 4.9

### New features:

* [[561](https://github.com/gap-system/gap/pull/561)] _Add NormalHallSubgroups, which is a new attribute returning a list of all normal Hall subgroups of a group._ 

### Improved and extended functionality:

* [[535](https://github.com/gap-system/gap/pull/535)] _Some small enhancements on Sylow and Hall subgroup computations, mostly for nilpotent groups._
* [[552](https://github.com/gap-system/gap/pull/552)] _Enhance MaximalNormalSubgroups for solvable groups by introducing new methods for MaximalNormalSubgroup for abelian and/or solvable groups, even if they are infinite. The new methods are only triggered if the group already knows that it is abelian and/or solvable._
* [[583](https://github.com/gap-system/gap/pull/583)] _Add new method for FrattiniSubgroup for abelian and/or nilpotent groups, even if they are infinite. The new method is only triggered if the group already knows that it is abelian and/or nilpotent._
* [[606](https://github.com/gap-system/gap/pull/606)] _Add new method for MinimalNormalSubgroups and Socle for nilpotent groups, even if they are infinite. The new methods are only triggered if the group already knows that it is nilpotent._

### Changed functionality:

* 

### Fixed bugs that could lead to crashes:

*

### Fixed bugs that could lead to incorrect results:

* 

### Fixed bugs that could lead to break loops:

*

### Other fixed bugs:

* Multiple minor corrections and performance improvements that are too numerous to mention.