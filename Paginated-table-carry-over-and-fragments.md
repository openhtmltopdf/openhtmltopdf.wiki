> 🚧 **In review — not yet released.** These features are implemented in
> [PR #197](https://github.com/openhtmltopdf/openhtmltopdf/pull/197) and have not
> been released in any version yet. The names and behaviour may still change
> before release. This page documents the pull request as it stands.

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

/* Drop the whole carried-forward foot on the last page, where a grand-total
   block below the table takes over. */
table tfoot:-fs-last-fragment { display: none; }
```

Head and foot are treated differently on purpose: the `thead` also carries the
column titles, so you hide a single row inside it; the `tfoot` here is nothing but
carry-forward scaffolding, so you can drop the whole section.

---

## Space reclamation

Hiding an edge row does **not** leave a reserved gap:

- **Footer on the last page** — the table shrinks by the hidden footer's height,
  so whatever follows the table (e.g. a grand-total block) moves up to sit right
  after the last item.
- **Brought-forward row on the first page** — the body flows up over the hidden
  row on the first page, so **one more row fits there**, while the row still
  appears normally on the continuation pages.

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
    -fs-page-break-min-height: 1cm;   /* don't leave the head stranded */
  }
  table.items tr, table.items thead, table.items tfoot { page-break-inside: avoid; }

  /* Running carry-over values in the repeated header and footer. */
  table.items thead tr.brought td.sum::after {
      content: -fs-running-attr(data-running-sum, start);
  }
  table.items tfoot tr.carried td.sum::after {
      content: -fs-running-attr(data-running-sum, last);
  }

  /* Drop the rows that don't apply on the edge pages. */
  table.items thead tr.brought:-fs-first-fragment { display: none; }
  table.items tfoot:-fs-last-fragment             { display: none; }

  /* The grand total is a separate table so it renders exactly once. */
  table.totals { page-break-inside: avoid; }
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
    <tfoot>
      <tr class="carried">
        <td>Carried forward</td><td class="sum"></td>
      </tr>
    </tfoot>
    <tbody>
      <tr><td>Item 1</td><td class="sum" data-running-sum="1 156.00">1 156.00</td></tr>
      <tr><td>Item 2</td><td class="sum" data-running-sum="3 352.00">2 196.00</td></tr>
      <!-- ... many more rows ... -->
    </tbody>
  </table>

  <table class="totals">
    <tr><td>Total</td><td>30 818.95</td></tr>
  </table>
</body>
</html>
```

Result: every page shows the column titles; pages after the first show
*Brought forward* with the value carried in; pages before the last show
*Carried forward* with the value carried out; the first page has no brought-forward
row and the last page has no carried-forward foot, and neither leaves a gap.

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

**Last page — no *Carried forward* footer; the grand-total table takes over,
sitting right after the last item:**

<img width="529" alt="End of the table on the last page, without a footer, followed by the totals table" src="https://github.com/user-attachments/assets/cc623371-044d-4565-b809-1e01b825a1d3" />

*(Screenshots from [PR #197](https://github.com/openhtmltopdf/openhtmltopdf/pull/197).)*

---

## Notes and limitations

- Requires `-fs-table-paginate: paginate` on the table.
- `-fs-running-attr` relays the attribute string verbatim; the engine performs no
  arithmetic. Compute the cumulative values when generating the HTML.
- Inside a `:-fs-first-fragment` / `:-fs-last-fragment` rule only `display` and
  `visibility` take effect; other properties are ignored with a warning.
- See also: [`-fs-if-cut-off`](Cut-off-page-support) for content that varies on
  horizontally cut-off (shadow) pages, and
  [Custom CSS properties](Custom-CSS-properties) for the other `-fs-*` features.
