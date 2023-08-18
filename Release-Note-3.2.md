**RBS 3.2 is a pre-released version.**

RBS 3.2 is a relatively minor upgrade. It includes many signature updates and some tool improvements. 

You can install it with `$ gem install rbs --pre` or using Bundler.

```ruby
gem 'rbs', '~> 3.2.0.pre'
```

Read the [CHANGELOG](https://github.com/ruby/rbs/blob/master/CHANGELOG.md) for the details.

### Upgrading note

* Type definitions are changed and it may result in unexpected type check failures. ([IO](https://github.com/ruby/rbs/pull/1399), [$DEBUG](https://github.com/ruby/rbs/pull/1427))
* Type name resolution in RBS is changed in [#1373](https://github.com/ruby/rbs/pull/1373). It's more compatible with Ruby's constant resolution, but may cause unexpected type check failures. 
* Ruby 2.7 is no longer supported. Ruby `>= 3.0` is required.