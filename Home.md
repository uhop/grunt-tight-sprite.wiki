Welcome to the [grunt-tight-sprite](https://github.com/uhop/grunt-tight-sprite) wiki!

This plugin is a grunt task harness for an efficient sprite packing implemented by [tight-sprite](https://github.com/uhop/tight-sprite) engine, which uses well-known mathematically sound and fully documented algorithms.

Following documentation is available:

- [Getting Started](wiki/Getting-Started) -- describes how to use the plugin.
- [Workflow](wiki/Workflow) -- how to setup a sane workflow with `grunt-tight-sprite`, and why.
- [FAQ](wiki/FAQ) -- you know what FAQ is :-)

All options are documented with multiple examples:

- [options.absolute](wiki/options.absolute) --
  indicates to use an absolute path of a generated sprite image in CSS. Default: `false`.
- [options.background](wiki/options.background) --
  specifies a color to be used as a background. Default: transparent.
- [options.classPrefix](wiki/options.classPrefix) --
  prefix for generated CSS class names. Default: `'sprite_'`.
- [options.cssDest](wiki/options.cssDest) --
  file name for a generated CSS file. Default: the same as `dest`, but with `'.css'` extension.
- [options.includeExt](wiki/options.includeExt) --
  include image file's extension in a generated CSS class name. Default: `false`.
- [options.jpeg](wiki/options.jpeg) --
  object, when specified it generates JPEG, or PNG when `null`. Default: `null` (PNG).
- [options.includePath](wiki/options.includePath) --
  include image file's path in a generated CSS class name. Default: `true`.
- [options.hide](https://github.com/uhop/grunt-tight-sprite/wiki/options.hide) --
  removes a prefix (usually a path) from a generated CSS class name. Default: `""`.
- [options.silent](wiki/options.silent) --
  suppress all informational output to console. Default: `false`.
- [options.template](wiki/options.template) --
  string template to generate individual entries corresponding to original source images
  in a sprite's CSS file.
- [options.templateFile](wiki/options.templateFile) --
  alternative way to specify a template as an external file. Default: none.
- [options.templateParams](wiki/options.templateParams) --
  a way to pass arbitrary parameters to a template. Default: `{}`.

Useful recipes how to improve your sprites even further:

- [Best practices: CSS for sprites](wiki/Recipe:-concise-CSS-templates-for-sprites).
- [Rebuild sprite on demand with `newer`](wiki/Recipe:-rebuild-sprite-on-demand-with-%60newer%60).
- [Rebuild sprite dynamically with `watch`](wiki/Recipe:-rebuild-sprites-dynamically-with-%60watch%60).
- [Compress PNG with zopflipng](wiki/Recipe:-compress-PNG-with-zopflipng).
- [Compress JPEG with jpegtran](wiki/Recipe:-compress-JPEG-with-jpegtran).
- [Compress to WebP](wiki/Recipe:-compress-to-WebP).
- [Serve WebP with nginx conditionally](wiki/Recipe:-serve-WebP-with-nginx-conditionally).
- [Compress to JPEG XR](wiki/Recipe:-compress-to-JPEG-XR).

If you have any questions, do not hesitate to email me. You can open issues for found bugs
or enhancement ideas in [Issues](https://github.com/uhop/grunt-tight-sprite/issues).

Happy sprite hunting!