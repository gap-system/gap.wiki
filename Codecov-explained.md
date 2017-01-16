We are using [Codecov](https://codecov.io) to produce code coverage reports. This service is quite useful, but unfortunately their documentation sucks. In order to help people interpret its output, I made some graphics with explanations. This all is based on [pull request #1075](https://github.com/gap-system/gap/pull/1075).

[![Codecov pull request comment explained](images/codecov-pr-comment.png)](images/codecov-pr-comment.png)

If you follow the [Current coverage](https://codecov.io/gh/gap-system/gap/pull/1075?src=pr) link, then you can get more detailed information about the coverage changes in the pull request. For me, the most interesting page typically is the one behind the [Compare](https://codecov.io/gh/gap-system/gap/pull/1075/compare) link. There, you are shown a diff with all the changes. New (i.e. added or changed) lines are shown in green, old (i.e. removed or replaced) lines in red. In addition, the leftmost line number column can be coloured with a darker shade of red or green. This indicates whether the line is covered (dark green) or not (dark red) by tests.

[![Codecov compare view explained](images/codecov-compare-view.png)](images/codecov-compare-view.png)
