The purpose of a rule is to take some piece of the html document, along
with the current options object, and return a list of errors.

## Mandatory properties
The following properties must be defined in a rule:

### `name` (string)
The name of the rule

### `description` (string)
A description of what the rule does. This property is unrelated to the
message text of errors returned by the rule.

## Rule-specific properties
Exactly one of these properties must be included. Each is a function
which returns a list of errors.

### `scan(line, opts)`
If defined, the rule is a line rule.

### `process(ASTnode, opts)`
If defined, the rule is an element rule. It may define a `filter`
property specifying which AST nodes should be passed to it.
