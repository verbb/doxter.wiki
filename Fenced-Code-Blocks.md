Doxter gives you the flexibility to define code blocks in a couple of different ways, denote what language is used in the code blcok, and dictate how code blocks are rendered. This flexibility makes it easy to bring your own syntax highlighter and integrate with Doxter the easy way.

## Standard Code Blocks
> Standard code blocks are defined by one level of identation to denote where the code block beings/ends

<pre>
    $greeting = 'Hello';

    echo $greenting;
</pre>

## Fenced Code Blocks
> Fenced code blocks use three backticks to denote where the code block begins/ends. You can also append a language identifier to the first set of backticks.

<pre>
```lang
$greeting = 'Hello';

echo $greeting;
```
</pre>

## Custom Block Markup
> Since different syntax highlighters require slightly different markup in order work, Doxter has provided a way for you to define exactly how your code should be rendered.


```html
    <pre><code data-language="{sourceLanguage}">{sourceCode}</code></php>
```
