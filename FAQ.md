## What kind of images are supported as sources?

GIF, PNG, and JPEG are supported. All other images should be recoded into that formats.

## What kind of output formats are supported?

PNG or JPEG. See [options.jpeg](./options.jpeg) for more details.

## Are animated images supported?

No.

## Are (semi)transparent images supported?

Yes. Don't forget to set PNG as an output format. See [options.jpeg](./options.jpeg) for more details.

## How to set a quality of a JPEG sprite?

See [options.jpeg](./options.jpeg) for more details.

## Can I create a progressive JPEG?

Yes. See [options.jpeg](./options.jpeg) for more details.

## Can I create a progressive PNG?

No.

## I am missing some fine-tune parameters.

Use post-processing steps to alter the output.

## Can I produce WEBP or JPEG XR slides?

Not directly. Produce a PNG or JPEG, and post-process it to your liking.

## `node-canvas` (a dependency of this plugin) fails to install.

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
