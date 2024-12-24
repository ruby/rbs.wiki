RBS 3.8 is a maintenance release for Ruby 3.4. It ships with type definition updates for Ruby 3.4.

* Deprecate `Kernel#Namespace` and `Kernel#TypeName` ([#2123](https://github.com/ruby/rbs/pull/2123))

You can install it with `$ gem install rbs` or using Bundler.

```rb
gem 'rbs', '~> 3.8.0'
```

Read the [CHANGELOG](https://github.com/ruby/rbs/blob/master/CHANGELOG.md) for the details.

## Deprecate `Kernel#Namespace` and `Kernel#TypeName`

Deprecated utility method `Kernel#Namespace` to avoid potential method name conflict with the new *namespace* feature, that might be provided in the future version of Ruby.

This PR also deprecated `Kernel#TypeName`.

You can use `RBS::Namespace.parse` and `RBS::TypeName.parse` to convert a String into `RBS::Namespace` and `RBS::TypeName` respectively.