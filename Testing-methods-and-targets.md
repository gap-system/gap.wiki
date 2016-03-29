# Tests 

This page describes the different test targets I would like to introduce.
It is important that the make targets for tests are exactly the thing that
run on travis, so that contributers who submit pull requests can run these
tests themselves and get consistent results. 

A test target will be a combination of a *suite* and a *level*, where we currently
define two *suites*: core and dist, and three *levels* quick, full, and intense.
Running a test should in the end be as simple as

```
# make test-core-full
```

## Suites

### core

The *core* tests are only permitted to test the core system and only 
rely on core functionality, and `NeededPackage`s. Tests in this category can
only rely on GAP as is installed after cloning the git repository, building
and executing `make bootstrap-pkg-minimal`. 

To test non-reliance on packages, the tests will be run with the `-A` option,
to test that packages do not break core tests, the tests will be run without
the `-A` option. 

### dist

The *dist*ribution tests test GAP as it is distributed, that is with
packages in the `bootstrap-pkg-full` archive. Tests here can rely on
package functionality that is available. Test authors should carefully 
consider moving tests that rely on package functionality to the package
in question.

## Levels

We assume reasonably modern hardware in a laptop (2 cores/4 threads, 
some RAM)

### quick

A single *quick* test should finish within seconds at most, and a
quick test file should not take longer than a minute.
The rationale is that people should be able to run this test target
and not be bothered by it.

### full

A single line in a *full* testfile should finish within minutes, a 
full test file should not take longer than ten minutes.

This should still be quick enough to be run before submitting a pull 
request that changes some major bits.

### intense

An *intense* test can basically take as long as it wants to, and
exercise the system in ways that are not possible with short tests.
These tests will be run on a regular basis (like every week), but 
not as part of CI

### overview
|       | command | file |
| ----- | ------- | ---- | 
| quick | < 2 seconds | < 1 minute |
| full  | < 1 minute | < 5 minutes |
| intense | any      | any      |

