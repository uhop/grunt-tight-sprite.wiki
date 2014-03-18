Type: `Boolean`

Default value: `true`

A boolean value that indicates if an image file's path should be included in a generated CSS class name.

Usually this flag is used when sources include files with the same names but in different folders.
If paths are not included, then generated CSS classes may accidentally collide.

## Examples

All examples below assume following source files:

```
images/icons/16x16/tool.png
images/icons/16x16/help.png
```

### Example #1

Default configuration:

```js
grunt.initConfig({
  tight_sprite: {
    icons: {
      options: {
        hide: "images/icons/"
      },
      src: ["images/icons/**/*.png"],
      dest: "images/icons.png"
    }
  }
})
```

The generated CSS files will include following CSS classes:

```css
.sprite_16x16_tool ...
.sprite_16x16_help ...
```

### Example #2

Exclude image file's path, while generating CSS class names:

```js
grunt.initConfig({
  tight_sprite: {
    icons: {
      options: {
        includePath: false,
        hide: "images/icons/"
      },
      src: ["images/icons/**/*.png"],
      dest: "images/icons.png"
    }
  }
})
```

The generated CSS files will include following CSS classes:

```css
.sprite_tool ...
.sprite_help ...
```
