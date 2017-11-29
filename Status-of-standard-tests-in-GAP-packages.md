Click on the corresponding badge to see the status and build logs for each package:

## Packages ready for the next releases
| for branch | status |
|-------|----|
| `master` | [![Build Status](https://travis-ci.org/gap-system/gap-docker-pkg-tests-master.svg?branch=master)](https://travis-ci.org/gap-system/gap-docker-pkg-tests-master) |
| `stable-4.8` | [![Build Status](https://travis-ci.org/gap-system/gap-docker-pkg-tests-stable.svg?branch=master)](https://travis-ci.org/gap-system/gap-docker-pkg-tests-stable) |

## Packages requiring inspection

| for branch | status |
|------------|--------|
| `master`   | [![Build Status](https://travis-ci.org/gap-system/gap-docker-pkg-tests-master-staging.svg?branch=master)](https://travis-ci.org/gap-system/gap-docker-pkg-tests-master-staging) |
| `stable-4.8` | [![Build Status](https://travis-ci.org/gap-system/gap-docker-pkg-tests-stable-staging.svg?branch=master)](https://travis-ci.org/gap-system/gap-docker-pkg-tests-stable-staging) |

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