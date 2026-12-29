---
title: Feature guide
nav_title: Guide
description: How Reuben's features work, with a short example you can build for each one.
---

This guide explains what Reuben does beyond turning Markdown into HTML.
Each page covers one feature, with an example you can build yourself.
The examples use [Rhai](https://rhai.rs) (usually pronounced like *rye*), a small scripting language, which the [Rhai book](https://rhai.rs/book/) documents in full.
Every example on these pages was built with Reuben {{ data.release.version }}, and the output shown is what Reuben printed.

If you haven't built a site yet, start with the [Quickstart](@/quickstart.md).
For the full list of settings and commands, refer to [Configuration](@/configuration.md).

## The pages

The pages build on each other, so read them in this order the first time:

1. [Rhai blocks](@/guide/rhai-blocks.md) put computed values into a page with `{{ }}` and `{% %}`.
2. [Sidecar scripts](@/guide/sidecars.md) run a script before a page and hand it variables.
3. [Folder scripts](@/guide/folder-scripts.md) run scripts for every page in a folder, before each page's sidecar.
4. [Modules](@/guide/modules.md) define functions once for the pages and layouts that bind them.
5. [Includes](@/guide/includes.md) pull a piece of Markdown into any page, with parameters.
6. [Data](@/guide/data.md) loads JSON, TOML, YAML, and Rhai files into the `data` value.
7. [Collections](@/guide/collections.md) turn one or more folders of pages into a sorted list and a tree.
8. [Layouts](@/guide/layouts.md) wrap each page in HTML and decide which layout a page gets.
9. [Page links](@/guide/linking.md) names a page by its source file, so links survive a move.
10. [Page addresses](@/guide/addresses.md) choose where each page is served, for the whole site, a folder, or one page.
11. [Redirects](@/guide/redirects.md) keep a page's previous addresses working.
12. [Move to pretty addresses](@/guide/pretty-addresses.md) moves a site from `.html` addresses to ones that end in `/`.
13. [Generate pages](@/guide/generate.md) builds one page for each item of a data list or a collection, from one file.
14. [Paginate a list](@/guide/paginate.md) splits a long list across numbered pages.
15. [Tags and categories](@/guide/taxonomies.md) gathers terms from a front matter list, with a page for each term and links to it.
16. [Move pages and files](@/guide/moving.md) moves a page, a folder or a static file with `reuben mv`, rewriting every link to it.
17. [Checks](@/guide/checks.md) warn about accessibility problems in your pages and likely mistakes in your scripts.
18. [Explain a page](@/guide/explain.md) shows every name a page can use and the file that set it.
