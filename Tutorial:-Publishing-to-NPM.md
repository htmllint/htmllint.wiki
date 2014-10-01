If you would like to be able to publish to `npm`, please ask [Coalman](/coalman) to add you as an owner to the npm package. Make sure you send him your username on npm.

Assuming you have been added to the owners for the package and have set up your environment (make sure to run `npm adduser`), you can take the following steps to prepare a new release:

1) Increment the version number in `package.json`. Try to adhere to [semver](http://semver.org/) when changing the version number.
2) Add the changes to the change log to help users understand the important changes.
3) Commit the changes in steps 1 + 2. Then tag this commit with the corresponding version number (for example, version 0.0.1 would be `v0.0.1`).
4) Push this commit to the repo's master branch and make sure it goes through.
5) After pushing this commit, you may the run an `npm publish` and the new version should be uploaded and available on npm.