# Htmllint Functional Specification

##Options
The set of options for htmllint is stored in a single Javascript object.
Each option is a single property of this object; it has a range of
possible values specified below.
If an option is ever assigned a value not in this range, an error will be
given and the linter will halt.
Each object has a default value, specified below.

###Option input
####As a function argument
The options argument to `htmllint` is an object specifying values for
any number of options. If it is omitted or `null` then the value
`{}` is used instead. Each option not specified will be set to its
default value and each other option will be set to the specified value.

For ease of use, presets may be defined by htmllint (none are specified
here). Each preset is a valid input as the option argument to
`htmllint`. The function `merge` is also provided.
`merge(o1, o2)`, where `o1` and `o2` are objects, returns
an object with all of the properties of `o2` and all of the
properties of `o1` which are not present in `o2`. Informally,
it overwrites the values in `o1` using those in `o2`.

####With comments
Options may be overwritten in the file being linted by using comments of
the following form:
    <!-- htmllint key1="value1" key2="value2" -->
      ...
    <!-- /htmllint -->
If the comment brackets `<!--`, `-->` are replaced with normal
angle brackets `<`, `>` then these comments give a valid html
tag (aside from the unsupported tag name "htmllint").

Attributes must be quoted. Attribute values are one of the following:
* A JSON value, such as `false` or `["style", "b", "i"]`.
* A string, differing from JSON because it is not quoted.
Options do not allow string arguments such as `"false"` that can be
parsed as valid JSON, so the above types cannot overlap.

Attribute names can be one of the following:
* An option name.
* The name "preset".
If the name is "preset", then the attribute value must be a string.
If the value is a preset, then that preset is applied to the list of
options using `merge`. Otherwise an error is given and linting halts.

###List of options
Valid option values are listed in bullet points. If no values are
specified, then the option is boolean and has only the valid values
`true` and `false`. If no default is specified, the default
value is `true`.

####indent-style (default "nonmixed")
* "tabs": Only tabs may be used for indentation.
* "spaces": Only spaces may be used for indentation.
* "nonmixed": Either tabs or spaces may be used, but not both
    in the same file.
* "none": No restriction.

####spec-char-escape
If set, special characters must be escaped.

####tag-self-close
Some names are required by the html5 specification to use self-closing
tags. If set, this behavior is enforced.

####tag-name-lowercase
If set, tag names must be lowercase.

####disallowed-tags (default `["style", "b", "i"]`)
The value of this option is a list of strings, each of which is a tag
name. Tags with any of the given names are disallowed.

####disable-inline-style
If set, inline styles may not be used.

####doctype-first
If set, the doctype must be the first element in the file.

####doctype-html5
If set, the doctype must specify html5.

####attr-name-style (default "lowercase")
A format specifier. Attribute names must conform to the given format.

####attr-no-duplication
If set, the same attribute name cannot be repeated for a given tag.

####attr-no-unsafe-chars
If set, unsafe characters may not be used in attribute values. <!---TODO-->

####attr-value-quotes (default "double")
* "double": Attribute values must be quoted using double quotes.
* "single": Attribute values must be quoted using single quotes.
* "quoted": Attribute values must be quoted.
* "none": No restriction.

####attr-value-not-empty
If set, attribute values cannot be empty. <!---TODO "" allowed?-->

####id-unique
If set, values for the `id` attribute may not be duplicated across
elements.

####id-class-ad-disabled
If set, the values for the `id` and `class` attributes may not
use the keyword `ad`.

####id-class-value (default "underscore")
The required format for `id`s and `class`es is
* "underscore": Lowercase and underscore-separated.
* "dash": Lowercase and separated by hyphens.
* "camel": camelCase (or CamelCase).
* "none": No restriction.

####alt-require
If set, the `alt` property must be set for `img` tags.

####src-not-empty
If set, a source must be given for each `img` tag. <!---TODO-->

####href-type (default "none")
* "absolute": All `href` tags must use absolute URLs.
* "relative": All `href` tags must use relative URLs.
* "none": No restriction.

####csslint
If set, scan css sections using csslint.

####jslint
If set, scan javascript sections using jslint.
