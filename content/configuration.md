---
title: Configuration
description: Every reuben.toml key, front matter field, _dir.toml default and command-line flag in Reuben.
---

This page is the reference for what you can set in a Reuben site and how you run Reuben.
It covers Reuben {{ data.release.version }}.
To build your first site, start with the [Quickstart](@/quickstart.md).

## Site folders

The [Site structure](@/site-structure.md) page lists the files and folders Reuben reads from the site root.

## reuben.toml

`reuben.toml` sits in the site root.
A site without one builds with the defaults in the table below.
Reuben treats an unknown key as an error and names it, so a typo can't pass silently.
It reports every config error in one run: each unknown key, each mistyped value, each bad include and each missing environment.

```text
error: reuben.toml: config: unknown field `titel`, expected one of `title`, `base_url`, `theme`, `params`, `collections`, `sitemap`, `trailing_slash`, `css`, `markdown`, `assets`, `redirects`, `a11y`, `ignore`
Found 1 error in 1 file
```

| Key           | Type             | Default      | What it does                                                         |
| ------------- | ---------------- | ------------ | -------------------------------------------------------------------- |
| `title`       | text             | empty        | The site title, available to scripts as `site.title`.                |
| `base_url`    | text             | `"/"`        | The address the site is served from, available as `site.base_url`.   |
| `theme`       | path             | none         | A folder of layouts, modules, includes, and static files.            |
| `params`      | table            | empty        | Your own values, available to scripts as `site.params`.              |
| `collections` | table of tables  | none         | Settings for the top-level folders of `content/`, and extra collections. |
| `taxonomies`  | table of tables  | none         | Front matter fields whose values are terms, such as tags. New in 0.9. |
| `sitemap`     | true or false    | `false`      | Whether Reuben writes `sitemap.xml`.                                 |
| `trailing_slash` | true or false | `true`      | Whether page addresses end in `/` or are served from `.html` files.  |
| `css`         | table            | see below    | How Reuben processes CSS files.                                      |
| `markdown`    | table            | see below    | Which optional Markdown features Reuben turns on.                    |
| `assets`      | table            | see below    | Whether Reuben hashes static file names and writes cache headers.    |
| `redirects`   | table            | see below    | How Reuben writes the redirects from pages' previous addresses.      |
| `a11y`        | table            | see below    | Which check rules to switch off, and which script checks to switch on. |
| `ignore`      | list of globs    | `["content/**/.*"]` | Site paths that no build, check or `serve` reads.             |
| `include`     | list of globs    | none         | More TOML files to merge into the configuration.                     |

### title and base_url

`title` is the site title.
A site without a `title` has an empty one.

`base_url` is where the site lives, such as `"https://example.com/"`.
Markdown links get only the path part of `base_url`, such as `/sub/`, so the same output works on any host.
The `url_for` helper joins the whole `base_url`.

### theme

`theme` is the path to a theme folder, relative to the site root:

```toml
theme = "theme"
```

If the path isn't a folder, Reuben stops with an error:

```text
error: reuben.toml: config: theme `./nope` is not a directory
```

[Theming](@/theming.md) explains what a theme folder holds.

### params

`params` holds any values you want your layouts and pages to read.
Reuben passes the table to scripts as `site.params`:

```toml
[params]
tagline = "Stacked high"
```

A page then reads it as `{{ site.params.tagline }}`.

### collections

A [collection](@/guide/collections.md) is a top-level folder of `content/` that holds at least one page.
Pages directly in `content/`, such as `index.md`, belong to no collection.
To change how a collection behaves, add a table named after its folder:

```toml
[collections.guide]
name = "docs"
layout = "doc"
sort = "weight"
```

| Key      | What it does                                                                                           |
| -------- | ------------------------------------------------------------------------------------------------------ |
| `name`   | The name scripts use for the collection, as in `collections.docs`. It defaults to the folder name.     |
| `layout` | The layout for every page in the collection that doesn't set its own `layout`.                         |
| `sort`   | The page field that orders the collection. Put `-` before the name for descending order.               |
| `folders` | The folders under `content/` that the collection spans. It defaults to the entry's own name.          |
| `exclude` | Subfolders of those folders to leave out, with everything inside them.                                |
| `where`  | A Rhai expression that a page must make `true` to be in the collection, such as `"page.featured == true"`. |

Pages that tie on the `sort` field, and every page when `sort` isn't set, are ordered by their path.
A page without the field comes after the pages that have it.

An entry whose name isn't a top-level folder defines an extra collection, and it must set `folders`:

```toml
[collections.writing]
folders = ["blog", "essays"]
where = "page.featured == true"
```

An extra collection can't set `layout`, since a page's layout comes from its top-level folder's collection.
A collection set up in `[collections]` always exists, with no pages when nothing matches.
`where` sees only `page`, without `toc`, `collections` and `terms`, and only Rhai's own functions.
A taxonomy field, such as `page.tags`, is there as the page writes it.

If two collections end up with the same name, Reuben reports an error naming both:

```text
error: reuben.toml: config: two collections are named "posts": `[collections.blog]` and `[collections.essays]`; give one another `name`
```

[Collections](@/guide/collections.md#errors) lists the other errors.

### taxonomies

`[taxonomies]` is new in Reuben 0.9.

Each `[taxonomies.<name>]` table makes the front matter field `<name>` a taxonomy, whose values are terms, such as tags or categories.
[Tags and categories](@/guide/taxonomies.md) shows how to build a page for each term and link to it.

```toml
[taxonomies.tags]
sort = "-date"

[taxonomies.categories]

[taxonomies.tags.slugs]
"C++" = "cpp"
"C#" = "csharp"
```

| Key     | What it does                                                                                              |
| ------- | --------------------------------------------------------------------------------------------------------- |
| `sort`  | The page field that orders each term's pages, read as a collection's `sort` is. Put `-` before the name for descending order. Pages that tie, and every page when `sort` isn't set, are ordered by path. |
| `slugs` | A table from a term, as pages write it, to its slug, for a term whose slug the usual rule gets wrong or can't make. |

Both keys are optional, so an empty table declares a taxonomy.
A table under it, such as `[taxonomies.tags.slugs]` alone, declares it too.
Taxonomies are set only in site configuration, meaning `reuben.toml`, its includes and environment files, never in a `_dir.toml` or front matter.

The name can hold only letters, digits, `_` and `-`.
It can't be a field Reuben reads: `title`, `draft`, `description`, `date`, `layout`, `weight`, `slug`, `address`, `aliases`, `prev_address`, `modules`, `generate`, `paginate` and `terms`.
A `slugs` key is matched against each trimmed entry exactly, so it can't be empty or have spaces around it.
A `slugs` value must be a valid slug of at most 200 bytes, already slugified, so that `"Go" = "Go Lang"` is an error that suggests `go-lang`.

Reuben reports every problem in `[taxonomies]` in one run:

```text
error: reuben.toml: config: `taxonomies."my tags"`: a taxonomy name must be letters, digits, `_` and `-`, not `my tags`
error: reuben.toml: config: `taxonomies.tags.feed`: unknown field `feed`, expected `sort` or `slugs`
error: reuben.toml: config: `taxonomies.tags.slugs." Rust "`: each page's terms are trimmed, so one with spaces around it never matches; use `Rust`
error: reuben.toml: config: `taxonomies.tags.slugs."C#"`: `c/sharp` isn't a valid slug, as a slug can't contain `/`
error: reuben.toml: config: `taxonomies.tags.slugs.Go`: `Go Lang` isn't slugified; use `go-lang`
error: reuben.toml: config: `taxonomies.title`: `title` is a front matter field Reuben reads, so it can't be a taxonomy
Found 6 errors in 1 file
```

Every build warns about a `slugs` entry that no page uses:

```text
warning: reuben.toml: `taxonomies.tags.slugs.Golang` maps a term no page uses
```

Declaring `categories` changes what the [`:categories` address token](@/guide/taxonomies.md#categories-in-addresses) gives, so it can move pages that use it.

### sitemap

Reuben writes no `sitemap.xml` unless you set `sitemap = true`:

```toml
sitemap = true
```

The file lists every HTML page except `404.html`.
That includes each page a [`generate`](@/guide/generate.md) file makes and each numbered page of a [paginated](@/guide/paginate.md) file, with the `<lastmod>` date of its file.
It needs an absolute `base_url`, one that starts with `http://` or `https://`.
Otherwise, Reuben skips the file and prints a warning:

```text
warning: sitemap.xml skipped: base_url must be absolute (http:// or https://)
```

To supply your own sitemap, add a page or static file named `sitemap.xml`, and it replaces the generated one.
To have no sitemap, leave `sitemap = false`, which is the default.

Each URL in the sitemap gets a `<lastmod>` date.
The date is the day, in UTC, of the last commit that touched the page's source file.
Without git, or for a file git has no commit for, it is the file's modification time.
A page you edited but haven't committed keeps the date of its last commit, because Reuben reads only git's history and index, never your working files through git.
In a shallow clone, such as many CI jobs make by default, every page gets the date of the one commit that was fetched.
Fetch the full history if the dates matter.
`reuben serve` tries `git` again after it fails, and it notices changes to `shallow`, `info/grafts` and `refs/replace` in the repository, so the dates follow a fetch of more history.

### trailing_slash

`trailing_slash` picks the form of every page address.
With the default, `true`, `content/blog/hello.md` is served at `/blog/hello/` from `blog/hello/index.html`.
With `false`, it is served at `/blog/hello` from `blog/hello.html`:

```toml
trailing_slash = false
```

The home page stays `/` and `404.md` stays `/404.html` either way.
[Page addresses](@/guide/addresses.md) shows the other ways to set an address.

### markdown

The `[markdown]` table turns optional Markdown features on and off.
Reuben adds nothing to the HTML of your Markdown unless you ask for it, so highlighting and math are off by default.
An unknown key in the table is a config error.

```toml
[markdown]
highlight = true
```

| Key                  | Type          | Default | What it does                                                                     |
| -------------------- | ------------- | ------- | -------------------------------------------------------------------------------- |
| `highlight`          | true or false | `false` | Highlights fenced code blocks in a known language.                               |
| `math`               | true or false | `false` | Reads `$…$` and `$$…$$` as math and renders it as MathML.                        |
| `footnote_backlinks` | true or false | `true`  | Links each footnote back to where the page cites it; an accessibility feature.   |

With `highlight` on, tokens in a fenced code block get `hl-` classes, and [`reuben css highlight`](@/cli.md#reuben-css-highlight) prints the CSS for them.
With it off, a fenced block is written as `<pre><code class="language-x">`, where `x` is the language, with the code escaped.

With `math` off, a `$` is plain text.
A `{{ … }}` inside `$…$` then runs as a block like any other, so `$x^{{2}}$` prints `$x^2$`, and `{{n}}` fails if `n` is undefined.
Turn `math` on to keep the braces literal.

Setting `footnote_backlinks = false` turns off an accessibility feature.
It removes the links from each footnote back to where the page cited it, which screen-reader and keyboard users rely on.

### css

The `[css]` table controls how Reuben processes every CSS file in the output.

| Key       | Type          | Default      | What it does                                                          |
| --------- | ------------- | ------------ | --------------------------------------------------------------------- |
| `minify`  | true or false | `true`       | Minifies the CSS.                                                     |
| `targets` | text          | `"defaults"` | A Browserslist query that names the browsers the CSS is lowered for.  |
| `bundle`  | true or false | `true`       | Inlines local `@import` rules.                                        |

```toml
[css]
minify = false
targets = "last 2 versions"
```

A `targets` query that Reuben can't read is an error that names `css.targets`.
Unknown keys in `[css]` are errors too.

### assets

The `[assets]` table controls the names of your static files and the cache rules that go with them.
Everything in it is off by default, so a site without the table builds as it always did.
An unknown key in the table is a config error.

```toml
[assets]
hash = true
headers = true
```

| Key       | Type          | Default | What it does                                                              |
| --------- | ------------- | ------- | ------------------------------------------------------------------------- |
| `hash`    | true or false | `false` | Adds a hash of each static file's content to its name.                    |
| `headers` | true or false | `false` | Writes a `_headers` file that tells the host to cache hashed files.       |
| `keep`    | list of globs | empty   | Static files that keep their names even when `hash` is on.                |

With `hash` on, Reuben renames each static file to `<stem>.<8-hex>.<ext>`, where the hex is a hash of the file's content.
A file named `css/site.css` becomes something like `css/site.d3c65ad5.css`.
A changed file gets a new name, so a browser can keep the old one for as long as it likes.
The [`asset()` helper](@/theming.md#link-to-static-files) gives a template the current name, and Reuben rewrites each `url()` in your CSS to match.

Some files keep their names, because browsers and hosts ask for them by name:

- Static files at the root of `static/`, such as `robots.txt` and `favicon.ico`.
- Everything under `.well-known/`.
- Files that match a glob in `keep`.

A `keep` glob is relative to the merged `static/` folder, after the site's files have replaced the theme's.
For example, `keep = ["fonts/*.woff2"]` leaves every font in `static/fonts/` under its own name.
Pages, `sitemap.xml`, and the other files Reuben builds are never renamed.

With `headers` on, Reuben writes a `_headers` file in the output.
Each hashed file gets `Cache-Control: public, max-age=31536000, immutable`, which lets a browser keep it for a year.
When every file in a folder is hashed, one rule covers the folder, and otherwise each hashed file gets its own rule.
Cloudflare Workers, Cloudflare Pages, and Netlify read this file.
If your `static/` folder has its own `_headers`, Reuben keeps it and adds its rules after yours.
A site with `base_url = "https://example.com/docs/"` gets rules that start with `/docs/`.

Two settings are config errors, because without them hashing isn't safe or `headers` has nothing to cache:

```text
error: reuben.toml: config: assets: `headers = true` needs `hash = true`
```

```text
error: reuben.toml: config: assets: `hash = true` needs `[css] bundle = true`
```

A host limits a `_headers` file to 100 rules, and Reuben reports an error if the file would need more:

```text
error: reuben.toml: config: `_headers` would need 122 rules; Cloudflare allows 100
```

To get under the limit, add `keep` globs for files that don't need a long cache.

### redirects

The `[redirects]` table picks how Reuben writes a redirect for each previous address that a page's `aliases` or a `prev_address` gives.
Both keys are on by default, and an unknown key in the table is a config error.

| Key     | Type          | Default | What it does                                                                 |
| ------- | ------------- | ------- | ---------------------------------------------------------------------------- |
| `rules` | true or false | `true`  | Writes a `<from> <to> 301` rule per redirect into `_redirects`, after the rules of your own `static/_redirects`. |
| `pages` | true or false | `true`  | Writes a small HTML redirect page at each previous address.                  |

```toml
[redirects]
pages = false
```

A `_redirects` built from a template can't take the rules, so it is an error while there are some; make it a plain static file or set `rules = false`.
[Redirects](@/guide/redirects.md) shows both kinds of output.

### a11y

Every build checks each page against 13 accessibility rules.
`reuben check` also runs two script rules, `missing-field` and `shadowed-function`, which read the site's scripts.
[Checks](@/guide/checks.md) describes each rule.

| Key       | Type          | Default | What it does                                                          |
| --------- | ------------- | ------- | --------------------------------------------------------------------- |
| `disable` | list of ids   | empty   | Rules to switch off, in every command.                                |
| `enable`  | list of ids   | empty   | Script rules to run in `reuben build` and `reuben serve` too.         |

List rule ids under `a11y.disable` to switch rules off for the whole site:

```toml
[a11y]
disable = ["main-landmark", "html-lang"]
```

The script rules read every script on the site a second time, so `reuben build` and `reuben serve` run them only when `a11y.enable` lists them:

```toml
[a11y]
enable = ["missing-field", "shadowed-function"]
```

A rule in `a11y.disable` stays off even when `a11y.enable` lists it, and in `reuben check` too.

The rule ids are:

- `heading-order`
- `link-text`
- `img-alt`
- `heading-id-unique`
- `table-header`
- `html-lang`
- `page-title`
- `single-h1`
- `main-landmark`
- `id-unique`
- `form-label`
- `link-target`
- `region-name`
- `missing-field`
- `shadowed-function`

An id that isn't a rule is an error:

```text
error: reuben.toml: config: unknown accessibility rule `bogus`
```

You can also switch rules off for one folder, in its `_dir.toml`, or for one page, in its front matter.
Each level adds to the ones above it, and a level can't switch back on a rule that a higher level switched off.
For the script rules, a folder or page setting covers only those pages' own blocks and sidecars.
`a11y.enable` works only in site configuration, meaning `reuben.toml` or an `--env` file, not in `_dir.toml` or front matter.

Findings print as warnings and never fail `reuben build`.
`reuben check` fails on them only with `--fail-on-warning`.

### ignore

`ignore` lists globs of site paths, relative to the site root, that no build, check or `serve` reads:

```toml
ignore = ["content/**/.*", "content/drafts", "static/**/*.psd"]
```

A folder that a glob matches is skipped whole, and a trailing `/` or a leading `./` is allowed.
`*` matches within one name, and `**` matches across folders.
A glob that starts with `/` is an error:

```text
error: reuben.toml: config: ignore: `/content/drafts` starts with `/`; globs are relative to the site root
```

The default is `["content/**/.*"]`, which skips dot files and folders under `content/`.
Setting `ignore` replaces the default, so keep `"content/**/.*"` in your list to go on skipping them.
Dot files in `data/`, `layouts/`, `includes/` and `modules/` are read, so add a glob such as `"data/**/.*"` to skip them.

An ignored file is as good as missing:

- An ignored layout, include or module counts as missing, so the theme's is used.
- A link to an ignored page is broken, as a link to a page that doesn't exist is.
- A CSS `@import` or a `load_data()` of an ignored file is an error that says why:

```text
error: Runtime error: load_data("content/drafts/list.json"): `content/drafts/list.json` is ignored by `ignore` (`content/drafts`), so the build never reads it
  --> content/index.md:6:4
  |
6 | {{ load_data("content/drafts/list.json") }}
  |    ^
```

`reuben explain` of an ignored file says so and names the glob:

```text
error: .: `content/drafts/menu.md` is ignored by `ignore` (`content/drafts`), so the build never reads it
```

Whatever `ignore` says, a build skips `.DS_Store`, `Thumbs.db`, and the temp files that editors write while you work: `.#*`, `.goutputstream-*`, `*.kate-swp`, `*.swp`, `*.swx`, `*.tmp` and names ending in `~`.
`load_data()` of an editor temp file is an error too, here for a `data/x.tmp`:

```text
error: Runtime error: load_data("data/x.tmp"): `data/x.tmp` is an editor temp file, so the build never reads it
  --> content/index.md:4:4
  |
4 | {{ load_data("data/x.tmp") }}
  |    ^
```

### include

`include` at the top level of a config file is a list of globs, relative to the site root.
Reuben merges the files each glob matches into the configuration after the file that names them, taking the globs in order and the matches of each glob in sorted path order:

```toml
include = ["config/*.toml"]
```

Tables merge key by key, and any other value replaces the one before it.
An included file can have `include` globs of its own, whose matches merge right after it.
A glob with a `..` part, or an absolute one, is an error, and so is a match that leads out of the site through a link:

```text
error: reuben.toml: config: the include glob `../shared/*.toml` has a `..`; globs are relative to the site root and stay inside it
```

`include` at the top level must be a list, so a string there is an error that points to include tables:

```text
error: reuben.toml: config: `include` at the top level must be a list of globs: invalid type: string "config/params.toml", expected a sequence; to include a file as a value, use a table such as `menu = { include = "menu.toml" }`
```

### Include tables

A table whose only key is `include`, anywhere below a config file's top level, is replaced by the TOML file it names.
Use one to keep a long value, such as a menu, in a file of its own:

```toml
[params]
menu = { include = "menu.toml" }
```

```toml
# menu.toml
soup = "Tomato"
sandwich = "Reuben"
```

Scripts then read `site.params.menu.soup`.
In a list, an include table becomes one item, the included file's table.
A file whose only key is `items`, a list, supplies several items at that point instead:

```toml
[params]
links = [
  { include = "links/home.toml" },
  { include = "links/more.toml" },
]
```

```toml
# links/more.toml
items = [
  { label = "Menu", url = "/menu/" },
  { label = "Hours", url = "/hours/" },
]
```

With `links/home.toml` holding one link, `site.params.links` holds three.
Include tables work in `[params]`, `[collections]` and any other table.
A table that holds `include` and another key is a plain value, so to keep a table whose only key is `include` as it is, add a second key or rename the key.

An include table's path is relative to the file that holds the table, and it must stay inside the site.
An included file can hold include tables and `include` globs of its own.
The globs stay relative to the site root, and their matches merge into the included file.

A cycle of includes is an error naming the whole chain, and an error in an included file, such as an unknown key, names that file.
Reuben reports these together with every other config error.
Take this `reuben.toml`, where `menu.toml` and the `a.toml` it includes include each other, `hours.toml` doesn't exist, and `config/params.toml` has a typo:

```toml
title = "Deli"
sitemap = "yes"
include = ["config/*.toml", "../shared/*.toml"]

[params]
menu = { include = "menu.toml" }
hours = { include = "hours.toml" }
```

`reuben build --env production --env staging`, with neither environment file present, reports every problem at once:

```text
error: menu.toml: config: includes form a cycle: menu.toml -> a.toml -> menu.toml
error: reuben.production.toml: config: there is no `reuben.production.toml` for `--env production`; create it, or check the name
error: reuben.staging.toml: config: there is no `reuben.staging.toml` for `--env staging`; create it, or check the name
error: reuben.toml: config: `params.hours`: the included `hours.toml` doesn't exist
error: reuben.toml: config: `sitemap`: invalid type: string "yes", expected a boolean
error: reuben.toml: config: the include glob `../shared/*.toml` has a `..`; globs are relative to the site root and stay inside it
error: config/params.toml: config: unknown field `titel`, expected one of `title`, `base_url`, `theme`, `params`, `collections`, `sitemap`, `trailing_slash`, `css`, `markdown`, `assets`, `redirects`, `a11y`, `ignore`
Found 7 errors in 5 files
```

[`reuben explain`](@/guide/explain.md) shows each key an included file set at its line in that file.
For the `menu` example above, with `config/params.toml` setting a `tagline`, it shows these rows:

```text
site.params.menu.sandwich  "Reuben"                                                                menu.toml:2
site.params.menu.soup      "Tomato"                                                                menu.toml:1
site.params.tagline        "Stacked high"                                                          config/params.toml:2
```

`reuben serve` rebuilds when any config file it read changes, and when an include target that doesn't exist yet appears, even while the config is broken.

### Environment overlays

Pass `--env <name>` to merge `reuben.<name>.toml` over the configuration.
Give `--env` more than once to merge several, in the order given.
The merge order is `reuben.toml` and the files it includes, then each environment file with the files it includes, in `--env` order.
The environments merge last, so the result is the same on every run.

For example, to set the real address only for production builds, put this in `reuben.production.toml`:

```toml
base_url = "https://example.com/"
```

Then build with the overlay.
Installed with npm? [Run these with `npx` in front](@/quickstart.md#install-reuben), as in `npx reuben build --env production`.

```sh
reuben build --env production
```

With a `reuben.preview.toml` that sets another `base_url`, `reuben build --env production --env preview` takes the preview one, because it merges last.

An environment file can use `include` globs and include tables, as `reuben.toml` can.
An `--env` that names a file that doesn't exist is an error, as the run above shows, and so is a name that is empty, starts with `.`, or holds `/` or `\`:

```text
error: .: config: `--env .x`: `.x` isn't an environment name: it names `reuben.<name>.toml`, so it can't be empty, start with `.` or hold `/` or `\`
```

## Front matter

Every Markdown page starts with front matter, which is a block of settings at the very top of the file.
Write it as YAML between two `---` lines, or as TOML between two `+++` lines:

```markdown
---
title: Rye bread
date: 2024-03-01
weight: 3
tags: [bread, rye]
---
```

```markdown
+++
title = "Rye bread"
date = 2024-03-01
+++
```

A Markdown file that doesn't start with front matter is an error with this message:

```text
file must start with front matter between `---` (YAML) or `+++` (TOML) lines
```

An opening line without a closing one is an error too: ``no closing `---` line``.
In YAML front matter, only `true` and `false` count as booleans, so `on` and `off` stay text.

| Field         | Type          | What it does                                                                                    |
| ------------- | ------------- | ----------------------------------------------------------------------------------------------- |
| `title`       | text          | The page title. It is required and can't be blank.                                              |
| `draft`       | true or false | Marks the page as a draft. The default is `false`.                                              |
| `description` | text          | A short description. Reuben uses it as the page's summary in collections and in the built-in page shell's `description` meta tag. |
| `date`        | text          | A date or timestamp, such as `2024-03-01`. Scripts read it as `page.date`.                      |
| `layout`      | text          | The name of the layout that wraps the page.                                                     |
| `weight`      | integer       | A number for ordering pages. Set a collection's `sort` to `weight` to use it.                   |
| `a11y`        | table         | `disable`, a list of [check](@/guide/checks.md) rule ids to switch off for this page.           |
| `modules`     | list          | More [modules](@/guide/modules.md) for this page to call, added to the ones its folders bind.   |
| `slug`        | text          | Replaces the last segment of the page's address. It works only in front matter.                 |
| `address`     | text          | The page's [address](@/guide/addresses.md), such as `/about-us/`, or a pattern such as `/:year/:slug/`. |
| `aliases`     | list          | Previous addresses that [redirect](@/guide/redirects.md) to the page, such as `["/2019/hello.html"]`. It works only in front matter. |
| `prev_address`| text          | A pattern for the address the page had before, which redirects to it.                          |
| `generate`    | table         | Makes the file a pattern for one page per item of a list, as [Generate pages](@/guide/generate.md) explains. |
| `paginate`    | table         | Splits the page's list across numbered pages, as [Paginate a list](@/guide/paginate.md) explains. |

A missing title is an error:

```text
error: content/index.md: front matter: `title` is required
```

A field that isn't in the table is yours.
Reuben passes it to scripts untouched, so `tags` in the example above becomes `page.tags`.
`slug`, `address`, `aliases` and `prev_address` set the page's address and its redirects, so a field of your own with one of those names needs another name.
Scripts read `page.slug`, but not `page.address`, `page.aliases` or `page.prev_address`.
`generate` and `paginate` must be tables, and scripts can't read them as `page.generate` or `page.paginate`, so a field of your own with either name, such as `generate: true`, is an error; rename it.

A field that `reuben.toml` declares as a [taxonomy](#taxonomies), such as `tags`, must be a list of text or numbers, and scripts still read it as written, as `page.tags`.
From Reuben 0.9, `terms` holds the page's terms, so a field of your own named `terms`, in front matter or a `_dir.toml`, is an error; rename it:

```text
error: content/blog/t.md: `terms` is the page's terms, which Reuben gives as `page.terms`; rename a field of your own that uses the name
```

Reuben also sets some names itself, and they win over front matter of the same name:

| Name              | What it holds                                                         |
| ----------------- | --------------------------------------------------------------------- |
| `page.url`        | The page's URL, such as `/guide/intro/`.                              |
| `page.path`       | The source path under `content/`, such as `guide/intro.md`.           |
| `page.slug`       | The page's slug, such as `intro`: its `slug` field, or else its file name without a date prefix. |
| `page.collection` | The name of the collection of the page's top-level folder, or an empty string for none. |
| `page.collections` | The names of every collection the page is in, sorted.               |
| `page.toc`        | The page's headings, as a list.                                       |
| `page.terms`      | The page's terms in each [taxonomy](@/guide/taxonomies.md#link-a-page-to-its-terms), by taxonomy name. New in 0.9. |

To format a date, call the `format_date` helper in a Rhai block, as in `{{ format_date(page.date, "%B %Y") }}`.
For `date: 2024-03-01`, that block outputs `March 2024`.

### Layouts

Reuben picks a page's layout in this order:

1. The page's `layout` field, which can also come from a `_dir.toml`.
2. The `layout` of the page's collection in `reuben.toml`.
3. A layout named `default`.

A layout name is a file name in `layouts/`, with or without `.html`.
A name without the extension, such as `post`, finds `post.html`, and when there's no `post.html`, the extension in another case, such as `post.HTML`.
Reuben looks in the site's `layouts/` first and then in the theme's.
If no layout is found and none was named, Reuben wraps the page in a plain built-in page shell.
If you name a layout that doesn't exist, Reuben reports an error:

```text
error: content/index.md: layout `missing` not found in the site or its theme
```

A layout name can't contain `/`, `\` or `..`.
[Layouts](@/guide/layouts.md) shows how to write a layout.

### Drafts

A draft page is left out of `reuben build`, `reuben serve`, and `reuben check` unless you pass `--drafts`.
Reuben leaves a draft out of the sitemap, the collections, and the navigation your theme builds from them.
A link to a draft page is an error when the drafts aren't built.

A folder is a draft when its `_dir.toml` sets `draft = true`, or when the `index.md` inside it is a draft.
Every page and file below that folder is hidden too.
A draft `index.md` directly in `content/` hides only itself.

`reuben build` counts what it skipped: `Built 2 pages, copied 0 static files (1 draft skipped)`.

## _dir.toml

A `_dir.toml` file in a folder of `content/` sets front matter defaults for every page in that folder and the folders below it.
It takes the same fields as front matter, plus any field of your own.
Reuben doesn't publish it.

```toml
description = "A page in the guide."
audience = "beginners"
```

Defaults layer from the outside in.
The `_dir.toml` in `content/` applies first, then the one in each folder on the way down, and the page's own front matter applies last.
Tables merge key by key, and any other value replaces the one before it.
A `title` can come from a `_dir.toml`, so pages in that folder don't need their own.

`address` and `prev_address` in a `_dir.toml` are patterns for every Markdown page below it, as [Page addresses](@/guide/addresses.md#give-a-folder-an-address-pattern) and [Redirects](@/guide/redirects.md#redirect-a-folder-with-prev_address) describe.
`slug` and `aliases` each name one page, so setting either in a `_dir.toml` is an error.
So are `generate` and `paginate`, which only a page's own front matter can set.
A taxonomy field, such as `tags = ["Guide"]`, tags every page below the `_dir.toml`, and Reuben checks it on the `_dir.toml` itself, even with no page below it.

`modules` and `scripts` are the exceptions.
`scripts` names [folder scripts](@/guide/folder-scripts.md), and each `_dir.toml` adds its list to the ones above it, so the outermost folder's scripts run first.
It must be a list of `.rhai` paths, relative to the `_dir.toml`, and it can't be set in front matter.

For `modules`, each `_dir.toml` adds its list to the ones above it, and a nearer folder wins when two bind the same name.

```toml
# content/shop/_dir.toml
modules = ["price", { path = "card", as = "cards" }, "./discounts.rhai"]
```

[Modules](@/guide/modules.md#bind-a-module-to-a-folder) explains each kind of entry.

A `draft` in a `_dir.toml` must be `true` or `false`, or Reuben reports this error:

```text
`draft` must be true or false
```

A `_dir.toml` that fails to load is reported against its own file, and Reuben doesn't repeat the problem on every page below it.

To see which file set each value, run `reuben explain`, which [Explain a page](@/guide/explain.md) describes.
For example, suppose `content/guide/intro.md` starts like this:

```markdown
---
title: Intro
weight: 1
description: Start here.
---
```

Then `reuben explain guide/intro.md` shows that the page's `audience` comes from the `_dir.toml` above, and that the page's own `description` replaced the folder's:

```text
page.audience        "beginners"       content/guide/_dir.toml:2
page.description     "Start here."     content/guide/intro.md:4
page.title           "Intro"           content/guide/intro.md:2
page.weight          1                 content/guide/intro.md:3
```

The [`reuben explain` command](@/cli.md#reuben-explain) lists the rest of the names.

## Commands

The [CLI reference](@/cli.md) lists every command with its options.
