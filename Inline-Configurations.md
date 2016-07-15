## Inline Configuration in htmllint
Sometimes it is necessary to use different option values for different
parts of an html document. Maybe there is an unavoidable break in style
at some point, or two different teams wrote different sections of the
document, or part of the page is written in an html-like language like svg
that has different linting standards.
Inline configurations allow a user to turn on or off certain options (or
pull in entire presets) at any line while linting.

#### The Format of Inline Configurations
Inline configurations are html comments, but are formatted like
self-closing html tags:
```
<!-- htmllint [key]="[value]" -->
```
In order for an inline configuration to be recognized, it must be an html
comment enclosed with `<!--` and `-->` __and__ begin with the keyword
'htmllint'.

Configurations must also use valid html attribute formatting. An unlimited
number of attributes are allowed in an inline configuration; each option
will be applied in order. Inline configurations only apply to the file
they are located in, and will not roll over to other files.

Values may be quoted using either double or single quotes, or may be left
without quotes if they contain no spaces. In any case, we will refer to
the string, ignoring surrounding quotes, as the "value" to be assigned to
the option.

When setting an [[option|options]], the value can be one of three things:
* A value for the option, encoded in pretty-much-JSON.
* A [preset](https://github.com/htmllint/htmllint/tree/master/lib/presets)
  name, preceded by the character `$`.
* The string `$previous`.

Additionally, we allow
* The name "preset" and a value giving the name of a preset.

These are discussed in the following sections.

#### Option value
To modify a single option, use an attribute with that option's name
and the value you wish to assign to it.

```
Option: tag-bans (disallow certain tags)
Arguments: false or an array

...
<!-- htmllint tag-bans="false" -->   // turn off linting for this rule
...
<!-- htmllint tag-bans="['p','style']" -->   // catch someone using <p> or <style>
...
```

The attribute name must be an existing option name, using `[a-zA-Z0-9]`
and/or the characters `-` and `_` (which are treated interchangeably).
The attribute value must be a JSON object
(for instance `["style", "b", "i"]`, or `false`), with two exceptions:
single quotes are allowed and will be treated like double quotes, and
string values (such as `"crlf"`), do not need to be quoted.

#### Preset name
Instead of supplying a value directly, the user may give the name of a
preset preceded by `$`. This causes that preset's value for the option to
be used.

#### `$previous`
Each option's previous value (if any) is stored, and may be recalled using
the special preset-like name `$previous`. This is useful if an option
should be temporarily disabled or changed, since the value it was at
before being changed is not always easy to determine.

```
Option: tag-bans (disallow certain tags)
Arguments: false or an array

...
<!-- htmllint tag-bans="false" -->   // turn off linting for this rule
...
<!-- htmllint tag-bans="$previous" -->   // go back to previous value
...
```

As a one-level undo, this option is inherently quite limited. Our team
discussed the possibility of a heirarchical undo, and we believe that the
feature would be very rarely needed and difficult to use correctly. In
particular, a group of people working on a large html document would need
to be aware of all of the option resets in the document to ensure that
two do not overlap (thus causing unexpected behavior when the settings
and resettings are mismatched). The `$previous` feature is intended only
for small sections when there is not very much space between an option
value and the reversion.

#### Presets
Sometimes, a user will want to change many options at once.
Supplying the name "preset", along with the name of a preset found in the
[envs](https://github.com/htmllint/htmllint/tree/master/lib/envs) folder,
changes every option to the value specified by that preset (provided the
preset specifies a value for that option).

```
Preset: none (turns off all linting options)
Preset: default (turns on htmllint's default team-picked linting options)

...
<!-- htmllint preset="$none" -->
...
<!-- htmllint preset="$default" -->
...
```
