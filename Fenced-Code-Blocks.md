Doxter gives you the flexibility to define code blocks in the _standard_ (indented) way or _fenced_. If you "fence" your code blocks, you can specify a language identifier. Additionally, you can tell Doxter exactly how to render your code blocks for easy integration with your syntax highlighter.

## Standard Code Blocks
> Standard code blocks are defined by one level (or more) of indentation to denote where the code block begins/ends

<pre>
    $greeting = 'Hello';

    echo $greeting;
</pre>

## Fenced Code Blocks
> Fenced code blocks use three (or five) backticks to denote where the code block begins/ends. You can also append a language identifier to the first set of backticks.

<pre>
```lang
$greeting = 'Hello';

echo $greeting;
```
</pre>

## Custom Block Template String
> Since different syntax highlighters require slightly different markup in order to work, Doxter provides a way for you to define exactly how your code should be rendered. This is done by allowing you to define a code block _"template string"_ that uses the placeholders `{sourceLanguage}` and `{sourceCode}`.

```html
    <pre><code data-language="{sourceLanguage}">{sourceCode}</code></php>
```
