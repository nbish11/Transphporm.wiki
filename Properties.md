Properties are not functions/modifiers. Instead, they are used to *describe* the data that is being transformed. A basic example is the `content-type` property:

```php
$data = '# A markdown heading

This is a markdown paragraph.

And a markdown list:

* Item 1
* Item 2
* etc...';

$response = $template->render($data);
```

```tss
main {
    content: data();

    // Here, the content-type is simply telling the rendering engine that the content is markdown
    // and should be rendered as such.
    content-type: markdown;
}
```

If you want to render the markdown as HTML for viewing in the browser, you will need to do this instead:

```tss
main {
    content: md2html(data());
    content-type: html;
}
```

In other words, you need to convert from markdown to HTML then, tell the rendering engine that you are rendering html.