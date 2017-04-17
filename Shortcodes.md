Doxter allows you to use shortcodes within a **Doxter Field** or in your source markdown passed to the `|doxter` filter.

This means that in addition to advanced markdown parsing, shortcodes are supported in cases where highly specialized markup is required but you want to have full control of the output.

## What are shortcodes?
A shortcode is a specific parsing rule that lets you do nifty things with very little effort.
Shortcodes can embed videos and images or create output that would normally require lots of complicated, ugly code in just one line.

In the following example, we will implement a shortcode that ships with Doxter --image shortcode-- from scratch.

## Image Shortcode
This shortcode creates a fluid image from a plain image source URL or from an asset.

```html
<!-- shortcode -->
[image src="/path/to/img.jpg" alt="My Image" class="fluid"]

<!-- output -->
<p><img src="/path/to/img.jpg" alt="My Image" class="fluid"/></p>
```

Not a great example, I know. We're not even saving any key strokes. However, this is just a simple example to illustrate that you provide simple shortcodes that can be processed and transformed into beautiful, hand-crafted html once rendered by Doxter.

## Video Shortcode
> Another shortcode that ships with Doxter is the *video* shortcode. To clarify, `[video]` is not yet usable, you must use `[youtube]` or `[vimeo]`. I'm reserving `[video]` for when I find a nice way to implement HTML5 video embedding.

This shortcode can turn this:

```
[vimeo src=213152344 color=333]
```
into this:

```html
<iframe
    width="560"
    height="315"
    src="https://player.vimeo.com/video/213152344?color=333&title=Default Title&byline=Default Byline&portrait=0"
    frameborder="0"
    webkitallowfullscreen
    mozallowfullscreen
    allowfullscreen>
</iframe>
```
