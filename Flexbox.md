> **Available from version `1.4.0`** ([#330](https://github.com/openhtmltopdf/openhtmltopdf/pull/330)).
> Before, `display: flex` was ignored and the items were stacked as blocks. Documents
> that already contain it look different from 1.4.0 on.

`display: flex` and `display: inline-flex` work as in browsers, except for the
[limits](#limits) below.

## Examples

Header with a logo on the left and the address on the right:

```html
<div style="display: flex; justify-content: space-between; align-items: center">
  <div>Logo</div>
  <div>Example Ltd.<br/>1 Example Street</div>
</div>
```

Two columns, the second twice as wide, with a gap:

```html
<div style="display: flex; gap: 10mm">
  <div style="flex: 1">one share</div>
  <div style="flex: 2">two shares</div>
</div>
```

Cards, three in a row, that do not break across pages:

```html
<style>
.cards { display: flex; flex-wrap: wrap; gap: 5mm; }
.card { box-sizing: border-box; width: 30%; border: 1px solid #888; padding: 3mm; break-inside: avoid; }
</style>
<div class="cards">
  <div class="card">1</div>
  <div class="card">2</div>
  <div class="card">3</div>
  <div class="card">4</div>
</div>
```

## Properties

| Property | Values |
|---|---|
| `display` | `flex`, `inline-flex` |
| `flex-direction` | `row`, `row-reverse`, `column`, `column-reverse` |
| `flex-wrap` | `nowrap`, `wrap`, `wrap-reverse` (rows only) |
| `flex-flow` | shorthand for the two above |
| `flex-grow`, `flex-shrink` | a number |
| `flex-basis` | `auto`, `content`, a length or a percentage |
| `flex` | shorthand, also `none`, `auto` and `initial` |
| `justify-content` | `flex-start`, `flex-end`, `start`, `end`, `left`, `right`, `center`, `space-between`, `space-around`, `space-evenly` |
| `align-items`, `align-self` | `stretch`, `flex-start`, `flex-end`, `start`, `end`, `self-start`, `self-end`, `center`, `baseline` |
| `align-content` | as `justify-content`, without `left` and `right`, and `stretch` |
| `gap`, `row-gap`, `column-gap` | a length or a percentage |

`auto` margins and `direction: rtl` work too. As in browsers, an item does not shrink
below its content, such as its longest word. Set `min-width: 0` on it to allow that.

## Page breaks

- Lines of a row, and items of a column, break between pages. A `gap` ends at the page break.
- Items side by side that are longer than a page continue next to each other on the next page.
- `break-inside: avoid` on an item moves its whole line to the next page.
- `break-before` and `break-after` work on items.
- A column over several pages is not flexed: `flex-grow` and `justify-content` only take
  effect when the column fits on one page.

## Limits

- `order` is not supported.
- Columns do not wrap.
- Images and other replaced elements keep their size as items: they do not grow, shrink
  or stretch. Set their `width` or `height`, or put them in a `<div>`.
- A percentage height does not see a height that comes from stretching or flexing.
- `display: flex` on `<table>`, `<thead>`, `<tbody>` or `<tfoot>` is ignored, to keep the
  structure of tagged PDFs. It works on rows and cells.
