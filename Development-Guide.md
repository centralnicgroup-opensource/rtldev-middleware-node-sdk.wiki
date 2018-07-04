Please read our [Contributing guide lines](https://github.com/hexonet/go-sdk/blob/master/CONTRIBUTING.md) first.

## Requirements

* Installed [GO/GOLANG](https://golang.org/doc/install). Restart your machine after installing GO.
* Installed nodejs/npm and globally installed module `auto-changelog`. We suggest to use [nvm](https://github.com/creationix/nvm). This is only required in case you plan to generate an updated changelog version.

We suggest to use [Visual Studio Code](https://code.visualstudio.com/) with installed plugins for GO/GOLANG Development described [here](https://code.visualstudio.com/docs/languages/go). VS Studio Code will ask you to install some plugins when you start developing e.g.: gopkgs, goreturns, gocode. Just confirm!
If you prefer any other IDE / Editor, it is fine.

## Run Tests and Source Code Validation

By running:
```bash
./scripts/test-go.sh
./scripts/validate-go.sh
```

## Clone your fork

Clone the git repository into your standard go folder structure by  `go get github.com/<username>/go-sdk`.

## Pull Request (PR) Procedure
* fork our project and create a new branch.
* [clone](https://github.com/hexonet/go-sdk/wiki/Development-Guide#clone-your-fork) it and check this branch out
* apply your desired changes / extensions
* [run tests and source code validation](https://github.com/hexonet/go-sdk/wiki/Development-Guide#run-tests-and-source-code-validation)
* commit and push it to remote
* open a pull request (PR)

**We care then about the rest** - no need to worry about things like building current realease and versioning. 

**You can stop here.**

The below sections are just for our reference.
TIA for your PR and thus for your support of this project. As we have further SDKs in other languages, it might take a bit of time to check if we can role out that PR as we want to keep all our SDKs aligned.

## Versioning

We use [SemVer](http://semver.org/) for versioning. For the versions available, see the [tags on this repository](https://github.com/hexonet/go-sdk/tags).

## Releasing

Merge the desired changes in case tests and code validation succeed.
Then create a new tag version by

```bash
git tag -a v1.2.3 master
# please replace the semver version accordingly

git push --tags
# push the tags to remote
```

Create a new release out of that new tag and provide release details about the changes applied in the [git interface](https://github.com/hexonet/go-sdk/releases). In case of breaking changes, describe what has changed and how to migrate.

## Update Changelog

After having changes merged and released, run 

```bash
./scripts/changelog.sh
```

Commit and push the changes. 

## Generate SDK Documentation

Read [here](https://github.com/hexonet/go-sdk/wiki/SDK-Documentation).