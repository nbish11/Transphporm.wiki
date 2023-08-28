A modifier is a property that *modifies* the value of another property. The modifier name will always start with the same name of the property it is related to.

For example, the `content` property has several modifiers:

- `content-type`: Tells Transphporm *how* to render the content in the DOM tree. Current supported values are `text` (default), and `html`.
- `content-mode`: Tells Transphporm *where* to render the content in the DOM tree. Possible values are:
  - `prepend`: place the content before the selected element;
  - `append` (default): place the content after the selected element; and
  - `replace`: replace the selected element with the content.

So, this TSS rule:

```tss
main {
    content: '<h1>A title</h1>';
    content-type: html;
    content-mode: prepend;
}
```

Applied to this DOM structure:

```html
<main>
    <p>A short paragraph.</p>
</main>
```

Will yield this DOM structure:

```html
<main>
    <h1>A title</h1>
    <p>A short paragraph.</p>
</main>
```