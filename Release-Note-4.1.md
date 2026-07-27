Some of the highlights in RBS 4.1 are:

* JRuby support ([#2998](https://github.com/ruby/rbs/pull/2998), [#2999](https://github.com/ruby/rbs/pull/2999), [#3000](https://github.com/ruby/rbs/pull/3000), [#3008](https://github.com/ruby/rbs/pull/3008))
* Inline RBS updates -- singleton methods, `module-self`, and instance variables in modules ([#2935](https://github.com/ruby/rbs/pull/2935), [#2921](https://github.com/ruby/rbs/pull/2921), [#2919](https://github.com/ruby/rbs/pull/2919))
* `RBS::Rewriter` API ([#2927](https://github.com/ruby/rbs/pull/2927))
* Faster type name resolution and parsing ([#2957](https://github.com/ruby/rbs/pull/2957), [#2946](https://github.com/ruby/rbs/pull/2946), [#2950](https://github.com/ruby/rbs/pull/2950))

You can install it with `$ gem install rbs` or using Bundler.

```rb
gem 'rbs', '~> 4.1.0'
```

Read the [CHANGELOG](https://github.com/ruby/rbs/blob/master/CHANGELOG.md) for the details.

## JRuby support

**PRs**: [#2998](https://github.com/ruby/rbs/pull/2998), [#2999](https://github.com/ruby/rbs/pull/2999), [#3000](https://github.com/ruby/rbs/pull/3000), [#3008](https://github.com/ruby/rbs/pull/3008), [#3019](https://github.com/ruby/rbs/pull/3019)

RBS now runs on JRuby.

The RBS parser is written in plain C with no dependency on the Ruby C API, which JRuby cannot load. RBS 4.1 compiles that same parser to a WebAssembly module and runs it on JRuby through a Wasm runtime, so JRuby gets the parser without a C extension.

```console
$ jruby -S gem install rbs
$ jruby -S rbs --version
```

On JRuby, `gem install rbs` resolves to the `rbs-X.Y.Z-java` gem automatically. The `-java` gem contains no native code -- just `rbs_parser.wasm`. The Chicory/ASM jars it needs are not shipped inside the gem; they are declared as `jar-dependencies` requirements and fetched from Maven when the gem is installed.

Passing the parsed result back to Ruby is the other half of the work. The parser serializes the AST into a compact binary format, which Ruby then decodes into the usual `RBS::AST` objects. See [docs/wasm_serialization.md](https://github.com/ruby/rbs/blob/master/docs/wasm_serialization.md) for the format.

The whole RBS test suite runs on JRuby in CI.

## Inline RBS updates

RBS 4.0 shipped inline RBS declarations as an experimental feature. RBS 4.1 continues to fill in the gaps.

> [!WARNING]
> RBS inline is still *experimental* and may change in future releases.

### Singleton method definitions

**PR**: [#2935](https://github.com/ruby/rbs/pull/2935)

`def self.` methods are now detected by the inline parser.

```ruby
class Calculator
  # @rbs () -> Integer
  def self.zero = 0
end
```

### `module-self` constraint

**PR**: [#2921](https://github.com/ruby/rbs/pull/2921)

The `module-self` annotation declares which classes or modules a module can be mixed into.

```ruby
# @rbs module-self: _Each[String]
module Enumerable2
end
```

This is equivalent to `module Enumerable2 : _Each[String]` in RBS. Multiple constraints can be declared with separate annotations, and a description can follow `--`.

```ruby
# @rbs module-self: Minitest::Test -- depending on assertion methods
module TestHelper
end
```

### Instance variables in module declarations

**PR**: [#2919](https://github.com/ruby/rbs/pull/2919)

Instance variable annotations now work inside `module` declarations, not just `class` declarations.

```ruby
module Configurable
  # @rbs @config: Hash[Symbol, untyped]

  def config = @config
end
```

See [docs/inline.md](https://github.com/ruby/rbs/blob/master/docs/inline.md) for the full syntax details.

## `RBS::Rewriter` API

**PR**: [#2927](https://github.com/ruby/rbs/pull/2927)

`RBS::Rewriter` is a new API for editing RBS source text while preserving the rest of the file as-is. It applies a set of replacements against a `RBS::Buffer` using `RBS::Location`, and rejects overlapping edits instead of silently corrupting the output.

```ruby
rewriter = RBS::Rewriter.new(buffer)
rewriter.add_comment(decl.location, content: "The class documentation")
```

`rbs annotate` is reimplemented on top of it.

## Performance improvements

**PRs**: [#2957](https://github.com/ruby/rbs/pull/2957), [#2946](https://github.com/ruby/rbs/pull/2946), [#2950](https://github.com/ruby/rbs/pull/2950), [#3022](https://github.com/ruby/rbs/pull/3022)

* `RBS::TypeName` and `RBS::Namespace` objects are interned in a shared trie, so equal type names share one object instead of being allocated repeatedly.
* Node creation no longer allocates a `Hash` per node.
* `RBS::InlineParser` is significantly faster on large Ruby sources containing non-ASCII characters.
* `RBS::Location` is write-barrier protected, so it can be promoted out of minor GC.

## Deprecations

### `RBS::Prototype::Runtime` is deprecated

**PR**: [#2956](https://github.com/ruby/rbs/pull/2956)

`RBS::Prototype::Runtime` -- the implementation behind `rbs prototype runtime` -- now prints a deprecation warning. See [#2841](https://github.com/ruby/rbs/issues/2841) for the background and the migration discussion.

### RDoc plugin parser is deprecated

**PR**: [#3016](https://github.com/ruby/rbs/pull/3016)

The RDoc plugin parser for RBS files is deprecated.

### Top-level `float` type alias is deprecated

**PR**: [#2695](https://github.com/ruby/rbs/pull/2695)

The `float` type alias is annotated with `%a{deprecated}`. Use `_ToF` directly.

```rbs
# Before
def scale: (float) -> Float

# After
def scale: (_ToF) -> Float
```

The alias still works; it only reports a diagnostic with type checkers that support the `%a{deprecated}` annotation.