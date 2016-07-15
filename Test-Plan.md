# Testing htmllint

Tests are run through the Gulp build process. They may be found at
[htmllint/test](https://github.com/htmllint/htmllint/tree/master/test).

Tests should be run for each new rule added, as we aim for
**100% test coverage.**

### To run the tests:
* Clone the repository locally. (Click the "clone in desktop" button from
  the htmllint main page.)
* Go to the htmllint folder with a command line.
* Run the command `npm install`, which will download all the dependencies
  (other modules) required for htmllint to run.
* htmllint uses Gulp as its task runner.
  Use the command `gulp test` to run all of the tests.
  It will print the percentage of code covered on completion, and should
  take under 10 seconds.

If you're looking to run htmllint itself, go to
[grunt-htmllint](https://github.com/htmllint/grunt-htmllint)
or any of the other supported interfaces.

## Test architecture
The three subfolders in htmllint/test test different aspects of the
system. Together they test for every possible scenario htmllint could
encounter. Just kidding.

#### functional: Per-rule tests
Each rule ([[not option|rules-versus-options]]) has a corresponding test
in this folder.
Each test exports a list of objects of the following form:
```javascript
module.exports = [
    {
        desc: 'should tell what this part tests',
        input: '<div>Some html to lint</div>',
        opts: { 'option': 'value' },
        output: 1 // The number of errors which should be emitted
    }, {
    // ...
    }
];
```
The script `functional/runner.js` calls the rule using the given input
and options, and signals an error (attached to the description) it the
number of errors returned does not match the number expected.

Since most changes to htmllint focus on a specific option, these test
cases constitute almost all of the tests a typical developer will need to
write.

#### unit: Other unit testing
Unit tests for other parts of htmllint. Tests are run using
[mocha](http://mochajs.org/).

#### fixtures: Test utilities
These files are used during end-to-end testing, which is actually
performed by the tests in the unit folder.
