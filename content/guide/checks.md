---
title: Checks
weight: 17
description: The accessibility and script rules Reuben checks, where each one runs, and how to switch each one off or on.
---

Reuben checks a site for problems that aren't errors: accessibility problems in each page, and likely mistakes in the site's scripts.
A finding prints as a warning with the file and line that caused it.
Findings never fail `reuben build`, and they fail `reuben check` only with `--fail-on-warning`.

- The accessibility checks run on every build.
  Reuben runs five rules on the page's content before it becomes HTML, and eight on the final HTML of the built page.
- The script checks, `missing-field` and `shadowed-function`, read the site's scripts.
  `reuben check` runs them, and `reuben build` and `reuben serve` run them only when `reuben.toml` turns them on.

[Configuration](@/configuration.md#a11y) shows the `[a11y]` setting.
This page lists each rule and shows what one finding looks like.

## The rules

Each rule has an id.
You use the id in a finding and when you switch the rule off or on.

| Rule                | What it checks                                                     |
| ------------------- | ------------------------------------------------------------------ |
| `heading-order`     | Headings don't skip a level on the way down.                       |
| `link-text`         | Links have text that says where they go.                           |
| `img-alt`           | Images have an alt attribute, which may be empty for decoration.   |
| `heading-id-unique` | No two headings on a page share an id.                             |
| `table-header`      | Tables have a header row or column.                                |
| `html-lang`         | The html element declares a language.                              |
| `page-title`        | The page has a non-empty title.                                    |
| `single-h1`         | The page has exactly one h1.                                       |
| `main-landmark`     | The page has a main landmark.                                      |
| `id-unique`         | No two elements on a page share an id.                             |
| `form-label`        | Form controls have a label.                                        |
| `link-target`       | Internal links and file references point at a page or file that is built. |
| `region-name`       | Focusable regions, such as code blocks and tables, have a name.    |
| `missing-field`     | A script reads a field that no page or data file has.              |
| `shadowed-function` | A script function replaces a Reuben helper, a Rhai built-in, or a function an earlier folder script defines. |

The first five rules read the page's headings, links, images, and tables.
The next eight read the built HTML, including your layout, so a layout is where you fix `html-lang`, `page-title`, `single-h1`, and `main-landmark`.
The last two read the site's scripts, as [Script checks](#script-checks) describes.

Some rules have details you can rely on:

- `heading-order` lets the first heading in a page's content be a level 2, because the layout supplies the page's `<h1>`.
- `link-text` flags a link with no text, and a link whose text is only `click here`, `here`, `read more`, `more`, `learn more`, or `link`.
  Capital letters and trailing punctuation don't matter.
- `form-label` accepts a wrapping `<label>`, a `<label for>` that matches the control's `id`, and a non-blank `aria-label`, `aria-labelledby`, or `title`.
  It skips hidden, submit, reset, button, and image inputs, and disabled inputs.
- `main-landmark` accepts a `<main>` element or a `role="main"`.
- `link-target` checks references that point into your site, and it skips external links, `mailto:` links, and links that are only a `#fragment`.
  It checks `<a href>`, `<link href>`, and `src` and `srcset` on `img`, `source`, `script`, `video`, and `audio`.
  The extra references are checked for every site, whether or not it uses [`[assets]`](@/configuration.md#assets).
  It also warns about a link to an address that [redirects](@/guide/redirects.md#link-to-the-page-not-the-redirect) to a page, and about a link to the other form of a page's address, such as `/about` for a page served at `/about/`, so the site's own links skip the redirect.
- `region-name` flags an element with `role="region"` and a `tabindex` of 0 or more that has no `aria-label`, `aria-labelledby`, or `title`.
  The markup Reuben writes for code blocks and tables always has a name, so it fires only on HTML from your own layouts, includes, or Markdown.
  It runs only when at least one of the rules from `html-lang` to `link-target` is on, because those rules decide whether Reuben reads each page's finished HTML a second time.

## See the findings

This page uses a bare layout that has no `lang`, no `<title>` text, and no `<main>`.
The layout is `layouts/bare.html`:

```html
<html>
<head><title></title></head>
<body>
{{ content }}
</body>
</html>
```

And this is `content/problems.md`, which breaks the other rules too:

```markdown
---
title: Problems
layout: bare
---
# First heading

# Second heading

### Skipped a level

[click here](/nowhere/)

<img src="/logo.png">

<h2 id="same">One</h2>

<h2 id="same">Two</h2>

<table><tr><td>cell</td></tr></table>

<input type="text" name="q">

<p id="dup">a</p>
<p id="dup">b</p>
```

The site also has a clean `content/index.md` that says "Fine.", so Reuben builds two pages.
`reuben build` prints a warning for each problem and still builds the site:

```text
Built 2 pages, copied 0 static files in 1ms
warning[html-lang]: the <html> element has no lang attribute
  --> content/problems.md (built as problems/index.html, line 1)
warning[page-title]: the page has no <title> text
  --> content/problems.md (built as problems/index.html, line 1)
warning[main-landmark]: the page has no <main> landmark
  --> content/problems.md (built as problems/index.html, line 1)
warning[single-h1]: found 2 <h1> elements, expected 1
  --> content/problems.md (built as problems/index.html, line 5)
warning[link-target]: links to `/nowhere/`, which isn't built
  --> content/problems.md (built as problems/index.html, line 7)
warning[link-target]: references `/logo.png`, which isn't built
  --> content/problems.md (built as problems/index.html, line 8)
warning[form-label]: <input> has no label
  --> content/problems.md (built as problems/index.html, line 12)
warning[id-unique]: id "dup" is used more than once on this page
  --> content/problems.md (built as problems/index.html, line 14)
warning[heading-order]: heading level 3 skips level 2
  --> content/problems.md:9:1
  |
9 | ### Skipped a level
  | ^
warning[link-text]: link text "click here" doesn't say where the link goes
   --> content/problems.md:11:1
   |
11 | [click here](/nowhere/)
   | ^
warning[img-alt]: image has no alt text
   --> content/problems.md:13:1
   |
13 | <img src="/logo.png">
   | ^
warning[heading-id-unique]: heading id "same" is already used by an earlier heading
   --> content/problems.md:17:1
   |
17 | <h2 id="same">Two</h2>
   | ^
warning[table-header]: table has no header cells
   --> content/problems.md:19:1
   |
19 | <table><tr><td>cell</td></tr></table>
   | ^
13 warnings in 1 file
```

Each finding names its rule in brackets, so you know which id to switch off.
The first group points into the built HTML, with the output file and the line in it.
The second group points at your source, with the line and column.

The count at the end takes in every kind of warning, so a plain `warning:` line, such as a skipped `sitemap.xml`, counts as one too.

The checks run on each page that a [`generate`](@/guide/generate.md) file makes and on each numbered page of a [paginated](@/guide/paginate.md) file.
A finding on one of them names its item, as in `(item "alice")`, or its page, as in `(page 2)`, so a problem that every such page has is reported once for each.
Here `content/team/member.md` makes a page for Alice and one for Bob, and shows an image without alt text:

```text
warning[img-alt]: image has no alt text
   --> content/team/member.md:10:1 (item "alice")
   |
10 | <img src="/{{ item_key }}.png">
   | ^
warning[img-alt]: image has no alt text
   --> content/team/member.md:10:1 (item "bob")
   |
10 | <img src="/{{ item_key }}.png">
   | ^
```

## Script checks

The script checks read every block, sidecar, layout, include, and module of the site, and warn about code that runs without an error but likely doesn't do what you meant.
Files in the theme never warn, so a theme you use can't fill your output with warnings you can't fix.

### missing-field

`missing-field` warns when a script reads a page field, a data file, or a data key that nothing has, and it suggests the nearest name.
Reading a field that doesn't exist isn't an error in Rhai, so without this check, a typo such as `{{ page.titel }}` silently prints nothing.
Suppose `content/about.md` has a `hero` field and a typo that reads it:

```markdown
---
title: About
hero: Rye
---

{{ page.heor }}
```

`reuben check` warns at the read:

```text
warning[missing-field]: no page has a field named `heor`; did you mean `hero`?
  --> content/about.md:6:9
  |
6 | {{ page.heor }}
  |         ^
Found 1 warning in 1 file
```

The rule knows every front matter key of every page, drafts included, every field Reuben computes, every field a script assigns, and every key of every data file.
A field counts as known when any page has it, so `page.hero` doesn't warn on a page without a `hero`.
It warns at the read, once, however many pages run that code, so a typo in a layout is one warning, not one per page.
It never warns about a field read through `item` on a [generated page](@/guide/generate.md) or through `pager` on a [paginated page](@/guide/paginate.md), whose fields come from the list rather than from a page.
From Reuben 0.9, it knows `page.terms`, so `page.terms.tags` doesn't warn on a page without tags.

A read that the script guards doesn't warn.
These reads are all guarded:

```markdown
{{ page.subtitle ?? "" }}

{{ page.author?.name }}

{{ page.tags?[0] }}

{{ if "banner" in page { page.banner } else { "" } }}
```

A read on the left of `??`, and one followed by `?.` or `?[`, is guarded.
So is a read of a name that the same file tests for, as in `if "banner" in page { page.banner }` or `p.contains("banner")`.

### shadowed-function

`shadowed-function` warns when a script function in the site's own code has the name and number of parameters of one of Reuben's helpers or a Rhai built-in, such as `fn escape(s)` or `fn len(s)`.
Such a function replaces the native one, so inside it, a call meant for the native one calls the function itself.
This sidecar, `content/about.rhai`, defines both:

```rhai
fn escape(s) { s }

fn len(s) { 0 }
```

`reuben check` warns about each one:

```text
warning[shadowed-function]: `fn escape(s)` in a sidecar is hidden by Reuben's helper `escape/1`, so blocks and layouts call the helper instead; rename it
  --> content/about.rhai:1:4
  |
1 | fn escape(s) { s }
  |    ^
warning[shadowed-function]: `fn len(s)` replaces Rhai's built-in `len/1`, so inside it `len(..)` calls itself; rename it or change its number of parameters
  --> content/about.rhai:3:4
  |
3 | fn len(s) { 0 }
  |    ^
Found 2 warnings in 1 file
```

A sidecar function with the name and number of parameters of one of Reuben's helpers gets its own message, because the page's blocks and layout call the helper, not the sidecar's function.
To keep both, give the function another name, or another number of parameters.

A function in a [folder script](@/guide/folder-scripts.md) that replaces one an earlier folder script defines gets a warning too, at the later definition.

### Where the script checks run

The script checks read every script on the site a second time, so only `reuben check` runs them by default.
To run them in `reuben build` and `reuben serve` too, list them under `a11y.enable` in `reuben.toml`:

```toml
[a11y]
enable = ["missing-field", "shadowed-function"]
```

`a11y.enable` takes rule ids, as `a11y.disable` does, and it works only in site configuration, meaning `reuben.toml` or an `--env` file, not in `_dir.toml` or front matter.
A rule in `a11y.disable` stays off even when `a11y.enable` lists it, and in `reuben check` too.

Neither script check warns about the blocks or sidecar of a draft that the build leaves out, but the draft's front matter keys still count as known fields.

## Check in CI

`reuben check` loads and renders the site the way `reuben build` does, but writes nothing.
It runs the script checks too, and prints every error and every warning, then a summary line:

```text
Found 13 warnings in 1 file
```

It exits with status 1 when it finds an error, and with status 0 otherwise, whatever warnings it prints.
To have a CI job fail on warnings as well, pass `--fail-on-warning`.
Installed with npm? [Run these with `npx` in front](@/quickstart.md#install-reuben), as in `npx reuben check --fail-on-warning`.

```sh
reuben check --fail-on-warning
```

Add `--drafts` to check draft pages too.
Add `--env <name>` to check with `reuben.<name>.toml` merged in, and repeat it to merge several.
A site with nothing to report prints `No problems found in 1 page`.

## Fix a broken file reference

The `link-target` rule used to look only at `<a href>`.
It now also looks at the files a page loads, so a site with a broken `src`, `srcset`, or `<link href>` gets new warnings after you upgrade.
The finding names the path that isn't built:

```text
warning[link-target]: references `/img/missing.png`, which isn't built
  --> content/index.md (built as index.html, line 11)
Found 1 warning in 1 file
```

To fix it, correct the path so it matches a built file, or add the missing file to `static/`.
In a layout, use the [`asset()` helper](@/theming.md#link-to-static-files), which fails the build when a path is wrong.
To turn the check off, add `link-target` to `a11y.disable`, as the next section shows:

```toml
[a11y]
disable = ["link-target"]
```

## Switch rules off

List rule ids under `a11y.disable`.
You can do it at three levels.

For the whole site, put the table in `reuben.toml`:

```toml
[a11y]
disable = ["main-landmark", "html-lang"]
```

For every page in a folder and the folders below it, put the same table in that folder's `_dir.toml`:

```toml
[a11y]
disable = ["single-h1", "link-target"]
```

For one page, put it in the page's front matter:

```markdown
---
title: Gallery
a11y:
  disable: [img-alt]
---
```

Each level adds to the ones above it.
A page skips every rule switched off in `reuben.toml`, in any `_dir.toml` on its path and in its own front matter.
A rule that a higher level switched off can't be switched back on below it.

The script checks work on code rather than on pages.
A `_dir.toml` or front matter `a11y.disable` that lists `missing-field` or `shadowed-function` covers only those pages' own blocks and sidecars.
Layouts, includes, and modules follow `reuben.toml` only.

An id that isn't a rule is an error, reported against the file it is in:

```text
error: reuben.toml: config: unknown accessibility rule `bogus`
```

Switching rules off in all three places for the page above silences every finding.
The site switches off `html-lang`, `page-title`, and `main-landmark`.
The folder `content/legacy/` switches off `single-h1`, `link-target`, `form-label`, and `id-unique`.
The page `content/legacy/problems.md` switches off the other five in its front matter:

```markdown
---
title: Problems
layout: bare
a11y:
  disable: [heading-order, link-text, img-alt, heading-id-unique, table-header]
---
```

Then `reuben check` reports:

```text
No problems found in 1 page
```

Broken source links such as `@/missing.md` are errors, not findings, so `a11y.disable` doesn't switch them off.
Refer to [Page links](@/guide/linking.md).
