Please read our [Contributing guide lines](https://github.com/hexonet/node-sdk/blob/master/CONTRIBUTING.md) first.

## Requirements

* Installed nodejs/npm. We suggest to use [nvm](https://github.com/creationix/nvm).

We suggest to use [Visual Studio Code](https://code.visualstudio.com/) with installed plugins for javascript Development described [here](https://code.visualstudio.com/docs/languages/javascript).
If you prefer any other IDE / Editor, it is fine.

## Pull Request (PR) Procedure

Mark your PR as `Work in Progress` if you're still working on things.
This can be achieved by prefixing your PR title with `WIP`.

* fork our project and create a new branch. forking is only required for external developers.
* clone it and check this branch out
* apply your desired changes / extensions
* commit and push it to remote. Please follow [these format rules](https://github.com/angular/angular.js/blob/master/DEVELOPERS.md#-git-commit-guidelines).  We suggest to use [commitizen](https://github.com/commitizen/cz-cli/blob/master/README.md).
* open a pull request (PR) - check results of Travis CI. There are possibly Code issues you can correct.

**We care then about the rest** - no need to worry about things like building current release and versioning. 

**You can stop here.**

The below sections are just for our reference.
TIA for your PR and thus for your support of this project. As we have further SDKs in other languages, it might take a bit of time to check if we can role out that PR as we want to keep all our SDKs aligned.

## Versioning

We use [SemVer](http://semver.org/) for versioning. For the versions available, see the [tags on this repository](https://github.com/hexonet/node-sdk/tags). New version numbers will be set automatically through npm module `semantic-release` which is part of our CI/CD.

## Releasing

Our Travis CI integration cares about checking the PR for issues.
If all looks fine, please care about rebasing to current HEAD of master branch.
Now you can merge the PR into master branch.
Travis CI and semantic-release care about releasing and uploading.
This also includes automatic update of changelog and source code documentation.