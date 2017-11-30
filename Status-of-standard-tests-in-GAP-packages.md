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

Please read the following information to ensure that you interpret the build logs properly.

By the *standard test* of a GAP package we denote the test which is specified in the `TestFile` component of the `PackageInfo.g` file. This usually provides a basic test of the package (for example, to check that it works as expected and/or that the manual examples are correct) and should take not more than several minutes. 

The standard test file can either consist of calls of `TestDirectory` or `Test` (in this case, it is common to call it `testall.g`, or be itself a test file, having an extension `.tst` and supposed to be read via `Test`. It is assumed that the latter case occurs if and only if the file contains the substring

    "gap> START_TEST("

(with exactly one space after the GAP prompt).

For packages redistributed with GAP, their standard tests are run by the GAP Group regularly, as a part of the standard GAP test suite. For the efficient testing it is recommended that the test specified in the `PackageInfo.g` file does not produce excessive output.

Packages may contain other test files as well, but those will be not a part of the automated testing. Such tests, which may produce excessive output and/or require substantial runtime, may be placed in some subdirectory (e.g. `extra`) in the `tst` directory of the package, with further instructions on how to run them.

their standard tests are run regularly, as a part of the standard GAP test suite.  
We run standard tests for GAP packages on several Linux and OS X computers in all possible combinations of builds in 32/64-bit mode and with/without GMP support. This table displays only the status for one of these tests, namely in 64-bit mode with GMP support on an 8-core Ubuntu desktop with many dependencies satisfied. It reports test results for the three configurations: with default packages loaded, with no packages loaded except needed by GAP (i.e. when GAP is started with `-A` command line option) and when all packages are loaded using `LoadAllPackages()`.

Because of different approaches to testing, used by different packages, it is not always easy to identify whether an automated test passed or failed. Presently, automated detection works fine if a package uses a single `.tst` file or uses `TestDirectory` to run a collection of tests. Otherwise, one should follow the convention to output a string of a fixed format to indicate the result of the test in the test script along the following lines:

    if testresult then
      Print("#I  No errors detected while testing"\n");
    else
      Print("#I  Errors detected while testing\n");
    fi;

Otherwise, for packages with the test output having neither `########> Diff` markers nor the `"#I  No errors detected while testing"` line, it's not clear whether the test passed or crashed. 
