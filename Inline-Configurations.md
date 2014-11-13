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

There are two types of attributes allowed: [[options|options]] and [presets](https://github.com/htmllint/htmllint/tree/master/lib/envs)  

#### options as attributes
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
Attribute values are one of the following:
* A JSON value: `["style", "b", "i"]`, or `false`.
* A string.
  
#### preset as an attribute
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