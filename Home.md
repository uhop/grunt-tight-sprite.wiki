Welcome to the [grunt-tight-sprite](https://github.com/uhop/grunt-tight-sprite) wiki!

This plugin is a grunt task harness for an efficient sprite packing implemented by [tight-sprite](https://github.com/uhop/tight-sprite) engine, which uses well-known mathematically sound and fully documented algorithms.

Following documentation is available:

- [Getting Started](wiki/Getting-Started) -- describes how to use the plugin.
- [Workflow](wiki/Workflow) -- how to setup a sane workflow with `grunt-tight-sprite`, and why.
- [FAQ](wiki/FAQ) -- you know what FAQ is :-)

All available options documented with multiple examples:

- General options:
  - [options.silent](wiki/options.silent)
    suppresses all informational output to console. Default: `false`.
  - [options.cssDest](wiki/options.cssDest) is a file name for a generated CSS file.
    Default: the same as `dest`, but with `'.css'` extension.
  - [options.jpeg](wiki/options.jpeg) is an object, when specified it generates JPEG,
    or PNG when `null`. Default: `null` (PNG).
  - [options.background](wiki/options.background) specifies a color to be used as a background.
    Default: *transparent*.
- CSS generation options:
  - [options.absolute](wiki/options.absolute) indicates to use an absolute path of
    a generated sprite image in CSS. Default: `false`.
  - Control CSS class names:
    - [options.classPrefix](wiki/options.classPrefix) is a prefix for generated CSS class names.
      Default: `'sprite_'`.
    - [options.includeExt](wiki/options.includeExt) includes image file's extension in
      a generated CSS class name. Default: `false`.
    - [options.includePath](wiki/options.includePath) includes image file's path in
      a generated CSS class name. Default: `true`.
    - [options.hide](https://github.com/uhop/grunt-tight-sprite/wiki/options.hide)
      removes a prefix (usually a path) from a generated CSS class name. Default: `""`.
    - [options.dotSeparator](wiki/options.dotSeparator) is a string, which is used
      to replace `.` symbols in path names before creating a CSS class name.
      Default: `"_"`.
    - [options.pathSeparator](wiki/options.pathSeparator) is a string, which is used
      to replace `/` or `\` symbols (depends on user's platform) in path names
      before creating a CSS class name. Default: `"_"`.
- Template-related options:
  - [options.fragment](wiki/options.fragment) treats template as a fragment for individual
    images, when set, and as a complete sprite CSS template otherwise. Default: `true`.
  - [options.templateFile](wiki/options.templateFile) is a name of an external file
    with a template to generate a custom CSS file. Default: *none*.
  - [options.templateParams](wiki/options.templateParams) offers a way to pass
    arbitrary parameters to a template. Default: `{}`.
  - **deprecated since 0.2.0:** [options.template](wiki/options.template) is a string template
    to generate sprite's CSS file.

Useful recipes (how to improve your sprites even further):

- [Best practices: CSS for sprites](wiki/Recipe:-concise-CSS-templates-for-sprites).
- [Rebuild sprite on demand with `newer`](wiki/Recipe:-rebuild-sprite-on-demand-with-newer).
- [Rebuild sprite dynamically with `watch`](wiki/Recipe:-rebuild-sprite-dynamically-with-watch).
- [Compress PNG with zopflipng](wiki/Recipe:-compress-PNG-with-zopflipng).
- [Compress JPEG with jpegtran](wiki/Recipe:-compress-JPEG-with-jpegtran).
- [Compress to WebP](wiki/Recipe:-compress-to-WebP).
- [Serve WebP with nginx conditionally](wiki/Recipe:-serve-WebP-with-nginx-conditionally).
- [Compress to JPEG XR](wiki/Recipe:-compress-to-JPEG-XR).

If you have any questions, do not hesitate to email me. You can open issues for found bugs
or enhancement ideas in [Issues](https://github.com/uhop/grunt-tight-sprite/issues).

Happy sprite hunting!