---
title: Modules
weight: 3
description: Write Rhai functions once in a module and call them from the pages that bind it.
---

A module is a Rhai file in `modules/` that defines functions.
A page calls a module's functions by its namespace, such as `price::format(450)`, once the page's folder binds the module.

Use a module for logic or markup you repeat, such as formatting a price, a card, or a button.
To pull a piece of Markdown into a page instead, use an [include](@/guide/includes.md).

## Write a module

Put a `.rhai` file in `modules/`.
The file's name, without `.rhai`, is the module's name, so `modules/price.rhai` is the `price` module.
A module in a subfolder, such as `modules/shop/price.rhai`, is named with a `/`, as in `shop/price`.

This module, `modules/price.rhai`, defines a constant and two functions, and the second calls the first:

```rhai
// Prices in whole dollars and cents.
const CURRENCY = "$";

fn format(cents) {
    let dollars = cents / 100;
    let rest = cents % 100;
    let pad = if rest < 10 { "0" } else { "" };
    `${global::CURRENCY}${dollars}.${pad}${rest}`
}

fn total(items) {
    let sum = 0;
    for item in items {
        sum += item.cents;
    }
    format(sum)
}
```

As in any [Rhai](https://rhai.rs/book/) function, the value of the last expression is the return value.
A function can call the other functions in its own module by name, as `total` calls `format`.
A function can't see the module's top-level variables, but it can read the module's constants through `global::`, as `format` reads `global::CURRENCY`.

This second module, `modules/card.rhai`, returns HTML:

```rhai
// A link styled as a card.
fn card(title, url) {
    raw(`<a class="card" href="${escape(url)}">${escape(title)}</a>`)
}

fn row(cards) {
    let html = "";
    for c in cards {
        html += card(c.title, c.url).to_string();
    }
    raw(`<div class="row">${html}</div>`)
}
```

`raw(...)` marks the text as HTML, so Reuben doesn't escape it when the page outputs it.
Each function escapes its own inputs with `escape()` first, so a stray `&` or `<` in a title can't break the page.

## Bind a module to a folder

A page can call a module only when the module is bound to it.
List the modules a folder's pages use in the folder's `_dir.toml`:

```toml
# content/shop/_dir.toml
modules = ["price", { path = "card", as = "cards" }]
```

Each entry is a module's name, and the page calls it by that name, so `price` becomes `price::`.
An entry written as a table, `{ path = "card", as = "cards" }`, binds the module under another name, here `cards::`.

A page in `content/shop/` can now call both modules:

```markdown
---
title: Cart
---

{% let items = [#{ name: "Rye", cents: 450 }, #{ name: "Pickle", cents: 105 }]; %}

Rye costs {{ price::format(450) }}, and the cart totals {{ price::total(items) }}.

{{ cards::row([#{ title: "Home & away", url: "/" }, #{ title: "Cart", url: "/shop/cart/" }]) }}
```

Reuben builds that into this HTML:

```html
<p>Rye costs $4.50, and the cart totals $5.55.</p>
<div class="row"><a class="card" href="/">Home &amp; away</a><a class="card" href="/shop/cart/">Cart</a></div>
```

### Nested folders and front matter

Lists add up from the outermost `_dir.toml` in, so a module bound in `content/_dir.toml` is available to every page on the site.
When two folders bind the same name to different modules, the nearer folder wins.

A page can add modules of its own with a `modules` list in its front matter:

```markdown
---
title: Home
modules: [logo, sandwich]
---

{{ logo::logo() }}
```

`modules` is one of Reuben's own fields in `_dir.toml` and in front matter, and [Configuration](@/configuration.md#front-matter) lists the others.

### Modules next to the pages

An entry that starts with `./` or `../` names a `.rhai` file relative to the `_dir.toml` that lists it, so a module can live next to the pages that use it:

```toml
# content/shop/_dir.toml
modules = ["price", "./discounts.rhai"]
```

That binds `content/shop/discounts.rhai` as `discounts::`.
A path can't leave the site's folder.

## Use one module from another

A module imports another with Rhai's `import`, at the top of the file, and calls it by the name after `as`:

```rhai
// modules/receipt.rhai
import "price" as price;

fn line(item) {
    `${item.name}: ${price::format(item.cents)}`
}
```

The imported module doesn't need to be bound to the page.
Its top-level code runs once, when Reuben first loads it, however many pages use it.

## Use a module in one block

A block can import a module for itself, without a `_dir.toml` entry:

```markdown
{{ import "price" as price; price::format(450) }}
```

In a page or a layout, the import serves only the block it's in, so each block that calls the module imports it.
In an [include](@/guide/includes.md#use-a-module-in-an-include), an import in a setup block serves every block after it.

## Sidecars and layouts

A page's [sidecar script](@/guide/sidecars.md) can call every module its page binds.
Its own functions and variables stay flat in the page, so a sidecar can give a module function a short name:

```rhai
fn format_price(cents) { price::format(cents) }
```

A [layout](@/guide/layouts.md) renders with the module set of the page it's rendering.
A theme's layout can't count on the site binding the theme's modules, so it imports them in each block that calls them:

```html
{{ import "page_chrome" as chrome; chrome::footer(site) }}
```

## Override a module from a theme

A [theme](@/theming.md) can have its own `modules/` folder.
A module in the site's `modules/` replaces the theme's module at the same path, so `modules/price.rhai` in the site replaces `modules/price.rhai` in the theme.
[Theming](@/theming.md#override-the-theme-from-your-site) shows an example.

## Errors

A call to a module the page doesn't bind names the module that has the function, and the `_dir.toml` to list it in:

```text
error: `price::format` isn't available here: `modules/price.rhai` has it, but there's no `_dir.toml` above `content/about.md`: create `content/_dir.toml` and list `price` in its `modules`
  --> content/about.md:5:14
  |
5 | Rye costs {{ price::format(450) }}.
  |              ^
```

A runtime error names the call in the page and the module function it happened in:

```text
error: Variable not found: CURRENCY (line 8, position 8)
  --> content/shop/cart.md:7:21
  |
7 | Rye costs {{ price::format(450) }}, and the cart totals {{ price::total(items) }}.
  |                     ^
  = in module `format` (modules/price.rhai:8:8)
```

That error comes from reading `CURRENCY` instead of `global::CURRENCY` inside a function.

A module that doesn't compile skips only the pages that use it, and every other page still builds, so the build reports their errors in the same run.

Before 0.4.0, these files lived in `includes/` and every function was global.
A `.rhai` file left directly in `includes/` is an error that says where to move it:

```text
error: includes/note.rhai: `includes/note.rhai` is a module now: move it to `modules/note.rhai`; a script include goes in a subfolder, like `includes/scripts/table.rhai`
```

To upgrade, move each `includes/x.rhai` to `modules/x.rhai`, list `x` in `content/_dir.toml`, and change each call `f()` to `x::f()`.

## Explain a page

[`reuben explain`](@/guide/explain.md) lists the functions in the site's and the theme's modules, as `name/arity`, with their parameters and the line that defines each one.
It lists them without their namespaces, so the source column tells you which module each one is in:

```text
card/2            (title, url)                                                            modules/card.rhai:2
format/1          (cents)                                                                 modules/price.rhai:4
row/1             (cards)                                                                 modules/card.rhai:7
total/1           (items)                                                                 modules/price.rhai:11
```
