---
title: Move to pretty addresses
weight: 12
description: Move a site or a folder from .html addresses to ones that end in a slash, and keep every previous address working.
---

A pretty address ends in `/`, as in `/blog/hello/`, rather than in `.html`, as in `/blog/hello.html`.
This page moves a site from `.html` addresses to pretty ones without breaking a single previous address.
It uses `trailing_slash` and `address` from [Page addresses](@/guide/addresses.md) and `prev_address` from [Redirects](@/guide/redirects.md).

The idea is the same in each case: change the pattern that makes the addresses, and set `prev_address` to the pattern that made them before.
Reuben then writes a redirect from each page's previous address to its new one.

## Move a folder

Suppose `content/blog/_dir.toml` gives each post an `.html` address under its date, as an earlier generator did:

```toml
address = "/:year/:month/:day/:slug.html"
```

`content/blog/hello.md`, with `date: 2024-05-01`, is at `/2024/05/01/hello.html`.
To move every post to a pretty address, change `address` and keep the previous pattern as `prev_address`:

```toml
address = "/:year/:month/:slug/"
prev_address = "/:year/:month/:day/:slug.html"
```

That one change moves the whole folder.
The post is now at `/2024/05/hello/`, and `_redirects` sends its previous address there:

```text
/2024/05/01/hello.html /2024/05/hello/ 301
```

Every other post in the folder and the folders below it moves the same way, with a redirect of its own.

## Move a whole site

Suppose `reuben.toml` sets `trailing_slash = false`, so each page is served from an `.html` file:

```toml
title = "Deli"
base_url = "https://example.com/"
trailing_slash = false
```

This site builds these files:

```text
dist/about.html
dist/blog.html
dist/blog/hello.html
dist/index.html
```

Visitors reach `about.html` at `/about`, and some have linked to `/about.html`.

### Switch to slashes

Remove `trailing_slash = false` from `reuben.toml`, or set it to `true`.
Every page now ends in `/`: `about.md` is at `/about/`, and `blog/hello.md` is at `/blog/hello/`.

### Redirect from the previous addresses

Add a `prev_address` that gives each page its `.html` address, in `content/_dir.toml`, so it covers every folder:

```toml
prev_address = "/:path/:slug.html"
```

`:path` is the page's folder under `content/`, which is empty for a page directly in `content/`, and Reuben joins the slashes around it.
The previous address without `.html`, such as `/about`, needs no redirect: it is the other form of `/about/`, and hosts already send it to the page.

An `index.md` takes `prev_address` only from its own front matter, so give each folder's index page an alias of its own instead:

```markdown
---
title: Blog
aliases: ["/blog.html"]
---
```

The home page needs none, since it stays at `/`.
The build now writes the pages and their redirects:

```text
dist/_redirects
dist/about.html
dist/about/index.html
dist/blog.html
dist/blog/hello.html
dist/blog/hello/index.html
dist/blog/index.html
dist/index.html
```

```text
/about.html /about/ 301
/blog.html /blog/ 301
/blog/hello.html /blog/hello/ 301
```

`dist/about.html` and `dist/blog.html` are now redirect pages, as [Redirects](@/guide/redirects.md#pages) describes.

### Fix your own links

[Source links](@/guide/linking.md), such as `@/about.md`, follow each page to its new address on their own.
A plain link to a previous address still works, but the [`link-target` check](@/guide/checks.md) warns about it, so the site's own links skip the redirect.
Here `content/blog/hello.md` links to `/about.html`, and the site has no layout of its own, so the line is one of Reuben's built-in page shell:

```text
warning[link-target]: links to `/about.html`, which redirects to `/about/`; link to the page
  --> content/blog/hello.md (built as blog/hello/index.html, line 12)
```

Change each such link to a source link, then run the check until it is clean:

```sh
reuben check --fail-on-warning
```

## Check the result

Run `reuben build` and read `dist/_redirects` to see every redirect the move made.
A page that `prev_address` can't give an address gets a warning naming it, as [Redirects](@/guide/redirects.md#redirect-a-folder-with-prev_address) shows, so no previous address is lost without a word.
