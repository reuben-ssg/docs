---
title: Page addresses
weight: 10
description: Choose where each page is served, with trailing_slash, address patterns, slug and dated file names.
---

A page's address is the path it's served at, such as `/blog/hello/`.
By default, Reuben takes it from the page's path under `content/`, so `content/blog/hello.md` is served at `/blog/hello/` from the file `blog/hello/index.html`.
This page shows how to change that for the whole site, for a folder, or for one page.

Links to a page by its source file, such as `@/blog/hello.md`, follow its address wherever it goes, as [Page links](@/guide/linking.md) explains.
To keep a page's previous address working after you change it, add a [redirect](@/guide/redirects.md).

## Choose the form of every address

`trailing_slash` in `reuben.toml` picks the form of every page address.
It is `true` by default, which serves each page at an address that ends in `/`.
Set it to `false` to serve each page at an address without one, from an `.html` file:

```toml
trailing_slash = false
```

| Page                     | `trailing_slash = true`             | `trailing_slash = false`        |
| ------------------------ | ----------------------------------- | ------------------------------- |
| `content/about.md`       | `/about/`, from `about/index.html`  | `/about`, from `about.html`     |
| `content/blog/hello.md`  | `/blog/hello/`, from `blog/hello/index.html` | `/blog/hello`, from `blog/hello.html` |
| `content/blog/index.md`  | `/blog/`, from `blog/index.html`    | `/blog`, from `blog.html`       |
| `content/index.md`       | `/`, from `index.html`              | `/`, from `index.html`          |
| `content/404.md`         | `/404.html`                         | `/404.html`                     |

The home page stays `/` and `404.md` stays `/404.html` either way.
For a site with `about.md`, `404.md` and two posts in `blog/`, `trailing_slash = false` builds these files:

```text
dist/404.html
dist/about.html
dist/blog/hello.html
dist/blog/rye.html
dist/index.html
```

`reuben serve` serves `about.html` at `/about`, and redirects the other form, `/about/`, to it.
With `trailing_slash = true`, it redirects `/about` to `/about/` instead.

## Set one page's address

`address` in a page's front matter sets its address exactly:

```markdown
---
title: About
address: /about-us.html
---
```

The page is then served at `/about-us.html`, whatever its file is called.
An address starts with `/`, and its end decides the file Reuben writes:

| `address`         | File written            |
| ----------------- | ----------------------- |
| `/about-us/`      | `about-us/index.html`   |
| `/about-us.html`  | `about-us.html`         |
| `/about-us`       | `about-us.html`         |

`address` sets a page's address whatever `trailing_slash` says.
A `slug` or an `address` can't hold `\`, `?` or `#`, and no folder or file name in the address can hold `\` or `:`.

## Give a folder an address pattern

`address` in a `_dir.toml` is a pattern for every Markdown page in the folder and the folders below it.
A pattern holds tokens such as `:year` and `:slug`, which each page fills in.
This `content/blog/_dir.toml` serves each post under its year and month:

```toml
address = "/:year/:month/:slug/"
```

`content/blog/hello.md`, with `date: 2024-05-01`, is then served at `/2024/05/hello/`, and `content/blog/rye.md`, with `date: 2024-03-01`, at `/2024/03/rye/`:

```text
dist/2024/03/rye/index.html
dist/2024/05/hello/index.html
```

A page's own `address` replaces the folder's, and a `_dir.toml` in a folder below replaces the one above it, as other [folder defaults](@/configuration.md#_dirtoml) do.

### Tokens

These are the tokens, with the value each gives for `content/blog/recipes/pickles.md`:

```markdown
---
title: Pickles & Brine — Ça va
date: 2024-07-09
categories: [Food, Sour Things]
---
```

| Token         | What it gives                                                      | For `pickles.md`      |
| ------------- | ------------------------------------------------------------------ | --------------------- |
| `:year`       | The year of the page's `date`, in four digits.                     | `2024`                |
| `:month`      | The month of the `date`, in two digits.                            | `07`                  |
| `:day`        | The day of the `date`, in two digits.                              | `09`                  |
| `:slug`       | The page's slug: its `slug` field, or else its file name.          | `pickles`             |
| `:filename`   | The page's file name, without `.md` or a date prefix.              | `pickles`             |
| `:title`      | The page's title, slugified.                                       | `pickles-brine-ca-va` |
| `:section`    | The page's top-level folder under `content/`.                      | `blog`                |
| `:path`       | The page's folder under `content/`.                                | `blog/recipes`        |
| `:categories` | Each entry of the page's `categories` field, slugified, joined by `/`. | `food/sour-things` |

From Reuben 0.9, with `[taxonomies.categories]` declared, `:categories` gives the page's category slugs as that [taxonomy](@/guide/taxonomies.md#categories-in-addresses) makes them, each once, and its `slugs` table applies.

Slugifying lower-cases the text, drops accents, and turns the letters that have none into plain ones, such as `ß` into `ss`, `ø` into `o` and `æ` into `ae`.
Then each run of other characters becomes one `-`, and a `-` at either end is dropped.

One more token, `:number`, gives a page's number, and works only in [`paginate.address`](@/guide/paginate.md#addresses); anywhere else it is an error.

A token that gives nothing, such as `:categories` on a page without categories, leaves no empty segment, because Reuben joins the slashes on either side of it.
A date token on a page without a `date` is an error, and so is `:title` on a title that slugifies to nothing.

### What keeps its own address

A pattern applies to Markdown pages, with these exceptions:

- An `index.md` takes an `address` only from its own front matter, so a folder's index page stays at the folder's address unless it sets one itself.
- The home page, `content/index.md`, is always served at `/`, so setting `address` on it is an error.
- `404.md` is always served at `/404.html`, so setting `address` on it is an error.
- A template, such as a `.html` or `.xml` file with front matter, keeps its path, so it ignores a folder's `address`, and setting one on it is an error.

## Change the last segment with slug

`slug` in front matter replaces the last segment of a page's address:

```markdown
---
title: Rye bread
slug: crust
---
```

`content/bread.md` is then served at `/crust/`.
`page.slug` shows the slug, and the `:slug` token uses it.
`slug` names one page, so it works only in front matter, and `slug` in a `_dir.toml` is an error.

## Date-prefixed file names

A file name that starts with a date, such as `2024-05-01-hello.md`, sets the page's `date` to `2024-05-01`, unless its front matter sets one.
The rest of the name, `hello`, is its slug, so `content/blog/2024-05-01-hello.md` is served at `/blog/hello/`.
Only a real calendar date at the very start counts, so `2024-02-30-b.md` keeps its whole name as its slug.

### Upgrading from 0.6

In 0.6, a date-prefixed page kept the date in its address, as in `/blog/2024-05-01-hello/`.
The build warns about each such page, naming its 0.6 address, its new one, and both fixes:

```text
warning: content/blog/2024-05-01-hello.md moved from `/blog/2024-05-01-hello/` to `/blog/hello/`: set `slug: 2024-05-01-hello` to keep the 0.6 address, or redirect from it with `aliases` or `prev_address`
```

To keep the 0.6 address, set `slug: 2024-05-01-hello` on the page.
To use the new address and keep the previous one working, redirect from it, either with an alias on the page or with a pattern in the folder's `_dir.toml`:

```toml
prev_address = "/blog/:year-:month-:day-:slug/"
```

Either fix resolves the warning, and the build then writes a redirect from `/blog/2024-05-01-hello/` to `/blog/hello/`.
The `_dir.toml` pattern applies to every page in the folder, so each page there without a `date` gets a warning on every build instead:

```text
warning: content/blog/rye.md gets no redirect from `prev_address` `/blog/:year-:month-:day-:slug/` (set in content/blog/_dir.toml): the pattern uses a date token but the page has no `date`; give it an `aliases` entry if it had a previous address
```

Give such a page an `aliases` entry, or use an alias on each dated page instead of the pattern, as [Redirects](@/guide/redirects.md#redirect-a-folder-with-prev_address) explains.
[Redirects](@/guide/redirects.md) explains `aliases` and `prev_address`.
The warning goes away before Reuben 1.0.

## Errors

Reuben reports every address problem in one run, each against the file that caused it.
A bad pattern in a `_dir.toml` is one error naming that file, and a page that can't fill a token is an error naming the page and the `_dir.toml` the pattern came from.
In this site, `content/blog/_dir.toml` sets `address = "/:year/:slug/"`, `content/menu/_dir.toml` sets `address = "/menu/:colour/"`, and the other files set what their errors name:

```text
error: content/404.md: `404.md` is always served at `/404.html`, so it can't set `address`
error: content/blog/nodate.md: the address uses a date token but the page has no `date` (the address `/:year/:slug/` is set in ./content/blog/_dir.toml)
error: content/index.md: the home page is always served at `/`, so it can't set `address`
error: content/menu/_dir.toml: address `/menu/:colour/` has an unknown token `:colour`
error: content/q.md: `slug` "what?" can't contain `?`
error: content/rel.md: address `about/` must start with `/`
error: content/shop/_dir.toml: `slug` names one page, so it can't be set in `_dir.toml`
Found 7 errors in 7 files
```

Two pages, or a page and a static file, that build to the same file are one error naming every source that writes it.
A page built to a file is an error too when another page is written inside a folder of the same name.
Here `rye.md` and `rye2.md` both set `address: /rye.html` beside a `static/rye.html`, `f.md` sets `address: /f.html`, and `g.md` sets `address: /f.html/g/`:

```text
error: content/f.md: builds to the file f.html, but ./content/g.md writes inside a folder of that name
error: content/rye.md: builds to rye.html, which ./content/rye2.md, ./static/rye.html also build to
Found 2 errors in 2 files
```

A folder or file name of only dots or spaces, which Windows can't create, is an error too, and so are names that differ only by trailing dots or spaces, such as `notes./` and `notes/`, since Windows drops them.

[`reuben explain`](@/guide/explain.md) shows a page's address on its first line, and its slug as `page.slug`.
