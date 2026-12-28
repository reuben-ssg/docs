---
title: Redirects
weight: 11
description: Keep a page's previous addresses working with aliases and prev_address, written as _redirects rules and redirect pages.
---

When a page's [address](@/guide/addresses.md) changes, links to the previous address from other sites and bookmarks stop working.
A redirect sends a visitor from the previous address to the page.
Reuben writes a redirect for each previous address a page lists in `aliases`, and for each one a folder's `prev_address` pattern gives.
Generated and paginated pages get theirs as [the section below](#redirect-generated-and-paginated-pages) explains.

## Redirect with aliases

`aliases` in a page's front matter lists the previous addresses that redirect to it:

```markdown
---
title: About
aliases: ["/about-us.html", "/team/"]
---
```

Each alias is one exact site-relative address, starting with `/`, with no `:token`.
Markdown pages and `.html` templates can set `aliases`, but a `_dir.toml` can't, since each alias names one page.

With a `base_url` of `https://example.com/`, the build writes `_redirects` with one rule for each alias:

```text
/about-us.html /about/ 301
/team/ /about/ 301
```

It also writes a small redirect page at each alias, so `dist/about-us.html` and `dist/team/index.html` hold:

```html
<!doctype html>
<html lang="en">
<head>
<meta charset="utf-8">
<title>About</title>
<meta http-equiv="refresh" content="0; url=/about/">
<link rel="canonical" href="https://example.com/about/">
<meta name="robots" content="noindex">
</head>
<body>
<p>This page has moved to <a href="/about/">About</a>.</p>
</body>
</html>
```

## Redirect a folder with prev_address

`prev_address` is a pattern, in the same syntax as [`address`](@/guide/addresses.md#give-a-folder-an-address-pattern), for the address each Markdown page had before.
Set it in a `_dir.toml` for a whole folder, or in one page's front matter.
Set beside `address`, it moves a folder to new addresses in one step and keeps each page reachable at its previous one.

This `content/blog/_dir.toml` moves the posts from day-and-`.html` addresses to month-and-slash ones:

```toml
address = "/:year/:month/:slug/"
prev_address = "/:year/:month/:day/:slug.html"
```

`content/blog/hello.md`, with `date: 2024-05-01`, is now served at `/2024/05/hello/`, and `_redirects` gets this rule:

```text
/2024/05/01/hello.html /2024/05/hello/ 301
```

A page that `prev_address` can't give an address, such as one without a `date` under `:year`, gets no redirect.
Every build warns about it, naming the page, the pattern and why, until you give the page an `aliases` entry of its own.
Here `content/blog/_dir.toml` sets only `prev_address = "/:year/:slug.html"`, and `content/blog/undated.md` has no `date`:

```text
warning: content/blog/undated.md gets no redirect from `prev_address` `/:year/:slug.html` (set in content/blog/_dir.toml): the pattern uses a date token but the page has no `date`; give it an `aliases` entry if it had a previous address
```

Like `address`, `prev_address` applies to Markdown pages, and an `index.md` takes it only from its own front matter.
Templates and `404.md` can't set it.

## Redirect generated and paginated pages

A [`generate` file](@/guide/generate.md#keep-previous-addresses) can't set `aliases` or `prev_address`, since it has no page of its own.
Its `generate.prev_address` takes a pattern, or a list of them, and each pattern gives every page it makes a redirect from the address the pattern gives that page:

```yaml
generate:
  from: data.team
  address: /team/:slug/
  prev_address: [/crew/:slug/, /staff/:slug.html]
```

```text
/crew/alice/ /team/alice/ 301
/crew/bob/ /team/bob/ 301
/staff/alice.html /team/alice/ 301
/staff/bob.html /team/bob/ 301
```

A [paginated file](@/guide/paginate.md#redirects)'s `aliases` and `prev_address` redirect to page 1.
With the default pagination address, each of them also redirects its own numbered addresses, such as `/posts/page/2/` for an alias `/posts/`, to the pages there.
Each numbered redirect follows the form of its alias, and an alias that ends in `.html` redirects page 1 alone.
With a `paginate.address` of its own, only page 1 gets redirects, and the build warns about it.

Warnings and errors about these redirects name the page by its file and its item or number, as in `content/team/member.md (item "alice")` and `content/blog/index.md (page 2)`.

## What gets a redirect

Some addresses need no redirect, and Reuben skips them without a word:

- An alias or previous address that is exactly the page's own.
- The other form of the page's own address, such as `/about` for a page at `/about/`.
  Hosts already send that form to the page.

An alias or previous address that differs from the page's own only in ways macOS or Windows ignore gets no redirect and a warning.
`/ABOUT/` differs from `/about/` only by case, so on macOS and Windows it is the page's own file, and its redirect page would replace the page:

```text
warning: content/about.md gets no redirect from `/ABOUT/`, which differs from its address `/about/` only by case, so on macOS and Windows it is the page's own file: a host that tells the two apart serves nothing there; remove it, or give the page an address of its own
```

Windows also ignores trailing dots and spaces, so `/about./` gets a warning too, whichever system builds the site.

A redirect from an address that something else already uses is an error, naming both:

- An address that a page or a static file builds to.
- An address that two pages redirect from.
- The other form of another page's address, such as `/team` while `content/team.md` is at `/team/`, since hosts send that address to the page.
  So is `/docs` beside a static `docs/index.html`.
- The other form of the page's own address while another page builds that form, or redirects from it.

```text
error: content/about.md: redirects from `/contact/`, but ./content/contact.md builds to that file or to a folder clashing with it
error: content/contact.md: redirects from `/hours/`, which ./content/pie.md also redirects from
error: content/contact.md: redirects from `/team`, but ./content/team.md is at its other form, and hosts send it there
error: content/guide.md: redirects from `/hours.html`, but ./static/hours.html builds to that file or to a folder clashing with it
Found 4 errors in 3 files
```

These checks cover aliases and the addresses `prev_address` gives alike.

## How redirects are written

The `[redirects]` table in `reuben.toml` picks how Reuben writes redirects.
Both ways are on by default:

```toml
[redirects]
rules = true
pages = true
```

| Key     | Type          | Default | What it does                                                                 |
| ------- | ------------- | ------- | ---------------------------------------------------------------------------- |
| `rules` | true or false | `true`  | Writes a `<from> <to> 301` rule per redirect into `_redirects`.              |
| `pages` | true or false | `true`  | Writes a small HTML redirect page at each from-address.                      |

### rules

Cloudflare Pages, Cloudflare Workers and Netlify read `_redirects` and answer each request for a from-address with a `301` redirect.
Reuben writes the rules sorted by from-address.
A page that lists two spellings of one address, such as `/crew` and `/crew.html`, gets a rule for each, and the two share one redirect page.

If your `static/` folder has its own `_redirects`, Reuben keeps it byte for byte and adds its rules after yours, so your rules win.
A `static/_redirects` with front matter is built from a template, which can't take the rules, so it is an error while the site has redirects:

```text
error: static/_redirects: config: builds `_redirects` from a template, so the rules for pages' `aliases` and `prev_address` can't be added to it; make it a plain static file, or set `[redirects] rules = false`
```

Cloudflare Pages reads at most 2,000 rules, so more is a warning:

```text
warning: _redirects has 2003 rules, but Cloudflare Pages reads at most 2,000; Netlify reads them all, or set `[redirects] rules = false` and serve them some other way
```

### pages

A redirect page works on any host, including one that doesn't read `_redirects`.
It has a refresh to the page, a canonical link and `noindex`, as the example above shows.
It uses no layout, and Reuben leaves it out of the sitemap, the checks and the page count.

### base_url with a path

When `base_url` has a path, such as `https://example.github.io/deli/`, Reuben prefixes both sides of each rule with it, and the redirect page's links too:

```text
/deli/about-us.html /deli/about/ 301
```

Addresses with spaces or non-ASCII characters are percent-encoded in the rules.
Redirects don't need a `base_url`, but a redirect page's canonical link is only absolute when `base_url` is.

## Link to the page, not the redirect

A link to an address that redirects still works, but it sends every reader through the redirect.
The [`link-target` check](@/guide/checks.md) warns about such a link, naming the page it redirects to, whether or not `pages` writes a page there.
It also warns about a link to the other form of a page's address, such as `/about` for a page served at `/about/`.
In the site above, with no layout of its own, `content/index.md` has this line:

```markdown
Read [the team page](/team/), [the about page](/about) and [hello](/2024/05/01/hello.html).
```

```text
warning[link-target]: links to `/2024/05/01/hello.html`, which redirects to `/2024/05/hello/`; link to the page
  --> content/index.md (built as index.html, line 12)
warning[link-target]: links to `/about`, but the page is served at `/about/`; use the form the site serves
  --> content/index.md (built as index.html, line 12)
warning[link-target]: links to `/team/`, which redirects to `/about/`; link to the page
  --> content/index.md (built as index.html, line 12)
```

A [source link](@/guide/linking.md), such as `@/about.md`, always gives the page's current address, so it never warns.

To move from `.html` addresses to ones that end in `/`, follow [Move to pretty addresses](@/guide/pretty-addresses.md).
