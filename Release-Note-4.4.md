Some of the highlights in RBS 4.4 are:

* Signature updates for Ruby 4.1
* The type definitions of `json` and `tsort` move to gem_rbs_collection ([#3420](https://github.com/ruby/rbs/pull/3420), [#3418](https://github.com/ruby/rbs/pull/3418))
* `rbs validate` reports more unresolved type names ([#3439](https://github.com/ruby/rbs/pull/3439), [#3440](https://github.com/ruby/rbs/pull/3440), [#3441](https://github.com/ruby/rbs/pull/3441))

You can install it with `$ gem install rbs` or using Bundler.

```rb
gem 'rbs', '~> 4.4.0'
```

Read the [CHANGELOG](https://github.com/ruby/rbs/blob/master/CHANGELOG.md) for the details.

## Signature updates for Ruby 4.1

**PRs**: [#3404](https://github.com/ruby/rbs/pull/3404), [#3405](https://github.com/ruby/rbs/pull/3405), [#3406](https://github.com/ruby/rbs/pull/3406), [#3407](https://github.com/ruby/rbs/pull/3407), [#3410](https://github.com/ruby/rbs/pull/3410), [#3423](https://github.com/ruby/rbs/pull/3423), [#3424](https://github.com/ruby/rbs/pull/3424), [#3425](https://github.com/ruby/rbs/pull/3425), [#3426](https://github.com/ruby/rbs/pull/3426), [#3433](https://github.com/ruby/rbs/pull/3433)

RBS 4.4 updates the signatures of the core classes and the standard libraries for Ruby 4.1.

* New methods, like `String#bit_count` and the other bit operations of `String`, `Module#descendants`, `Range#clamp`, `Kernel#autoload_relative`, `Dir.scan`, `Enumerator::Lazy#tap_each`, and `Method#source_range` with `Ruby::SourceRange`
* New arguments, like `offset:` of `Array#index`, `parents:` of `Dir.mkdir` and `Dir.rmdir`, `recursive:` of `File.unlink`, and `timeout:` of `Ractor.receive`
* `Class.new` is declared as a singleton method, because Ruby 4.1 removed `Class#initialize`
* `Monitor` is defined in core as `Thread::Monitor`, so it can be used without the `monitor` library. On Ruby 4.0 and older, `require "monitor"` is still needed.
* `IO::Buffer` is split into `IO::Buffer::Storage` and `IO::Buffer::Slice`
* `ObjectSpace._id2ref` is removed, and `Module#ruby2_keywords`, `Proc#ruby2_keywords`, and `Hash.ruby2_keywords_hash` are deprecated

The signatures of the default gems that Ruby 4.1 ships are updated too.

| Library | Changes |
|---|---|
| openssl 4.1.0 | `OpenSSL::HPKE`, `OpenSSL::SSL::DTLSSocket`, `PKey#encapsulate`, `PKey#decapsulate`, `Digest#squeeze`, and more |
| net-http 0.10.0 | The QUERY method: `Net::HTTP#query`, `Net::HTTP#request_query`, and `Net::HTTP::Query` |
| io-console 0.9 | `IO::Console::Mode`, `IO#hide_cursor`, `IO#show_cursor`, and `IO#input_pending?`. `IO::ConsoleMode` is a deprecated alias. |
| ipaddr 1.3 | `IPAddr.netmask`, `IPAddr#multicast?`, `IPAddr#to_bits`, `IPAddr#to_hex`, and more |
| time 0.5 | `Time.rfc3339`, `Time#rfc3339`, and `zone:` of `Time.parse` |
| zlib 3.3 | `Zlib.dump` and `Zlib.load` |
| strscan 3.2 | `StringScanner#integer_at` |
| psych 5.5 | `Psych::DisallowedInstanceVariables` |
| socket | `Socket.gethostbyname`, `Socket.gethostbyaddr`, and `TCPSocket.gethostbyname` are removed |
| delegate 0.7.0 | `Delegator.delegating_block` is removed |

## `json` and `tsort` move to gem_rbs_collection

**PRs**: [#3420](https://github.com/ruby/rbs/pull/3420), [#3418](https://github.com/ruby/rbs/pull/3418), [#3412](https://github.com/ruby/rbs/pull/3412)

The type definitions of `json` and `tsort` are now maintained in [gem_rbs_collection](https://github.com/ruby/gem_rbs_collection).

* `json` has the type definitions of both json 2.x and json 3.x there. Ruby 4.1 ships json 3, which removes some APIs of json 2.x.
* `tsort` is a bundled gem since Ruby 4.1.

`rbs collection install` installs them from gem_rbs_collection, in the version that matches the one in `Gemfile.lock`. This also applies when they are listed in the `dependencies` of the `manifest.yaml` of another gem.

With json 3.3.0 in `Gemfile.lock`, the type definitions of json 3.x are installed:

```console
$ rbs collection install
Installing json:3.0 (json@1f276d7ca6c)
It's done! 1 gems' RBSs now installed.
```

The copies in the stdlib of RBS are kept for compatibility, but they are deprecated. `stdlib/json` stays at json 2.x.

## `rbs validate` reports more unresolved type names

**PRs**: [#3439](https://github.com/ruby/rbs/pull/3439), [#3440](https://github.com/ruby/rbs/pull/3440), [#3441](https://github.com/ruby/rbs/pull/3441)

`rbs validate` reports type names that cannot be resolved in more places:

* A relative type name that does not resolve in its context, even if a type with the same name exists at the top level
* The super class of a class and the self types of a module
* The upper and lower bounds of method type parameters

```rbs
class C
  def a: [T < Nope] (T) -> void
end
```

```
a.rbs:2:14...2:18: Could not find Nope (RBS::NoTypeFoundError)
```

## Upgrade guide

`rbs validate` may report new errors on RBS files that passed with RBS 4.3. The reported type names were already unresolved, and RBS ignored them. Write a name that resolves in its context, such as `::Foo::Bar` for a top-level class.
