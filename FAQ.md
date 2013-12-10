### What kind of images are supported as sources?

GIF, PNG, and JPEG are supported. All other images should be recoded into that formats.

### What kind of output formats are supported?

PNG or JPEG. See [options.jpeg](./options.jpeg) for more details.

### Are animated images supported?

No.

### Are (semi)transparent images supported?

Yes. Don't forget to set PNG as an output format. See [options.jpeg](./options.jpeg) for more details.

### How to set a quality of a JPEG sprite?

See [options.jpeg](./options.jpeg) for more details.

### Can I create a progressive JPEG?

Yes. See [options.jpeg](./options.jpeg) for more details.

### Can I create a progressive PNG?

No.

### Can I create SASS/LESS/Stylus file instead of CSS?

Yes. In fact any kind of text format is possible. See [options.template](./options.template)
and [options.templateFile](./options.templateFile) for more details.

You may want to specify [options.cssDest](./options/cssDest) with an appropriate extension,
rather than rely on a default behavior, which uses always `'.css'` extension.

### Generated sprites can be compressed better.

True. Canvas is bad at producing a well-compressed file. I use a post-processing
for that, and other similar things:

- to optimize PNG I run `zopflipng` to losslessly compress the result even further. See
  https://code.google.com/p/zopfli/ for details.
- to optimize JPEG I use `jpegtran`, which is a part of standard tools available
  on Linux, and other platforms. See http://jpegclub.org/jpegtran/ for more details.
- to produce WEBP, I generate PNG, and convert it with `cwebp`, which is readily
  available on Linux, and other platforms. See
  https://developers.google.com/speed/webp/docs/cwebp for more details.
- to produce JPEG XR, I suggest to generate a PNG file, and convert it with
  [ImageMagick](http://www.imagemagick.org/script/formats.php) to JXR.

### I am missing some parameters for fine-tuning.

Use post-processing steps to alter the output.

### Can I produce WEBP or JPEG XR sprites?

Not directly. Produce a PNG or JPEG, and post-process it to your liking.

### Why do I have to use post-processing steps?

`grunt-tight-sprite` does one thing, and it does it well. In order to support
a separation of concerns, it was decided to keep it short and sweet delegating
where possible to other specialized tools.

### How to run external commands as post-processing steps?

It is possible to run shell commands as a part of `grunt` process. Popular plugins
for that are [grunt-exec](https://github.com/jharding/grunt-exec), and
[grunt-shell](https://github.com/sindresorhus/grunt-shell).

### `node-canvas` (a dependency of this plugin) fails to install.

If it fails with this message:

```
flock: ./Release/linker.lock: Bad file descriptor
```

then according to https://github.com/TooTallNate/node-gyp/issues/147
you should simply issue a following command in your terminal before
running install again:

```
export LINK=g++
```

### What layout engine is used?

A special layout engine was designed for this project called
[tight-sprite](https://github.com/uhop/tight-sprite).