---
title: Collections
weight: 7
description: Turn a folder of pages, or several, into a sorted list and a tree that layouts can read.
---

A collection is a top-level folder of `content/` that holds at least one page, or a set of folders you name in `reuben.toml`.
Reuben gives every collection to every page and layout as `collections.<name>`, with its pages in order and its folder structure as a tree.
Use a collection to build a blog index, a list of recent posts, or a sidebar.

[Configuration](@/configuration.md#collections) lists the settings a collection takes.
This page shows how to use the collection from a page.

## Make a collection

A folder directly under `content/` is a collection, and you don't have to declare it.
`content/posts/` is the collection `posts`.
Pages directly in `content/`, such as `index.md`, belong to no collection.

To change how a collection behaves, add a table for it in `reuben.toml`:

```toml
[collections.posts]
name = "blog"
sort = "-date"
layout = "post"
```

This renames the collection to `blog`, so scripts read `collections.blog`.
It sorts the pages by `date`, newest first, because the `-` in front of the field reverses the order.
It also gives every page in the folder the `post` [layout](@/guide/layouts.md).

A collection set up in `[collections]` always exists, even when no page is in it, such as when every page in its folder is a draft.
Then `collections.posts.len()` is `0`, where a folder that isn't set up and has no pages has no collection, so `collections.posts.len()` is an error.

## Span several folders

An entry whose name isn't a top-level folder defines an extra collection, beside the automatic one for each folder.
`folders` lists the folders under `content/` that it spans:

```toml
[collections.writing]
folders = ["blog", "essays"]
exclude = ["blog/archived"]
sort = "-date"
```

The site then has `collections.writing` alongside `collections.blog` and `collections.essays`.
An extra collection without `folders` is an error, because it has no folder of its own:

```text
error: reuben.toml: config: `[collections.ghost]` isn't a folder under content/; add `folders`
```

The tree of a collection that spans several folders has one child per folder, so `collections.writing.tree.children` holds a node for `blog` and one for `essays`.
An extra collection can't set `layout`, since a page's layout comes from the collection of its own top-level folder.

## Leave pages out

`exclude` lists subfolders of the collection's folders to leave out, with everything inside them.
`where` is a [Rhai](https://rhai.rs/book/) expression that a page must make `true` to be in the collection:

```toml
[collections.featured]
folders = ["blog", "essays"]
where = "page.featured == true"
```

`where` and `exclude` work in a folder's own entry too, so `exclude = ["blog/archived"]` under `[collections.blog]` leaves those pages out of `collections.blog`.
A `where` expression sees only `page`, as a script does, but without `page.toc` and `page.collections`, and only Rhai's own functions, without `print`, `debug`, `sleep` and `timestamp`.
It can't read `site`, `data` or `collections` for now.

Take a site with these pages and both entries above:

```text
content/
├── blog/
│   ├── archived/
│   │   └── gone.md
│   ├── hello.md
│   └── rye.md
├── essays/
│   └── pickles.md
└── index.md
```

`hello.md` and `gone.md` set `featured: true`, and each page has a `date`.
`content/index.md` lists the writing:

```markdown
---
title: Home
---
{%
let items = "";
for post in collections.writing {
    items += `- ${post.title}, ${post.date}` + "\n";
}
%}

{{ markdown(items) }}

The blog has {{ collections.blog.len() }} pages, and {{ collections.featured.len() }} pieces are featured.
```

Reuben builds this HTML:

```html
<ul>
<li>On pickles, 2024-06-01</li>
<li>Hello, 2024-05-01</li>
<li>Rye, 2024-03-01</li>
</ul>
<p>The blog has 3 pages, and 2 pieces are featured.</p>
```

`gone.md` is in `collections.blog` and `collections.featured`, but `exclude` leaves it out of `collections.writing`.

## Which collections a page is in

`page.collections` lists the public name of every collection a page is in, sorted.
`page.collection` names the collection of the page's top-level folder, the one its layout comes from, even when a `where` or an `exclude` leaves the page out of it.
[`reuben explain`](@/guide/explain.md) shows both, here for `content/blog/hello.md`:

```text
page.collection       "blog"                                                                  computed
page.collections      ["blog", "featured", "writing"]                                         computed
collections.blog      3 pages                                                                 collection blog
collections.essays    1 page                                                                  collection essays
collections.featured  2 pages                                                                 collection featured
collections.writing   3 pages                                                                 collection writing
```

Reuben sets `page.collections` itself, so a front matter field named `collections` is replaced by it.

A file with a [`generate`](@/guide/generate.md) table isn't in its folder's collection, and the pages it makes join no collection.
A [paginated](@/guide/paginate.md) page is in its collections as page 1, and its pages 2 onwards are in none.

## Read a collection

Take this site, which has four pages in `content/posts/` and the `post` layout:

```text
layouts/
└── post.html
content/
├── index.md
└── posts/
    ├── archive/
    │   └── old.md
    ├── first.md
    ├── index.md
    └── second.md
```

The layout, `layouts/post.html`, wraps each page in a minimal HTML page:

```html
<!doctype html>
<html lang="en">
<head>
<meta charset="utf-8">
<title>{{ page.title }}</title>
</head>
<body>
<main>
<article>
<h1>{{ page.title }}</h1>
{{ content }}
</article>
</main>
</body>
</html>
```

The three posts have a `title` and a `date`.
`second.md` also has a `description`.
`content/posts/index.md` lists them:

```markdown
---
title: Blog
---
{%
let items = "";
for post in collections.blog {
    if post.path != page.path {
        items += `- [${post.title}](${post.url}), ${post.date}: ${post.summary}` + "\n";
    }
}
%}

{{ markdown(items) }}

The newest post is {{ collections.blog[0].title }}.
The oldest is {{ collections.blog.sort_by("date")[0].title }}.
```

The setup block loops over the collection, skips the index page itself, and builds a Markdown list.
`markdown()` turns the list into HTML.
Reuben builds this HTML for the page:

```html
<ul>
<li><a href="/posts/second/">Second post</a>, 2024-03-01: A short summary.</li>
<li><a href="/posts/first/">First post</a>, 2024-01-05: The first body paragraph.</li>
<li><a href="/posts/archive/old/">Old post</a>, 2023-06-01: An old paragraph.</li>
</ul>
<p>The newest post is Second post.
The oldest is Old post.</p>
```

The newest post comes first because of `sort = "-date"`.
The `sort_by("date")` call in the last line makes a second, oldest-first list without changing the collection.

## What a collection holds

A collection works like a list of pages, and it has a few extras:

| Use                                  | What it gives                                                     |
| ------------------------------------ | ----------------------------------------------------------------- |
| `collections.blog.len()`             | The number of pages.                                              |
| `collections.blog[0]`                | One page, by position. An index past the end is an error.         |
| `for post in collections.blog { }`   | Each page in order.                                               |
| `collections.blog.pages`             | The pages as a list.                                              |
| `collections.blog.tree`              | The folder structure as nested maps. Described below.                   |

A collection also has three methods, and each gives a list:

- `.sort_by("field")` gives the pages sorted by a field.
  Put `-` before the name to reverse the order.
- `.filter(|p| test)`, which takes a [Rhai closure](https://rhai.rs/book/), gives the pages for which the test is `true`.
  The test must return `true` or `false`.
- `.map(|p| value)` gives one value for each page, such as `p.title`.

Each page in `.pages` is a map of the page's fields:

| Field         | What it holds                                                                  |
| ------------- | ------------------------------------------------------------------------------ |
| `title`       | The title from the front matter.                                               |
| `description` | The description, or `()` when the page has none.                               |
| `summary`     | The description, or else the plain text of the first paragraph.                |
| `date`        | The date as text, or `()` when the page has none.                              |
| `weight`      | The weight, or `()` when the page has none.                                    |
| `layout`      | The layout name from the front matter, or `()`.                                |
| `draft`       | `true` for a draft page built with `--drafts`, and `false` otherwise.          |
| `url`         | The page's URL, such as `/posts/first/`.                                       |
| `path`        | The source path under `content/`, such as `posts/first.md`.                    |
| `slug`        | The last part of the URL.                                                      |
| `collection`  | The name of the collection of the page's top-level folder.                     |
| `collections` | The names of every collection the page is in, sorted.                          |
| `toc`         | The page's headings.                                                           |
| `terms`       | The page's terms in each [taxonomy](@/guide/taxonomies.md#link-a-page-to-its-terms), new in Reuben 0.9. |

Any other front matter field, such as `tags`, is in the map too.
A collection holds the pages that are in the build, so a draft page isn't in any collection unless you build with `--drafts`.
Pages that aren't Markdown, such as `.html` templates, join a collection too, but other templates, such as an `.xml` feed, don't.

## Sort a collection

The `sort` setting names a page field.
Reuben orders the pages by that field, and by path when two pages tie.
Without a `sort` setting, a collection is ordered by path.
These rules apply to `sort` and to `.sort_by()`:

- Numbers sort before text, and text sorts before missing values, whichever direction you sort in.
- A `date` is text, so `2024-03-01` sorts correctly because the year comes first.
- A page that doesn't have the field comes last.

A guide such as this one uses `weight` for its order.
Each page sets `weight: 1`, `weight: 2` and so on, and the collection sets `sort = "weight"`:

```toml
[collections.guide]
sort = "weight"
```

## Use the tree

`collections.blog.tree` is the folder structure, starting at the collection's own folder.
Each node is a map with a `title`, a `url`, a `path`, `is_dir`, and a list of `children`.
The tree is sorted by the same `sort` setting as the collection.

A folder that has an `index.md` takes its title and URL from that page.
A folder without one has the folder's name as its `title` and an empty `url`.
The `archive` folder in the example has no `index.md`, so its node has the title `archive` and an empty `url`.

This module, `modules/outline.rhai`, turns a node's children into nested lists:

```rhai
// Turns the `children` of a collection's tree into nested lists.
fn outline(children) {
    if children.len() == 0 {
        return "";
    }
    let html = "<ul>";
    for node in children {
        html += `<li>${escape(node.title)}${outline(node.children)}</li>`;
    }
    html + "</ul>"
}
```

The function calls itself for each folder.
A page whose folder binds the [module](@/guide/modules.md) outputs its result with `raw()`:

```markdown
{{ raw(outline::outline(collections.blog.tree.children)) }}
```

```html
<ul><li>Second post</li><li>First post</li><li>archive<ul><li>Old post</li></ul></li></ul>
```

A theme can build a sidebar from the tree with a module like this one; this site's theme does.

## Errors

Two collections can't share a name.
If you give a collection a name that another one has, Reuben reports an error naming both, whether they are two `[collections]` entries or a folder and an entry:

```text
error: reuben.toml: config: two collections are named "posts": `[collections.blog]` and `[collections.essays]`; give one another `name`
```

```text
error: reuben.toml: config: two collections are named "essays": the folder `content/essays` and `[collections.writing]`; give one another `name`
```

A clash between two entries is reported even when one of them has another error, such as a mistyped value or a folder that doesn't exist:

```text
error: reuben.toml: config: `collections.notes.sort`: invalid type: integer `3`, expected a string
error: reuben.toml: config: two collections are named "x": `[collections.notes]` and `[collections.writing]`; give one another `name`
Found 2 errors in 1 file
```

Each folder in `folders` and `exclude` must exist, an `exclude` must be inside one of the collection's folders, and no folder in `folders` can be inside another:

```text
error: reuben.toml: config: `collections.writing.exclude`: `blog/zzz` isn't a folder under content/
error: reuben.toml: config: `collections.writing.exclude`: `essays` isn't inside any of the collection's `folders`
error: reuben.toml: config: `collections.writing.folders`: `blog/archived` is inside `blog`, so its pages would be listed twice; keep only `blog`
error: reuben.toml: config: `collections.writing.folders`: `nope` isn't a folder under content/
Found 4 errors in 1 file
```

A `where` with a syntax error, or one that reads anything but `page`, is a config error.
A `where` that fails on a page, or gives something other than `true` or `false`, is an error for each way it fails, listing every page that fails that way:

```text
error: reuben.toml: config: `collections.a.where`: Script is incomplete at position 17 of `where`
error: reuben.toml: config: `collections.b.where`: Undefined variable: site at position 1 of `where`
error: `where` of collection `c`: `where` must give true or false
   --> reuben.toml:13:1
   |
13 | where = "page.date"
   | ^
   = while rendering content/blog/archived/gone.md, content/blog/hello.md and content/blog/rye.md
error: `where` of collection `d`: Function not found: len (()) at position 11 of `where`
   --> reuben.toml:17:1
   |
17 | where = "page.tags.len() > 0"
   | ^
   = while rendering content/blog/archived/gone.md, content/blog/hello.md and content/blog/rye.md
Found 4 errors in 1 file
```

Here each of the entries `a` to `d` sets `folders = ["blog"]`, `a` sets `where = "page.featured =="`, `b` sets `where = "site.title == 1"`, and no page in `blog/` has `tags`.
To read a field that only some pages have, guard it:

```toml
where = '"tags" in page && page.tags.len() > 0'
```

A `filter` test that doesn't return `true` or `false` is an error, and so is an index past the end of a collection:

```text
error: Runtime error: index 9 is out of range for a collection of 1
  --> content/posts/a.md:4:21
  |
4 | {{ collections.posts[9] }}
  |                     ^
error: Runtime error: filter: the function must return true or false, not i64
  --> content/posts/a.md:6:22
  |
6 | {{ collections.posts.filter(|p| 1) }}
  |                      ^
```

[`reuben explain`](@/guide/explain.md) shows each collection a page can read, with its page count:

```text
page.collection   "blog"                                                           computed
collections.blog  4 pages                                                          collection blog
```
