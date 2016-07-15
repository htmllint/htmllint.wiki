<img src="https://docs.google.com/drawings/d/1ts1scZKStyA-cybkwlKxXLf_4Q9XhRmw4dzRRvhjG1E/pub?w=1398&h=714">
<a href="https://docs.google.com/drawings/d/1ts1scZKStyA-cybkwlKxXLf_4Q9XhRmw4dzRRvhjG1E/pub?w=1398&h=714" target="_blank">Download this image (larger)</a>

The core of htmllint is a big function (`lint` from `lib/linter.js`) that
takes an HTML page and any number of options objects and returns a list of
errors. This work is split into three parts:
* HTML input is split into lines ("shredded") and parsed by htmlparser2.
* The resulting lines and parse tree are fed into rules.
* Meanwhile, options are managed according to user inputs and fed to rules.

## Input processing

#### Parser
The parser (htmlparser2) takes a string containing html and returns a list
of AST nodes. Details about the parser and the structure of AST nodes are
given in [[Parser Output|parser-output]].

#### Lines
The html is also split into lines for rules like `indent-style` and
`line-max-len`.

## Rules
Rules are discussed in more detail in [[Rule Design|rule-design]].

A rule takes a line of html or an AST node, along with an options object,
and returns a list of errors. There are two top-level rules, `dom` and
`line`, which are called directly by the linter (on the entire DOM and the
list of all lines, respectively). All other rules have an `on` property
which specifies which type of element they apply to. These rules must be
called by another rule, which extracts those elements from other elements
that contain them. For some values of `on`, the rule may also specify a
`filter`, which selects which elements it will be called on. For instance,
for a rule that applies to attributes, the `filter` property gives a list
of names, and the rule will be applied only to attributes with those
names.

In this way, rules form a tree in which rules are called by other rules.
Bits of html are passed down the tree, and errors are passed back up and
combined at each node.

The list of rules which are called by each rule (its "subscribers") are
precomputed for efficiency: regardless of the number of total rules, a
given line or DOM element only incurs a performance penalty for the rules
which are actually run on it.

## Options
The options object is updated in a somewhat complicated manner:
* Options passed as arguments are read.
* After parsing, inline configurations are parsed.
* During parsing, the `line` and `dom` rules update `opts` using the
  parsed inline configurations.

This ensures that changes to options are received at the appropriate time
while avoiding excessive computation.

#### Initial options
In addition to the `html` argument to `lint`, any number of objects may
be passed as arguments. These are treated as maps, whose keys are the
names of rules and whose values are their values. They are combined with
each other and the `default` preset to form a set of rules as input.

#### Inline configuration parsing
Each comment in the parsed html is checked for the keyword `htmllint`.
If it matches, it is parsed according to the rules given in
[[Inline Configuration|inline-configurations]]. Parsed configurations
are then stored by ending index in an array for easy access.

#### Option updating
After inline configuration parsing, we have an object that functions
like a generator: calling it with a character index that is greater than
the previous index yields the configuration at that index. This object
is used by the `dom` and `line` rules to generate options which are
passed to the other rules. Since an inline configuration must be a valid
DOM object (and hence cannot be found in the middle of opening and
closing tags), the options do not need to be updated more frequently
than once at the beginning of each DOM node.
