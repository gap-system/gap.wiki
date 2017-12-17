Click on the corresponding badge to see the status and build logs for each package in three scenarios: when GAP is started with no packages (except required to run GAP); with default set of packages; and with all available packages loaded.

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

The standard test file can either consist of calls of `TestDirectory` or `Test` (in this case, it is common to call it `testall.g`), or be itself a test file, having an extension `.tst` and supposed to be read via `Test`. It is assumed that the latter case occurs if and only if the file contains the substring

    "gap> START_TEST("

(with exactly one space after the GAP prompt).

For packages redistributed with GAP, their standard tests are run by the GAP Group regularly, as a part of the standard GAP test suite. For the efficient testing it is recommended that the test specified in the `PackageInfo.g` file does not produce excessive output.

Packages may contain other test files as well, but those will be not a part of the automated testing. Such tests, which may produce excessive output and/or require substantial runtime, may be placed in some subdirectory (e.g. `extra`) in the `tst` directory of the package, with further instructions on how to run them.

Because of different approaches to testing, used by different packages, it is not always easy to identify whether an automated test passed or failed. Presently, automated detection works fine if a package uses a single `.tst` file or uses `TestDirectory` to run a collection of tests. Otherwise, one should follow the convention to output a single string of a fixed format to indicate that the test had been finished, along the following lines:

    if testresult then
      Print("#I  No errors detected while testing"\n");
    else
      Print("#I  Errors detected while testing\n");
    fi;

If these rules are not followed, for packages with the test output having neither `########> Diff` markers nor the `"#I  No errors detected while testing"` line, it's not clear whether the test passed or crashed (for example, it could happen that its compilation failed or it crashed in the middle of the test).

# Package tests in the master branch

In addition to tests on Travis CI (reflecting the status of packages in archives `packages-master.tar.gz` and `packages-stable-4.8.tar.gz`), the table below reports the status of package tests for package versions as in the table [here](https://github.com/gap-system/gap/wiki/Status-of-standard-tests-in-GAP-packages), performed in a 64-bit build of GAP master branch on Linux.

Package name | default | no packages | all packages
| --- | --- | --- | --- |
ace | PASS | PASS | PASS
alnuth | PASS | PASS | PASS
anupq | PASS | PASS | PASS
atlasrep | 35 DIFFS | 37 DIFFS | 35 DIFFS
automgrp | PASS | PASS | PASS
browse | 35 DIFFS | 35 DIFFS | 35 DIFFS
circle | PASS | PASS | PASS
cohomolo | PASS | PASS | PASS
congruence | PASS | PASS | PASS
crime | CRASH | CRASH | CRASH
crisp | PASS | PASS | PASS
crypting | PASS | PASS | PASS
ctbllib | 14 DIFFS | 14 DIFFS | 14 DIFFS
cubefree | PASS | PASS | PASS
cvec | PASS | PASS | PASS
digraphs | PASS | PASS | PASS
example | PASS | PASS | PASS
factint | PASS | PASS | PASS
fga | UNCLEAR | UNCLEAR | UNCLEAR
fining | PASS | PASS | PASS
float | PASS | PASS | PASS
forms | PASS | PASS | PASS
fplsa | PASS | PASS | PASS
fr | 1 DIFFS | 1 DIFFS | 7 DIFFS
gbnp | 1 DIFFS | 1 DIFFS | 3 DIFFS
genss | PASS | PASS | PASS
grape | PASS | PASS | PASS
groupoids | CRASH | CRASH | CRASH
guarana | 6 DIFFS | 6 DIFFS | 6 DIFFS
guava | PASS | PASS | PASS
hap | PASS | PASS | PASS
hapcryst | 9 DIFFS | 9 DIFFS | 9 DIFFS
happrime | UNCLEAR | UNCLEAR | UNCLEAR
help | PASS | PASS | PASS
idrel | PASS | PASS | PASS
intpic | PASS | PASS | PASS
irredsol | PASS | PASS | PASS
json | PASS | PASS | PASS
kan | 8 DIFFS | 8 DIFFS | 8 DIFFS
laguna | PASS | PASS | PASS
linboxing | NOT LOADED | NOT LOADED | NOT LOADED
loops | UNCLEAR | UNCLEAR | UNCLEAR
lpres | PASS | PASS | PASS
modisom | 5 DIFFS | 5 DIFFS | 5 DIFFS
normalizinterface | PASS | PASS | PASS
nq | PASS | PASS | 3 DIFFS
numericalsgps | PASS | PASS | PASS
openmath | PASS | PASS | PASS
orb | PASS | PASS | PASS
patternclass | PASS | PASS | PASS
permut | PASS | PASS | PASS
polenta | PASS | PASS | PASS
polycyclic | UNCLEAR | UNCLEAR | UNCLEAR
polymaking | 5 DIFFS | 5 DIFFS | 5 DIFFS
primgrp | PASS | PASS | PASS
profiling | 6 DIFFS | 6 DIFFS | 6 DIFFS
qaos | UNCLEAR | UNCLEAR | UNCLEAR
qpa | PASS | PASS | PASS
radiroot | UNCLEAR | UNCLEAR | UNCLEAR
rcwa | PASS | PASS | PASS
resclasses | PASS | PASS | PASS
scscp | PASS | PASS | PASS
semigroups | CRASH | CRASH | CRASH
sgpviz | PASS | PASS | 5 DIFFS
simpcomp | 1 DIFFS | 1 DIFFS | 1 DIFFS
smallgrp | PASS | PASS | 5 DIFFS
smallsemi | PASS | PASS | PASS
spinsym | PASS | PASS | PASS
tomlib | UNCLEAR | UNCLEAR | UNCLEAR
toric | PASS | PASS | PASS
unipot | 10 DIFFS | 10 DIFFS | 10 DIFFS
unitlib | 1 DIFFS | 1 DIFFS | 1 DIFFS
utils | PASS | PASS | PASS
uuid | 1 DIFFS | 1 DIFFS | 1 DIFFS
wedderga | PASS | 11 DIFFS | 1 DIFFS
xmod | PASS | PASS | PASS
xmodalg | 5 DIFFS | 14 DIFFS | 7 DIFFS
zeromqinterface | CRASH | CRASH | CRASH

# Package tests in the stable branch

Another table reports the status of package tests for package versions as in the table [here](https://github.com/gap-system/gap/wiki/Status-of-standard-tests-in-GAP-packages), performed in a 64-bit build of GAP stable-4.8 branch on Linux.

Package name | default | no packages | all packages
| --- | --- | --- | --- |
ace | PASS | PASS | PASS
alnuth | PASS | PASS | PASS
anupq | PASS | PASS | PASS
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
example | CRASH | CRASH | CRASH
factint | PASS | PASS | PASS
fga | UNCLEAR | UNCLEAR | UNCLEAR
fining | PASS | PASS | PASS
float | NOT LOADED | NOT LOADED | NOT LOADED
forms | PASS | PASS | PASS
fplsa | PASS | PASS | PASS
fr | 3 DIFFS | 3 DIFFS | 4 DIFFS
gbnp | 1 DIFFS | 1 DIFFS | 3 DIFFS
genss | PASS | PASS | PASS
grape | PASS | PASS | PASS
groupoids | PASS | PASS | PASS
guarana | 6 DIFFS | 6 DIFFS | 6 DIFFS
guava | PASS | PASS | PASS
hap | 1 DIFFS | 1 DIFFS | 1 DIFFS
hapcryst | 9 DIFFS | 9 DIFFS | 9 DIFFS
happrime | UNCLEAR | UNCLEAR | UNCLEAR
help | PASS | PASS | PASS
idrel | PASS | PASS | PASS
intpic | PASS | PASS | PASS
irredsol | PASS | PASS | PASS
json | PASS | PASS | PASS
kan | PASS | PASS | PASS
laguna | PASS | PASS | PASS
linboxing | NOT LOADED | NOT LOADED | NOT LOADED
loops | UNCLEAR | UNCLEAR | UNCLEAR
lpres | PASS | PASS | PASS
modisom | PASS | PASS | PASS
normalizinterface | PASS | PASS | PASS
nq | PASS | PASS | PASS
numericalsgps | PASS | PASS | PASS
openmath | PASS | PASS | PASS
orb | PASS | PASS | PASS
patternclass | PASS | PASS | PASS
permut | PASS | PASS | PASS
polenta | PASS | PASS | PASS
polycyclic | 9 DIFFS | 9 DIFFS | 9 DIFFS
polymaking | 5 DIFFS | 5 DIFFS | 5 DIFFS
profiling | 4 DIFFS | 4 DIFFS | 4 DIFFS
qaos | UNCLEAR | UNCLEAR | UNCLEAR
qpa | PASS | PASS | PASS
radiroot | UNCLEAR | UNCLEAR | UNCLEAR
rcwa | PASS | PASS | PASS
resclasses | PASS | PASS | PASS
scscp | PASS | PASS | PASS
semigroups | NOT LOADED | NOT LOADED | NOT LOADED
sgpviz | PASS | PASS | PASS
simpcomp | PASS | PASS | PASS
smallsemi | PASS | PASS | PASS
spinsym | PASS | PASS | PASS
tomlib | UNCLEAR | UNCLEAR | UNCLEAR
toric | PASS | PASS | PASS
unipot | PASS | PASS | 3 DIFFS
unitlib | PASS | PASS | PASS
utils | PASS | PASS | PASS
wedderga | 3 DIFFS | 13 DIFFS | 3 DIFFS
xmod | PASS | PASS | PASS
xmodalg | PASS | 14 DIFFS | 3 DIFFS