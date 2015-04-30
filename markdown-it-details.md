# `markdown-it` details

## Options

If options are supplied as `markdownItOptions` object, it is used as is (see [markdown-it](https://github.com/markdown-it/markdown-it) to learn details). Otherwise, a following default object is used:

```js
{
  html: true,
  typographer: true
}
```

## List of used plugins

Following `markdown-it` plugins are included with default parameters:

* [markdown-it-abbr](https://www.npmjs.com/package/markdown-it-abbr)
* [markdown-it-checkbox](https://www.npmjs.com/package/markdown-it-checkbox)
* [markdown-it-deflist](https://www.npmjs.com/package/markdown-it-deflist)
* [markdown-it-emoji](https://www.npmjs.com/package/markdown-it-emoji)
* [markdown-it-footnote](https://www.npmjs.com/package/markdown-it-footnote)
* [markdown-it-highlightjs](https://www.npmjs.com/package/markdown-it-highlightjs)
* [markdown-it-ins](https://www.npmjs.com/package/markdown-it-ins)
* [markdown-it-mark](https://www.npmjs.com/package/markdown-it-mark)
* [markdown-it-math](https://www.npmjs.com/package/markdown-it-math)
* [markdown-it-smartarrows](https://www.npmjs.com/package/markdown-it-smartarrows)
* [markdown-it-sub](https://www.npmjs.com/package/markdown-it-sub)
* [markdown-it-sup](https://www.npmjs.com/package/markdown-it-sup)
* [markdown-it-video](https://www.npmjs.com/package/markdown-it-video)

## How to add CSS classes

It is very important to style a presentation just so, and when using HTML, the only proper way to style text is to use CSS. Unfortunately a vanilla Markdown doesn't provide this capability. `grunt-slice-markdown` includes [markdown-it-container](https://www.npmjs.com/package/markdown-it-container) configured to support a following syntax:

```md
# Example

::: class: my-red
This is *red* paragraph.
:::

::: class: right big
This paragraph is **right-aligned** and uses **big** font.
:::
```

It may produce a following output:

```html
<h1>Example</h1>

<div class="my-red">
This is <em>red</em> paragraph.
</div>

<div class="right big">
This paragraph is <strong>right-aligned</strong> and
uses <strong>big</strong> font.
</div>
```

It is up to user to define such classes in their CSS file. Anything after `class: ` is not verified, but placed in `class` attribute as is.
