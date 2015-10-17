Wat highlights the code snippets it displays based on themes. This highlighting is based on [highlight.js](https://highlightjs.org/), a powerful syntax highlighter; and [Chalk](https://github.com/chalk/chalk), the most popular ANSI coloring library.

When code is run through highlight.js, words are assigned various "classes". All assignable classes [are listed here](https://github.com/dthree/wat/wiki/Themes-|-List-of-Classes).

To add a theme, you'll be creating a `{theme-name}.json` file in [`./config/themes/`](https://github.com/dthree/wat/tree/master/config/themes), which assigns [Chalk ANSI styles](https://github.com/dthree/wat/wiki/Themes-|-List-of-Chalk-Styles) to each class, by language. For example, to make a theme where all comments are `bold` `green` and no other syntax highlighting is applied, you would make the following:

```
{
  "default": {
    "comment": ["green", "bold"]
  }
}
```
The `default` key applies those styles to code blocks of every language unless specified.

If you wanted all Javascript code blocks to be peculiar in having magenta comments, you would add this on:

```
{
  "default": {
    "comment": ["green", "bold"]
  },
  "js": {
    "comment": "magenta"
  }
}
```

[List of supported languages.](https://github.com/isagalaev/highlight.js/tree/master/src/languages)

#### OKay, so where do I get started?

The best way to make a theme is to [copy an existing theme](https://github.com/dthree/wat/tree/master/config/themes), and edit it to your liking.

You can also shamelessly rip off [existing styles](https://highlightjs.org/static/demo/) from highlight.js, and convert [the style's CSS](https://highlightjs.org/static/demo/styles/googlecode.css) to the closest ANSI color matches.

#### I'm done! This is the best style ever!

Great! Submit a Pull Request!