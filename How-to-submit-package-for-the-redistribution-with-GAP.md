To submit the package for the redistribution with GAP:

* Look at checklist for package authors, currently in the Example package's manual [here](http://www.gap-system.org/Manuals/pkg/example/doc/chapA.html#X84619DEB8161417E). In particular, please provide a short (no longer than several minutes) test specified in the `PackageInfo.g` file to allow automated testing that the package works.

* Validate the  `PackageInfo.g` file of the package using the function [`ValidatePackageInfo`](https://www.gap-system.org/Manuals/doc/ref/chap76.html#X79767C2482FF6F55).

* Establish the package webpage and make the `PackageInfo.g` file available at the appropriate URL there. For packages hosted on GitHub, we suggest is to use [ReleaseTools](https://github.com/gap-system/ReleaseTools) and [GitHubPagesForGAP](https://github.com/gap-system/GitHubPagesForGAP) which allow you to automate creation of the webpage and subsequent routine steps to publish a new release of the package.

* Send to GAP Support the URL of the `PackageInfo.g` file or submit a pull request to add this URL to [currentPackageInfoURLList](https://github.com/gap-system/gap-distribution/blob/master/DistributionUpdate/PackageUpdate/currentPackageInfoURLList) together with a brief information on your package. If the package requires compilation and/or has non-trivial dependencies, please emphasise the necessary details.