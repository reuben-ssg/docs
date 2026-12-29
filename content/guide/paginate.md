---
title: Paginate a list
weight: 14
description: Split a collection or a data list across numbered pages with a paginate table, and link the pages with pager.
---

A `paginate` table in a page's front matter splits a list across numbered pages.
The page lists the first few items, and Reuben builds a page 2, a page 3 and so on for the rest, each from the same file.
Use it for a blog index or an archive that would be too long as one page.

## Split a list

This site has five posts in `content/blog/`, each with a `date`, and `reuben.toml` sorts the blog newest first:

```toml
[collections.blog]
sort = "-date"
```

`content/blog/index.md` lists the posts two at a time:

```markdown
---
title: Blog
layout: list
paginate:
  from: collections.blog
  size: 2
---
{%
let list = "";
for post in pager.items {
    list += `- [${post.title}](${post.url}), ${post.date}` + "\n";
}
%}

{{ markdown(list) }}
```

Its layout, `layouts/list.html`, numbers each page and links its neighbours:

```html
<!doctype html>
<html lang="en">
<head>
<meta charset="utf-8">
<title>{{ page.title }}, page {{ pager.number }} of {{ pager.count }}</title>
</head>
<body>
<main>
<h1>{{ page.title }}</h1>
{{ content }}
<nav aria-label="Pages">
{{ if pager.prev != "" { raw(`<a href="${pager.prev}">Newer posts</a>`) } }}
Page {{ pager.number }} of {{ pager.count }}
{{ if pager.next != "" { raw(`<a href="${pager.next}">Older posts</a>`) } }}
</nav>
</main>
</body>
</html>
```

With a home page beside it, `reuben build` writes the blog index as three pages:

```text
Built 9 pages, copied 0 static files in 12ms
```

```text
dist/blog/index.html
dist/blog/page/2/index.html
dist/blog/page/3/index.html
dist/blog/post-1/index.html
dist/blog/post-2/index.html
dist/blog/post-3/index.html
dist/blog/post-4/index.html
dist/blog/post-5/index.html
dist/index.html
```

The `<main>` of `dist/blog/page/2/index.html` holds:

```html
<h1>Blog</h1>
<ul>
<li><a href="/blog/post-3/">Post 3</a>, 2024-03-01</li>
<li><a href="/blog/post-2/">Post 2</a>, 2024-02-01</li>
</ul>

<nav aria-label="Pages">
<a href="/blog/">Newer posts</a>
Page 2 of 3
<a href="/blog/page/3/">Older posts</a>
</nav>
```

The page still builds as page 1, at its usual address and in its collection.
A file is never one of its own items, so `content/blog/index.md` leaves itself out of its list, and it stays in the collection everywhere else.
Pages 2 onwards are in no collection, and `reuben build` and `reuben check` count them, as "Built 9 pages" shows.
An empty list still builds page 1.

The `list` layout reads `pager`, so only paginated pages can use it.
A page that isn't paginated has no `pager`, and a block that reads it fails with ``Variable not found: pager``.

## The paginate table

| Key       | Required | What it does                                                                      |
| --------- | -------- | --------------------------------------------------------------------------------- |
| `from`    | yes      | The list, as `data.<key>[.<key>…]`, `collections.<name>` or `taxonomies.<name>`, as for [`generate`](@/guide/generate.md#the-generate-table). |
| `size`    | yes      | How many items each page shows, a whole number of at least 1.                      |
| `address` | no       | The pattern for the addresses of pages 2 onwards. It must hold `:number`.         |

Any other key in the table is an error.
A `paginate` table is an error in a `_dir.toml`, on a template, on `404.md`, and on a file that also sets `generate`.

A collection's items come in the collection's `sort` order, as `collections.<name>.pages` lists them.
An array in `data` gives its items in order, and a map gives its entries' values in key order.
A taxonomy, new in Reuben 0.9, gives its terms in slug order, counting the terms in the build, for an [index of terms](@/guide/taxonomies.md#split-an-index-of-terms) split into pages.

## What pager holds

Every page of a paginated file, page 1 included, sees `pager` in its blocks, sidecar, folder scripts and layout:

| Field    | What it holds                                                                 | Page 1 of the blog above |
| -------- | ----------------------------------------------------------------------------- | ------------------------ |
| `items`  | The page's items. A collection's items are maps, as `collections.<name>.pages` lists them, and a taxonomy's are [term maps](@/guide/taxonomies.md#what-a-term-holds). | Post 5 and Post 4 |
| `number` | The page's number, from 1.                                                    | `1`                      |
| `count`  | How many pages there are.                                                     | `3`                      |
| `size`   | How many items each page shows, from `paginate.size`.                         | `2`                      |
| `total`  | How many items there are.                                                     | `5`                      |
| `prev`   | The previous page's URL, or `""` on page 1.                                   | `""`                     |
| `next`   | The next page's URL, or `""` on the last page.                                | `"/blog/page/2/"`        |
| `first`  | Page 1's URL.                                                                 | `"/blog/"`               |
| `last`   | The last page's URL.                                                          | `"/blog/page/3/"`        |
| `urls`   | Every page's URL, in order.                                                   | `["/blog/", "/blog/page/2/", "/blog/page/3/"]` |

`pager` is read-only, as `page` and `data` are, which [Rhai blocks](@/guide/rhai-blocks.md#read-only-names) explains.

Between a file's pages, only `page.url` and `pager` change.
`page.title`, `page.draft`, `page.collection`, `page.collections` and `page.toc` are page 1's on every page.

## Addresses

Pages 2 onwards follow page 1's address:

| Page 1                                    | Page 2          | File written                |
| ----------------------------------------- | --------------- | --------------------------- |
| `/blog/`                                  | `/blog/page/2/` | `blog/page/2/index.html`    |
| `/blog`, with `trailing_slash = false`    | `/blog/page/2`  | `blog/page/2.html`          |
| `/`, the home page                        | `/page/2/`      | `page/2/index.html`         |
| `/`, with `trailing_slash = false`        | `/page/2`       | `page/2.html`               |

No page is built at `page/1/`.

`paginate.address` places pages 2 onwards instead.
It is a pattern in the syntax of [`address`](@/guide/addresses.md#give-a-folder-an-address-pattern), and it must hold `:number`, which gives each page's number:

```yaml
paginate:
  from: collections.blog
  size: 2
  address: /blog/p/:number/
```

Pages 2 and 3 are then at `/blog/p/2/` and `/blog/p/3/`.
The other tokens give page 1's values, so `/:path/p/:number/` gives `/blog/p/2/` for `content/blog/index.md`.
`:number` works only in `paginate.address`, so it is an error in a page's `address`, `prev_address` or `aliases`, a `_dir.toml`'s `address`, `generate.address` and `generate.prev_address`.

A page 1 whose address ends in `.html` needs `paginate.address`, since pages 2 onwards can't follow it:

```text
error: content/a.md: page 1 is at `/a.html`, which pages 2 onwards can't follow, so set `paginate.address` for them
```

## Drafts

A draft member of a collection, and a term that only drafts carry, counts only in a build with drafts.
Add two draft posts to the blog above, and its seven posts fill four pages, so page 4, which only the drafts make, is built only with `--drafts`.
With `--drafts`, the draft members count in `pager.total`, `pager.count`, `pager.last` and `pager.urls` too.

A page that only a draft member fills still has its file's own `page.draft`.
A draft paginated file builds none of its pages without `--drafts`.

## Redirects

A paginated file's `aliases` and `prev_address` [redirect](@/guide/redirects.md) to page 1.
With the default pagination address, each alias and the previous address also redirect their own numbered addresses to the pages there, so a list that moved keeps every page's address.
With this front matter on `content/blog/index.md`:

```yaml
aliases: [/posts/, /news.html]
prev_address: /journal/
```

the build writes these `_redirects` rules:

```text
/journal/ /blog/ 301
/journal/page/2/ /blog/page/2/ 301
/journal/page/3/ /blog/page/3/ 301
/news.html /blog/ 301
/posts/ /blog/ 301
/posts/page/2/ /blog/page/2/ 301
/posts/page/3/ /blog/page/3/ 301
```

Each numbered redirect follows the form of its alias, so `/posts` redirects `/posts/page/2` and `/archive/` redirects `/archive/page/2/`, whatever form the site's own pages use.
An alias that ends in `.html`, such as `/news.html`, redirects page 1 alone, as such an address has no numbered form.
A numbered page that only `--drafts` builds gets its redirects only then.

With a `paginate.address` of its own, a file's aliases and previous address redirect page 1 alone, and `reuben build` and `reuben check` warn about it:

```text
warning: content/blog/index.md has `aliases` and its own `paginate.address`, so only page 1 gets a redirect; pages 2 onwards get none
```

A numbered page's redirect onto another page's address is the usual [redirect error](@/guide/redirects.md#what-gets-a-redirect), naming the page as `content/blog/index.md (page 2)`.

## Links, checks, the sitemap and serve

A plain link to a numbered page's address, such as `/blog/page/2/`, resolves and is checked like a link to any page, and so is an `#anchor` on it, against that page's own ids.
A [source link](@/guide/linking.md) to the file, such as `@/blog/index.md`, is to page 1.

[Checks](@/guide/checks.md) run on each numbered page, and each finding names its page, so a problem that every page has is reported once for each.
The `missing-field` check never warns about a field read through `pager`.
`sitemap.xml` lists every numbered page, with the `<lastmod>` date of its file.

`reuben serve` renders a page of a paginated file again only when something it uses changes: its `pager` (its items, how many pages there are and their URLs), its file and that file's sidecar, folder scripts and `_dir.toml` files, any file it used, such as its layout, includes and modules, or what its code reads.
So an edit to one item renders the page that lists it alone, and an item added to the last page renders that page alone.
An item that comes or goes changes `pager.total` on every page, so a change to the total alone renders only the pages whose code may read it.
Code may read it when it names `pager.total`, or uses `pager` as a whole, such as printing it, giving it to a variable or passing it to a function or an include.
Code that only reads other fields, as in `pager.items` and `pager.number`, doesn't.
An item that can't be compared renders its page on every rebuild.

To see the pages a file makes, run [`reuben explain`](@/guide/explain.md#explain-generated-and-paginated-pages).
To move a paginated file, use [`reuben mv`](@/guide/moving.md#move-generate-and-paginate-files), which moves its numbered pages with it.

## Errors

A script error that several pages of a paginated file run into is reported once, listing each page, as `content/blog/index.md (page 2)`.
A problem with the table or its list is an error that names the file, and Reuben reports every such error in the site in one run:

```text
error: content/b.md: `paginate.address` `/b/:slug/` has no `:number`, so every numbered page would share it
error: content/b.md: `paginate`: `size` must be a whole number of at least 1, not `0`
error: content/d.md: `paginate` and `generate` can't both be set: a `generate` file has no page of its own to split
error: content/e.md: `from`: there is no `data.nope`, as `data` has no key `nope`
error: content/f.md: `from`: `data.menu.a.n` is a number, not an array or a map, so it has no items
error: content/g.md: `paginate.address` `/g/:year/:number/`: the address uses a date token but the page has no `date`
```

A `paginate.address` that doesn't expand, as for `content/g.md`, which has no `date`, is one error on the file, which then builds no numbered pages.
A data value that failed to load reports its own error, and the file builds one page.
A numbered page whose address another page has is the usual collision error:

```text
error: content/blog/index.md (page 2): builds to blog/page/2/index.html, which ./content/blog/page/2.md also builds to
```

Before 0.8, `paginate` was a field of your own, which scripts read as `page.paginate`.
A field of your own with that name, such as `paginate: true`, is now an error, so rename it:

```text
error: content/a.md: `paginate` splits a page's list across numbered pages, so it must be a table with `from` and `size`; rename a field of your own that uses the name
```
