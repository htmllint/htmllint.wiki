There are three ways to use htmllint: directly from javascript, with a
grunt task, or from the command line.

In each case, htmllint does two things:

* Accept options from the user
* Output errors in a readable format.

Although the methods of passing in options are different, you can always
place [[Inline Configurations|inline-configurations]] in an html file to
change the options for that file.


# Javascript
After loading the htmllint npm module, you can simply call it:

```js
var htmllint = require('htmllint');

// Uses a default, global Linter instance.
var output = htmllint(html, opts);

// Equivalently, with a new instance.
var myLinter = new htmllint.Linter();
var output = myLinter.lint(html, opts);
```

The arguments are
* `html`, the html markup to be linted (a string)
* An option object whose keys are option names and whose values are their
  desired values.

The result is a promise. To see its value, use
```js
output.then(function(out) { console.log(out); });
```
or assign it to a variable similarly.

The obtained output is a list of errors. Each error is an object with the
following properties:
* `line`: The line number on which the error starts.
* `column`: The column number on which the error starts.
* `code`: An error code.
* `data`: Additional information for the error code.
* `rule`: The rule that generated the error.


# Grunt ([grunt-htmllint](https://github.com/htmllint/grunt-htmllint))
The input to a grunt task is similar to the javascript input, but it is
built with files, rather than raw html, in mind:
```js
{
  src: ['any file globs here'],
  options: {
    // this object should be the same as the `opts` argument to
    // the htmllint function
  }
}
```

The result of the `htmllint` grunt task should be the same as the command
line output (excluding the output that `grunt` gives out of course).


# Command line ([htmllint-cli](https://github.com/htmllint/htmllint-cli))
Run htmllint on a file using
```sh
$ npm install -g htmllint-cli
$ htmllint file.html [options]
```

Each option to `htmllint` has the form `--key value`, where `key` and
`value` are formatted as in inline configuration (that is, key is an option
name and value is a mostly-JSON encoding of its value).

The `htmllint` command outputs one line per issue raised by the linter, with
a line, column, and error message.
