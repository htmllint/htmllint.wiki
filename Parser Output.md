The parser for htmllint should accept a string and output an array of
structures (DOM objects) of the following form:

```JSON
{
  "location": { "line": <int>, "column": <int> },
  "name": <string>,
  "attrib": <object>,
  "parent": <DOM>,
  "open": <string>,
  "close": <string>,
  "content": [<DOM>],
  "prev": <string>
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

#### Prev
The string between the last `>` character and the opening `<` of this
tag.

## Representing text
Text is represented by an object with only the `location` and `context`
properties set. `prev` gives the text as a raw string.

# Example input and output
Input:
```html
<body prop="value" prop2='val'><div id="Hello, World!">
  Some text</dIv>
  <div>abcd<b/>efgh</div>
</body>
```

Output:
```javascript
body = {
  location: { "line": 1, "column": 1 },
  name: "body",
  attrib: { prop: "value", prop2: "val" },
  parent: null,
  open: "body prop=\"value\" prop2='val'",
  close: "body",
  content: [div1, div2],
  prev: ""
};

div1 = {
  location: { "line": 1, "column": 33 },
  name: "div",
  attrib: { id: "Hello, World!" },
  parent: body,
  open: 'div id="Hello, World!"',
  close: "dIv",
  content: [text1],
  prev: ""
};

div2 = {
  location: { "line": 3, "column": 3 },
  name: "div",
  attrib: {},
  parent: body,
  open: "div",
  close: "div",
  content: [btag, text2],
  prev: "\n  "
};

text1 = {
  location: { "line": 2, "column": 3 },
  prev: "\n  Some text"
};

btag = {
  location: { "line": 3, "column": 12 },
  name: "b",
  attrib: {},
  parent: body,
  open: "b",
  prev: "abcd"
};

text2 = {
  location: { "line": 2, "column": 16 },
  prev: "efgh"
};
```
