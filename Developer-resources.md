This page lists various websites, mailing lists etc. useful for GAP developers.

## Version control

We currently use three GitHub organizations to handle GAP related stuff:
- [gap-system](https://github.com/gap-system/) hosts the source code for GAP itself, the main GAP website, and various central utilities
  - owners: Alexander Konovalov, Chris Jefferson, Max Horn, Steve Linton
  - the main GAP source code repository is at <https://github.com/gap-system/gap>
  - the sources for the GAP website are at <https://github.com/gap-system/GapWWW>

- [gap-packages](https://github.com/gap-packages/) hosts repositories for many GAP packages
  - owners: Alexander Konovalov, Chris Jefferson, Max Horn, Steve Linton
  — we list all of them plus some additional hosted elsewhere at <http://gap-packages.github.io/>

- [gap-infra](https://github.com/gap-infra/) hosts repositories used for testing of all GAP packages in various combinations, using Travis
  - owners: Alexander Konovalov, Chris Jefferson, Max Horn, Steve Linton

- [gap-actions](https://github.com/gap-actions/) hosts repositories used for CI testing of GAP and GAP packages
  - owners: Chris Jefferson, Max Horn, Sergio Siccha, Wilf Wilson

## Mailing lists

* GAP development discussion mailing list <gap@gap-system.org> — subscribe at <https://mail.gap-system.org/mailman/listinfo/gap>
* GAP user discussion mailing list <forum@gap-system.org> — subscribe at <https://mail.gap-system.org/mailman/listinfo/forum>
* GAP support mailing list <support@gap-system.org> — subscribe at <https://mail.gap-system.org/mailman/listinfo/support>

## Contributing

* For information on how to contribute see the [CONTRIBUTING.md](https://github.com/gap-system/gap/blob/master/CONTRIBUTING.md).

## Chat and other communication

* Twitter: <https://twitter.com/gap_system>
  - admin: Alexander Konovalov
* Twitter for commit notifications only: <https://twitter.com/gap_commits>
  - admin: Alexander Konovalov
* [Slack](http://slackhq.com) chat discussions around the development and usage of GAP, GAP packages, etc.
  - admins: Alexander Konovalov, Chris Jefferson, Max Horn

## CI

* Our CI is based on GitHub Actions
  * We have [[Slack notifications for GitHub Actions]]

* We also used to use [AppVeyor](https://www.appveyor.com/) and [Travis CI](https://travis-ci.org/) but no more

* [Codecov](https://codecov.io) reports test coverage
  - admins: Max Horn, and in general any GitHub admin (?) of the gap-system GitHub org ??
  — see <https://codecov.io/gh/gap-system/gap> (also [[Codecov explained]])

* [Coveralls](https://coveralls.io) also reports test coverage
  - admins: Max Horn, and in general any GitHub admin (?) of the gap-system GitHub org ??
  - see <https://coveralls.io/github/gap-system/gap>

* [Jenkins](https://jenkins.io): private CI instance run in St Andrews
  - admins: Alexander Konovalov
  - only reachable from within St Andrews network (also via VPN)
  - responsible for many tasks:
    - creates package distribution tarballs
    - triggers Docker image rebuilds on Docker Hub via cron job
    - ...


## Docker

* [Docker Hub](https://hub.docker.com)
  - admins: Alexander Konovalov, Max Horn, Sebastian Gutsche
  - see <https://cloud.docker.com/u/gapsystem/repository/list>
  - source for our Docker images can be found here: <https://github.com/gap-system?q=docker>

* GitHub bot account, for use on Docker: https://github.com/gap-docker-bot


## Miscellaneous

* Website <https://www.gap-system.org>
  - admins: Alexander Konovalov, Max Horn, ...
  - hosted by the University of St Andrews
  - sources at <https://github.com/gap-system/GapWWW>