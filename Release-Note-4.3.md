Some of the highlights in RBS 4.3 are:

* Class singleton types as module self types ([#3267](https://github.com/ruby/rbs/pull/3267), [#3380](https://github.com/ruby/rbs/pull/3380), [#3381](https://github.com/ruby/rbs/pull/3381))
* `--inline` option to load inline RBS declarations with the `rbs` command ([#3204](https://github.com/ruby/rbs/pull/3204))
* Faster definition building with on-demand method resolution ([#3346](https://github.com/ruby/rbs/pull/3346))
* Type checking improvements in `rbs test` ([#3385](https://github.com/ruby/rbs/pull/3385), [#3194](https://github.com/ruby/rbs/pull/3194), [#3352](https://github.com/ruby/rbs/pull/3352), [#3377](https://github.com/ruby/rbs/pull/3377))

You can install it with `$ gem install rbs` or using Bundler.

```rb
gem 'rbs', '~> 4.3.0'
```

Read the [CHANGELOG](https://github.com/ruby/rbs/blob/master/CHANGELOG.md) for the details.

## Class singleton types as module self types

**PRs**: [#3267](https://github.com/ruby/rbs/pull/3267), [#3380](https://github.com/ruby/rbs/pull/3380), [#3381](https://github.com/ruby/rbs/pull/3381)

A module can declare `singleton(C)` as its self type. This is for modules that are `extend`ed to a class, like the `ClassMethods` modules of Rails concerns. The module can call the class methods of the class without copying them to an interface.

```rbs
class Model
  def self.find: (Integer) -> instance
end

module ClassMethods : singleton(Model)
  def find_or_raise: (Integer) -> Model   # Can call `find` of `singleton(Model)`
end

class User < Model
  extend ClassMethods
end
```

## Loading inline RBS declarations with `--inline`

**PR**: [#3204](https://github.com/ruby/rbs/pull/3204)

The `--inline` option of the `rbs` command loads inline RBS declarations from Ruby files, like `-I` loads RBS files. This allows `rbs validate` to check inline declarations.

```ruby
# lib/calc.rb
class Calculator
  # @rbs (Integer, Integer) -> Intger
  def add(a, b) = a + b
end
```

```console
$ rbs --inline lib validate
ERROR -- rbs: lib/calc.rb:3:31...3:37: Could not find Intger (RBS::NoTypeFoundError)

    # @rbs (Integer, Integer) -> Intger
                                 ^^^^^^
```

When a directory is given, all `.rb` files under the directory are loaded. When a file is given, the file is loaded regardless of its extension. The option works with the commands that load the RBS environment, like `validate`, `method`, `methods`, `ancestors`, and `paths`.

## Faster definition building

**PR**: [#3346](https://github.com/ruby/rbs/pull/3346)

`DefinitionBuilder` used to build the table of all of the methods of a definition when the definition was built. The table of a class was a copy of the table of its superclass, and the methods of a module were defined again for each class and module that mixes it in.

RBS 4.3 resolves a method when it is requested, and the definitions share the methods they inherit instead of copying them.

Building all of the definitions of an environment, with Ruby 4.0:

| Environment | Before | After |
|---|---|---|
| core, stdlib, and the Rails gems of gem_rbs_collection (3,879 classes and modules) | 2.7s, 670MB | 0.4s (+0.5s to resolve all of the methods), 295MB |
| The above and 300 models with the signatures `rbs_rails` generates | 6.4s, 1,493MB | 0.8s (+1.6s to resolve all of the methods), 715MB |

`Definition#methods` is not a `Hash` any more. See the [Upgrade guide](#definitionmethods-is-not-a-hash).

## `rbs test` improvements

### Calls are checked with the signature of the receiver's class

**PR**: [#3385](https://github.com/ruby/rbs/pull/3385)

`rbs test` installs the hook in the class that implements the method, and used to check every call with the signature of that class. It now checks a call with the signature of the receiver's class, or the nearest superclass that declares the method.

```rbs
class Shape
  def area: () -> Numeric
end

class Square < Shape
  def area: () -> Integer
end
```

```ruby
class Shape
  def area = 1.5
end

class Square < Shape
end

Square.new.area
```

```console
$ RBS_TEST_TARGET=Shape RBS_TEST_OPT="-I sig" RBS_TEST_RAISE=true ruby -r rbs/test/setup shape.rb
...: TypeError: [Square#area] ReturnTypeError: expected `::Integer` but returns `1.5` (RBS::Test::Tester::TypeError)
```

RBS 4.2 checked this call with `Shape#area` and didn't report the error. A call from `super` in an overriding method is still checked with the signature of the hooked class.

### `self`, `instance`, and `class` are resolved from the receiver

**PRs**: [#3194](https://github.com/ruby/rbs/pull/3194), [#3195](https://github.com/ruby/rbs/pull/3195)

`self`, `instance`, and `class` types are resolved from the receiver of the call, in `rbs test` and in `RBS::UnitTest::TypeAssertions`. `rbs test` didn't check `instance` before.

The error message shows the receiver's class when it is different from the class in the tag.

```
[Foo.make] ReturnTypeError: expected `instance` but returns `#<Foo>` (receiver: SubFoo)
```

### Other fixes

* `%a{implicitly-returns-nil}` is respected ([#3352](https://github.com/ruby/rbs/pull/3352))
* An `Enumerator` is checked by its class only, without iterating it ([#3377](https://github.com/ruby/rbs/pull/3377)). The check consumed the enumerator before the program did, and never finished with an endless one.
* Optional record fields are validated when the key is present ([#3137](https://github.com/ruby/rbs/pull/3137))
* The hooks work with `BasicObject` subclasses ([#3382](https://github.com/ruby/rbs/pull/3382)), methods copied with `define_method` ([#3354](https://github.com/ruby/rbs/pull/3354)), classes copied with `dup`/`clone` ([#3356](https://github.com/ruby/rbs/pull/3356)), and the `**`, `!~`, and `` ` `` operators ([#3353](https://github.com/ruby/rbs/pull/3353))
* `rbs test` exits with the exit status of the tested command ([#3132](https://github.com/ruby/rbs/pull/3132))

## Upgrade guide

RBS 4.3 has some incompatible changes in the library API and the type definitions of some bundled gems.

### `Definition#methods` is not a `Hash`

**PR**: [#3346](https://github.com/ruby/rbs/pull/3346)

* `Definition#methods` returns a `RBS::Definition::MethodTable`. It has `#[]`, `#fetch`, `#key?`, `#each`, `#each_key`, `#keys`, `#size`, and other reader methods. `#to_h`, `#select`, `#reject`, and `#transform_values` return hashes. The other methods of `Hash` are not available.
* `MethodTable#[]` returns `Method?`, where `Hash#[]` was declared to return `Method`. Use `#fetch` or a `nil` check to type check the code that reads `definition.methods[name]`.
* `TypeDef#type` and the readers of the annotations are methods instead of attributes. They are declared `%a{pure}`, so Steep narrows their types as before.
* The private methods of `DefinitionBuilder`, `#define_instance`, `#define_interface`, `#import_methods`, `#define_method`, and `#special_accessibility`, are removed.

### `base64`, `nkf`, and `bigdecimal` ship their own type definitions

**PR**: [#3239](https://github.com/ruby/rbs/pull/3239)

`base64` 0.3.0, `nkf` 0.3.0, and `bigdecimal` 4.1.0 ship their type definitions in their `sig/` directories, and the copies in the stdlib of RBS are deprecated. When the copies are used, `rbs collection` tells the version of the gem to depend on.

Add the gems to the dependencies of your Ruby program to use their type definitions: `base64` (>= 0.3.0), `nkf` (>= 0.3.0), or `bigdecimal` (>= 4.1.0). `kconv` and `bigdecimal-math` are shipped in the `nkf` and `bigdecimal` gems, so delete them from the RBS dependencies in `rbs_collection.yaml` or `manifest.yaml`.
