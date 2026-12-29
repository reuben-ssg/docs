---
title: Tags and categories
weight: 15
description: Declare tags and categories in reuben.toml, then build a page for each term, an index of terms, and links from every page to its terms.
---

Taxonomies are new in Reuben 0.9.

A taxonomy turns a front matter list, such as `tags` or `categories`, into terms that Reuben gathers from every page.
Each term has a slug, a name, a list of the pages that carry it and, once a file makes one, a page of its own.
Use a taxonomy for a page per tag, an index of tags, and links from each post to its tags.

Reuben builds no term pages by itself.
You write one [`generate`](@/guide/generate.md) file for the term pages and an ordinary page for the index, so they have front matter, layouts and addresses like any other page.

## Declare a taxonomy

A `[taxonomies.<name>]` table in `reuben.toml` makes the front matter field `<name>` a taxonomy:

```toml
[taxonomies.tags]
sort = "-date"

[taxonomies.categories]
```

The table can be empty.
`sort` orders each term's pages, as a [collection's `sort`](@/guide/collections.md#sort-a-collection) does, and `slugs` gives a term a slug of its own, as [Slugs and names](#slugs-and-names) shows.
[Configuration](@/configuration.md#taxonomies) lists the keys and the names a taxonomy can't take.

Declaring a taxonomy doesn't change the field itself.
`page.tags` is still the list as the page writes it, so scripts that read it keep working.
A field that `reuben.toml` doesn't declare means nothing special, whatever its name.

## Tag the pages

Each page lists its terms as a list of text or numbers:

```markdown
---
title: Rye bread
date: 2024-03-01
tags: [Bread, Rye]
categories: [Baking]
---
Dark and dense.
```

A field can come from a [`_dir.toml`](@/configuration.md#_dirtoml), as any front matter can, so `tags = ["Guide"]` in `content/guide/_dir.toml` tags every page in the folder.

Pages carry terms when they could join a [collection](@/guide/collections.md): Markdown pages and `.html` templates in a folder of `content/`, `index.md` files included.
These carry no terms:

- Pages directly under `content/`, the home page included, which are in no collection.
- Other templates, such as `feed.xml`, and files under `static/`.
- `generate` files and the pages they make, term pages included.
- Pages 2 onwards of a [paginated](@/guide/paginate.md) file, while page 1 carries its file's terms.

A page directly under `content/`, a template, a file under `static/` or a `generate` file that sets a taxonomy field itself, rather than from a `_dir.toml`, gets a warning saying it carries no terms:

```text
warning: content/about.md: `tags` gives this page no terms, as a page directly under content/ is in no collection
```

A page in a collection folder that `exclude` or `where` leaves out of every collection still carries its terms.

Each entry is trimmed, and an entry that a page lists twice, in any spelling of one slug, counts once on that page.
A number is its text, so `2.0` is the term `2` and `1.5` is the term `1.5`.

## Make a page for each term

This site declares the two taxonomies above and has four posts:

| Post                       | `date`       | `tags`             |
| -------------------------- | ------------ | ------------------ |
| `content/blog/rye.md`      | `2024-03-01` | `[Bread, Rye]`     |
| `content/blog/pickles.md`  | `2024-05-01` | `[Sour, Bread]`    |
| `content/blog/reuben.md`   | `2024-07-01` | `[Bread, Sour]`    |
| `content/notes/c.md`       | `2024-08-01` | `["C++"]`          |

`rye.md` also has `categories: [Baking]`, as in the example above.

`content/tags/term.md` makes a page for each tag:

```markdown
---
title: Tag
layout: tag
generate:
  from: taxonomies.tags
  address: /tags/:slug/
  title: name
---
```

`from: taxonomies.tags` gives one item per term, and `title: name` gives each page its term's name as its title.
Without `generate.title`, every term page has the file's `title`.

The `<main>` of its layout, `layouts/tag.html`, lists the term's pages through `item`:

```html
<main>
<h1>Pages tagged {{ page.title }}</h1>
<ul>
{% let list = ""; for p in item.pages { list += `<li><a href="${p.url}">${escape(p.title)}</a></li>` + "\n"; } %}
{{ raw(list) }}
</ul>
</main>
```

`content/tags/index.md` lists every tag with its page count:

```markdown
---
title: Tags
---
{%
let list = "";
for t in taxonomies.tags {
    list += `- [${t.name}](${t.url}) (${t.count})` + "\n";
}
%}

{{ markdown(list) }}
```

With a home page beside them, `reuben build` writes ten pages, among them the index and a page for each of the four tags:

```text
dist/tags/bread/index.html
dist/tags/c/index.html
dist/tags/index.html
dist/tags/rye/index.html
dist/tags/sour/index.html
```

The `<main>` of `dist/tags/bread/index.html` lists the posts newest first, as `sort = "-date"` asks:

```html
<h1>Pages tagged Bread</h1>
<ul>
<li><a href="/blog/reuben/">The Reuben</a></li>
<li><a href="/blog/pickles/">Pickles</a></li>
<li><a href="/blog/rye/">Rye bread</a></li>
</ul>
```

The index lists the terms in slug order:

```html
<ul>
<li><a href="/tags/bread/">Bread</a> (3)</li>
<li><a href="/tags/c/">C++</a> (1)</li>
<li><a href="/tags/rye/">Rye</a> (1)</li>
<li><a href="/tags/sour/">Sour</a> (2)</li>
</ul>
```

`C++` has the slug `c`, which [Slugs and names](#slugs-and-names) shows how to change.

`content/tags/term.md` at `/tags/:slug/` and `content/tags/index.md` at `/tags/` are the layout this guide recommends, but any address works.
Since `content/tags/` is a folder of `content/`, it is also the collection `tags`, which holds the index alone, as the `generate` file builds no page of its own.
That does no harm, and it is separate from `taxonomies.tags`.

### One file for each taxonomy

One `generate` file makes a taxonomy's term pages, and a second one over the same taxonomy is an error on each file:

```text
error: content/tags/term.md: content/topics/term.md also makes a page for each `taxonomies.tags` term, but a term has one page; keep one of the files
error: content/topics/term.md: content/tags/term.md also makes a page for each `taxonomies.tags` term, but a term has one page; keep one of the files
```

A site with no `generate` file over a taxonomy has no pages for its terms, and every term's `url` is `""`.

### What the term page can set

A term page's slug and `item_key` are its term's slug, so `generate.slug` is an error over a taxonomy.
`generate.title` and `generate.date` can name only `name` and `slug`, the fields a term has before its page renders.
A term has no date, so a term page has its file's `date`, if any.

Every other key works as for any [`generate`](@/guide/generate.md) file.
`generate.prev_address` gives each term page a [redirect](@/guide/redirects.md), and an address can use `:title`, the term's name slugified, in place of `:slug`.

## What a term holds

Each term, in `taxonomies.<name>`, a term page's `item` and a term index's `pager.items`, is a map:

| Field   | What it holds                                                                                          |
| ------- | ------------------------------------------------------------------------------------------------------ |
| `name`  | The term's name, as [Slugs and names](#slugs-and-names) picks it.                                      |
| `slug`  | The term's slug.                                                                                       |
| `url`   | The URL of the term's page, or `""` when no page is built for it in this build.                        |
| `count` | How many pages in the build carry the term.                                                            |
| `pages` | Those pages, in the taxonomy's `sort` order, or else by path.                                          |

Each page in `pages` is a map, as [`collections.<name>.pages`](@/guide/collections.md#what-a-collection-holds) lists it, with `summary` and `terms` included.
`pages` works like a collection: it has `len()`, indexing, `for`, `map`, `filter` and `sort_by`, and `.pages` gives it as a list.

## Link a page to its terms

`page.terms` is a map from each declared taxonomy's name to the page's terms in it, in the order its field lists them.
Each term is a map of `name`, `slug` and `url`, with no `count` or `pages`.
In the site above, which has no `generate` file over `categories`, `{{ page.terms.to_json() }}` on `content/blog/rye.md` gives:

```json
{"categories":[{"name":"Baking","slug":"baking","url":""}],"tags":[{"name":"Bread","slug":"bread","url":"/tags/bread/"},{"name":"Rye","slug":"rye","url":"/tags/rye/"}]}
```

So a layout links each post to its tags:

```html
{% let tags = ""; for t in page.terms.tags { if t.url != "" { tags += `<a href="${t.url}">${escape(t.name)}</a> `; } } %}
{{ raw(tags) }}
```

Testing `t.url != ""` keeps the layout working on a site, or in a build, with no page for a term.

Every page has every declared taxonomy as a key, with `[]` where it carries none of its terms, so one layout can read `page.terms.tags` on every page without `?`.
On a site with no taxonomies, `page.terms` is `#{}`.
Collection items have `terms` too, so a blog index can list each post's tags with links.

## List every term

`taxonomies` is a map from each declared taxonomy's name to its terms, in slug order.
Blocks, sidecars, folder scripts and layouts see it, as they see `collections`.
On a site with no taxonomies, it is `#{}`.

Like `collections`, `taxonomies` is [read-only](@/guide/rhai-blocks.md#read-only-names).
To order the terms another way, sort a copy, as this page lists the most-used tags first:

```markdown
---
title: Popular tags
---
{%
let tags = taxonomies.tags;
tags.sort(|a, b| b.count - a.count);
let list = "";
for t in tags {
    list += `- ${t.name}: ${t.count}` + "\n";
}
%}

{{ markdown(list) }}
```

```html
<ul>
<li>Bread: 3</li>
<li>Sour: 2</li>
<li>C++: 1</li>
<li>Rye: 1</li>
</ul>
```

To change a term's pages, copy them into a list with `.pages` first, as in `let p = item.pages.pages;`.

An [include](@/guide/includes.md) and a collection's `where` don't see `taxonomies`.
Pass an include what it needs, such as `include("tags.md", #{ tags: taxonomies.tags })`.

Terms' `pages` are built only when some script names `taxonomies`, or a `generate` or `paginate` file reads a taxonomy.
A site that reads only `page.terms` doesn't read its pages twice.

## Split an index of terms

`paginate` over a taxonomy splits a long index of terms across numbered pages.
`content/tags/all.md` lists the four tags above two at a time:

```markdown
---
title: All tags
paginate:
  from: taxonomies.tags
  size: 2
---
{%
let list = "";
for t in pager.items {
    list += `- [${t.name}](${t.url}) (${t.count})` + "\n";
}
%}

{{ markdown(list) }}
```

It builds `/tags/all/` and `/tags/all/page/2/`, which lists `Rye` and `Sour`.
`pager.items` holds term maps, and `pager.total` counts the terms in the build.
Any number of paginated files can read one taxonomy, and they give the terms no `url`.

A term page itself can't be split into numbered pages yet, as a file can't set both `generate` and `paginate`.

## Slugs and names

A term is one slug in one taxonomy.
Its slug is the entry slugified, by the rule the [`:title` token](@/guide/addresses.md#tokens) uses, so `Sour Things` has the slug `sour-things`.

That rule turns every run of characters other than ASCII letters and digits into one `-`, so `C++`, `C#` and `C` all give `c`, and an entry such as `🦀` or `日本語` gives nothing.
`slugs` in `reuben.toml` gives such a term a slug of its own, keyed by the term as pages write it:

```toml
[taxonomies.tags.slugs]
"C++" = "cpp"
"C#" = "csharp"
"日本語" = "japanese"
```

The key matches the trimmed entry exactly, so `"C++"` maps `C++` but not `c++`.
Each value must already be a slug, as `slugify` would make it, of at most 200 bytes.
An entry with no slug and no `slugs` entry is an error on the page, and so is one whose slug is over 200 bytes.

Every build warns about a `slugs` entry that no page uses:

```text
warning: reuben.toml: `taxonomies.tags.slugs.Golang` maps a term no page uses
```

### Two spellings of one term

Entries with one slug are one term.
If `pickles.md` above wrote `bread` while the other posts write `Bread`, they would make one term, `bread`.
The term's name is the spelling the most pages use, and when spellings tie, the first in code point order.
Drafts count toward the name, so a term's name and slug are the same with and without `--drafts`.

Every build warns once about each term its pages write more than one way, listing each spelling with its pages:

```text
warning: tags term "bread" is written 2 ways: "Bread" (content/blog/reuben.md, content/blog/rye.md) and "bread" (content/blog/pickles.md); they are one term, named "Bread"; to keep them apart, give one a slug of its own in `[taxonomies.tags.slugs]`
```

To merge them, write one spelling everywhere.
To keep them apart, give one a slug of its own in `slugs`.

The warning lists only the pages in the build, marking a draft `(draft)` with `--drafts`, so a merge that only drafts cause warns only then.

## Drafts

A draft's terms count only with `--drafts`.
A term that only drafts carry, and its page, exist only in a build with `--drafts`, and `reuben build` counts that page with the drafts it skipped.
With `--drafts`, draft pages count in each term's `count` and are listed in its `pages`.

A term's `url` is `""` in a build that leaves its page out, such as when the term file is a draft or every page that carries the term is.

## Categories in addresses

The [`:categories` token](@/guide/addresses.md#tokens) joins a page's categories into its address.
With `[taxonomies.categories]` declared, it gives the page's category slugs as the taxonomy makes them, `slugs` included, each slug once, in the page's order.
This page, with `address: /:categories/:slug/`, shows the difference:

```markdown
---
title: Pickles
address: /:categories/:slug/
categories: [Food, Sour Things, food]
---
```

| `reuben.toml`                                              | Address                  |
| ---------------------------------------------------------- | ------------------------ |
| No `[taxonomies.categories]`                               | `/food/sour-things/food/pickles/` |
| `[taxonomies.categories]`                                  | `/food/sour-things/pickles/` |
| `[taxonomies.categories.slugs]` with `"Sour Things" = "sour"` | `/food/sour/pickles/` |

So declaring `categories` can move a page's address, and a [redirect](@/guide/redirects.md) keeps the previous one working.
A page with a bad entry in `categories` gets none of its categories in its address, as well as the error.
`:categories` is still an error in `generate.address`, `generate.prev_address` and `paginate.address`.

## Links, checks, the sitemap and serve

Term pages are generated pages, so they are linked, checked and listed in the sitemap as [generated pages](@/guide/generate.md#checks-the-sitemap-and-serve) are, each named as `content/tags/term.md (item "bread")`.
A term page and another page at one address are the usual collision error.

A term that no page carries any more, as when its only spelling changes, has no page and gets no redirect.
A link to its previous address is then a broken link.

`reuben serve` renders a page again when its `page.terms` changes, even without an edit to the page, as when another page changes a term's name.
It renders a term page again only when its term's name, slug, URL or count changes, or a page that carries the term changes, and a page that reads `taxonomies` when any term changes.
So adding a tag to one post renders that post, the term pages that list it, and the pages that read `taxonomies` or show the post's terms, and no other post.

[`reuben explain`](@/guide/explain.md) lists `page.terms` as set by Reuben, and the [`missing-field` check](@/guide/checks.md#missing-field) knows it.
[`reuben mv`](@/guide/moving.md#what-stops-a-move) refuses a move that would leave a term with no page:

```text
error: `content/tags/term.md` would no longer make its page at `/tags/c/` after the move, as no page would carry the `tags` term "C++"; keep a page that carries it, or redirect that address in `static/_redirects`
```

## Errors

Reuben reports every problem with a taxonomy in one run, beside the site's other errors.
A taxonomy field that isn't a list, or an entry that isn't text or a number, is an error naming the page or `_dir.toml`, the field and the entry:

```text
error: content/blog/bad.md: `categories`: "🦀" slugifies to nothing; give it a slug in `[taxonomies.categories.slugs]`
error: content/blog/bad.md: `categories`: entry 2 is true or false, not text or a number
error: content/blog/bad.md: `categories`: entry 3 is empty
error: content/blog/bad.md: `tags` must be a list, even of one term; write it as `["Bread"]`
```

A page with such an error carries none of that taxonomy's terms, and it still builds.
These checks run on every page, those that carry no terms included, and on every `_dir.toml`, even one with no page under it.

A problem with a `generate` or `paginate` file over a taxonomy is an error naming the file:

```text
error: content/tags/all.md: `from`: there is no taxonomy `tag`; the taxonomies are `categories` and `tags`
error: content/tags/slug.md: `generate.slug` can't be set over `taxonomies.tags`: each term's page has the term's slug, by which the term finds its page
error: content/tags/slug.md: `generate.title` names `count`, which a term has only once its page renders; it can name `name` or `slug`
```

A page or `_dir.toml` that sets `terms` is an error, since Reuben gives a page's terms as `page.terms`:

```text
error: content/blog/t.md: `terms` is the page's terms, which Reuben gives as `page.terms`; rename a field of your own that uses the name
```

A collection's `where` that reads `page.terms` is an error, since `where` runs before term pages exist; read the field as written, such as `page.tags`, instead.
[Configuration](@/configuration.md#taxonomies) lists the errors in `[taxonomies]` itself.
