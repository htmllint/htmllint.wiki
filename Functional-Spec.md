# The requirements

For the benefit of all those working on the code for this project:

**Our goal is to make an HTML Linter tool with NodeJS and make this linter available through npm.**

## Functional Requirements (Services Needed)
* Compatible with HTML5.
* Compatible with Grunt.
* Every thing must be configurable.

## Usability, Availability Requirements (How Easy It Is)
* Available via npm
* Works with Grunt

## Performance Requirements (Speed, Capacity, Memory)
* Finished in under 1 second
* Goes through all code

## Error Handling Requirements (How to Handle)
* Error includes full debug information on line number of HTML and section of Linter
* Logged

## Interface Requirements (User and Program)
* npm module

## Constraints Requirements (Systems and Tolerances)
* 

## Inverse Requirements (What will it NOT do?)
* Correct HTML (forgiveness)


# Use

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

For ease of use, presets may be defined by htmllint.
Presets are members of the object `htmllintPresets`.
Each preset is a valid input as the option argument to
`htmllint`. The function `merge` is also provided.
`merge(o1, o2)`, where `o1` and `o2` are objects, returns
an object with all of the properties of `o2` and all of the
properties of `o1` which are not present in `o2`. Informally,
it overwrites the values in `o1` using those in `o2`.

The following presets are provided. Other presets may be defined.
* `default`: The default values (given in the list of options below).
* `none`: All options are set to `false`.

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

###List of options
Valid option values are listed in bullet points, or explicitly specified.
If no values are specified, then the option is boolean and has only the
valid values `true` and `false`. If no default is specified, the default
value is `true`.

The value `false` is valid for any option. If used, that option does not
provide restrictions on the html input.

The following values may be used for format specifiers. A format
specifier is a requirement on the form of a string.
* "lowercase": All letters are lowercase.
* "underscore": Lowercase and underscore-separated.
* "dash": Lowercase and separated by hyphens.
* "camel": camelCase (or CamelCase).

####indent-style (default "nonmixed")
* "tabs": Only tabs may be used for indentation.
* "spaces": Only spaces may be used for indentation.
* "nonmixed": Either tabs or spaces may be used, but not both
    in the same file.
* `false`: No restriction.

####indent-num-spaces (default 4)
The value of this option is either `false` or a positive integer. If it
is a number and spaces are used for indentation, then the number of spaces
must be a multiple of that number.

####spec-char-escape
If set, special characters must be escaped.

####tag-self-close
Choose between forcing the optional self-close / in void elements in
html5 (html4 style) or not.  Void elements are defined as `area`, 
`base`, `br`, `col`, `embed`, `hr`, `img`, `input`, `keygen`, `link`,
 `menuitem`, `meta`, `param`, `source`, `track`, and `wbr`.

####tag-name-lowercase
If set, tag names must be lowercase.

####disallowed-tags (default `["style", "b", "i"]`)
The value of this option is a list of strings, each of which is a tag
name. Tags with any of the given names are disallowed.

####disable-inline-style
If set, inline styles (using the `style` attribute) may not be used.

####doctype-first
If set, the doctype must be the first element in the file.

####doctype-html5
If set, the doctype must specify html5.

####attr-name-style (default "lowercase")
A format specifier, or `false`. If set, attribute names must conform to
the given format.

####attr-no-duplication
If set, the same attribute name cannot be repeated for a given tag.

####attr-no-unsafe-chars
If set, unsafe characters may not be used in attribute values.
The unsafe characters are those whose unicode values lie in the ranges
0000-001f, 007f-009f, 00ad, 0600-0604, 070f, 17b4, 17b5,
200c-200f, 2028-202f, 2060-206f, feff, fff0-ffff.

####attr-value-quotes (default "double")
* "double": Attribute values must be quoted using double quotes.
* "single": Attribute values must be quoted using single quotes.
* "quoted": Attribute values must be quoted.
* `false`: No restriction.

####attr-value-not-empty
If set, attribute values cannot be empty. This does not prevent the value
`""`.

####id-unique
If set, values for the `id` attribute may not be duplicated across
elements.

####id-class-ad-disabled
If set, the values for the `id` and `class` attributes may not
use the word "ad".
This rule only restricts cases of the substring "ad" surrounded by
non-alphanumeric characters.

####id-class-value (default "underscore")
A format specifier, or `false`. If set, `id`s and `class`es must fit the
given format.

####alt-require
If set, the `alt` property must be set for `img` tags.

####img-src-not-empty
If set, a source must be given for each `img` tag.

####href-type (default `false`)
* "absolute": All `href` tags must use absolute URLs.
* "relative": All `href` tags must use relative URLs.
* `false`: No restriction.

####csslint
If set, scan css sections using csslint.

####jslint
If set, scan javascript sections using jslint.
