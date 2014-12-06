# Test Plan

Tests are run through the Gulp build process.  
Tests can be found at [htmllint/test](https://github.com/htmllint/htmllint/tree/master/test). 

Tests should be run for each new rule added, as we aim for **100% test coverage.** 

### To run the tests:
* Clone the repository locally.(Click the "clone in desktop" button from the htmllint main page.)
* Go to the htmllint folder with a command line.
* run the command `npm install`, which will download all the dependencies (other modules) required for htmllint to run.
* htmllint uses Gulp as its task runner. Use the command `gulp test` to run all of the tests. It will spit out the code coverage when completed (should take < 10 seconds).
  
If you're looking to run htmllint itself, go to [grunt-htmllint](https://github.com/htmllint/grunt-htmllint) or any of the other supported interfaces.