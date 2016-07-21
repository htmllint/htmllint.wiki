There are three ways to use htmllint: using javascript, using a grunt
task, and using the command line.

In all cases, a general form will be followed:

1. User will select the options.
2. Based on which mode of connection the user chooses (Grunt, JavaScript, Command Line), the user will follow the subheadings below.

## Javascript
After loading the htmllint npm module, you can simply call it:

```javascript
var htmllint = require('htmllint');

// uses a default, global linter instance
var output = htmllint(html, opts);
// this is also functionally equivalent
var myLinter = new htmllint.Linter();
var output = myLinter.lint(html, opts);
```

whose arguments are the html file to be linted (a string) and an option
object (see below). The result is a list of errors; an exact definition
is given below in the results section.

### Output
The result of `lint` is a list of objects, each of which has the
following properties:
* `line`: The line number on which the error starts.
* `column`: The column number on which the error starts.
* `msg`: An error message.
* `errcode`: An error code. Error codes will be enumerated and defined
  outside this spec.


## Grunt Task
The grunt task should follow the javascript mode of use closely. The 
configuration for the grunt task should be as follows:

```js
{
  src: ['any file globs here'],
  options: {
    // this object should be the same as the `opts` argument to 
    // the htmllint function
  }
}
```

### Output
The result of the `htmllint` grunt task should be the same as the 
command line output (excluding the output that `grunt` gives out of
course).

## Command line
Run the script provided by htmllint-cli using

```sh
$ npm install -g htmllint-cli
$ htmllint file.html [options]
```

The format of options is given below. The output will be a JSON-encoded
version of the javascript output.

### Options
Each option to `htmllint` has the form `--key value`, where `key` and
`value` are formatted identically to the html comment form described in
the previous section, and treated identically.

### Output
The `htmllint` command should output one line per issue raised by 
the linter, where each line is of the format:

```handlebars
{{! this line is a valid handlebars template where the data
object is an issue emitted from the linter }}
({{line}}, {{column}}): {{msg}}
```
