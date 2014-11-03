# User Types

htmllint verifies that html files match certain specifications.
This functionality is useful for almost anyone who writes html; a few
more specific cases are given below.
* A beginner to html wishes to verify that his or her test webpages are
  correct and follow good practice. He will use JavaScript to call htmllinter.
* The leader of a programming team at a company wants to maintain and
  enforce a set of standards for the html documents the team writes. They use Grunt for automation of tasks at will. 
* A hobbyist web programmer or freelancer wants to make sure his or her
  html pages follow current standards, using a highly customizable tool
  to account for his or her personal style decisions. He uses the command line to access npm modules for his work.


# Design Principles

* Follow a specified format for naming rules.
* It should be possible to configure any rule.
* Configurable rules should be highly flexible - meaning everything we can provide, we should provide.


# Requirements (prioritized)

1. The software will be compatible with Grunt and available via npm.
2. Verification of basic HTML5 compliance
    (e.g. matched angle brackets and tags).
3. Verification of essential good practice like providing a source for
    images and quoted attribute values.
4. Verification of style issues like mixed tabs and spaces.
5. Configurability: it should be possible to disable or modify any rule.
6. Ease of configurability: the above should be simple, intuitive, and
    consistent.
7. Completeness of output: Output should include full debugging
    information and give the rule violated as well as the column and
    line number.
8. Ease of reading output: Output should be concise but intuitive.
9. Performance: Should finish small pages (under 100 KB) in under 1
    second.
10. Extendability: Users should be able to add custom tests using
    javascript and without modifying the htmllint source.
 


# Use Cases

## Modes of use
There are three ways to use htmllint: using javascript, using a grunt
task, and using the command line.

In all cases, a general form will be followed:

1. User will select the options.
2. Based on which mode of connection the user chooses (Grunt, JavaScript, Command Line), the user will follow the subheadings below.

### Javascript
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

### Grunt Task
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

### Command line
Run the script provided by htmllint-cli using

```sh
$ npm install -g htmllint-cli
$ htmllint file.html [options]
```

The format of options is given below. The output will be a JSON-encoded
version of the javascript output.

# Options
[[Go to the options|options]]
The set of options for htmllint is stored in a single javascript object.
Each option is a single property of this object; it has a range of
possible values specified below.
If an option is ever assigned a value not in this range, an error will be
given and the linter will halt.

# Option input
### As a function argument
The options argument to `lint` is an object specifying values for
any number of options. If it is omitted or `null` then the value
`{}` is used instead. Each option not specified will be set to its
default value and each other option will be set to the specified value.

For ease of use, presets may be defined by htmllint.
Presets are members of the object `htmllintPresets`.
Each preset is a valid input as the option argument to
`lint`. The function `merge` is also provided.
`merge(o1, o2)`, where `o1` and `o2` are objects, returns
an object with all of the properties of `o2` and all of the
properties of `o1` which are not present in `o2`. Informally,
it overwrites the values in `o1` using those in `o2`.

The following presets are provided. Other presets may be defined.
* `default`: The default values (given in the list of options below).
* `none`: All options are set to `false`.

### With Inline Configurations
__note: this is a functional specification that is not kept up to date. please see__ [[Inline Configurations|inline-configurations]]
Options may be overwritten in the file being linted by using comments of
the following form:

    <!-- htmllint key1="value1" key2="value2" -->
      ...
    <!-- /htmllint -->

If the comment brackets `<!--`, `-->` are replaced with normal
angle brackets `<`, `>` then these comments give a valid html
tag (aside from the unsupported tag name "htmllint").

The given key-value pairs are applied sequentially, in the given order.
Later assignments may overwrite earlier ones within the same tag without
error.

Attributes must be quoted. Attribute values are one of the following:
* A JSON value, such as `false` or `["style", "b", "i"]`.
* A string, differing from JSON because it is not quoted.
* The symbol `$` followed by the name of a preset. In this case, the
  value of that option in the given preset is used.

Options do not allow string arguments such as `"false"` that can be
parsed as valid JSON, so the above types cannot overlap.

Attribute names can be one of the following:
* An option name.
* The name "preset".

If the name is "preset", then the attribute value must be a string.
If the value is a preset, then that preset is applied to the list of
options using `merge`. Otherwise an error is given and linting halts.

### On the command line
Each option to `htmllint` has the form `--key value`, where `key` and
`value` are formatted identically to the html comment form described in
the previous section, and treated identically.

# Output
### In JavaScript
The result of `lint` is a list of objects, each of which has the
following properties:
* `line`: The line number on which the error starts.
* `column`: The column number on which the error starts.
* `msg`: An error message.
* `errcode`: An error code. Error codes will be enumerated and defined
  outside this spec.

### On the command line
The `htmllint` command should output one line per issue raised by 
the linter, where each line is of the format:

```handlebars
{{! this line is a valid handlebars template where the data
object is an issue emitted from the linter }}
({{line}}, {{column}}): {{msg}}
```

### Grunt task
The result of the `htmllint` grunt task should be the same as the 
command line output (excluding the output that `grunt` gives out of
course).
