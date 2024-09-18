Some of the highlights in RBS 3.6 are:

* Generics improvements ([#1994](https://github.com/ruby/rbs/pull/1994))

You can install it with `$ gem install rbs --pre` or using Bundler.

```rb
gem 'rbs', '~> 3.6.0.pre'
```

Read the [CHANGELOG](https://github.com/ruby/rbs/blob/master/CHANGELOG.md) for the details.

## Generics improvements

### Upper bound can be any type

The upper bounds can be any type, not limited to class/module types, interface types, and singleton types.

```rbs
interface _Foo[T < String?]
  def foo: () -> T
end

type foo = _Foo[String]     # OK
type bar = _Foo[Integer?]   # Error
```

### Default types

The generic type parameters can have default types.

```rbs
interface _Each[Element, Return = void]
  def each: { (Element) -> void } -> Return
end

type foo = _Each[Integer]    # Equivalent to _Each[Integer, void]
```

The default types allows adding generic parameters without breaking compatibilities.