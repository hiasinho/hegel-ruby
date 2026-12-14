# Hegel for Ruby — moved

This repository is retired. Its experimental Ruby frontend for
[`libhegel`](https://hegel.dev/reference/libhegel) has been removed and is no
longer maintained.

Use **[meganemura/hegel-ruby](https://github.com/meganemura/hegel-ruby)** instead.

- Source: <https://github.com/meganemura/hegel-ruby>
- Gem: [`hegeltest`](https://rubygems.org/gems/hegeltest)
- Docs: [README](https://github.com/meganemura/hegel-ruby#readme)

It is a complete, actively maintained property-based testing library for Ruby
built on the native Hegel engine, with RSpec and Minitest support, stateful
testing, a published gem with prebuilt `libhegel` for Linux, macOS, and
Windows, and RBS signatures.

## Migrating

1. Replace this repository's gem (unpublished, from-source only) with the
   published one:

   ```ruby
   # Gemfile
   gem "hegeltest", group: :test
   ```

2. `require "hegel"` instead of `require "hegel/minitest"`.
3. Replace the old `hegel(...) { |test_case| ... }` block with
   `Hegel.test { |tc| ... }`, and `test_case.draw` with `tc.draw`.
4. Include the generators: `Hegel::Syntax::Methods` (or call them as
   `Hegel::Generators.integers(...)`).
5. Drop `.ruby-version` pinning, the `script/fetch-libhegel` step, and any
   local `libhegel` vendoring — the gem ships the matching engine per platform.

## License

The MIT [`LICENSE`](LICENSE) in this repository covers only the historical
contents of this repository, which are preserved in its git history.
`hegeltest` has its own license.
