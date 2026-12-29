---
title: Rhai blocks
weight: 1
description: Put computed values into a page with output blocks and setup blocks.
---

A [Rhai](https://rhai.rs/book/) block is a piece of code inside a page.
Reuben runs it when it builds the page and puts the result in its place.
[Rhai](https://rhai.rs) is the small scripting language Reuben uses.
You only need its expressions to start: numbers, text, lists, and field access such as `page.title`.
The Rhai book covers the whole language.

There are two kinds of blocks.

| Block              | What it does                                                         |
| ------------------ | -------------------------------------------------------------------- |
| `{{ expression }}` | An output block. Reuben replaces it with the value of the expression. |
| `{% statements %}` | A setup block. Reuben runs it and outputs nothing.                    |

## Output blocks

An output block holds one expression, and the page shows its value.
This page declares three tags in its front matter and prints them:

```markdown
---
title: Blocks demo
tags: [soup, sandwich, pickle]
---
{% let count = page.tags.len(); %}

{% let names = page.tags.map(|t| t.to_upper()); %}

The page "{{ page.title }}" has {{ count }} tags: {{ names }}.

Sum: {{ 6 * 7 }}.

{{ if count > 2 { "Many tags." } else { "Few tags." } }}
```

Reuben builds it into this HTML, and it turns the straight quotes in Markdown text into curly quotes:

```html
<p>The page “Blocks demo” has 3 tags: SOUPSANDWICHPICKLE.</p>
<p>Sum: 42.</p>
<p>Many tags.</p>
```

The list of names prints with nothing between the items, because Reuben outputs each item of a list in turn.
The last block shows that a block can hold more than a single value: here it holds an `if` expression.

Reuben finds the end of a block by reading the Rhai code in it, so a `}}` inside a string or a comment doesn't close the block early.
A block with no closing `}}` is an error.

## Setup blocks

A setup block runs statements, such as `let`, and outputs nothing.
Variables a setup block creates stay available to every later block on the page, and to the page's layout.

Put each setup block in its own paragraph, with a blank line before and after it.
A setup block that shares a paragraph with other text leaves that text's line break behind.

## What a block can output

Reuben turns the value of an output block into page content by its type:

| Value                                   | What Reuben outputs                                                           |
| --------------------------------------- | ----------------------------------------------------------------------------- |
| Text                                    | The text, with `<`, `>`, `&`, `"`, and `'` escaped. Reuben doesn't read it as Markdown. |
| A number, `true` or `false`, or a character | Its text.                                                                |
| The result of `raw()` or `markdown()`   | HTML, as it is.                                                               |
| A list                                  | Each item in turn, with nothing between them.                                 |
| `()`                                    | Nothing.                                                                      |
| A map                                   | An error, because Reuben can't tell which field you want.                     |

Text is escaped, so this block outputs the markup as visible characters:

```markdown
A string with markup: {{ "<b>bold</b> & **not bold**" }}.
```

```html
<p>A string with markup: &lt;b&gt;bold&lt;/b&gt; &amp; **not bold**.</p>
```

To output HTML you built yourself, wrap it in `raw()`:

```markdown
Raw HTML: {{ raw("<b>bold</b>") }}.
```

```html
<p>Raw HTML: <b>bold</b>.</p>
```

Use `raw()` only on markup you wrote.
It skips the escaping that protects the page from stray `<` and `&` characters.
To turn Markdown text into HTML, use the `markdown()` helper, which the [Sidecar scripts](@/guide/sidecars.md) page shows.

### Line breaks in backtick strings

Backtick strings are handy for HTML because they can hold `${ }` expressions and double quotes, but Rhai doesn't process escapes such as `\n` inside them.
A `\n` stays a backslash followed by `n`:

```markdown
{{ raw(`<pre>a\nb</pre>`) }}
```

```html
<pre>a\nb</pre>
```

For a line break, put a real one inside the backticks, or use a double-quoted string, where `\n` works:

```markdown
{{ raw(`<pre>a
b</pre>`) }}

{{ raw("<pre>a\nb</pre>") }}
```

Both output the same HTML:

```html
<pre>a
b</pre>
```

## What a block can use

Every block on a page can read these names:

| Name          | What it holds                                                          |
| ------------- | ---------------------------------------------------------------------- |
| `page`        | The page's front matter and its computed fields, such as `page.url`.  |
| `site`        | The site's `title`, `base_url`, and `params`.                           |
| `data`        | The files in `data/`. Refer to [Data](@/guide/data.md).                     |
| `collections` | Every collection. Refer to [Collections](@/guide/collections.md).           |
| `taxonomies`  | Every taxonomy's terms, new in Reuben 0.9. Refer to [Tags and categories](@/guide/taxonomies.md#list-every-term). |
| `item`, `item_key` | On a [generated page](@/guide/generate.md#what-a-generated-page-sees) only, the item it is built from and its key. |
| `pager`       | On a [paginated page](@/guide/paginate.md#what-pager-holds) only, the page's items and the links between its pages. |

A block can also use the variables the page's [sidecar script](@/guide/sidecars.md) sets, the functions of the [modules](@/guide/modules.md) the page binds, and these built-in helpers:

| Helper                    | What it does                                                                 |
| ------------------------- | ---------------------------------------------------------------------------- |
| `raw(text)`               | Marks text as HTML, so Reuben doesn't escape it.                              |
| `escape(text)`            | Escapes `<`, `>`, `&`, and `"`, for text you put inside HTML you build by hand. |
| `markdown(text)`          | Renders Markdown text as HTML. It doesn't run `{{ }}` blocks inside the text. |
| `list.sort_by(field)`     | Sorts a list of maps. `list` is any list of maps, such as a collection or `data.menu`, and `field` is the name of a key in each map, in quotes. Put `-` before the name to reverse the order, as in `collections.blog.sort_by("date")` or `data.menu.sort_by("-price")`. |
| `load_data(path)`         | Reads a `.json`, `.toml`, `.yaml`, or `.yml` file inside the site.             |
| `url_for(path)`           | Gives the URL of a page, from its source file. Refer to [Page links](@/guide/linking.md). |
| `asset(path)`             | Gives the URL of a static file, hashed when `[assets] hash` is on. Refer to [Link to static files](@/theming.md#link-to-static-files). |
| `format_date(date, format)` | Formats a date, such as `format_date(page.date, "%B %Y")`.                  |
| `include(name, params)`   | Pulls in an include with a map of parameters, or `include(name)` without. Refer to [Includes](@/guide/includes.md). |

## Read-only names

`page`, `site`, `data`, `collections`, `taxonomies`, `item` and `pager` are constants: code can read them, but not change them.
That holds in every block, sidecar, folder script, layout, include and data script.
These are all errors:

- Assigning into one, or adding a key to it or to a map or array inside it, as in `data.extra = 1`, `page.badge = true` or `data.team.extra = 1`.
- Writing into a character, slice or bit of one, as in `page.title[0] = 'X'`.
- Changing `this` in a function called on part of one, as in `this.seen = 1` in a module function called as `data.team.poke()`, or in a closure passed to `data.people.map`.
- Calling a method that changes the value it's called on, as in `data.tags.push(x)` or `page.toc.sort()`.

Each error says how to fix it:

```text
error: Cannot modify constant data; it's read-only, so copy the part it changes first and change the copy, as in `let team = data.team; team.extra = 1;`
  --> content/index.md:5:4
  |
5 | {{ data.team.extra = 1; "" }}
  |    ^
error: Non-pure method 'sort' cannot be called on constant; the value is read-only, so copy it first and call the method on the copy, as in `let tags = page.tags; tags.sort();`
   --> content/index.md:13:14
   |
13 | {{ page.tags.sort(); "" }}
   |              ^
```

To change a value, copy the part you change into a variable of your own first, and change the copy:

```rhai
let team = data.team;
team.extra = 1;

let tags = page.tags;
tags.sort();
```

The copy is yours to change, and `data` and `page` stay as they were for every other block and page.
The same goes for `page.terms` and `taxonomies`, as in `let tags = taxonomies.tags; tags.sort(|a, b| b.count - a.count);`.
A term's `pages` and a collection are lists you can't change in place, so copy them as lists with `.pages` first, as in `let p = item.pages.pages; p[0].title = "New";`.
A script's own constants are read-only in the same way: `const X = #{ a: 1 }; X.b = 2` is an error that says to copy it first, and so is `X.sort()`.
An error for a value that Rhai names no constant for, such as `this` in a function called on part of `data`, says the value is read-only and to copy it first.

### Upgrading from 0.7

Before 0.8, assigning to a key these names already had was an error, and so was calling a method such as `push` or `sort` on them.
Adding a key, as in `data.extra = 1` or `page.badge = true`, and writing into a character, as in `page.title[0] = 'X'`, still changed them.
Reuben 0.8 uses Rhai 1.28, which makes these errors too, so a site that did this needs the copy above.
So what an include added to `site` or `data` no longer reaches the includes rendered after it.
The front matter names `generate` and `paginate` now belong to [Generate pages](@/guide/generate.md) and [Paginate a list](@/guide/paginate.md), so rename a field of your own that used either of them.

### Closures that read the value they're called on

A closure can read a value inside a method call on that same value:

```markdown
{{ data.blog.posts.filter(|p| p.author == data.site.owner).map(|p| p.title) }}

{{ page["tags"].filter(|t| t != page.title) }}
```

Before 0.8, such a call failed with "Data race detected".
The same holds in a collection's `where`, and for an include rendered from a closure, as in `data.tags.map(|t| include("tag.md", #{ t: t }))`.
A closure made in one block, script or layout and passed to a method in a later one works too.

One case still fails: a closure that reads a local variable the method call is made on.
That is a `let` variable, or a `const` declared in the same block or script, as in `let d = data; d.blog.posts.filter(|p| d.site.owner == p.author)`:

```text
error: content/two.md: Data race detected on argument #1 of function 'filter'; the closure reads a value the method call is using, so copy what it reads into its own variable first, as in `let owner = data.site.owner; data.posts.filter(|p| p.author == owner)`
```

Copy what the closure reads into its own variable first, as the error says:

```rhai
let d = data;
let owner = d.site.owner;
d.blog.posts.filter(|p| owner == p.author)
```

A `const` declared in an earlier block of the page works without the copy.

## Show a block without running it

Reuben doesn't run blocks inside code.
A fenced code block, an indented code block, and inline code all stay as you wrote them.
That is how this page shows `{{ page.title }}` without printing a title.

Math stays as you wrote it only when you set `math = true` in the `[markdown]` table of `reuben.toml`.
With math off, which is the default, `$…$` is ordinary text, so a block inside it runs.

Everywhere else, including raw HTML in the page, Reuben runs the block.
To show a literal `{{` in running text, output it from a block:

```markdown
A literal pair of braces: {{ "{{" }} and {{ "}}" }}.
```

```html
<p>A literal pair of braces: {{ and }}.</p>
```

A lone `}}` outside a block is plain text, so only the opening `{{` and `{%` need this escape.

## Errors

A block that fails is an error at the block's file, line, and column.
Reuben reports every failing block in one run:

```text
error: can't output a map; output one of its fields
  --> content/index.md:9:3
  |
9 | {{ #{ a: 1 } }}
  |   ^
error: Variable not found: undefined_name
   --> content/index.md:11:4
   |
11 | {{ undefined_name + 1 }}
   |    ^
error: Script is incomplete
   --> content/index.md:13:8
   |
13 | {{ 1 + }}
   |        ^
Found 3 errors in 1 file
```

A field that doesn't exist on a map is not an error.
`{{ page.titel }}` outputs nothing, because a missing field is `()`.
If a block prints nothing, run [`reuben explain`](@/guide/explain.md) to see which names the page has.
`reuben check` warns about such a read with the [`missing-field` rule](@/guide/checks.md#missing-field), as in ``no page has a field named `titel`; did you mean `title`?``.

Two limits keep a script from hanging a build.
Reuben stops a block that does too much work, and it blocks `eval`:

```text
error: Too many operations
error: reserved keyword 'eval' is disabled
```

`eval` runs a string as code, so a page or data file could build and run code that the site's author never wrote out.
Reuben blocks it so every script that runs is visible in the site's files.
The message is Rhai's own wording.

A script can print to the terminal while it runs.
`print("hello")` writes the page's path and the text to Reuben's output, and it adds nothing to the page:

```text
./content/index.md: hello from print
```

`reuben serve` renders again only the pages a change can affect, so a page's `print` and `debug` output appears only when that page renders.
