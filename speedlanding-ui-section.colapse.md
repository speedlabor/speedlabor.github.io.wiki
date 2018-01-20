The CSS file provides you a way to hide content, but let the user view it by clicking a `label`.

## How do I use this feature in my HTML file

### _First step:_

```xhtml
<section class="colapse"></section>
```

This markup represents the root child necessary for using this feature.

### _Second step:_

```xhtml
<section class="colapse">
  <input id="{{some-identifier}}" type="checkbox" />
</section>
```

The first child of `section.colapse` must match the `input#{{some-identifier}}[type="checkbox"]` CSS selector.

### _Third step:_

```xhtml
<section class="colapse">
  <input id="{{some-identifier}}" type="checkbox" />
  <label for="{{some-identifier}}"></label>
</section>
```
The last child of `section.colapse` must match the `label[for="{{some-identifier}}"]` CSS selector.
This `label` element should contain no text (so also should match the `:empty` CSS selector).
The inner text will be inserted by the `content: "";` CSS property. It will be a `▼` character first.
As soon as the `input` element owns the attribute `checked="checked"` it will be a `▲` character.

### _Last step:_

```xhtml
<section class="colapse">
  <input id="{{some-identifier}}" type="checkbox" />
  <p>Hello</p>
  <p>World!</p>
  <label for="{{some-identifier}}"></label>
</section>
```

Any other child (except the first child and the last child) of the `section.colapse` element should only be visible if the `input` element owns the attribute `checked="checked"`.