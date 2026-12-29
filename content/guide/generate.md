---
title: Generate pages
weight: 13
description: Build one page for each item of a data list or a collection, from one Markdown file with a generate table.
---

A `generate` table in a page's front matter turns the file into a pattern.
Reuben builds one page from it for each item of a list, such as each person in a data file, each post in a collection or each tag.
Use it for pages that share their text and layout and differ only in their data, such as a page for each team member, product or release.

## Make a page for each item

`data/team.toml` lists two people, each under a key of its own:

```toml
[alice]
name = "Alice"
role = "Slicer"

[bob]
name = "Bob"
role = "Cashier"
```

`content/team/member.md` makes a page for each of them:

```markdown
---
title: Team member
generate:
  from: data.team
  address: /team/:slug/
  title: name
---
{{ item.name }} works here as a {{ item.role }}.
The key is {{ item_key }}.
This page is {{ page.url }}, built from {{ page.path }}, titled {{ page.title }}.
```

`from` names the list, `address` is the pattern for each page's address, and `title` names the item field that holds each page's title.
With a home page beside it, `reuben build` writes three pages:

```text
Built 3 pages, copied 0 static files in 3ms
```

```text
dist/index.html
dist/team/alice/index.html
dist/team/bob/index.html
```

The `<main>` of `dist/team/alice/index.html` holds:

```html
<h1>Alice</h1>
<p>Alice works here as a Slicer.
The key is alice.
This page is /team/alice/, built from team/member.md, titled Alice.</p>
```

The file itself builds no page of its own.
It isn't in its folder's [collection](@/guide/collections.md), and "Built 3 pages" doesn't count it.

## The generate table

| Key            | Required | What it does                                                                          |
| -------------- | -------- | ------------------------------------------------------------------------------------- |
| `from`         | yes      | The list, as `data.<key>[.<key>…]`, `collections.<name>` or `taxonomies.<name>`.      |
| `address`      | yes      | The pattern for each page's address.                                                  |
| `slug`         | no       | The item field that holds each page's slug.                                           |
| `title`        | no       | The item field that holds each page's title. Without it, each page has the file's `title`. |
| `date`         | no       | The item field that holds each page's date. Without it, each page has the file's `date`. |
| `prev_address` | no       | A pattern, or a list of patterns, for each page's previous addresses.                 |

Any other key in the table is an error.
The keys and the collection name in `from` can hold only letters, digits, `_` and `-`.

## Where the items come from

`from` names one of four kinds of list:

| List                          | Each item                          | `item_key`                                 |
| ----------------------------- | ---------------------------------- | ------------------------------------------ |
| An array in `data`            | An item of the array, in order.    | Its index, from 0.                         |
| A map in `data`               | An entry's value, in key order.    | The entry's key.                           |
| `collections.<name>`          | A member of the collection.        | The member's path under `content/`, such as `blog/hello.md`. |
| `taxonomies.<name>`           | A term of the taxonomy, in slug order. | The term's slug.                        |

A map in a data file, such as `data/team.toml` above, gives one page for each of its keys.

`taxonomies.<name>` is new in Reuben 0.9.
It gives one page for each term of a [taxonomy](@/guide/taxonomies.md) that `reuben.toml` declares, and each item is a map of the term's `name`, `slug`, `url`, `count` and `pages`.
[Tags and categories](@/guide/taxonomies.md#make-a-page-for-each-term) shows a page for each tag.

### Slugs

Each page needs a slug of its own, which the `:slug` token and `page.slug` give.
Reuben takes it from the first of these that applies:

1. The item field that `generate.slug` names, which must be text or a number.
2. A map entry's key.
3. A collection member's slug, or a term's slug.
4. The item itself, when it is text or a number, as in a list of tags.

Over a taxonomy, `generate.slug` is an error, since each term's page must have the term's slug.
An array of maps has no slug of its own, so it needs `generate.slug`.
Without it, each item is an error:

```text
error: content/q.md: item [0] of `data.people`: it is a map, which can't be its own slug; set `generate.slug` to the item field that holds each slug
```

## Addresses

`generate.address` takes the tokens of a [folder's address pattern](@/guide/addresses.md#tokens), and each page fills them in:

| Token                         | What it gives for a generated page                                   |
| ----------------------------- | -------------------------------------------------------------------- |
| `:slug`                       | The page's slug.                                                     |
| `:title`                      | The page's title, slugified: the item's, with `generate.title`.      |
| `:year`, `:month`, `:day`     | The page's date: the item's, with `generate.date`, or else the file's. |
| `:path`, `:section`, `:filename` | The file's folder, top-level folder and file name.                |

The pattern must hold at least one of `:slug`, `:title`, `:year`, `:month` and `:day`, or every page would share one address.
`:categories` reads a field of the file's front matter that the items don't have, so it is an error too.
The end of the pattern decides the file Reuben writes, as for [one page's address](@/guide/addresses.md#set-one-pages-address), so `/team/:slug.html` writes `team/alice.html`.

A `generate` file places only the pages it makes, so its own `address`, `slug`, `aliases` and `prev_address` are errors, and an `address` or `prev_address` from a `_dir.toml` doesn't apply to it.
A `generate` table is an error in a `_dir.toml`, on a template, on any `index.md` and on `404.md`.

## Titles and dates

`data/releases.yaml` lists two releases:

```yaml
- version: v1
  name: First release
  released: 2024-05-01
- version: v2
  name: Second release
  released: 2025-01-15
```

`content/releases.md` takes each page's slug, title and date from the item:

```markdown
---
title: Release
generate:
  from: data.releases
  slug: version
  title: name
  date: released
  address: /releases/:year/:slug/
---
{{ page.title }} ({{ item.version }}, item_key {{ item_key }}) came out on {{ format_date(page.date, "%B %-d, %Y") }}.
```

Reuben builds `dist/releases/2024/v1/index.html` and `dist/releases/2025/v2/index.html`, and the first one's `<main>` holds:

```html
<h1>First release</h1>
<p>First release (v1, item_key 0) came out on May 1, 2024.</p>
```

Over a taxonomy, `generate.title` and `generate.date` can name only `name` and `slug`, since a term's `url`, `count` and `pages` are known only once its page renders.

## What a generated page sees

A generated page's blocks, sidecar, folder scripts and layout see two names that other pages don't have:

| Name       | What it holds                                                                                   |
| ---------- | ----------------------------------------------------------------------------------------------- |
| `item`     | The item the page is built from. For a collection, the member as `collections.<name>.pages` lists it, `summary` included. For a taxonomy, the [term](@/guide/taxonomies.md#what-a-term-holds). |
| `item_key` | The item's map key, its array index from 0, the member's path under `content/`, or the term's slug. |

An [include](@/guide/includes.md) sees them only when they are passed to it, as in `include("card.md", #{ person: item })`.
`item` and `item_key` are read-only, as `page` and `data` are, which [Rhai blocks](@/guide/rhai-blocks.md#read-only-names) explains.

Each page has its own `page.title`, `page.date`, `page.slug` and `page.url`, while `page.path` is the file's.
`page.collection` is the collection of the file's folder when that collection exists in the build, and `""` otherwise.
A collection exists when `reuben.toml` sets it up, or when a page in the build is in it, so a folder that holds only drafts has one only with `--drafts`.
`page.collections` is empty, since a generated page joins no collection.

## Make pages from a collection

With `from: collections.<name>`, each member of the collection gives a page.
In this site, `content/blog/` holds `index.md`, `hello.md` and a draft, `rye.md`, and `content/print/post.md` makes a printable page for each post:

```markdown
---
title: Printable
generate:
  from: collections.blog
  address: /print/:slug/
  title: title
---
{{ item.title }}, at {{ item.url }}, from {{ item_key }}.
```

`title: title` gives each page the title of its member.
The folder's `index.md` is a member of the collection too, so `reuben build` writes `dist/print/blog/index.html` and `dist/print/hello/index.html`.
The `<main>` of `dist/print/hello/index.html` holds:

```html
<h1>Hello</h1>
<p>Hello, at /blog/hello/, from blog/hello.md.</p>
```

## Drafts

A generated page is a draft when its file is a draft, when its collection member is, or when every page that carries its term is.
Like any draft, it is built only with `--drafts`, so in the site above, `/print/rye/` is built only by `reuben build --drafts`.
`reuben build` counts it with the drafts it skipped.

## Keep previous addresses

`generate.prev_address` is a pattern, or a list of them, for the addresses the pages had before.
Each pattern gives every page a [redirect](@/guide/redirects.md) from the address the pattern gives it, read from its item as `generate.address` is:

```yaml
generate:
  from: data.team
  address: /team/:slug/
  title: name
  prev_address: [/crew/:slug/, /staff/:slug.html]
```

The build writes these `_redirects` rules, and a redirect page at each address:

```text
/crew/alice/ /team/alice/ 301
/crew/bob/ /team/bob/ 301
/staff/alice.html /team/alice/ 301
/staff/bob.html /team/bob/ 301
```

A pattern that gives a page its own address gives it no redirect.
A pattern that can't be read for an item, such as `:year` when the page has no date, gives that page no redirect and a warning on every build, while the other items still redirect:

```text
warning: content/team/member.md (item "alice") gets no redirect from `generate.prev_address` `/:year/:slug/`: the pattern uses a date token but the page has no `date`; fix the pattern or the item if the page had that address
```

A previous address that is the page's own file only in another case, such as `/Team/:slug/` beside `/team/:slug/`, gets the usual warning, which names the item:

```text
warning: content/team/member.md (item "alice") gets no redirect from `/Team/alice/`, which differs from its address `/team/alice/` only by case, so on macOS and Windows it is the page's own file: a host that tells the two apart serves nothing there; remove it, or give the page an address of its own
```

Two items whose previous addresses meet, or an item's previous address that another page has, is the usual [redirect error](@/guide/redirects.md#what-gets-a-redirect), naming each by its file and item.

## Link to a generated page

A plain link to a generated page's address, such as `/team/alice/`, resolves and is checked like a link to any page, and so is an `#anchor` on it, against that page's own ids.
A [source link](@/guide/linking.md) to the file, such as `@/team/member.md`, is an error, since the file has no page of its own:

```text
warning[link-target]: links to `#top` on `team/member.md` (item "alice"), which has no such id
  --> content/index.md:4:6
  |
4 | Meet [Alice](/team/alice/#top) and [the team](@/team/member.md).
  |      ^
error: links to `team/member.md`, which makes pages but has no page of its own; link to the address of a page it makes, such as `/team/alice/`
  --> content/index.md:4:36
  |
4 | Meet [Alice](/team/alice/#top) and [the team](@/team/member.md).
  |                                    ^
```

## Checks, the sitemap and serve

[Checks](@/guide/checks.md) run on each generated page, and each finding names its file and item, so a problem that every generated page has is reported once for each.
`sitemap.xml` lists every generated page, with the `<lastmod>` date of its file.

`reuben serve` renders a generated page again only when something it uses changes: its item, its folder's collection, its file and that file's sidecar, folder scripts and `_dir.toml` files, or what its code reads.
So an edit to one item of a data list, or to one member's page, renders that item's page alone.
A page that reads `item_key` also renders again when its key changes, as an array item's index does when an item is added or removed before it.
An item that can't be compared, such as one that holds a function pointer, renders its page on every rebuild.

To see the pages a file makes, and where each `item` comes from, run [`reuben explain`](@/guide/explain.md#explain-generated-and-paginated-pages).
To move a `generate` file, use [`reuben mv`](@/guide/moving.md#move-generate-and-paginate-files), which keeps its pages' previous addresses.

## Errors

A script error that several generated pages run into is reported once, naming each page.
Here `content/print/post.md` outputs `{{ item }}`, and an item of a collection is a map:

```text
error: can't output a map; output one of its fields
  --> content/print/post.md:8:3
  |
8 | {{ item }}
  |   ^
  = while rendering content/print/post.md (item "blog") and content/print/post.md (item "hello")
Found 1 error in 1 file
```

A problem with the table, the list or an item is an error that names the file, and the item when it made a page.
Reuben reports every such error in the site in one run, beside any error in the file's other front matter.
These are some of them:

```text
error: content/a.md: `from`: there is no `data.nope`, as `data` has no key `nope`
error: content/c.md: `from`: there is no collection `nope`; this site has none
error: content/d.md: `generate.address` `/d/` has none of `:slug`, `:title`, `:year`, `:month` or `:day`, so every page would share it
error: content/d.md: `generate`: unknown field `colour`, expected one of `from`, `address`, `slug`, `title`, `date`, `prev_address`
error: content/e.md: `address` places the file's own page, which a `generate` file doesn't have; set `generate.address` for the pages it makes
error: content/f.md (item "alice"): `generate.address` `/f/:year/:slug/`: the address uses a date token but the page has no `date`
error: content/g.md (item "bob"): the item has no field `name`, which `generate.title` names
error: content/p.md: item [3] of `data.people`: `slug` "a/b" can't contain `/`
error: content/p.md (item "ada"): item [1] of `data.people`: it has the same slug as item [0]; each item needs a slug of its own
error: content/p.md (item "x"): can't read the item's `when` "soon" as a date for `generate.date`
error: content/t.md: `from`: there is no taxonomy `tag`; the taxonomies are `categories` and `tags`
```

These are errors:

- A `from` that names nothing, or a value that isn't an array or a map, and a collection or taxonomy that doesn't exist.
- Over a taxonomy, `generate.slug`, a `generate.title` or `generate.date` that names `count`, `url` or `pages`, and a second `generate` file over the same taxonomy.
- An item whose slug, title or date is missing, of the wrong type, or not a valid slug or date, an item whose title is empty, and an item whose address doesn't expand.
- An item whose slug another item already has, which builds no page.
- Two items that build to one file, or an item and another page, which is the usual collision error, naming each by its file and item.
  So is a redirect over a generated page.

An item with no usable slug, or with another item's slug, has its title and date checked too.
A data file that fails to load gives its `generate` files no pages, and no second error.

Before 0.8, `generate` was a field of your own, which scripts read as `page.generate`.
A field of your own with that name, such as `generate: true`, is now an error, so rename it:

```text
error: content/b.md: `generate` makes one page per item of a list, so it must be a table with `from` and `address`; rename a field of your own that uses the name
```
