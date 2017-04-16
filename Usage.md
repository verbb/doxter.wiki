Doxter adds markdown editor field and an advanced markdown parsing filter.

## Doxter Filter (`|doxter`)
> Doxter provides a filter that you can use to parse markdown in plain text fields or any other string that contains markdown, regardless of where it's coming from. If it contains valid markdown, it will parse it.

Craft provides a markdown filter as well and you use it like this:

```twig
{{ `'# Markdown Rules'|markdown` }}
```

You can also use the shorter alias: `|md`.

However, Doxter goes beyond simple markdown parsing. It also provides support for *Reference Tags*, *Linkable Headers*, *Shortcodes*, and a few other things. And you use it in the same way as the Craft markdown filter.

```twig
{{ '# Doxter Rules`|doxter }}
```

Because Doxter does more than just parse markdown, you have the ability to pass in an options object.

```twig
{{ '# Doxter Rules'|doxter({addHeaderAnchors: false, parseShortcodes: false}) }}
```

## Doxter Field
> If you want to get the benefit of advanced markdown parsing but also have a pretty good experience while writing your markdown, then the Doxter field is what you want.

Once you create a Doxter field and add it to your section type, you'll be able to get the rendered html like this:

```twig
{{ entry.doxterFieldHandle }}
```

If you want to get back what you typed into the editor without modification, you can use:

```twig
{{ entry.doxterFieldHandle.raw }}
```

That's it, all the features you can take advantage of, are documented in this Wiki.
