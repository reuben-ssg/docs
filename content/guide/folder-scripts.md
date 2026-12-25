---
title: Folder scripts
weight: 3
description: Run Rhai scripts for every page in a folder, named in its _dir.toml, before each page's sidecar.
---

A folder script is a `.rhai` file that runs for every page in a folder and the folders below it.
A folder's `_dir.toml` names its folder scripts in `scripts`, and each one runs before the page's own [sidecar script](@/guide/sidecars.md).
Use one for variables and functions that many pages share, such as a card or a byline, without a sidecar for every page.

To share functions that only some pages call, by a namespace, use a [module](@/guide/modules.md) instead.

## Name a folder script

List the scripts in `scripts`, relative to the `_dir.toml`:

```toml
# content/blog/_dir.toml
scripts = ["../shared/cards.rhai", "blog-helpers.rhai"]
```

Each path must be a `.rhai` file inside `content/`.
Reuben never publishes it, and it isn't a page.

Take a blog whose `content/blog/_dir.toml` is the one above, with a subfolder that names one more script:

```toml
# content/blog/recipes/_dir.toml
scripts = ["recipe-helpers.rhai"]
```

The three scripts are short.
`content/shared/cards.rhai` reads the site title and defines a card:

```rhai
let site_name = site.title;

fn card(title) { `[${title}]` }
```

`content/blog/blog-helpers.rhai` sets a section and defines a label that calls `card`:

```rhai
let section = "Blog";

fn label(title) { card(title) }
```

`content/blog/recipes/recipe-helpers.rhai` sets another section and its own `card`:

```rhai
let section = "Recipes";

fn card(title) { `Recipe: ${title}` }
```

`content/blog/hello.md` uses the variables and functions:

```markdown
---
title: Hello
---
{{ card(page.title) }} in {{ section }}.
```

It builds to `<p>[Hello] in Blog.</p>`.
`content/blog/recipes/rye.md`, which also has a sidecar, `rye.rhai`, uses them too:

```markdown
---
title: Rye bread
---
{{ card(page.title) }} and {{ label(page.title) }}, in {{ section }} on {{ site_name }}.
```

It builds to `<p>Recipe: Rye bread and [Rye bread], in Recipes on Deli.</p>`.
The next section explains each part of that.

## Run order

Unlike other lists in `_dir.toml`, `scripts` adds to the lists above it.
For a page, Reuben runs:

1. The outermost folder's scripts, in list order.
2. Each inner folder's scripts, in list order, down to the page's own folder.
3. The page's sidecar.

Each script sees the variables, functions and imports of the ones before it, as the sidecar does.
So `recipe-helpers.rhai` replaces `section` for the pages in `recipes/`, and `rye.md` reads `site_name` from `cards.rhai`.

A later function with the same name and number of parameters replaces an earlier one for the scripts after it and for the page's blocks and layout.
That is why `card` in `rye.md` gives `Recipe: Rye bread`.
A function keeps calling the versions defined before it, so `label`, from `blog-helpers.rhai`, still calls the `card` of `cards.rhai`, and gives `[Rye bread]`.
A `private` function passes to no later script, and the page's blocks can't call it.

Folder scripts otherwise behave as [sidecars](@/guide/sidecars.md) do.
Their top-level variables and functions reach the page's blocks and its layout, they see `page`, `site`, `data` and `collections`, and they call the modules the page binds.
A function with the name and number of parameters of one of Reuben's helpers, such as `fn escape(text)`, is hidden, as a sidecar's is, so blocks and layouts call the helper instead.
One with another number of parameters, such as `fn escape(text, quote)`, can be called.

## Replaced functions

[`reuben check`](@/guide/checks.md#shadowed-function) reports each function that a later folder script replaces, at the later definition:

```text
warning[shadowed-function]: `fn card(title)` here replaces the one in `content/shared/cards.rhai` for the pages beneath `content/blog/recipes/_dir.toml`; rename one if both are meant to stay
  --> content/blog/recipes/recipe-helpers.rhai:3:4
  |
3 | fn card(title) { `Recipe: ${title}` }
  |    ^
Found 1 warning in 1 file
```

If both functions are meant to stay, rename one.
If the replacement is what you meant, as it is here, the warning is safe to leave, or you can switch the rule off in `reuben.toml`.
For the script checks, folder scripts follow `reuben.toml` only, as layouts, includes and modules do, so a `_dir.toml` or front matter `a11y.disable` doesn't cover them.

## Explain a page

[`reuben explain`](@/guide/explain.md) lists each folder script a page runs, in order, with the `_dir.toml` that names it.
It credits each variable and function to the script whose definition the page ends up with.
For `rye.md`, these are the rows after `collections`:

```text
scripts           1 of 3                                                                  folder script content/shared/cards.rhai (content/blog/_dir.toml)
scripts           2 of 3                                                                  folder script content/blog/blog-helpers.rhai (content/blog/_dir.toml)
scripts           3 of 3                                                                  folder script content/blog/recipes/recipe-helpers.rhai (content/blog/recipes/_dir.toml)
site_name         "Deli"                                                                  folder script content/shared/cards.rhai:1 (content/blog/_dir.toml)
section           "Recipes"                                                               folder script content/blog/recipes/recipe-helpers.rhai:1 (content/blog/recipes/_dir.toml)
servings          4                                                                       content/blog/recipes/rye.rhai:1
card/1            (title)                                                                 folder script content/blog/recipes/recipe-helpers.rhai:3 (content/blog/recipes/_dir.toml)
label/1           (title)                                                                 folder script content/blog/blog-helpers.rhai:3 (content/blog/_dir.toml)
```

`servings` comes from the page's sidecar, `rye.rhai`.
Explaining a folder script itself names the `_dir.toml` files that name it:

```text
error: .: `content/shared/cards.rhai` is a folder script, not a page: `content/blog/_dir.toml` names it, so explain a page beneath it to see what it sets
```

## Errors

A folder script that is missing or doesn't parse, one named twice on one folder's path, one outside `content/` or [ignored](@/configuration.md#ignore), and one that is also a page's sidecar are each one error.
The error names the `_dir.toml`, or the script itself for one that doesn't parse, and Reuben skips the pages beneath it rather than reporting each one.
A folder script that fails as it runs is one error listing every page it failed on.
`scripts` must be a list of `.rhai` paths, and it works only in a `_dir.toml`, so `scripts` in a page's front matter is an error.

```text
error: content/a/_dir.toml: config: `scripts`: `missing.rhai` isn't a file: there's no `content/a/missing.rhai`
error: content/b/_dir.toml: config: `scripts`: `../shared/cards.rhai` is named twice, so it would run twice
error: content/c/_dir.toml: config: `scripts`: `../../reuben.rhai` leads outside content/; folder scripts live under content/
error: content/d/_dir.toml: config: `scripts`: `content/d/p.rhai` is the sidecar of `content/d/p.md`; a folder script can't also be a page's sidecar, so rename it
error: Unexpected ';'
  --> content/e/broken.rhai:1:9
  |
1 | let z = ;
  |         ^
error: Indexer unavailable: () [i64]
  --> content/f/fails.rhai:1:22
  |
1 | let first = page.tags[0];
  |                      ^
  = while rendering content/f/p1.md and content/f/p2.md
error: content/g.md: config: `scripts` names folder scripts, so it can only be set in a `_dir.toml`; rename a field of your own that uses the name
error: content/shared/_dir.toml: config: `scripts` must be a list of `.rhai` files, such as `scripts = ["blog.rhai"]`
Found 8 errors in 8 files
```

A script that a folder above already names is named twice on that path too:

```text
error: content/blog/recipes/_dir.toml: config: `scripts`: `../../shared/cards.rhai` is already a folder script of `content/blog/_dir.toml`, so it would run twice for the pages here
```

A folder script moves only with the folder that holds it, since `reuben mv` refuses to move a single `.rhai` file.
When a folder that holds folder scripts moves, [`reuben mv`](@/guide/moving.md#collections-and-folder-scripts) rewrites `scripts` in each `_dir.toml` that names them.
That works for a folder that holds only scripts too, such as `content/shared/`.
With a `content/menu/_dir.toml` that also names `../shared/cards.rhai`, `reuben mv --dry-run content/shared content/common` prints:

```text
moved content/shared -> content/common
content/blog/_dir.toml:1: "../shared/cards.rhai" -> "../common/cards.rhai"
content/menu/_dir.toml:1: "../shared/cards.rhai" -> "../common/cards.rhai"
dry run: nothing was changed
```
