Type: `String`

Default value: *none*

This option corresponds to [options.template](./options.template), but allows to
specify a template value in an external file.

The alternative way to supply a template is to use [options.template](./options.template).
If both are specified at the same time, `options.template` supersedes `options.templateFile`.

An inline template can be formed in `Gruntfile.js` using an ordinary JavaScript. An external
template can embed arbitrary JavaScript, yet it cannot access variables and functions defined
elsewhere. In order to reduce this limitation, we can use
[options.templateParams](./options.templateParams), which allows to pass an arbitrary object
as a parameter.

See [options.template](./options.template) and [options.templateParams](./options.templateParams)
for more details.
