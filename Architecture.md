
<img src="https://docs.google.com/drawings/d/1ts1scZKStyA-cybkwlKxXLf_4Q9XhRmw4dzRRvhjG1E/pub?w=1398&amp;h=714">

The model above is a data flow architecture. `htmllint` can be run in a few different ways, but the core module will take a configuration (json) and a string or stream of html. The html will be fed into an html parser (creating a parse tree). This parse tree will then be fed to a series of rules that check the dom for certain errors. These errors are aggregated and returned as the output of the core module.