> **Available from version `1.1.63`**, implemented in
> [PR #197](https://github.com/openhtmltopdf/openhtmltopdf/pull/197).
> The *totals inside the table* pattern and the flush-edge guarantee below are
> available from version `1.1.76`,
> [PR #218](https://github.com/openhtmltopdf/openhtmltopdf/pull/218).

# Carry-over values and fragment control for paginated tables

These features build on [`-fs-table-paginate: paginate`](Custom-CSS-properties),
which repeats a table's `thead` and `tfoot` on every page the table's rows span.
They let a long, paginated table (a multi-page invoice is the motivating example):

1. **carry a running value across pages** — e.g. show *"Brought forward"* at the
   top of each page and *"Carried forward"* at the bottom, and
2. **drop the header/footer rows that only make sense in the middle** — the
   brought-forward line on the first page and the carried-forward line on the
   last page — with the freed space reclaimed so nothing is left as a gap.

All three parts are independent; you can use the running value on its own, or the
fragment pseudo-classes on their own.

---

## `-fs-running-attr(<attribute>, start | last)`

A `content` function (used like `counter(page)`) that reads a value published on
the table's **body rows** and echoes it, per page, from the repeated header or
footer.

Each body row carries the value as an attribute — on the `<tr>` itself or on any
cell within it (the first occurrence in document order wins). The engine does not
compute anything; it simply relays the string you put there. You would typically
generate the cumulative value (a running sum, a running count, …) when you build
the HTML.

| Second argument | Value returned on a given page |
|-----------------|--------------------------------|
| `start` | the value in effect when the page **started** — i.e. the value carried in from the previous page. Empty on the first page, because no row has been placed yet. |
| `last`  | the value from the **last** row placed on the page — i.e. the value to carry forward to the next page. |

The value is resolved at render time (like the page counters), once the final
row-to-page assignment is known. Pages with no body row of their own inherit the
previous page's value.

```css
/* Brought forward: the running total carried in at the top of the page. */
table thead tr.brought td.sum::after {
    content: -fs-running-attr(data-running-sum, start);
}

/* Carried forward: the running total at the bottom of the page. */
table tfoot tr.carried td.sum::after {
    content: -fs-running-attr(data-running-sum, last);
}
```

```html
<tbody>
  <tr><td>Item 1</td><td class="sum" data-running-sum="1 156.00">1 156.00</td></tr>
  <tr><td>Item 2</td><td class="sum" data-running-sum="3 352.00">2 196.00</td></tr>
  <!-- ... -->
</tbody>
```

With this, each page's *Brought forward* equals the previous page's *Carried
forward*, and the final *Carried forward* equals the grand total.

The second argument mirrors the `start` / `last` positions of the CSS Generated
Content for Paged Media `string()` function, so the two stay conceptually aligned.

### Why not `attr()`?

The standard `attr()` function resolves against the element the `content` sits on
and is evaluated once, before pagination exists — so a header/footer cell that has
no such attribute of its own yields the empty string, and it has no notion of
"which page". `-fs-running-attr` is a distinct, page-aware function precisely so
it does not change the meaning of `attr()`.

---

## `:-fs-first-fragment` and `:-fs-last-fragment`

Two pseudo-classes that match a **repeated table section** (`thead` / `tfoot`), or
a **row within it**, on the page where that section first / last appears. Think of
them as `:first-of-type` / `:last-of-type` but over the *page appearances
(fragments)* of a repeated section rather than over DOM siblings. A table that
fits on a single page matches **both** (its head and foot appear exactly once).

Only `display` and `visibility` are honored inside such a rule — the pseudo-class
expresses "hide me on this fragment". Any other declaration is ignored and logged
as a warning (this mirrors how `::first-line` / `::first-letter` restrict which
properties apply).

```css
/* Drop the brought-forward row on the first page only.
   Target the ROW, not the thead — the column titles must stay on page 1. */
table thead tr.brought:-fs-first-fragment { display: none; }

/* Drop the whole carried-forward foot on the last page, where the totals
   take over. Scope the rule to the carry foot (see the pattern below). */
table tfoot.carry:-fs-last-fragment { display: none; }
```

Head and foot are treated differently on purpose: the `thead` also carries the
column titles, so you hide a single row inside it; the `tfoot` here is nothing but
carry-forward scaffolding, so you can drop the whole section.

---

## Space reclamation

Hiding an edge row does **not** leave a reserved gap:

- **Footer on the last page** — the table shrinks by the hidden footer's height,
  so whatever follows (the totals section, closing text) moves up to sit right
  after the last item.
- **Brought-forward row on the first page** — the body flows up over the hidden
  row on the first page, so **one more row fits there**, while the row still
  appears normally on the continuation pages.

---

## Keep the whole carry chain inside the table

The one rule that makes the pattern robust: **anything that takes part in the
carry chain must be table content.**

A grand-total block that merely *follows* the table sits outside the chain, and
that has a sharp edge. When the block does not fit under the last item row,
ordinary block pagination moves the *block* to the next page — but the *table*
does not break. The table's last page still counts as its last fragment, so the
carried-forward foot is suppressed there, and the totals land on a page that no
brought-forward row annotates. The result is an invoice whose sums appear on a
page with no carry-over at all.

Put the totals into the table instead, as a trailing section after the items:

```html
<tbody class="totals">
  <tr><td colspan="3"></td><td>Net total</td><td class="sum">30 818.95</td></tr>
  <tr><td colspan="3"></td><td>VAT 20 %</td><td class="sum">6 163.79</td></tr>
  <tr><td colspan="3"></td><td>Total due</td><td class="sum">36 982.74</td></tr>
</tbody>
```

Now, when the totals do not fit, it is the *table* that breaks: the previous
page keeps its carried-forward foot (it is no longer the last fragment), the
next page opens with the repeated head whose brought-forward row shows the
carried value, and the totals render below it. The chain closes on every page.

Details worth knowing:

- A second `<tfoot>` behaves identically: only the **first** footer group in
  document order becomes the repeating footer; every further one is laid out as
  a plain body section, in document order. `<tbody class="totals">` is simply
  the HTML5-valid spelling of the same thing.
- **Order matters.** The carry `tfoot` must be the first footer group in the
  file, and the totals section must come *after* the item `tbody`.
- **Scope the last-fragment rule to the carry foot**
  (`tfoot.carry:-fs-last-fragment`) — a bare `tfoot:-fs-last-fragment` would
  also hide totals spelled as a second tfoot.
- The totals cells take part in the table's column grid; `colspan` places the
  labels, which aligns the amounts under the items' amount column for free.
- Give the totals section `page-break-inside: avoid` so it moves as one block.

### The flush edge

If the items plus totals end exactly at a page's bottom edge, there is no room
left for the hidden carried-forward foot's natural position. The engine
guarantees this cannot produce artifacts: a footer hidden via
`:-fs-last-fragment` never opens a page fragment of its own. The last page
carrying actual table content counts as the last fragment — no phantom page
showing just a repeated header, no carried-forward line under the totals, no
blank trailing page. (Guaranteed since
[PR #218](https://github.com/openhtmltopdf/openhtmltopdf/pull/218); the visual
tests `invoice-multi-page-tall.html` and `invoice-multi-page-flush.html` pin
the pattern and this edge.)

---

## Full example: a multi-page invoice

```html
<html>
<head>
<style>
  @page { size: A4; margin: 2cm; }

  table.items {
    width: 100%;
    border-collapse: collapse;
    -fs-table-paginate: paginate;
    -fs-page-break-min-height: 1cm;   /* show at least 1cm of the table before a break */
  }
  table.items tr, table.items thead, table.items tfoot { page-break-inside: avoid; }

  /* Running carry-over values in the repeated header and footer. */
  table.items thead tr.brought td.sum::after {
      content: -fs-running-attr(data-running-sum, start);
  }
  table.items tfoot.carry tr.carried td.sum::after {
      content: -fs-running-attr(data-running-sum, last);
  }

  /* Drop the rows that don't apply on the edge pages. */
  table.items thead tr.brought:-fs-first-fragment { display: none; }
  table.items tfoot.carry:-fs-last-fragment       { display: none; }

  /* The totals are table content (see the rule above); they render once, at
     the table's end, and move as one block. */
  table.items tbody.totals { page-break-inside: avoid; }
</style>
</head>
<body>
  <table class="items">
    <thead>
      <tr><th>Description</th><th class="sum">Amount</th></tr>
      <tr class="brought">
        <td>Brought forward</td><td class="sum"></td>
      </tr>
    </thead>
    <tfoot class="carry">
      <tr class="carried">
        <td>Carried forward</td><td class="sum"></td>
      </tr>
    </tfoot>
    <tbody>
      <tr><td>Item 1</td><td class="sum" data-running-sum="1 156.00">1 156.00</td></tr>
      <tr><td>Item 2</td><td class="sum" data-running-sum="3 352.00">2 196.00</td></tr>
      <!-- ... many more rows ... -->
    </tbody>
    <tbody class="totals">
      <tr><td>Total</td><td class="sum">30 818.95</td></tr>
    </tbody>
  </table>
</body>
</html>
```

Result: every page shows the column titles; pages after the first show
*Brought forward* with the value carried in; pages before the last show
*Carried forward* with the value carried out; the first page has no brought-forward
row and the last page has no carried-forward foot, and neither leaves a gap. If
the totals do not fit under the last item, the table breaks and the carry chain
follows them onto the final page.

### What it renders

**First page — header without the *Brought forward* row (it flows straight into the
first item; one more row fits):**

<img width="529" alt="Table header on the first page, without a brought-forward row" src="https://github.com/user-attachments/assets/37108734-8986-461d-be8d-18f03660a938" />

**First page — footer with the *Carried forward* value:**

<img width="529" alt="Table footer on the first page, showing carried forward" src="https://github.com/user-attachments/assets/96796403-a711-4e87-b6cd-4d7ca923d7f1" />

**Second page — header now shows *Brought forward* (equal to the previous page's
carried-forward value):**

<img width="529" alt="Table header on the second page, showing brought forward" src="https://github.com/user-attachments/assets/b2b9cf64-3196-4695-90b7-c9fb7aae79b9" />

**Continuation pages — both *Brought forward* (top) and *Carried forward* (bottom):**

<img width="529" alt="Table header and footer on a continuation page" src="https://github.com/user-attachments/assets/0f559104-1327-4983-bfee-12125949563b" />

**Last page — no *Carried forward* footer; the totals take over, sitting right
after the last item:**

<img width="529" alt="End of the table on the last page, without a footer, followed by the totals table" src="https://github.com/user-attachments/assets/cc623371-044d-4565-b809-1e01b825a1d3" />

*(Screenshots from [PR #197](https://github.com/openhtmltopdf/openhtmltopdf/pull/197).)*

---

## Notes and limitations

- Requires `-fs-table-paginate: paginate` on the table.
- `-fs-running-attr` relays the attribute string verbatim; the engine performs no
  arithmetic. Compute the cumulative values when generating the HTML.
- Inside a `:-fs-first-fragment` / `:-fs-last-fragment` rule only `display` and
  `visibility` take effect; other properties are ignored with a warning.
- Keep summary blocks that belong to the carry chain inside the table (see
  above). The visual-test fixtures `invoice-multi-page.html`,
  `invoice-multi-page-tall.html` and `invoice-multi-page-flush.html` in the
  repository demonstrate the base machinery, the totals-inside pattern and the
  flush edge, with the design rationale in their CSS comments.
- See also: [`-fs-if-cut-off`](Cut-off-page-support) for content that varies on
  horizontally cut-off (shadow) pages, and
  [Custom CSS properties](Custom-CSS-properties) for the other `-fs-*` features.
