# QuickAlias

> [!WARNING]
> **QuickAlias is no longer maintained.** The repository is archived and will not receive fixes or new releases.
> Version 0.1.0 remains available on [Hex](https://hex.pm/packages/quick_alias) and keeps working as published.
> If you need changes, fork the repository.

QuickAlias allows aliasing entire namespaces of modules in your `.iex.exs`
files.

## Usage

Before:

```elixir
alias MyProject.Foo
alias MyProject.Bar
alias MyProject.Baz
```

After:

```elixir
use QuickAlias, MyProject
```

## Installation
Add `quick_alias` to your list of dependencies in `mix.exs`:

```elixir
def deps do
  [{:quick_alias, "~> 0.1.0"}]
end
```

## Contributing

See the [CONTRIBUTING] document.
Thank you, [contributors]!

  [CONTRIBUTING]: https://github.com/beam-community/.github/blob/main/CONTRIBUTING.md
  [contributors]: https://github.com/beam-community/quick_alias/graphs/contributors

## License

QuickAlias is (c) 2016 Blake Williams, George Brocklehurst, and thoughtbot, inc.
It contains free software that may be redistributed under the terms specified in
the [LICENSE] file.

[LICENSE]: /LICENSE

## About

![thoughtbot](https://thoughtbot.com/logo.png)

QuickAlias is maintained and funded by thoughtbot, inc. The names and logos for
thoughtbot are trademarks of thoughtbot, inc.

We love open source software, Elixir, and Phoenix. See [our other Elixir
projects][elixir-phoenix], or [hire our Elixir Phoenix development team][hire]
to design, develop, and grow your product.

[elixir-phoenix]: https://thoughtbot.com/services/elixir-phoenix?utm_source=github
[hire]: https://thoughtbot.com?utm_source=github
