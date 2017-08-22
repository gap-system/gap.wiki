This table reports the status of package standard tests in the release candidate for the next minor release.

Please read the following information to ensure that you interpret the table properly.

By the *standard test* of a GAP package we denote the test which is specified in the `TestFile` component of the `PackageInfo.g` file. For deposited packages, these tests are run regularly, as a part of the standard GAP test suite. Packages may contain other test files as well, but those will be not a part of the automated testing.

We run standard tests for GAP packages on several Linux and OS X computers in all possible combinations of builds in 32/64-bit mode and with/without GMP support. This table displays only the status for one of these tests, namely in 64-bit mode with GMP support on an 8-core Ubuntu desktop with many dependencies satisfied. It reports test results for the three configurations: with default packages loaded, with no packages loaded except needed by GAP (i.e. when GAP is started with `-A` command line option) and when all packages are loaded using `LoadAllPackages()`.

Because of different approaches to testing, used by different packages, it is not always easy to identify whether a test passed or failed. Hence this table does not contain false positives (i.e. the test failed, but is reported as passing), but may still contain false negatives (i.e. the test passed, but is not reported as such).

Namely, the automated detection of the result of the test is relying on lines containing the substrings 
```
#I  Errors detected while testing
```
or
```
#I  No errors detected while testing
```
(with exactly two spaces after `#I`), dependently on the test result.

Packages with the standard test being `.tst` file will comply with this rule straightforwardly, because such `.tst` files will be tested using the function `Test`. This function returns `true` or `false` dependently whether the test passed or not. Therefore, if the test log produced by `make testpackages` does not contain the line with a substring `#I  No errors detected while testing`, the test failed.

Packages that use `TestDirectory` for their tests also do not have to do anything, because in this case the needed string will be printed by `TestDirectory`.

Some packages have more elaborate testing procedures (for example, they may have several `.tst` files and/or other tests in the form of GAP input files). In this case, they provide a GAP input file (often called `testall.g`). For such packages, we recommend to analyse in that file whether tests passed or failed and then display one of the two strings given above, for example:
```
LoadPackage( pkgname );
pkgdir := DirectoriesPackageLibrary( pkgname, "tst" );
Read( Filename( pkgdir, "function_to_test_package.g" ) );
testresult:=FunctionToTestPackage();
for ff in ["testA.tst","testB.tst"] do
  fn := Filename( pkgdir, ff );
  Print("#I  Testing ", fn, "\n");
  if not Test( fn, rec(compareFunction := "uptowhitespace") ) then
    testresult:=false;
  fi;
od;  
if testresult then
  Print("#I  No errors detected while testing package ", pkgname, "\n");
else
  Print("#I  Errors detected while testing package ", pkgname, "\n");
fi;
```
(one could also replace the `for` loop by the call to `TestDirectory`).

For those packages with `.g` test files which already comply with this rule, the table below should properly report their status. When packages do not comply with the rule, we try to make a guess. In case the test log contain diffs indicated by the line beginning with `########> Diff`, the test definitely failed, and we report a number of diffs. 

Please also note that diffs in the package tests does not necessarily mean errors - they may caused by randomised algorithms producing different output in different test cases. If it is too difficult to make the test passing in all configurations, we recommend to package authors at least to adjust the test output to the version seen with default packages loaded. 

For packages with the test output having neither `########> Diff` markers nor the `"#I  No errors detected while testing"` line, it's not clear whether the test passed or crashed. In this case the script that produces the table reports if the packages can not be loaded or tries to guess what happened. 

| Package name | default packages | no packages | all packages |
|--------------|---------|-------------|--------------|
ace | PASS | PASS | PASS
alnuth | 12 DIFFS | 12 DIFFS | 12 DIFFS
anupq | 2 DIFFS | 2 DIFFS | 2 DIFFS
atlasrep | 6 DIFFS | 6 DIFFS | 6 DIFFS
automgrp | PASS | PASS | PASS
browse | 35 DIFFS | 35 DIFFS | 35 DIFFS
circle | PASS | PASS | PASS
cohomolo | PASS | PASS | PASS
congruence | PASS | PASS | PASS
crime | UNCLEAR | UNCLEAR | UNCLEAR
crisp | PASS | PASS | PASS
ctbllib | 13 DIFFS | 13 DIFFS | 13 DIFFS
cubefree | PASS | PASS | PASS
cvec | PASS | PASS | PASS
digraphs | PASS | PASS | PASS
example | PASS | PASS | PASS
factint | PASS | PASS | PASS
fga | UNCLEAR | UNCLEAR | UNCLEAR
fining | PASS | PASS | PASS
float | NOT LOADED | NOT LOADED | NOT LOADED
forms | UNCLEAR | UNCLEAR | UNCLEAR
fplsa | CRASH | CRASH | CRASH
fr | 4 DIFFS | 4 DIFFS | 6 DIFFS
gbnp | 1 DIFFS | 1 DIFFS | 3 DIFFS
grape | PASS | PASS | PASS
groupoids | PASS | PASS | PASS
guarana | 11 DIFFS | 11 DIFFS | 11 DIFFS
guava | PASS | PASS | PASS
hap | 1 DIFFS | 1 DIFFS | 1 DIFFS
hapcryst | 9 DIFFS | 9 DIFFS | 9 DIFFS
happrime | UNCLEAR | UNCLEAR | UNCLEAR
help | NOT LOADED | NOT LOADED | NOT LOADED
idrel | PASS | PASS | PASS
intpic | 1 DIFFS | 1 DIFFS | 1 DIFFS
irredsol | PASS | PASS | PASS
json | PASS | PASS | PASS
kan | PASS | PASS | PASS
laguna | 3 DIFFS | 3 DIFFS | 3 DIFFS
linboxing | NOT LOADED | NOT LOADED | NOT LOADED
loops | UNCLEAR | UNCLEAR | 1 DIFFS
lpres | UNCLEAR | UNCLEAR | UNCLEAR
modisom | PASS | PASS | PASS
normalizinterface | NOT LOADED | NOT LOADED | NOT LOADED
nq | PASS | PASS | PASS
numericalsgps | PASS | PASS | 4 DIFFS
openmath | PASS | PASS | PASS
orb | PASS | PASS | PASS
patternclass | 34 DIFFS | 34 DIFFS | 34 DIFFS
permut | PASS | PASS | PASS
polenta | 26 DIFFS | 26 DIFFS | 26 DIFFS
polycyclic | 9 DIFFS | 9 DIFFS | 9 DIFFS
polymaking | 5 DIFFS | 5 DIFFS | 5 DIFFS
profiling | 4 DIFFS | 4 DIFFS | 4 DIFFS
qaos | UNCLEAR | UNCLEAR | UNCLEAR
qpa | PASS | PASS | PASS
radiroot | 13 DIFFS | 13 DIFFS | 13 DIFFS
rcwa | PASS | PASS | PASS
resclasses | PASS | PASS | PASS
scscp | PASS | PASS | PASS
semigroups | PASS | PASS | PASS
simpcomp | PASS | PASS | PASS
smallsemi | PASS | PASS | PASS
spinsym | PASS | PASS | PASS
tomlib | UNCLEAR | UNCLEAR | UNCLEAR
toric | PASS | PASS | PASS
unipot | PASS | PASS | 3 DIFFS
unitlib | CRASH | CRASH | CRASH
utils | PASS | PASS | PASS
wedderga | 2 DIFFS | 5 DIFFS | 3 DIFFS
xmod | PASS | PASS | PASS
xmodalg | PASS | 14 DIFFS | 3 DIFFS