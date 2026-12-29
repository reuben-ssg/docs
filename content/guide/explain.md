---
title: Explain a page
weight: 18
description: List every name a page can use, with its value and the file and line that set it.
---

`reuben explain` answers two questions about one page: which names can it use, and where did each value come from.
It lists every name in scope for the page, with the name's value and the file and line that set it.
Use it when a block prints nothing, when a value isn't the one you expected, or when you want to know which `_dir.toml` or sidecar script a field comes from.

## Run it

Give the command a page.
Installed with npm? [Run these with `npx` in front](@/quickstart.md#install-reuben), as in `npx reuben explain docs/order.md`.
You can name the page in three ways, and all three explain the same page:

```sh
reuben explain content/docs/order.md
reuben explain docs/order.md
reuben explain /docs/order/
```

The first form is the page's source path, the second is its path under `content/`, and the third is its URL.
`reuben explain` finds a draft page too, without `--drafts`.
It explains a draft as `reuben build --drafts` writes it, with collections that include drafts, and any other page as a build without drafts writes it.

Add `--root <ROOT>` to explain a site in another folder, and `--env <name>` to merge `reuben.<name>.toml` over `reuben.toml` first, repeating it to merge several in order.

## Read the output

This example site has a `reuben.toml`, a `data/menu.json`, a module, a `_dir.toml`, and a sidecar script:

```text
reuben.toml
data/menu.json
modules/badge.rhai
content/docs/_dir.toml
content/docs/order.md
content/docs/order.rhai
```

`data/menu.json` lists two dishes:

```json
[{ "name": "Reuben", "price": 12 }, { "name": "Pickle plate", "price": 6 }]
```

The [module](@/guide/modules.md) `modules/badge.rhai` defines one function:

```rhai
fn badge(text) {
    raw(`<span class="badge">${escape(text)}</span>`)
}
```

`reuben.toml` sets a title, an absolute `base_url`, a `params` value, and a collection:

```toml
title = "Deli docs"
base_url = "https://deli.example/"

[params]
author = "Ada"

[collections.docs]
sort = "weight"
```

The folder default, `content/docs/_dir.toml`, sets a field of your own and binds the module:

```toml
audience = "customers"
modules = ["badge"]
```

The page, `content/docs/order.md`, has front matter and one block:

```markdown
---
title: Ordering
weight: 2
description: How to place an order.
---
{{ badge::badge("new") }} The cheapest dish costs {{ cheapest.price }}.
```

The sidecar, `content/docs/order.rhai`, sets `cheapest`:

```rhai
let cheapest = data.menu.sort_by("price")[0];
```

`reuben explain docs/order.md` prints this:

```text
content/docs/order.md (/docs/order/)

page.audience       "customers"                                                             content/docs/_dir.toml:1
page.description    "How to place an order."                                                content/docs/order.md:4
page.title          "Ordering"                                                              content/docs/order.md:2
page.weight         2                                                                       content/docs/order.md:3
page.draft          false                                                                   computed
page.url            "/docs/order/"                                                          computed
page.path           "docs/order.md"                                                         computed
page.slug           "order"                                                                 computed
page.collection     "docs"                                                                  computed
page.collections    ["docs"]                                                                computed
page.toc            []                                                                      computed
site.title          "Deli docs"                                                             reuben.toml:1
site.base_url       "https://deli.example/"                                                 reuben.toml:2
site.params.author  "Ada"                                                                   reuben.toml:5
data.menu           [2 items]                                                               data/menu.json
collections.docs    1 page                                                                  collection docs
cheapest            #{"name": "Pickle plate", "price": 6}                                   content/docs/order.rhai:1
badge::badge/1      (text)                                                                  modules/badge.rhai:1
helpers             raw, escape, markdown, sort_by, load_data, url_for, format_date, asset  built-in
```

The first line names the page's source file and its URL.
Each row after it has three columns: the name, its value, and its source.

| Source                            | Meaning                                                              |
| --------------------------------- | -------------------------------------------------------------------- |
| `content/docs/order.md:4`         | A file and line, such as a front matter field, a config key, or a sidecar variable. |
| `content/docs/_dir.toml:1`        | A folder default. The page's own value wins when it sets the same field. |
| `menu.toml:2`                     | A config key that an [included file](@/configuration.md#include-tables) set, at its line in that file. |
| `computed`                        | Reuben set the value itself, such as `page.url` and `page.toc`.      |
| `collection docs`                 | A collection. The value is its page count.                           |
| `data.team (data/team.toml)`      | A generated page's `item` or `item_key`: the list it comes from, and its file. |
| `item.name (data/team.toml)`      | A generated page's `page.title` or `page.date`, set from the item's field by `generate.title` or `generate.date`. |
| `paginate over collections.blog`  | A paginated page's `pager`, and the list it splits.                  |
| `folder script content/shared/cards.rhai (content/blog/_dir.toml)` | A [folder script](@/guide/folder-scripts.md#explain-a-page), and the `_dir.toml` that names it. |
| `built-in`                        | A built-in helper.                                                   |

Each group of rows tells you something:

- `page.*` rows hold the page's front matter fields first, and then Reuben's computed fields.
  `page.audience` shows that the folder's `_dir.toml` supplied a field the page never wrote.
- `site.*` rows hold the site's title, base URL, and each `params` value.
- `data.*` rows hold one row for each data file, and for each [data script](@/guide/data.md).
- `collections.*` rows list each [collection](@/guide/collections.md) with its page count.
- `item` and `item_key` rows appear on a [generated page](@/guide/generate.md), and a `pager` row on a [paginated page](@/guide/paginate.md).
- From Reuben 0.9, `page.terms` is among the computed fields on every page, and a [term page](@/guide/taxonomies.md)'s `item` and `item_key` name `taxonomies.<name> (content)` as their source.
  `taxonomies` itself gets no row.
- Rows with no prefix are variables from the page's [sidecar script](@/guide/sidecars.md), such as `cheapest`, or from its folder scripts.
- `scripts` rows list the [folder scripts](@/guide/folder-scripts.md) the page runs, in order, as in `1 of 3`.
- `name/arity` rows are functions the page can call.
  A sidecar's functions come first, as in `format_price/1`, and then each [module](@/guide/modules.md) function the page binds, under the namespace the page calls it by, as in `badge::badge/1`.
  The number is how many parameters the function takes, the parentheses list their names, and the source names the file that defines it.
  A sidecar's `private` functions are listed too, with `(private)` after their parameters, as in `amount/1  (cents) (private)`, because only the sidecar's own functions can call them.
  A module the page doesn't bind isn't listed, even when a layout imports it.
- The last row lists the built-in helpers.

The value column shows each value in its Rhai form, so text has quotes and a map starts with `#{`.
A value longer than 60 characters doesn't fit a row.
Reuben counts a long list or map instead, as in `[2 items]` and `#{3 keys}`, and it cuts any other long value and ends it with `…`.
`data.menu` shows `[2 items]` for that reason.

## Find the cause of a problem

A name that isn't in the list is a name the page can't use.
That is how you find a misspelled field: `{{ page.titel }}` prints nothing, and `reuben explain` shows `page.title` and no `page.titel`.
[`reuben check`](@/guide/checks.md#missing-field) finds such reads across the whole site, and suggests the name you likely meant.

A value that comes from the wrong place shows in the source column.
If a page's `description` is the folder's, the source says `_dir.toml`, and the page needs its own `description`.

Reuben builds the page to explain it, so errors in the page, its sidecar script, its `_dir.toml` files, its modules and includes, and the data appear too.
When the page can't build, `reuben explain` prints the names it found, then the errors, and exits with status 1.
This is a page whose sidecar reads past the end of a list:

```text
content/broken.md (/broken/)

page.title        "Broken"                                                                content/broken.md:2
page.draft        false                                                                   computed
page.url          "/broken/"                                                              computed
page.path         "broken.md"                                                             computed
page.slug         "broken"                                                                computed
page.collection   ""                                                                      computed
page.collections  []                                                                      computed
page.toc          []                                                                      computed
site.title        ""                                                                      computed
site.base_url     "/"                                                                     computed
helpers           raw, escape, markdown, sort_by, load_data, url_for, format_date, asset  built-in
error: Array index 5 out of bounds: only 2 elements in array
  --> content/broken.rhai:2:18
  |
2 | let third = jobs[5];
  |                  ^
Found 1 error in 1 file
```

The sidecar's variables are missing from the list, because the sidecar failed.

## Explain generated and paginated pages

A [`generate` file](@/guide/generate.md) builds no page of its own, so `reuben explain` of its path lists the pages it makes, each with its address, and then explains the first of them that a build without drafts writes.
For the team members in [Generate pages](@/guide/generate.md#make-a-page-for-each-item), `reuben explain team/member.md` prints:

```text
content/team/member.md makes 2 pages from data.team:
  alice  /team/alice/
  bob    /team/bob/

content/team/member.md (/team/alice/)

page.title        "Alice"                                                                 item.name (data/team.toml)
page.draft        false                                                                   computed
page.url          "/team/alice/"                                                          computed
page.path         "team/member.md"                                                        computed
page.slug         "alice"                                                                 computed
page.collection   ""                                                                      computed
page.collections  []                                                                      computed
page.toc          []                                                                      computed
site.title        ""                                                                      computed
site.base_url     "/"                                                                     computed
data.team         #{2 keys}                                                               data/team.toml
item              #{"name": "Alice", "role": "Slicer"}                                    data.team (data/team.toml)
item_key          "alice"                                                                 data.team (data/team.toml)
helpers           raw, escape, markdown, sort_by, load_data, url_for, format_date, asset  built-in
```

`page.title` comes from the item's `name`, which `generate.title` names, not from the file's front matter.
`item` and `item_key` name the list they come from and its file, such as `data.team (data/team.rhai)` for a [data script](@/guide/data.md#data-scripts), or `collections.blog (content/blog/hello.md)`, with the member's own file, for a collection.
A sidecar or folder script that declares `item` again is listed in its place.

To explain one generated page, give its address, as in `reuben explain /team/bob/`.
`reuben explain /` is always the home page, even beside a `generate` file whose folder sorts before it.

A page that only `reuben build --drafts` writes is marked `(draft)` and counted apart:

```text
content/print/post.md makes 2 pages (1 more with --drafts) from collections.blog:
  blog   /print/blog/
  hello  /print/hello/
  rye    /print/rye/  (draft)
```

When some items make no page, such as items with no title, the first line says how many items the list has, and the errors on those items follow the list of names.
Here `data.team` has three items, and only one of them has a `name`:

```text
content/team/member.md makes 1 page from 3 items in data.team:
  alice  /team/alice/
```

An error on one item is shown only for that item's page, or for its file when the item makes no page.
A file whose list is empty says it makes no pages and is explained itself, with no address after its name:

```text
content/n.md makes no pages from data.none

content/n.md
```

A [paginated file](@/guide/paginate.md)'s path lists each page with its address, and then explains page 1, with a `pager` row:

```text
content/blog/index.md makes 3 pages (1 more with --drafts) from collections.blog:
  page 1  /blog/
  page 2  /blog/page/2/
  page 3  /blog/page/3/
  page 4  /blog/page/4/  (draft)
```

```text
pager             #{10 keys}                                                              paginate over collections.blog
```

To explain another page, give its address, as in `reuben explain /blog/page/2/`.

## When no page matches

If the argument matches no page, Reuben says so and exits with status 1:

```text
error: .: no page matches `nope.md`: give a path like content/blog/x.md, a path under content/ like blog/x.md, or a URL like /blog/x/
```

The `.` at the start of the message is the site root, which is `.` when you run the command from it.

A file that [`ignore`](@/configuration.md#ignore) skips is never a page, and `reuben explain` says which glob skips it:

```text
error: .: `content/drafts/menu.md` is ignored by `ignore` (`content/drafts`), so the build never reads it
```
