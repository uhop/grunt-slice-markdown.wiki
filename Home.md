# Plugin 0.2.x options

*For old 0.1.x options see [old docs](./Docs\ for\ 0.1.x).*

## `splitter`

Regular expression to split a markdown file on individual segments. By default it splits by horizontal rules as defined in the official documentation: [horizontal rules](http://daringfireball.net/projects/markdown/syntax#hr).

Default: `/^(?:\-(?:\s*\-){2,})|(?:_(?:\s*_){2,})|(?:\*(?:\s*\*){2,})\s*$/gm`

## `attributes`

Regular expression to detect and extract optional HTML attributes from a segment for its container. By default it is a line starting with `::` &mdash; everything after that in line is considered a verbatim string of attributes. If omitted, an empty string is used.

Default: `/^(?:\r?\n)*::\s+(.*?)\s*\r?\n/`

## `templateFile`

Path to a template file, which is interpreted as JST popularized by [underscore.template](http://underscorejs.org/#template) and [lodash.template](https://lodash.com/docs#template). Internally the plugin uses [Lo-Dash](https://lodash.com/)'s implementation.

Default: `resources/template.jst`, which is defined as

```html
<!DOCTYPE html>
<html lang="en">
  <head>
    <meta charset="utf-8" />
    <title><%= params.title || "Created with grunt-slice-markdown" %></title>
  </head>
  <body>
    <article>
    <% sections.forEach(function(section){ %>
      <section <%= section.attributes %>><%= section.content %></section>
    <% }); %>
    </article>
  </body>
</html>
```

It is assumed that individual projects will use the default only for testing purposes, and will always supply their own template file to generate whatever text they need. You can find simple examples of different templates in `tests/`.

## `templateOptions`

Object, which defines options passed to [lodash.template](https://lodash.com/docs#template), when it instantiates a template. See [lodash.template](https://lodash.com/docs#template) documentation for more details.

As an example, it is possible to redefine delimiters to use something truly custom.

Default: `{}`.

## `templateParams`

Object, which is passed to a template as `params`. Can be anything.

Default: `{}`.

## `markdownItOptions`

Object, which governs behavior of a Markdown processor. Internally the plugin uses [markdown-it](https://github.com/markdown-it/markdown-it). See its documentation for more details.

For convenience, a number of useful plugins is included, as well as a custom tag to wrap an arbitrary text in a container with user-specified CSS classes. Read all about it in [how markdown-it is used](markdown-it\ details).

Default: `{html: true, typographer: true}`.

# Template parameters

When instantiating a template with a segment, two parameters are passed down with following names:

* `sections` is an array of objects describing individual sections. Each object has two properties:
  * `attributes` is a string of optional attributes extracted by plugin (see above the corresponding option). It is an empty string, when unspecified.
  * `content` is a string, which holds a literal text of a segment.
* `params` is a custom object passed to the plugin as an option (see above).
