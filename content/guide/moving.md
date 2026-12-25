---
title: Move pages and files
weight: 13
description: Move a page, a folder or a static file with reuben mv, which rewrites every link to it and keeps its previous address working.
---

`reuben mv` moves a page, a folder under `content/`, or a file or folder under `static/`.
It rewrites every link to what moved, and it gives each moved page its previous address as an [alias](@/guide/redirects.md), so links from other sites keep working.
`reuben move` is the same command.

Before it changes anything, `reuben mv` checks the moved site as a build would.
If the move would break the site, it lists every problem and changes nothing.

## Move a page

Take this site, where `content/index.md` links to a note, and the layout's navigation links to the same note by its address:

```text
content/
├── blog/
│   └── index.md
├── index.md
└── notes/
    ├── hello.md
    └── rye.png
layouts/
└── default.html
static/
└── img/
    └── logo.png
```

`content/index.md` links to the note in two ways and shows the logo:

```markdown
---
title: Home
---
Read [hello](@/notes/hello.md) and [its photo](notes/hello.md#photo).

<img src="/img/logo.png" alt="The deli's logo">
```

Paths are relative to the site root, so run the command from there.
Installed with npm? [Run these with `npx` in front](@/quickstart.md#install-reuben), as in `npx reuben mv --dry-run content/notes/hello.md content/blog/`.
To see what moving the note into the blog would do, add `--dry-run`:

```sh
reuben mv --dry-run content/notes/hello.md content/blog/
```

```text
moved content/notes/hello.md -> content/blog/hello.md
content/index.md:4: @/notes/hello.md -> @/blog/hello.md
content/index.md:4: notes/hello.md -> blog/hello.md
alias /notes/hello/ added to content/blog/hello.md
note: layouts/default.html:5: mentions `/notes/hello/`, which moves to `/blog/hello/`
dry run: nothing was changed
```

Each line says one thing:

- `moved` names each rename.
  Moving into an existing folder, such as `content/blog/`, keeps the name, as `mv` does.
- A line with a file and line number is a link it rewrites, from the destination as written to the new one.
- `alias … added` is the previous address it adds to the page's `aliases`.
- `note:` is something worth checking that doesn't stop the move.
  Here the layout links to the note by its address, which the alias keeps working.

Run it again without `--dry-run` to make the move, and it prints the same lines without the last one.
The page now starts with its previous address:

```markdown
---
title: Hello
aliases: ["/notes/hello/"]
---
```

`reuben build` then warns about the layout's link on every page, because it now goes through the redirect, so you can change it to `/blog/hello/`:

```text
Built 3 pages, copied 2 static files in 2ms
warning[link-target]: links to `/notes/hello/`, which redirects to `/blog/hello/`; link to the page
  --> content/blog/hello.md (built as blog/hello/index.html, line 5)
warning[link-target]: links to `/notes/hello/`, which redirects to `/blog/hello/`; link to the page
  --> content/blog/index.md (built as blog/index.html, line 5)
warning[link-target]: links to `/notes/hello/`, which redirects to `/blog/hello/`; link to the page
  --> content/index.md (built as index.html, line 5)
3 warnings in 3 files
```

## Move a folder or a static file

A folder moves with everything in it, and each page in it gets an alias:

```sh
reuben mv --dry-run content/blog content/posts
```

```text
moved content/blog -> content/posts
content/index.md:4: @/blog/hello.md -> @/posts/hello.md
content/index.md:4: blog/hello.md -> posts/hello.md
alias /blog/hello/ added to content/posts/hello.md
alias /blog/ added to content/posts/index.md
dry run: nothing was changed
```

A static file or folder moves the same way, and links to it are rewritten, in pages and in layouts alike.
Here the layout's `<head>` also links the logo, as `<link rel="icon" href="/img/logo.png">`:

```sh
reuben mv --dry-run static/img static/images
```

```text
moved static/img -> static/images
content/index.md:6: /img/logo.png -> /images/logo.png
layouts/default.html:3: /img/logo.png -> /images/logo.png
dry run: nothing was changed
```

A file in `content/` that isn't a page, such as `rye.png`, moves with its folder, and links to it are rewritten too:

```text
moved content/notes -> content/photos
content/blog/hello.md:9: /notes/rye.png -> /photos/rye.png
dry run: nothing was changed
```

## What it rewrites

`reuben mv` rewrites:

- `@/` and relative `.md` [source links](@/guide/linking.md), in Markdown and in raw HTML.
- Links to static files and to files in `content/`, in Markdown, raw HTML, templates and the site's own layouts.
- A moved page's own relative links, so they still point where they did.
- `folders` and `exclude` in [`[collections]`](@/guide/collections.md), in whichever config file sets them, and the name of a `[collections.<folder>]` entry of a top-level folder it moves.
- `scripts` in each `_dir.toml`, which names [folder scripts](@/guide/folder-scripts.md).

It changes only the bytes of each link's destination, and it parses each edited file again before it writes anything, so an edit that would change anything else is refused.

A moved page whose address changes gets its previous address added to its `aliases`.
So does a page that leaves a folder whose `prev_address` gave it a redirect, since its new place would lose it.
For a page in `content/archive/`, whose `_dir.toml` sets `address = "/:year/:slug/"` and `prev_address = "/:year/:slug.html"`, moving it to `content/blog/` keeps both:

```text
moved content/archive/rye.md -> content/blog/rye.md
alias /2019/rye/ added to content/blog/rye.md
alias /2019/rye.html added to content/blog/rye.md
dry run: nothing was changed
```

## What stops a move

`reuben mv` lists every problem in one run, and with any problem it changes nothing:

```text
error: after the move, content/about/index.md: builds to about/index.html, which content/about.md also builds to
error: layouts/default.html:5: `@/blog/hello.md` names a page that moves, in a script `mv` doesn't rewrite; change it by hand and run `mv` again
2 errors; nothing was moved
```

It checks the moved site as the build checks it, with and without drafts, so these stop a move:

- A new address that collides with another page, a static file or a redirect.
- A published page left linking to a page that is a draft at its new place.
  A page that becomes a draft gets no alias, so a mention of its address elsewhere stops the move too:

  ```text
  error: `content/blog/hello.md` is a draft after the move, which the build leaves out, but `content/index.md` links to it
  error: layouts/default.html:5: `/blog/hello/` names a file that moves, where `mv` doesn't rewrite it; change it by hand and run `mv` again
  2 errors; nothing was moved
  ```

- A source path, or a relative include or module name, in a script or a block, such as `url_for("@/blog/hello.md")` in a layout.
  `mv` doesn't rewrite scripts, so change these by hand first.
- A moved static file's address in a place `mv` can't rewrite, such as a stylesheet, `_headers`, a `data/` file or a config file:

  ```text
  error: static/site.css:1: `/img/logo.png` names a file that moves, where `mv` doesn't rewrite it; change it by hand and run `mv` again
  ```

A moved page's previous address in such a place is only a note, since its alias keeps it working.
So is a change of folder defaults, such as `layout`, at the page's new place, here for a move into a folder whose `_dir.toml` sets `layout` and `section`:

```text
note: content/shop/hello.md:1: takes other folder defaults at its new place, so it may look different: `layout`, `section`
```

`reuben mv` also refuses a move that can't be made safely:

| Error                                                                         | Cause                                                                 |
| ----------------------------------------------------------------------------- | --------------------------------------------------------------------- |
| ``error: `content/nope.md` doesn't exist``                                    | Nothing is there to move.                                             |
| ``error: `reuben.toml` isn't under content/ or static/``                      | `mv` moves only what is under `content/` or `static/`.                |
| ``error: `content/blog/hello.md` and `static/hello.md` aren't both under content/ or both under static/`` | A move can't go from one to the other. |
| ``error: `content/index.md` takes its address from its name, so nothing can move from or onto it`` | The home page and `404.md` keep their names.                |
| An error that `content/blog` can't move into itself, at `content/blog/sub`     | A folder can't move inside itself.                                    |
| ``error: `content/hello.md` can't move to `content/blog/hello.md`, which exists`` | The destination exists, here for `reuben mv content/hello.md content/blog/`. |
| ``error: `content/blog/hello.md` would be something else at `content/blog/hello.rhai`: a name the build skips, a script, or another type of page`` | The new name would change what the file is. |
| ``error: `content/notes/rye.png` isn't a page, a folder or a static file; move the page or folder it belongs to`` | A file in `content/` that isn't a page moves only with its folder. |
| ``error: `content/drafts/hello.md` is ignored by `ignore` (`content/drafts`), so the build never reads it`` | The source or destination is [ignored](@/configuration.md#ignore). |
| ``error: `static/menu.toml` is a config file another config file includes; move it by hand and change what names it`` | Another config file includes it. |

A folder move that would ignore a file inside it, or stop ignoring one, is refused with the same message as a move to an ignored path.
`mv` never follows a symbolic link, and it refuses to replace a file reached through one.

## Collections and folder scripts

A move that would rename a [collection](@/guide/collections.md) that scripts read by name, such as `collections.essays`, is refused, with the fix:

```text
error: the collection `essays` would be named `articles` after the move, but scripts read it by name, at content/index.md:4; give `[collections.essays]` the line `name = "essays"` first, so it keeps its name
1 error; nothing was moved
```

With `name = "essays"` in `[collections.essays]`, the same move renames the entry, and the folder in another collection's `folders`:

```text
moved content/essays -> content/articles
reuben.toml:4: "essays" -> "articles"
reuben.toml:8: essays -> articles
alias /essays/rye/ added to content/articles/rye.md
dry run: nothing was changed
```

So is a move that would leave a collection that scripts read by name with no page in it, or remove it.

An `exclude` entry that the move would put outside every folder of its collection, or a `folders` entry it would put inside another one, is removed, with a note.
In this site, `[collections.writing]` sets `folders = ["blog", "essays"]` and `exclude = ["blog/archived"]`:

```text
moved content/blog/archived -> content/notes/archived
reuben.toml:5: "blog/archived" removed
alias /blog/archived/gone/ added to content/notes/archived/gone.md
note: reuben.toml:5: `blog/archived` leaves `exclude` of `writing`, since `notes/archived` is outside every folder of `writing`
dry run: nothing was changed
```

A moved page that leaves or joins a collection set up in `[collections]` or read by name gets a note, with where it is read:

```text
note: content/blog/n.md:1: is in other collections at its new place: joins `writing` (read at content/index.md:4)
```

A moved page that runs other folder scripts at its new place gets the folder defaults note, naming `scripts`.
A folder that holds folder scripts moves with them, even when it holds nothing else, and each `_dir.toml` that names them is rewritten.
Here `content/blog/_dir.toml` and `content/menu/_dir.toml` both name `../shared/cards.rhai`, and `content/shared/` holds only scripts:

```text
moved content/shared -> content/common
content/blog/_dir.toml:1: "../shared/cards.rhai" -> "../common/cards.rhai"
content/menu/_dir.toml:1: "../shared/cards.rhai" -> "../common/cards.rhai"
dry run: nothing was changed
```

A move that would name one folder script twice on one folder path is refused:

```text
error: content/menu/_dir.toml: `scripts`: `content/shared/cards.rhai` would be a folder script of `content/blog/_dir.toml` too, so it would run twice for the pages here; remove it from one of them first
```

A page can't move beside a folder script of its own name, which would become its sidecar:

```text
error: `content/blog/blog-helpers.md` would make the folder script `content/blog/blog-helpers.rhai` its sidecar; give the page another name
```

## Paths

Each path can be relative to the site root, or absolute inside the site.
A path is relative to the current folder only when you pass the site root with `--root` and run `reuben mv` from a folder inside the site:

```sh
cd content/blog
reuben mv --root ../.. hello.md ../shop/
```

Without `--root`, the current folder is the site root, so from `content/blog`, `reuben mv hello.md ../shop/` looks for `hello.md` at the site root and fails.
A path outside the site, such as `/tmp/x.md`, is an error naming only that path, even when the other path is fine:

```text
error: `/tmp/x.md` isn't under content/ or static/
1 error; nothing was moved
```

`reuben mv` reads `reuben.toml` without any environment, so an `ignore` set only in a `reuben.<name>.toml` doesn't apply to it.
It still finds mentions of what moves in every config file the site reads, each environment's included.

## If something changes mid-move

`reuben mv` works out the whole move before it touches a file.
If a file it plans to edit changes, or a destination appears, between planning and moving, it stops before anything is written.
If a rename fails, it undoes the renames and folders it made before it, so the site is as it was.
If an edited file can't be put in place, every other one still is, and the error names where each waiting file is.
