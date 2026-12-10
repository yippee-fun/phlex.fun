---
title: Upgrading to Phlex v3
---

# Upgrading to Phlex v3

Phlex 3 is mostly about speed. Components are now [compiled](/miscellaneous/compiler) on their first render, attributes can be serialized by a C extension, and components can render on any Ractor. For most apps, the upgrade is a version bump and a search for one pattern: **content blocks passed to `new`**.

This page lists every breaking change in `phlex` 3.0 and `phlex-rails` 3.0, roughly from most to least likely to affect you.

## Upgrade with an AI agent

If you use Claude Code, Codex or a similar coding agent, you can paste this prompt into it from the root of your app. It describes every breaking change, tells the agent what to search for, and asks it to run your tests.

```md
Upgrade this project from Phlex 2.x to Phlex 3.0 (and phlex-rails 2.x to 3.0 if it uses phlex-rails). The full guide is at https://www.phlex.fun/miscellaneous/v3-upgrade, but everything you need is below. Work through each step, keep changes minimal, and don't refactor anything unrelated.

## 1. Check requirements and bump versions

- Phlex 3 needs Ruby 3.3 or later. phlex-rails 3 needs Rails 8.0 or later (below 9). If the project doesn't meet these, stop and tell me instead of upgrading Ruby or Rails yourself.
- Update the Gemfile to `gem "phlex", "~> 3.0"` (and `gem "phlex-rails", "~> 3.0"` if present), then run `bundle update phlex` (add `phlex-rails` to that command if the app uses it). `refract` moves to 2.0 with it.
- Phlex now includes a C extension that builds on CRuby 4.0+. If the build fails, the install still succeeds and Phlex falls back to Ruby, so a warning here is not a blocker.
- Run the test suite once before changing code, so you know which failures are new.

## 2. Content blocks passed to `new` (most important)

In Phlex 3, `Component.new` no longer takes a content block. A block given to `new` is passed to `initialize` and SILENTLY DROPPED, so nothing errors; the content just disappears (or a template that calls `yield` raises LocalJumpError).

Search every Ruby and ERB file (app/, lib/, test/, spec/, and anywhere components are rendered) for a block attached directly to `.new` on a Phlex component, including:
- `render Card.new { ... }` and `render Card.new(title: "x") { ... }`. Braces bind to `new`, so this is broken.
- `Card.new { ... }` assigned to a variable, returned from a method, or passed to `render` later.
- `Card.new(...) do ... end` unless it is the unparenthesized argument of a method call. `render Card.new do ... end` is fine, but `render(Card.new do ... end)`, `x = Card.new do ... end`, `return Card.new do ... end` and `[Card.new do ... end]` are broken.
- ERB: `<%= render Card.new(...) { ... } %>`.

Fix each one by moving the block to `render` or `call`, which works in Phlex 2 and 3:
- `render Card.new(title: "x") { "Hi" }` → `render(Card.new(title: "x")) { "Hi" }`
- `Card.new { "Hi" }.call` → `Card.new.call { "Hi" }`
- In ERB, `<%= render Card.new do %>...<% end %>` already passes the block to `render` and is fine.
If the component must carry its block to be rendered elsewhere, use `Card.new(title: "x").with_content { "Hi" }` or `Card.with_content(title: "x") { "Hi" }` (new in 3.0).

These are NOT affected, leave them alone: `render Card.new do ... end` (do/end binds to `render`), Kit calls like `Card(title: "x") { ... }`, and `Card.call { ... }` on the class.

If the project overrides `self.new` on a component or base class to handle a block, remove that override.

## 3. Other phlex changes

Search for and fix each of these:
- `render` given a class that isn't a component (e.g. `render String`, or a variable that might hold one) now raises `Phlex::ArgumentError` instead of rendering nothing.
- `plain` with a block (`plain("x") { ... }`) now raises. Output the block's content separately.
- `tag(...)` with a custom element name must start with a lowercase letter (`/\A[a-z][a-z0-9-]*\z/`).
- Nested fragments with the same name (`fragment("a") { fragment("a") { } }`) now raise, even when no fragments are selected. Rename the inner one. Sibling fragments can still share a name.
- Fragment names are now compared as strings, so `fragment(:stats)` matches `fragments: ["stats"]`. Remove any workarounds for that.
- `Phlex::CSV`: a `yielder` method now raises. Rename it to `around_row` and change `yield` to `super`. A CSV that defines `view_template` for its rows must rename it to `row_template`. Rows with a different number of columns from the first row raise `Phlex::RuntimeError` (since 2.4.3).
- `Phlex::FIFOCacheStore` now stores values with Marshal instead of JSON. Values must be Marshal-able, and cache hits on plain data (strings, symbols, numbers, booleans, nil, arrays, hashes) return deeply frozen objects, so don't mutate a value read from the cache. Symbols now round-trip as symbols. `require "json"` is no longer needed for it.
- The `Phlex::DoubleRenderError` message changed. If a test matches the old message, update it. To render the same instance twice on purpose, pass `rerenderable: true` to `call` every time.
- `mix` now merges Symbol tokens with String tokens: `mix({class: "a"}, {class: :b})` gives `{class: ["a", :b]}` (rendering `class="a b"`), where 2.x kept only `:b`. Check places that relied on a Symbol replacing a String (or the reverse); use the `class!:` override key if you meant to replace.
- Attribute output changes: `false` inside class/token arrays and style arrays/hashes is now skipped instead of raising, and an empty style collection (`style: {}`, `style: [nil]`, `style: {color: nil}`) now omits the `style` attribute entirely. Update snapshot/HTML assertions if they expected `style=""`.
- Components define a public `parent` method in 3.0 (the component that rendered this one). If a component already defines its own `parent` method, it keeps working (yours takes precedence), but check nothing else expected `parent` to be undefined.

## 4. phlex-rails changes (skip if the project doesn't use phlex-rails)

- The `helpers` method was removed and now raises `NoMethodError`. Replace each `helpers.foo` with the matching adapter (`include Phlex::Rails::Helpers::Foo` then call `foo`), a `register_value_helper`/`register_output_helper` call, or `view_context.foo` as a last resort. The adapter for `foo_bar` is usually `Phlex::Rails::Helpers::FooBar`; see https://www.phlex.fun/rails/helpers.
- A class that includes `Phlex::Rails::Layout` can now ONLY be used as a Rails layout (`layout -> { Views::Layouts::Application }`). Rendering it any other way raises. Search for `include Phlex::Rails::Layout`. If that class or any subclass is ever rendered with `render`, `call`, a Kit call, from ERB or from a controller action (for example a `Views::Base` that includes it to get `<head>` helpers, or a composition layout that wraps page content), replace it with `include Phlex::Rails::Layout::Helpers`.
- `turbo_refreshes_with` outputs its meta tags in place only inside a class that includes `Phlex::Rails::Layout`. Elsewhere, including composition layouts with `Layout::Helpers`, it delegates to Turbo's `provide :head`, so either make sure the layout does `yield(:head)` or use `turbo_refresh_method_tag` and `turbo_refresh_scroll_tag` directly.
- Rendering an `ActiveRecord::Relation` (`render @articles`) now goes through Rails' collection rendering, so partials get counter locals like `article_counter`, and an empty relation renders nothing. Arrays are still iterated by Phlex. Check pages that render relations of partials still look right.
- Components are now compiled at boot, on autoload and after reload. Nothing needs to change, but if you see "Phlex::Compiler couldn't compile …" warnings, they are harmless (that component renders uncompiled). Run `bin/rails phlex:compiler:explain` to see what the compiler leaves to the runtime. Do not add `compile false` unless a test fails only when compiled.
- New helper adapters exist for `polymorphic_path`, `polymorphic_url`, `dom_target`, `relative_time_in_words`, `rich_textarea_tag`, `datalist_tag`, `javascript_module_preload_tag`, `csrf_meta_tag`, `fieldset_tag` and several Turbo helpers. If the project registered any of these itself with `register_value_helper` or `register_output_helper`, you can switch to the built-in adapter, but it's optional.

## 5. The compiler

Phlex 3 compiles components on first render. It should be invisible: compiled and uncompiled output is identical. If a test fails ONLY because of the compiler (it passes with the compiler off: in a Rails app set `config.phlex.compile = false` in config/environments/test.rb, because phlex-rails re-enables and precompiles at boot; otherwise call `Phlex::Compiler.disable!` before any component renders), then:
- If the failure involves changing a module after it's been included in a component (e.g. stubbing a helper method on a module in a test), call `Phlex::Compiler.recompile(ComponentClass)` after the change, or stub on the component class instead.
- Tests that check `Method#source_location`, coverage of specific lines in component files, or debugger breakpoints see generated code. Add `compile false` to that component only if it matters.
- Otherwise, add `compile false` to the smallest class that fixes it and tell me which one, because it may be a Phlex bug worth reporting.

## 6. Verify

- Run the full test suite and fix any new failures.
- Search once more for `.new {`, `.new(...) {`, `.new do` and `.new(...) do` on component classes to make sure none were missed.
- If it's a Rails app, run `bin/rails phlex:compiler:explain` and boot the app (or run system tests) to check pages render.
- Finish with a short summary: what you changed, anything you weren't sure about, and any place you added `compile false` or couldn't fix.
```

The rest of this page explains each change in more detail.

## Requirements <Badge type="danger" text="breaking" />

- **Ruby 3.3** or later (was 3.2).
- **phlex-rails 3.0** requires **Rails 8.0** or later, below 9 (was 7.1), and `phlex` 3.0.
- `phlex` now depends on `refract` 2.0, `erb` 5.0.2 or later and `rake`.

```ruby
gem "phlex", "~> 3.0"
gem "phlex-rails", "~> 3.0" # if you use Rails
```

## Content blocks go to `render`, not `new` <Badge type="danger" text="breaking" />

In Phlex 2, `Phlex::SGML.new` was overridden to keep a block given to `new` and render it as the component’s content. Phlex 3 uses Ruby’s own `new`, so a block given to `new` is passed to `initialize`, which ignores it.

**Nothing raises.** The content just disappears, or a `view_template` that calls `yield` raises `LocalJumpError`. This is the change most likely to affect you, so search for it carefully.

```ruby
# Phlex 2 only: the block is silently dropped in Phlex 3
render Card.new(title: "Hello") { "World" }
Card.new { "World" }.call
```

Pass the block to `render` or `call` instead. This works in both Phlex 2 and 3, so you can make the change before upgrading.

```ruby
render(Card.new(title: "Hello")) { "World" }
Card.new.call { "World" }
```

Watch for `do…end` too. It binds to `new` whenever `new` isn’t the unparenthesized argument of a method call, as in `render(Card.new do … end)` or `card = Card.new do … end`.

Some forms already pass the block to `render` and don’t need to change:

```ruby
render Card.new(title: "Hello") do # do…end binds to render
  "World"
end

Card(title: "Hello") { "World" } # Kit calls
Card.call { "World" }            # Class.call passes its block on
```

If you need a component to carry its content block around until it’s rendered somewhere else, use the new [`with_content`](/components/rendering#carrying-a-content-block):

```ruby
card = Card.with_content(title: "Hello") { "World" }
render card
```

## The compiler is on by default

Components compile on their first render. This is designed to be invisible, and for nearly every app it is. If you hit one of the [differences](/miscellaneous/compiler#differences-you-might-notice), you can turn it off for one class with `compile false`, or everywhere with `Phlex::Compiler.disable!` (or `config.phlex.compile = false` in Rails).

Read more about [the compiler](/miscellaneous/compiler).

## Other `phlex` changes

### Rendering a class that isn’t a component <Badge type="danger" text="breaking" />

`render String` used to render nothing. It now raises `Phlex::ArgumentError: You can't render a String.`

### `plain` doesn’t take a block <Badge type="danger" text="breaking" />

`plain("x") { … }` now raises `Phlex::ArgumentError: plain does not accept a block.` Before, the block was ignored.

### Custom tag names <Badge type="danger" text="breaking" />

Names passed to [`tag`](/sgml/helpers#tag) must start with a lowercase letter. `tag(:"1-x")` raises `Phlex::ArgumentError: Invalid HTML tag: 1-x`. `tag` now also finds elements you’ve registered with `register_element`.

### Nested fragments with the same name <Badge type="danger" text="breaking" />

A fragment nested inside another fragment with the same name now raises, even if you aren’t selecting fragments. Sibling fragments can still share a name.

Fragment names are now compared as Strings, so `fragment(:stats)` is found by `fragments: ["stats"]`.

### `Phlex::CSV` <Badge type="danger" text="breaking" />

- The `yielder` and `view_template` APIs deprecated in 2.x are [removed](/csv/#removed-apis). Rename `yielder` to `around_row` and change `yield` to `super`. Rename a row `view_template` to `row_template`.
- A row with a different number of columns from the first row raises `Phlex::RuntimeError: Column count mismatch: expected 2, got 1.` (This landed in 2.4.3, so it’s only new if you’re upgrading from 2.4.2 or earlier.)

### `Phlex::FIFOCacheStore` <Badge type="danger" text="breaking" />

The [in-memory cache store](/components/caching) now copies values with Marshal instead of JSON. Values must be Marshal-able. A cache hit on plain data (Strings, Symbols, numbers, booleans, `nil`, Arrays and Hashes) returns a shared, deeply frozen copy, so don’t mutate it. Symbols now come back as Symbols, `fetch` accepts and ignores options such as `expires_in:`, and you no longer need to `require "json"`.

### Attributes

- `false` is now skipped in token lists, style lists and style hashes, so `class: ["btn", active && "active"]` works.
- An empty style collection, such as `style: {}` or `style: {color: nil}`, now leaves out the `style` attribute instead of rendering `style=""`.
- [`mix`](/sgml/helpers#mix) now merges Symbol and String tokens. `mix({class: "a"}, {class: :b})` gives `{class: ["a", :b]}`, so it renders `class="a b"` where 2.x rendered `class="b"`.
- `Date`, `Time` and objects that respond to `to_h` work inside nested attribute hashes, such as `data: {at: Date.today}`.

See [Attributes](/sgml/attributes).

### Rendering a component more than once

Components still render once by default, but the `Phlex::DoubleRenderError` message has changed. You can now [render an instance again](/components/rendering#rendering-a-component-again) by passing `rerenderable: true` to `call` each time.

### New in 3.0

- [`parent`](/components/rendering#the-parent-component) returns the component that rendered this one. If your components define a `parent` method of their own, it still takes precedence.
- [`with_content`](/components/rendering#carrying-a-content-block) stores a content block on a component.
- Components can [render on other Ractors](/components/rendering#rendering-on-other-ractors).
- A [C extension](/design/attribute-caching#the-c-extension) serializes attributes on CRuby 4.0 and later. It’s built when the gem is installed. Set `PHLEX_NATIVE=false` when installing to skip it.
- Phlex’s Ruby LSP add-on works with ruby-lsp 0.27 and adds go-to-definition and hover for Kit calls.

## `phlex-rails` changes <Badge type="danger" text="Rails" />

### `helpers` is removed <Badge type="danger" text="breaking" />

`helpers` was deprecated in 2.x and now raises `NoMethodError`. Use a [helper adapter](/rails/helpers), register the helper with `register_value_helper` or `register_output_helper`, or call it on `view_context`.

```ruby
# Before
helpers.time_ago_in_words(created_at)

# After
include Phlex::Rails::Helpers::TimeAgoInWords
time_ago_in_words(created_at)
```

### `Phlex::Rails::Layout` is only for Rails layouts <Badge type="danger" text="breaking" />

A class that includes `Phlex::Rails::Layout` can only be rendered by Rails as a layout, as in `layout -> { Views::Layouts::Application }`. Rendering it as a component raises a `Phlex::ArgumentError`.

If you render your layout by composition, wrapping each view’s content in a layout component, include `Phlex::Rails::Layout::Helpers` instead. It has the same helpers without the Rails layout behaviour. See [Layouts](/rails/layouts).

### `turbo_refreshes_with`

Inside a class that includes `Phlex::Rails::Layout`, `turbo_refreshes_with` outputs its meta tags where you call it. Anywhere else it now uses Turbo’s own helper, which puts the tags in `content_for(:head)`. A composition layout should use `turbo_refresh_method_tag` and `turbo_refresh_scroll_tag` instead.

### Rendering a Relation

`render @articles` with an `ActiveRecord::Relation` now uses Rails’ collection rendering, so partials get counter locals such as `article_counter`, and an empty relation renders nothing. An Array is still iterated by Phlex.

### Compiling at boot

phlex-rails compiles your components at boot, as they’re autoloaded, and again after a reload. Two new rake tasks show what the compiler does: `bin/rails phlex:compiler:explain` and `bin/rails "phlex:compiler:source[Components::Card]"`. See [the compiler](/miscellaneous/compiler#rails).

### New helper adapters

New adapters include `PolymorphicPath`, `PolymorphicURL`, `DOMTarget`, `RelativeTimeInWords`, `RichTextAreaTag`, `DatalistTag`, `JavaScriptModulePreloadTag` and several Turbo helpers. `FieldSetTag` gains `fieldset_tag` and `CSRFMetaTags` gains `csrf_meta_tag`. See [Helpers](/rails/helpers).

### Rendering fragments

`component.fragments("name")` returns something you can pass to `render` or `turbo_stream`, which renders only those fragments. See [Fragments](/components/fragments).

### Ruby LSP

The phlex-rails Ruby LSP add-on shows where each component is rendered, offers helper adapters as completions, jumps from `fragments(…)` and `partial(…)` to their definitions, and shows compiler messages and a “Show compiled source” lens. See [Installation & generators](/rails/generators).
