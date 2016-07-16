The purpose of a rule is to take some piece of the html document, along
with the current options object, and return a list of errors.

## Linting properties
`name` and `lint` must be defined in a rule. `end` is optional.

### `name` (string)
The name of the rule.

### `lint(obj, opts)`
`obj` is either a line of text (that is, a string) or an AST node,
although the `line` rule takes the list of all lines rather than a single
line. `opts` is a map from option names to their values. This function
lints the input according to the given options and returns a list of
errors found.

### `end()`
After linting, this function will be called if it exists. It may return
errors, which will be reported as usual. However, none of the rules
currently implemented output errors. They are used simply to reset state
so that linting can be run again safely without rebuilding the rule tree.

## Domain definition
The `on` property is required for all rules except the root rules `dom`
and `line`. The `filter` property is strictly optional.

### `on` (list of strings)
This property defines which elements the rule operates on.

### `filter` (list of strings)
Some types in `on` define a string property of the objects which is used
as a filter. If a rule defines the `filter` property, then it will be
passed only those objects for which this property matches one of the
strings in `filter`.

### Possible domains
The following schematic shows the possible domains, and their `filter`
properties.

* `line` (no filter).
* `dom` are AST objects, filtered by `type`
  (see [[Parser Output|parser-output]]).
  - `tag` are only the objects whose type is "tag", filtered by `name`.
    + `attr` are the attributes of tags, filtered by `name`.

To see how these objects are extracted, look at the correspondingly-named
files `line.js`, `dom.js`, `tag.js`, and `attr.js` in
[lib/rules](https://github.com/htmllint/htmllint/lib/rules).
