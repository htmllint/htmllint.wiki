Although they are related, a rule is not the same thing as an option.
Options may modify the behavior of multiple rules, and rules may depend
on multiple options. Because rules are not exposed to htmllint's users,
the users do not need to know this distinction. But developers should be
aware of it in order to avoid confusion while discussing changes to the
rules or options.

Options are the things that users can set. They are listed on
[[this page|options]] and each controls a specific aspect of htmllint's
behavior. Some options, like `id-class-style`, apply to more than one kind
of object, but the goal in creating options is to be as logically coherent
to the user as possible.

Rules are the scripts located in `lib/rules`. Typically each deals with a
specific type of element, as indicated by its `on` and `filter` attributes
(see [[Rule Design|rule-design]]). However, there are frequently multiple
rules that apply to the same kind of element (for instance, `img-req-src`
and `img-req-alt`). Overall, rules are organized to make development as
easy as possible. They are separated as much as possible, and combined if
processing can be shared between two similar tasks. Option values are
passed to rules via the second argument to `module.exports.lint`, which
is usually labelled `opts`.

Frequently rules are named after the dominant option that controls them,
and in fact it took a while for the htmllint team to realize that options
should be logically separate from rules. It is generally safe to mix up
rules and options in the cases where there is a one-to-one correspondence,
such as `spec-char-escape`.
