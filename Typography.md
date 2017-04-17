I'm a big fan of beautiful typography and when writing Doxter, I decided to add the ability to apply typographic styles to the rendered content.

Doxter uses *Smarty Pants* behind the scenes and you can find out more about what it does on their [project on github](https://github.com/michelf/php-smartypants)

Here are a few _typography styles_ that will be applied when `addTypographyStyles` is enabled.

- Straight quotes (" and ') into “curly” quote HTML entities
- Backtick-style quotes (``like this'') into “curly” quote HTML entities
- Dashes (-- and ---) into en- and em-dash entities
- Three consecutive dots (...) into an ellipsis entity
- French guillemets done using (<< and >>) into true « guillemets » HTML entities.
- Comma-style quotes (,,like this`` or ''like this,,) into their curly equivalent.
- Replace existing spaces with non-break spaces around punctuation marks where appropriate, can also add or remove them if configured to.
- Replace existing spaces with non-break spaces for spaces used as a thousand separator and between a number and the unit symbol that follows it (for most common units).

## `|doxterTypography` Filter
You may already know that if you don't want to use a Doxter field to write your markdown, or if you already have markdown stored elsewhere, you can use the `|doxter` filter to take advantage of Doxter's advanced parsing capabilities.

If `addTypographyStyles` is set to `true`, the typography styles above will be applied to the rendered content. But, if you want to only apply typography styles without parsing the content, you can use:

```twig
{{ "I'm in love with typography. --Selvin Ortiz"|doxterTypography }}
```

