## DRAFT

----

**RBS 2.7.0.pre.1 is the latest version of RBS 2.7.**

Some of the highlights in RBS 2.7 are:

* Self type bindings in procs and blocks ([#1077](https://github.com/ruby/rbs/issues/1077))
* RDoc plugin ([#1048](https://github.com/ruby/rbs/pull/1048))

You can install it with `$ gem install --pre rbs` or using bundler.

```
gem 'rbs', '~> 2.7.0.pre.1'
```

See the [CHANGELOG](https://github.com/ruby/rbs/blob/master/CHANGELOG.md) for the details.

You can upgrade RBS 2.6 in Ruby programs safely without any modification, if you don't use the self type binding.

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

### Signature updates