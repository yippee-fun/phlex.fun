---
title: The compiler
---

# The compiler <Badge type="tip" text="3.0+" />

Phlex 3 compiles your components. The first time a component class renders, Phlex reads the methods it defines, works out which calls are elements, text and attributes, and redefines those methods so they append straight to the output buffer instead of calling element methods one by one. Static markup is escaped and joined once, when compiling, rather than on every render.

You don’t need to do anything to use it. It’s on by default, and it’s designed to be invisible: a compiled component renders exactly what it would have rendered uncompiled. Code the compiler can’t compile faithfully is left to the runtime, never compiled approximately.

```ruby
class Card < Phlex::HTML
  def initialize(title:)
    @title = title
  end

  def view_template(&)
    article(class: "card") do
      h2 { @title }
      div(class: "body", &)
    end
  end
end

Card.new(title: "Hello").call { "World" }
```

```html
<article class="card"><h2>Hello</h2><div class="body">World</div></article>
```

The output is the same whether the component is compiled or not. Only the speed changes.

## When components compile

Each class compiles on its first render, on the main Ractor. Rendering on another Ractor never compiles, so call `Phlex::Compiler.precompile` first if you render there. (See [Rendering on other Ractors](/components/rendering#rendering-on-other-ractors).)

If a class can’t be compiled, Phlex warns once and keeps rendering it uncompiled:

```text
Phlex::Compiler couldn't compile Card, so it renders uncompiled: Phlex::Compiler::Error: card.rb:3: …
```

In Rails, phlex-rails compiles components for you: at boot (after eager loading in production, before any forking), as Zeitwerk loads them in development, and again after a code reload. See [Rails](#rails).

## Turning it off

### For one component

Say `compile false` in a class to render it, and its subclasses, uncompiled. A subclass can turn it back on with `compile true`.

```ruby
class Components::Legacy < Components::Base
  compile false
end

Components::Legacy.compile? # => false
```

`compile` takes only `true` or `false`. Anything else raises `Phlex::ArgumentError`.

### Everywhere

```ruby
Phlex::Compiler.disable!
```

`Phlex::Compiler.enable!` turns it back on. It takes an optional `on_failure:` callable to replace the default warning:

```ruby
Phlex::Compiler.enable!(on_failure: ->(component, error) {
  Rails.logger.warn("#{component} renders uncompiled: #{error.message}")
})
```

In Rails, use `config.phlex.compile = false` and `config.phlex.on_compile_failure` instead. See [Rails](#rails).

## Seeing what it did

### `explain`

`Phlex::Compiler.explain` lists everything in a component that the compiler leaves to the runtime, and why. Each entry has a `path`, `line` and `message`, and prints as `path:line: message`.

```ruby
class Card < Phlex::HTML
  def view_template
    div(**extra) { "Hi" }
  end

  def extra = { class: "card" }
end

puts Phlex::Compiler.explain(Card)
```

```text
card.rb:3: div's attributes are serialised together because a key is splatted or isn't a literal
```

Nothing here is an error. Uncompiled parts render correctly, just without the extra speed. An empty list means the component compiles in full.

### `source`

`Phlex::Compiler.source` returns the Ruby a component compiles to, as a String, with a comment naming each file it came from. It doesn’t evaluate anything, so it’s safe to call on any component. It returns an empty String if there’s nothing to compile.

```ruby
puts Phlex::Compiler.source(Card)
```

The generated code is long and full of guards. It’s meant for debugging and curiosity, not for reading every day.

## Other methods

| Method | What it does |
| --- | --- |
| `Phlex::Compiler.precompile(klass)` | Compiles a class the way its first render would, respecting `compile false`. Use it before forking or starting Ractors. |
| `Phlex::Compiler.compile(klass)` | Compiles a class whatever its `compile` setting says, and raises `Phlex::Compiler::Error` if it can’t. |
| `Phlex::Compiler.compiled?(klass)` | Whether the class has been compiled. |
| `Phlex::Compiler.recompile(klass)` | Compiles a class again, for example after changing a module it includes. |
| `Phlex::Compiler.decompile(klass)` | Puts back the original, uncompiled methods. |
| `Phlex::Compiler.forget(*klasses)` | Drops what the compiler recorded about classes a code reloader has unloaded. |

## What it won’t compile

The compiler refuses code it can’t compile exactly, and the class renders uncompiled. That includes:

- methods marked `ruby2_keywords`;
- a `using` that only applies to part of a file;
- two `def`s of the same method on one line;
- local variables or methods named like the compiler’s own (starting with `__phlex_`);
- a file that’s been edited since it was loaded (it compiles again once reloaded);
- refinements or Ruby redefinitions of core methods the compiled code calls, such as `String#include?`;
- redefining an element or helper on a single instance, with `extend` or a singleton method.

Methods a component gets from a mixed-in module aren’t compiled. They work exactly as before, just without the speedup.

## Differences you might notice

The compiler aims to be invisible, but a few things can tell the difference:

- **Changing a module after it’s mixed in.** If you change an element or helper through a module already mixed into a compiled component (define, remove, or change its visibility), the compiled component doesn’t see it. Call `Phlex::Compiler.recompile` on that class. Redefining a method on the class itself, or including a new module, recompiles automatically.
- **Tools that look at source locations.** Compiled methods run from generated source, so `Method#source_location`, `caller_locations`, line coverage, line breakpoints and `TracePoint` see a generated path. Exception backtraces are mapped back to your file, but `backtrace_locations` (which Rails’ error page reads) isn’t. If you need a debugger breakpoint in a component, say `compile false` while you debug, or call `Phlex::Compiler.disable!`.
- **Attributes with literal keys skip the attribute cache.** Their values’ `to_s` or `to_h` runs on every render, rather than once per distinct set of attributes.
- **Constants are read once.** A constant whose value is rendered as text may be inlined with what it held when the component compiled.
- **`method_added` runs again** for each method when a class compiles, recompiles or decompiles.

## Rails <Badge type="danger" text="Rails" />

phlex-rails drives the compiler for you. Two settings control it, in `config/application.rb`, an environment file or an initializer:

```ruby
# Turn the compiler off everywhere (calls Phlex::Compiler.disable!)
config.phlex.compile = false

# Replace the default warning when a component can’t be compiled
config.phlex.on_compile_failure = ->(component, error) {
  Rails.logger.warn("#{component} renders uncompiled: #{error.message}")
}
```

There are two rake tasks:

```sh
bin/rails phlex:compiler:explain
```

Eager-loads the app and prints everything the compiler leaves to the runtime, as `path:line: message` lines for files in your app. If there’s nothing to report, it prints `Every component compiles in full.`

```sh
bin/rails "phlex:compiler:source[Components::Card]"
```

Prints the Ruby `Components::Card` compiles to. Quote the argument in zsh.

The Ruby LSP add-on in phlex-rails also shows `explain`’s messages as code lenses on the lines they refer to, and adds a “Show compiled source” lens to each component.
