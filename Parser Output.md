The parser for htmllint should accept a string and output an array of
structures (DOM objects) of the following form:

```JSON
{
  "location": { "line": <int>, "column": <int> },
  "name": <string>,
  "attrib": <object>,
  "open": <string>,
  "close": <string>,
  "content": [<DOM>],
  "context": <string>
}
```

#### Location
A line and column number (both start at 1).

#### Name
The name given in the open tag.

#### Attrib
A dictionary whose members are the attributes of the DOM object.
For each attribute `key="value"`, `attrib[key] === 'value'`.

#### Open
The string contained between the angle brackets of the opening tag.

#### Close
The string contained between `</` and `>` of the closing tag.
Empty for self-closing tags.

#### Content
A list of DOM objects contained in this DOM object.

#### Context
The string between the last `>` character and the opening `<` of this
tag.

## Representing text
Text is represented by an object with only the `location` and `context`
properties set. `context` gives the text as a raw string.
