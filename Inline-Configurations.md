### With Inline Configurations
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