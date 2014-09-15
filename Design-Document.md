## Architecture

<img src="https://docs.google.com/drawings/d/1ts1scZKStyA-cybkwlKxXLf_4Q9XhRmw4dzRRvhjG1E/pub?w=1398&amp;h=714">
<a href="https://docs.google.com/drawings/d/1ts1scZKStyA-cybkwlKxXLf_4Q9XhRmw4dzRRvhjG1E/edit" target="_blank">See a larger version on Google Draw</a>

## Decomposition

### Modules

#### grunt-htmllint

This is a plugin for the grunt task runner that enables htmllint to be run as a grunt task and be configured in a `gruntfile.js`.

#### htmllint

htmllint takes options objects and html files from input modules and reports a list of errors in a form defined by [[Parser Output|parser-output]]

##### parser

The parser takes a string containing html and returns a list of AST nodes. The structure of an AST node is given in [[Parser Output|parser-output]].

##### rules

A rule takes lines of html or AST nodes and an options object and specifies error codes to throw.  It is called by the parser.  The structure of a rule is given in [[rule-design]].

### Processes

This project runs exclusively on a single node.js process (without clustering). Due to the threading model of node.js, there is a single thread.

### Data

This project may take persistent data, but it doesn’t use and create it internally. The core htmllint module takes html and a config, which may come from a persistent data store but could come from any number of places.

## Detailed Module Definitions

Refer to the [[API-doc]]

## Detailed Data Definitions



## Design Decisions
Refer to [[Design Decisions|Decisions]]