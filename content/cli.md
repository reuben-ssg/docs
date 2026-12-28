---
title: CLI reference
description: Every Reuben command, with its options and what it prints.
---

This page is the reference for the `reuben` commands.
To set up a site, refer to [Configuration](@/configuration.md).

Every command takes `-h` and `--help`.
`reuben --version` and `reuben -V` print the version.
Every command that reads a site takes `--root <ROOT>`, the site root, which defaults to `.`.

## reuben new

```sh
reuben new [OPTIONS] <PATH>
```

`reuben new` creates a minimal site in a new or empty folder, creating any missing parent folders.

| Option   | What it does                                                                                       |
| -------- | -------------------------------------------------------------------------------------------------- |
| `<PATH>` | The folder to create the site in.                                                                  |
| `--npm`  | Also writes a `package.json` that pins the version of Reuben that ran the command, for `npm install`. |

It writes `reuben.toml`, `content/index.md`, and a `.gitignore` that leaves out the build output and the [`.reuben-cache/` folder](#the-reuben-cache-folder), then prints what to run next:

```text
Created a site in my-site
  reuben.toml
  content/index.md
  .gitignore
Initialised a Git repository.

Next steps:
  cd my-site
  reuben serve
```

With `--npm`, it also writes `package.json`, with `dev`, `build`, and `check` scripts, and adds `node_modules/` to `.gitignore`.
Its next steps are then `npm install` and `npm run dev`.

`reuben new` runs `git init` when `git` is on the `PATH`, and makes no commit.
Without `git`, it prints a note and still succeeds.

It refuses a folder that already has files in it, and a path that is a file, before it writes anything:

```text
Error: `my-site` already exists and isn't empty: choose a new folder or empty this one
```

If it fails partway, it removes only what it created.

## reuben build

```sh
reuben build [OPTIONS]
```

`reuben build` builds the site into the output folder.
It loads the whole site, renders every page, and only then swaps the result into place.
If the build fails, Reuben leaves the previous output as it was.
Reuben collects every independent error and reports them together, so you see all of them in one run.

| Option          | What it does                                                                  |
| --------------- | ----------------------------------------------------------------------------- |
| `--root <ROOT>` | The site root, which contains `content/` and optionally `static/`. Default `.`. |
| `--out <OUT>`   | The output folder. It defaults to `<root>/dist`.                              |
| `--drafts`      | Includes pages marked as drafts.                                              |
| `--env <NAME>`  | Merges `reuben.<name>.toml` over `reuben.toml`. Repeat it to merge several, in order. |
| `--jobs <N>`    | Reads, renders, and writes with this many threads.                            |
| `--cached`      | Builds from `.reuben-cache/` and updates it, rendering only what changed.     |
| `--clean`       | Deletes `.reuben-cache/` and the output folder before building.               |

Without `--jobs`, Reuben uses the performance cores on a Mac with Apple silicon and one thread per core elsewhere.
Deleting the previous output after a build runs on up to four threads of its own, whatever `--jobs` says.

A plain `reuben build` renders every page, and it neither reads nor writes the [`.reuben-cache/` folder](#the-reuben-cache-folder).
With `--cached`, it starts from that folder, renders only the pages that changed since the folder was written, keeps the unchanged files in the output folder, and then updates the folder.
With `--clean`, it deletes `.reuben-cache/` and the output folder, then builds everything.
As with any build, Reuben won't delete an output folder that it didn't create, as described below.
`--cached` and `--clean` can't be combined:

```text
error: the argument '--cached' cannot be used with '--clean'
```

A successful build prints a summary and exits with status 0:

```text
Built 2 pages, copied 0 static files in 1ms
```

CSS files go through the `[css]` settings, and Reuben doesn't count them as copied static files.
Warnings print after the summary, followed by a count such as `3 warnings in 2 files`.
The count takes in every kind of warning: [check findings](@/guide/checks.md), and plain `warning:` lines such as a skipped `sitemap.xml`.
Warnings never fail a build.

A failed build prints each error, then `Found 1 error in 1 file`, and exits with status 1.

Reuben marks each output folder it builds with a file beside it, named after the folder, such as `.dist.reuben-output` for `dist/`.
It refuses to replace an output folder that isn't empty and has no such file:

```text
error: dist: output directory isn't empty and wasn't created by Reuben (no matching `.<name>.reuben-output` file beside it), so it won't be cleared: delete the folder, or pass a different `--out`
```

## reuben serve

```sh
reuben serve [OPTIONS]
```

`reuben serve` builds the site in memory, serves it, rebuilds when a file changes, and reloads the browser tabs that show what changed.
It writes nothing to `dist/`.
The only thing it writes is the [`.reuben-cache/` folder](#the-reuben-cache-folder), so the next `reuben serve` starts warm.

| Option          | What it does                                                                    |
| --------------- | ------------------------------------------------------------------------------- |
| `--root <ROOT>` | The site root. Default `.`.                                                     |
| `--port <PORT>` | The port to listen on, on 127.0.0.1 only. `0` picks a free one. Default `1111`. |
| `--drafts`      | Includes pages marked as drafts.                                                |
| `--env <NAME>`  | Merges `reuben.<name>.toml` over `reuben.toml`. Repeat it to merge several, in order. |
| `--jobs <N>`    | Reads and renders with this many threads.                                       |
| `--no-reload`   | Rebuilds on change, but adds no reload script and opens no event stream.        |
| `--clean`       | Deletes `.reuben-cache/` before starting.                                       |
| `--no-cache`    | Neither reads nor writes `.reuben-cache/`.                                      |

Without `--jobs`, `reuben serve` picks its threads the same way as [`reuben build`](#reuben-build).

Reuben prints the address when the server starts:

```text
Serving at http://127.0.0.1:1111
```

If the first build fails, the server doesn't start and Reuben exits with status 1.

### Rebuilds

`reuben serve` watches `content/`, `includes/`, `modules/`, `layouts/`, `data/`, and `static/`, the theme folder, `reuben.toml`, every `reuben.<name>.toml`, and every config file that an [include](@/configuration.md#include) pulls in.
It also rebuilds when an include target that doesn't exist yet appears, even while the config is broken.
Editors' temp files, such as `.swp` files, don't trigger a rebuild.
It rebuilds once 40 ms pass with no new file event, so the several events of one editor save make one rebuild.
A steady stream of events delays a rebuild by at most a second.

A rebuild renders again only the pages a change can affect.
Every other page keeps its output and its warnings from the last rebuild, so the result matches a clean build.

- Editing a page's body renders that page alone.
- Editing a page's title renders the pages whose scripts can read titles.
- Editing an include, a layout, or a module renders the pages that use it.
- Editing one item of a data list or one member of a collection renders the [generated page](@/guide/generate.md#checks-the-sitemap-and-serve) built from it, and the [numbered page](@/guide/paginate.md#links-checks-the-sitemap-and-serve) that lists it.

After each rebuild, Reuben prints how many pages it rendered out of how many the site has:

```text
Rebuilt 1 of 4 pages in 1 ms
```

A page that isn't rendered again doesn't run its scripts, so the output of its `print` and `debug` calls appears only when the page renders.

If a rebuild fails, Reuben prints the errors in full and keeps serving the last good build.

### Warnings

The first build prints every warning, followed by a count, as `reuben build` does.
After that, a rebuild prints only the warnings that are new since the last successful rebuild, then a line with the total, the files it is in, and what changed.
Here, on a site whose `a11y.enable` lists `missing-field`, an edit to `content/index.md` added one warning and fixed two:

```text
warning[missing-field]: no page has a field named `heor`; did you mean `hero`?
  --> content/index.md:5:9
  |
5 | {{ page.heor }}
  |         ^
3 warnings in 2 files (1 new, 2 fixed)
Rebuilt 2 of 2 pages in 3 ms
```

When the warnings didn't change, the line gives only the total and the files, as in `3 warnings in 2 files`.
Plain warnings, such as a skipped `sitemap.xml`, count in the total but not in the files.
When the last warning is fixed, the line reads `0 warnings (1 fixed)`, and when there are no warnings and nothing was fixed, Reuben prints no line.
A warning whose line moved counts as one fixed and one new.
A rebuild that fails prints its errors in full, and only the warnings that are new since the last successful rebuild.

### Reload the browser

The server adds a live-reload script to the HTML it serves.
Your built site never contains it.

After a rebuild, the server reloads only the tabs whose page changed, or that use an image or script that changed.
When a stylesheet is the only change, the server swaps it in place, so the page keeps its scroll position and form input.
A rebuild that changes no output reloads nothing.

With `--no-reload`, Reuben still rebuilds on every change, but it adds no reload script and opens no event stream, so you reload the page yourself.

The path `__reuben/` is reserved for the server, so no page, static file or redirect may build to it, in any case, such as `__Reuben/`, or with trailing dots, such as `__reuben./`, since macOS and Windows read those as the same folder.

### Addresses

`reuben serve` serves each page at the address the build gives it.
Under `trailing_slash = false`, it serves `hello.html` at `/hello`, and redirects `/hello/` to it.
With the default, it serves `hello/index.html` at `/hello/`, and redirects `/hello` to it, as it does `/docs` to `/docs/` for a static `docs/index.html`.
Live reload follows a page at either address.
[Page addresses](@/guide/addresses.md) describes `trailing_slash`.

## The .reuben-cache folder

`.reuben-cache/` is a folder at the site root where `reuben serve` and `reuben build --cached` save what they rendered.
The next run starts from it and renders only the pages that changed in between.

`reuben serve` reads the folder when it starts.
It writes the folder after the first build, and again after a rebuild once a second passes with no file event, so writing it never delays the next rebuild.
`reuben build --cached` reads the folder before it builds and writes it after.
A plain `reuben build` neither reads nor writes it, and neither does `reuben check`.

Reuben starts from the cache only when it matches the run: the same Reuben version, `--env`, `--drafts`, and site root.
Otherwise the run starts cold and renders every page, which is only slower.
The site root counts as you give it, so another spelling of the same folder, such as an absolute path instead of `.`, starts cold.
To tell which files changed since the cache was written, Reuben compares each file's size and modification time, as Git and Cargo do.

| Command                    | What it does with `.reuben-cache/`                            |
| -------------------------- | ------------------------------------------------------------- |
| `reuben serve`             | Starts from it when it matches, and writes it.                |
| `reuben serve --clean`     | Deletes it, builds everything, and writes it again.           |
| `reuben serve --no-cache`  | Neither reads nor writes it.                                  |
| `reuben build`             | Neither reads nor writes it.                                  |
| `reuben build --cached`    | Starts from it when it matches, and writes it.                |
| `reuben build --clean`     | Deletes it and the output folder, and doesn't write it again. |

Deleting the folder is always safe: the next run renders everything and writes it again.
If the folder can't be written, `reuben serve` and `reuben build --cached` print a warning and carry on.

The folder belongs to your machine, so keep it out of version control.
`reuben new` adds it to the site's `.gitignore`.
For a site made some other way, add this line to `.gitignore`:

```text
.reuben-cache/
```

## reuben check

```sh
reuben check [OPTIONS]
```

`reuben check` loads and renders the site like `reuben build`, but it writes nothing.
It also runs the [script checks](@/guide/checks.md#script-checks), `missing-field` and `shadowed-function`, which `build` and `serve` run only when `reuben.toml` turns them on.
It prints every error and every warning, and then a summary line.

| Option              | What it does                                                 |
| ------------------- | ------------------------------------------------------------ |
| `--root <ROOT>`     | The site root. Default `.`.                                  |
| `--drafts`          | Includes pages marked as drafts.                             |
| `--env <NAME>`      | Merges `reuben.<name>.toml` over `reuben.toml`. Repeat it to merge several, in order. |
| `--jobs <N>`        | Reads and renders with this many threads.                    |
| `--fail-on-warning` | Fails when there are warnings, not only errors.              |

Without `--jobs`, `reuben check` picks its threads the same way as [`reuben build`](#reuben-build).

The command exits with status 1 when it finds an error, and with status 0 otherwise.
Warnings, check findings included, don't change the exit status unless you pass `--fail-on-warning`, which makes any warning exit with status 1 too.
To have a CI job stop on warnings as well as errors, run:

```sh
reuben check --fail-on-warning
```

The summary line is `No problems found in 2 pages` or a count such as `Found 1 error and 2 warnings in 2 files`.
The count takes in every kind of warning, as the `reuben build` summary does.

## reuben explain

```sh
reuben explain [OPTIONS] <PAGE>
```

`reuben explain` lists every name in scope for one page, with its value and the file and line that set it.
`<PAGE>` is a path such as `content/blog/x.md`, a path under `content/` such as `blog/x.md`, or a URL such as `/blog/x/`.

| Option          | What it does                                                 |
| --------------- | ------------------------------------------------------------ |
| `<PAGE>`        | The page to explain.                                         |
| `--root <ROOT>` | The site root. Default `.`.                                  |
| `--env <NAME>`  | Merges `reuben.<name>.toml` over `reuben.toml`. Repeat it to merge several, in order. |

The list covers the page's front matter and computed names, `site`, `data`, `collections`, the variables and functions a sidecar script defines (a `.rhai` file next to the page, with the same name, that runs before the page's blocks), the functions of the modules the page binds, and the built-in helpers.
A sidecar's `private` functions are listed too, marked `(private)`, because only the sidecar's own functions can call them.
It also finds draft pages, and explains each as `reuben build --drafts` writes it.
For a file that makes pages with `generate` or `paginate`, it first lists each page the file makes with its address, as [Explain a page](@/guide/explain.md#explain-generated-and-paginated-pages) shows.
Here is the output for the `guide/intro.md` page described above, in a site whose `reuben.toml` is:

```toml
title = "Deli"
base_url = "https://example.com/"

[params]
tagline = "Stacked high"

[collections.guide]
name = "docs"
sort = "weight"
```

The output is:

```text
content/guide/intro.md (/guide/intro/)

page.audience        "beginners"                                                             content/guide/_dir.toml:2
page.description     "Start here."                                                           content/guide/intro.md:4
page.title           "Intro"                                                                 content/guide/intro.md:2
page.weight          1                                                                       content/guide/intro.md:3
page.draft           false                                                                   computed
page.url             "/guide/intro/"                                                         computed
page.path            "guide/intro.md"                                                        computed
page.slug            "intro"                                                                 computed
page.collection      "docs"                                                                  computed
page.collections     ["docs"]                                                                computed
page.toc             [#{"id": "intro", "level": 1, "text": "Intro"}]                         computed
site.title           "Deli"                                                                  reuben.toml:1
site.base_url        "https://example.com/"                                                  reuben.toml:2
site.params.tagline  "Stacked high"                                                          reuben.toml:5
collections.docs     1 page                                                                  collection docs
helpers              raw, escape, markdown, sort_by, load_data, url_for, format_date, asset  built-in
```

If the site has errors, `reuben explain` prints them after the list and exits with status 1.
If no page matches, Reuben reports an error that ends with the forms it accepts:

```text
no page matches `nope.md`: give a path like content/blog/x.md, a path under content/ like blog/x.md, or a URL like /blog/x/
```

## reuben mv

```sh
reuben mv [OPTIONS] <FROM> <TO>
```

`reuben mv` moves a page, a folder under `content/`, or a file or folder under `static/`, and rewrites every link to what moved.
`reuben move` is the same command.
A moved page whose address changes gets its previous address added to its `aliases`, so the previous address redirects to it.
A moved `generate` file whose pages' addresses change gets the previous form of its pattern added to `generate.prev_address`, as [Move pages and files](@/guide/moving.md#move-generate-and-paginate-files) explains.

| Option          | What it does                                                                                       |
| --------------- | -------------------------------------------------------------------------------------------------- |
| `<FROM>`        | What to move, under `content/` or `static/`.                                                       |
| `<TO>`          | Where it goes: a new path, or an existing folder to move it into.                                   |
| `--root <ROOT>` | The site root. Default `.`.                                                                        |
| `--dry-run`     | Prints what would change, and changes nothing.                                                      |

Each path is relative to the site root, or absolute inside the site.
When you run it from a folder inside the site and name the site root with `--root`, a path can also be relative to the current folder.
`reuben mv` prints each rename, each rewritten link, each added alias and each note:

```text
moved content/notes/hello.md -> content/blog/hello.md
content/index.md:4: @/notes/hello.md -> @/blog/hello.md
content/index.md:4: notes/hello.md -> blog/hello.md
alias /notes/hello/ added to content/blog/hello.md
note: layouts/default.html:5: mentions `/notes/hello/`, which moves to `/blog/hello/`
```

With `--dry-run`, it ends with `dry run: nothing was changed`.
If the move would break the site, it prints every problem, ends with a count such as `2 errors; nothing was moved`, changes nothing, and exits with status 1.
[Move pages and files](@/guide/moving.md) describes what it rewrites and what stops a move.

## reuben css highlight

```sh
reuben css highlight [--theme <THEME>]
```

Fenced code blocks in a known language build with `hl-` classes on their tokens, but only when `[markdown] highlight = true` is set.
`reuben css highlight` prints the CSS for those classes.
`--theme` takes a built-in theme name or the path to a `.tmTheme` file, and defaults to `base16-ocean.dark`.
The built-in themes are `InspiredGitHub`, `Solarized (dark)`, `Solarized (light)`, `base16-eighties.dark`, `base16-mocha.dark`, `base16-ocean.dark`, and `base16-ocean.light`.
Save the output in a stylesheet in your `static/` folder, or write your own rules for the same classes.
