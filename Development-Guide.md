Please read our [Contributing guide lines](https://github.com/hexonet/node-sdk/blob/master/CONTRIBUTING.md) first.

## Requirements

* Installed nodejs/npm and globally installed module `auto-changelog`. We suggest to use [nvm](https://github.com/creationix/nvm). This module is only required in case you plan to generate an updated changelog version.

We suggest to use [Visual Studio Code](https://code.visualstudio.com/) with installed plugins for javascript Development described [here](https://code.visualstudio.com/docs/languages/javascript).
If you prefer any other IDE / Editor, it is fine.

## Run Tests and Source Code Validation

By running `npm test`.
Source Code validation is up to now covered through the IDE itself using plugins for linting and beautifying.
See [.jsbeautifyrc](https://github.com/hexonet/node-sdk/blob/master/.jsbeautifyrc) and [.jshintrc](https://github.com/hexonet/node-sdk/blob/master/.jshintrc).

## Pull Request (PR) Procedure
* fork our project and create a new branch.
* clone it and check this branch out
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
Make sure you're logged in via npm. Then release a new version by

```bash
npm version (major|minor|patch)
# use major for breaking release changes
# use minor for new / reviewed features and functionality
# use patch for bugfix releases

npm publish
```

Provide release details about the changes applied in the [git interface](https://github.com/hexonet/go-sdk/releases). In case of breaking changes, describe what has changed and how to migrate.

## Update Changelog

Changelog will be updated within the release process.

## Generate SDK Documentation

[SDK Documentation](https://github.com/hexonet/node-sdk/wiki/SDK-Documentation) will be updated within the release process.