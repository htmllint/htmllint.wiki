# Decisions
Our decisions and why we made them should go here.

## Project Organization
#### Github
* All the code goes on GitHub, for Version Control.
* We also have the Wiki on Github, to keep it "close to" the code, so to speak.

#### Google Group
* We have a private Google Group for discussion threads on certain functionality.
* It is private so we can feel free to ask any question to one another.
* We are using it over Gitter or Facebook because it allows us to better see the history of conversations.

#### Facebook
* Instant Communication, right to our cell phones. This lets us respond to issues quickly.

#### Website
* The website is the "landing point", so to speak, for our project. It should link to the Wiki pages for more information, since they are easier to create and edit than full web pages on the site.

## Inline Configuration

Our client requested that we include some sort of mechanism for altering the options configuration within an html file.  We were split between two methods of implementing this.  The first was to attach configuration flags to DOM objects, the second was to attach them to sets of lines.
The first option was good because
* It has a one-to-one correlation with calls to rules that have process functions
* you would not have to explicitly close/reset the configuration
It was not good because
* It would be tricky to implement (user could create nested, possibly conflicting configurations)
* Each DOM object the user intends to lint with inline configuration would need to be flagged separately

The second option was good because
* Easier to implement
* Our client wanted it that way
* Because it's a recognizable config pattern to jslint users.

### Further decision on Inline Rules

We decided to not have a close or revert option when we're creating configurations because in a multiuser workflow, adding a new inline configuration would change the behaviour of reverts later in the document, and this might lead to confusion.

## Forking htmlparser2

Our initial proof-of-concept app included a parser as a library.  This was good because
* The parser was fast
* No reinventing the wheel

This was bad because the parser was fast because its output was limited
* We couldn't reliably pull out line numbers
* We couldn't view attribute quotation marks 
* We couldn't implement rules that depended on context
We decided to fork htmlparser2 and not support it as a parser because having more than one parser would have been unwieldy.

## structure of the inline configuration object

In order for the linter to give the rules the information they need, it needs to know the current configuration for all dom objects.  in order to support inline configuration, we need to parse the html for configuration flags. and store all of those configurations.  We talked about doing this two ways - by storing a configuration each time we hit a new configuration flag or by storing diffs and building up the configuration as we traverse the AST and pass nodes to the rules.
* We decided to store diffs and build up the configuration, because it should be more efficient with processing and memory.

## How rules should subscribe/filter ast nodes

Our proof of concept app passed every dom element to every rule.  This created inefficiencies as some rules only apply to certain tags.  We wanted rules to be able to specify which tags should be passed to them.  There were two ways of doing this we discussed - storing this information in the name of the function the rule called and storing this information in a property called filter.
* We decided to store this information in a property because it was cleaner?

## Context of the inline configuration flags

Should we be able to embed config flags within lines or should config flags have their own lines?
* config flags within lines might be useful (examples?  also audience, (would anyone who uses a linter be writing the kind of code this would be useful to support)?)
* if flags have their own lines, figuring out their context is much cleaner.  if we let flags be within lines, we would have to store indices as well as line numbers.
* We aren't sure about this yet.