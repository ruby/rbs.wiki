Some of the highlights in RBS 3.5 are:

* Optional record keys ([#1717](https://github.com/ruby/rbs/pull/1717))
* *Untyped* function parameters ([#1806](https://github.com/ruby/rbs/pull/1806))
* Add lexer API ([#1829](https://github.com/ruby/rbs/pull/1829), [#1831](https://github.com/ruby/rbs/pull/1831))

You can install it with `$ gem install rbs` or using Bundler.

```rb
gem 'rbs', '~> 3.5.0.pre'
```

Read the [CHANGELOG](https://github.com/ruby/rbs/blob/master/CHANGELOG.md) for the details.

> [!WARNING]
> * RBS 3.5 has many stdlib signature updates. Updating to 3.5 may cause having different type checking results.
> * Using new syntax may cause issues with tools that doesn't support RBS 3.5

## Optional record keys

## *Untyped* function parameters

## Lexer API

`Parser.lex` method returns the list of tokens from the input, without constructing syntax tree.

```rb
tokens = RBS::Parser.lex(source)
```

The tokens contains all tokens from the source code, including comments and trivia tokens.

You can use the API to implement linters or something that works on comments.