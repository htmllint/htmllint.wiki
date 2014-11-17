## Using Inline Configurations with htmllint
inline configuration is a wonderful part of the linting process that allows a user to turn on or off certain options (or pull in entire presets) at any line of their linted code.
inline configurations can be used to stop generating linting areas from sections of your html that you know will not conform to normal html standards.

#### The Format of Inline Configurations
Inline configurations are recognized as a hybrid comment/html element, like so:
```
<!-- htmllint [key]="[value]" -->
```
In order for an inline configuration to be recognized, it must be a comment with `<!--` and `-->` at each side __and__ have 'htmllint' at the start.

It must also use valid html attribute formatting. An unlimited number of attributes are allowed in an inline  configuration. Each option will be applied in order. Also, inline configurations only apply to the file they are located in, they will not role over to other files.

Values may be quoted using either double or single quotes, or may be left without quotes if they contain no spaces. In any case, we will refer to the string ignoring surrounding quotes as the "value" to be assigned to the option.

The value can be one of three things:
* An [[option|options]].
* A [preset](https://github.com/htmllint/htmllint/tree/master/lib/presets) name, preceded by the character `$`.
* The string `$previous`.
These are discussed in the following sections.

#### Options
To modify a single option, use that option name followed by the quoted attribute value.
```
Option: tag-bans (disallow certain tags)
Arguments: false or an array

...
<!-- htmllint tag-bans="false" -->   // turn off linting for this rule
...
<!-- htmllint tag-bans="['p','style']" -->   // catch someone using <p> or <style>
...
```
The attribute name must be an option name, using `[a-zA-Z0-9]` and/or the characters `-` and `_`.
The attribute value must be a JSON object (for instance `["style", "b", "i"]`, or `false`), with some exceptions.
First, single quotes are allowed and will be replaced with double quotes.
Next, if the value is a string (such as `"crlf"`), it does not need to be quoted.

#### Presets
Sometimes, a user will want to change many options at once. By supplying a preset name mapping to a preset found at the [envs](https://github.com/htmllint/htmllint/tree/master/lib/envs) folder, the user can change all options present to the values in that preset.

```
Preset: none (turns off all linting options)
Preset: default (turns on htmllint's default team-picked linting options)

...
<!-- htmllint preset="$none" -->
...
<!-- htmllint preset="$default" -->
...
```

You must supply the symbol `$` followed by the name of a preset.

#### `$previous`
An option may be given the value `$previous` to reset its value to the value it had before the last time it was changed. Only a single value is kept, so there is no way to restore an option's value after multiple updates to that option.
