This is a page to collect most important changes planned to appear in GAP 4.10. 

To check if there are new pull requests that have to be added to these release notes, use the following query: [`is:pr -label:"not for release notes" -label:"added to release notes" is:closed merged:>=2017-12-19 base:master is:merged`](
https://github.com/gap-system/gap/pulls?utf8=%E2%9C%93&q=is%3Apr+-label%3A%22not+for+release+notes%22+-label%3A%22added+to+release+notes%22+is%3Aclosed+merged%3A%3E%3D2017-12-19+base%3Amaster+is%3Amerged+). For each pull request there, decide what to do with it: if it should be mentioned in these release notes, then add it in the appropriate place below, and afterwards give it the "added to release notes" label. Otherwise, add the "not for release notes" label. In either case, it will be removed from the list shown by the query.

## New features:

## Improved and extended functionality:
* [#2041](https://github.com/gap-system/gap/pull/2041) Teach FrattiniSubgroup methods to check for solvability 
* [#2053](https://github.com/gap-system/gap/pull/2053) Compute modular inverses of integers faster
* [#2061](https://github.com/gap-system/gap/pull/2061),[#2086](https://github.com/gap-system/gap/pull/2086) Speed up GcdInt, PValuation, RootInt, SmallestRootInt, IsPrimePowerInt
* [#2091](https://github.com/gap-system/gap/pull/2091) Refactor DeclareAttribute and NewAttribute 

## Fixed bugs that could lead to crashes:

## Fixed bugs that could lead to incorrect results:
* [#2085](https://github.com/gap-system/gap/pull/2085) Fix a bug in JenningsLieAlgebra and PCentralLieAlgebra

## Fixed bugs that could lead to break loops:

## Other fixed bugs:

## Removed or obsolete functionality