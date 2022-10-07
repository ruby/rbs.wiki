**RBS 2.7.0 is the latest version of RBS 2.7.**

Some of the highlights in RBS 2.7 are:

* Self type bindings in procs and blocks ([#1077](https://github.com/ruby/rbs/issues/1077))
* RDoc plugin ([#1048](https://github.com/ruby/rbs/pull/1048))

You can install it with `$ gem install rbs` or using bundler.

```
gem 'rbs', '~> 2.7.0'
```

See the [CHANGELOG](https://github.com/ruby/rbs/blob/master/CHANGELOG.md) for the details.

You can upgrade RBS 2.6 in Ruby programs safely without any modification.

### Self type bindings in procs and blocks

See [#1077](https://github.com/ruby/rbs/issues/1077) for the detail.

Some Ruby methods like `#instance_eval` evaluates the block with `self` other than outside of the block.

```ruby
123.instance_eval do
  # self is `123`, not the toplevel object
end
```

The feature is frequently used in DSL definitions, or `.scope` method in `ActiveRecord::Base` is one of the most frequently seen examples of the feature.

RBS 2.7 introduces a new syntax to declare a block is evaluated under different `self`:

```rbs
class Foo
  def foo: () { () [self: String] -> void } -> void
end
```

The `[self: String]` is the self type binding of a block of method `#foo`. The implementation would look like the following:

```ruby
class Foo
  # foo receives a block, and it evaluate with self that is a String
  def foo(&block) = "hello".instance_eval(&block)
end
```

### RDoc plugin

RBS 2.7 provides a RDoc plugin that reads RBS files and generates RDoc.

```
$ bundle exec rdoc sig
```

This is preliminary implementation of the RDoc support. It lacks many important features -- supporting generic classes, generating interface & type alias docs, ...

**Acknowledgement:** This is a work by [a contributor](https://github.com/raosush) supported by Google Summer of Code 2022.

### Signature updates

* fiber ([#1071](https://github.com/ruby/rbs/pull/1071))
* rubygems ([#1107](https://github.com/ruby/rbs/pull/1107))
* `OptionParser` ([#1114](https://github.com/ruby/rbs/pull/1114))
* `Set` ([#1110](https://github.com/ruby/rbs/pull/1110))
* `RDoc::Markup` ([#1109](https://github.com/ruby/rbs/pull/1109))
* `BigDecimal` ([#1053](https://github.com/ruby/rbs/pull/1053))
* `ERB::Util`, `ERB::DefMethod` ([#1074](https://github.com/ruby/rbs/pull/1074))
* `Float::Infinity` ([#1095](https://github.com/ruby/rbs/pull/1095))
* `Logger` ([#1046](https://github.com/ruby/rbs/pull/1046))
* `IO.pipe`, `IO.foreach` ([#1057](https://github.com/ruby/rbs/pull/1057))
* `Module#refine` ([#1064](https://github.com/ruby/rbs/pull/1064))
* `Regexp.new` ([#1059](https://github.com/ruby/rbs/pull/1059))
* `StringIO#write` ([#1065](https://github.com/ruby/rbs/pull/1065))
* `Symbol#start_with?` ([#1118](https://github.com/ruby/rbs/pull/1118))
* `URL::*.build` ([#1118](https://github.com/ruby/rbs/pull/1118))
* `Warning.#warn`, `Kernel.#warn` ([#1056](https://github.com/ruby/rbs/pull/1056))
