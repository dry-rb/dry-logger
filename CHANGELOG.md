# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/), and this project adheres to [Break Versioning](https://www.taoensso.com/break-versioning).

## [Unreleased]

### Added

### Changed

### Deprecated

### Removed

### Fixed

### Security

[Unreleased]: https://github.com/dry-rb/dry-logger/compare/v1.4.0...main

## [1.4.0] - 2026-12-12

### Changed

- In `#log` and the log level methods (`#info`, `#error`, etc.), when you give a block that returns a payload Hash, the first argument is now treated as the message, and the progname stays as the logger's ID. Before, the first argument also became the progname. (@timriley in #44)

  ```ruby
  logger = Dry.Logger(:my_app, formatter: :json)

  logger.error(RuntimeError.new("boom")) { {path: "/x"} }
  # Before: {"progname":"boom",...,"path":"/x","exception":"RuntimeError","message":"boom",...}
  # After:  {"progname":"my_app",...,"path":"/x","exception":"RuntimeError","message":"boom",...}

  logger.info("hello") { {path: "/x"} }
  # Before: {"progname":"hello",...,"message":"hello","path":"/x"}
  # After:  {"progname":"my_app",...,"message":"hello","path":"/x"}
  ```

  To set a progname with a payload block, use the `progname:` keyword argument. A block that returns a message (not a Hash) still makes the first argument the progname, as with Ruby's `Logger`.
- In the log level methods and `#log`, when you give both keyword arguments and a block that returns a payload Hash, the two payloads are now merged. Before, the block's payload replaced the keyword payload. If a key is in both, the block's value is used. (@timriley in #44)

  ```ruby
  logger.info("hello", verb: "GET") { {path: "/x"} }
  # Before: {...,"message":"hello","path":"/x"}
  # After:  {...,"message":"hello","verb":"GET","path":"/x"}
  ```

[1.4.0]: https://github.com/dry-rb/dry-logger/compare/v1.3.1...v1.4.0

## [1.3.1] - 2026-11-24

### Security

- Log only the payload's keys when logging crashes. Previously the crash handler wrote the whole unfiltered payload to `$stdout`, including values matching the log filters. (@parndt in GHSA-w372-6w8v-8874)

[1.3.1]: https://github.com/dry-rb/dry-logger/compare/v1.3.0...v1.3.1

## [1.3.0] - 2026-11-18

### Added

- Support `Regexp` log filters, matched against each key and its full dotted path, ignoring case. (@timriley in #43)

### Changed

- Match log filters on substrings, ignoring case. For example, `"password"` now also filters `password_confirmation`, and `"user.token"` filters `admin.user.token_hash`. (@timriley in #43)
- Match string and symbol filters literally. Use a `Regexp` filter (such as `/pass/`) instead of regex syntax in a string. (@timriley in #43)
- Strip whitespace from the start and end of string and symbol filters. Ignore blank filters, and print a warning. (@timriley in #43)
- Filter hashes inside arrays, such as `{users: [{password: "secret"}]}`. (@timriley in #43)
- Only filter inside hashes and arrays, not hash-like `Enumerable` objects. Convert these to hashes (for example, with `#to_h`) before logging. (@timriley in #43)

[1.3.0]: https://github.com/dry-rb/dry-logger/compare/v1.2.2...v1.3.0

## [1.2.2] - 2026-03-13

### Fixed

- Exception when message and metadata have different encodings (@katafrakt in #40)

[1.2.2]: https://github.com/dry-rb/dry-logger/compare/v1.2.1...v1.2.2

## [1.2.1] - 2025-12-16

### Changed

- Support Ruby 4.0 by adding the `"logger"` gem to the list of runtime dependencies. (@timriley in #39)

### Fixed

- Ensure changes to `logger.context` and calls to `logger.tagged` are threadsafe. (@timriley in #38)

[1.2.1]: https://github.com/dry-rb/dry-logger/compare/v1.2.0...v1.2.1

## [1.2.0] - 2025-11-05

### Changed

- When a block is given when logging, do not execute the block if the severity is lower than the configured logger level. (@p8 in #33)
- When a block is given when logging, and that block returns a hash, use that hash as the log payload. (@p8 in #34)

### Fixed

- When filtering logged data, filter on a copy of the given hash, rather then mutating it directly. (@timriley in #35)

## [1.1.0] - 2025-04-17

### Added

- Support `::Logger`'s log rotation in stream-based logger backends, via `shift_size:` and `shift_age:` arguments (@wuarmin in #31)

## [1.0.4] - 2024-05-10

### Fixed

- Accept log messages via given block, ensuring compatibility with standard Ruby logger (via #28) (@komidore64)

### Changed

- Drop support for Ruby 2.7 (via #29) (@timriley)

## [1.0.3] - 2022-12-09

### Added

- Support for ruby 2.7 (needs backports gem that *you* need to add to your Gemfile) (via #24) (@solnic)

## [1.0.2] - 2022-11-24

### Fixed

- Handle `:log_if` in Proxy constructors (via #23) (@solnic)

## [1.0.1] - 2022-11-23

### Fixed

- Support for `log_if` in proxied loggers (via 81115320b490034ddf9dfe4f3775322b9271e0cd) (@solnic)
- Support exceptions and payloads in proxied loggers (via 93b3fd59ebbdc7e63620eb064694d58455df831f) (@solnic)

## [1.0.0] - 2022-11-17

This is a port of the original Hanami logger from hanami-utils extended with support for logging
dispatchers that can log to different destinations and plenty more.

### Added

- Support arbitrary logging backends through proxy (via #12) (@solnic)
- Support for conditional logging when using arbitrary logging backends (via #13) (@solnic)
- Support for registering templates via `Dry::Logger.register_template` (via #14) (@solnic)
- Support for payload keys as template tokens (via #14) (@solnic)
- Support for payload value formatter methods, ie if there's `:verb` token your formatter can implement `format_verb(value)` (via #14) (@solnic)
- Support block-based setup (via #16) (@solnic)
- Support for defining cherry-picked keys from the payload in string templates (via #17) (@solnic)
- Support for `%<payload>s` template token. It will be replaced by a formatted payload, excluding any key that you specified explicitly in the template (via #17) (@solnic)
- Support for colorized output using color tags in templates (via #18) (@solnic)
- Support for `colorize: true` logger option which enables severity coloring in string formatter (via #18) (@solnic)
- `:details` template: `"[%<progname>s] [%<severity>s] [%<time>s] %<message>s %<payload>s"` (@solnic)
- A new option `on_crash` for setting up a logger-crash handling proc (via #21) (@solnic)
- Handle logger crashes by default using a simple `$stdout` logger (via #21) (@solnic)
- Support for regular logger backends that don't support `log?` predicate (@solnic)
- Support for providing a string template for log entries via `template` option (via #7) (@solnic)
- `:rack` string log formatter which inlines request info and displays params at the end (@solnic)
- Conditional log dispatch via `#log_if` backend's predicate (via #9) (@solnic)
- Add support for shared context and tagged log entries (via #10) (@solnic)

[1.2.0]: https://github.com/dry-rb/dry-logger/compare/v1.1.0...v1.2.0
[1.1.0]: https://github.com/dry-rb/dry-logger/compare/v1.0.4...v1.1.0
[1.0.4]: https://github.com/dry-rb/dry-logger/compare/v1.0.3...v1.0.4
[1.0.3]: https://github.com/dry-rb/dry-logger/compare/v1.0.2...v1.0.3
[1.0.2]: https://github.com/dry-rb/dry-logger/compare/v1.0.1...v1.0.2
[1.0.1]: https://github.com/dry-rb/dry-logger/compare/v1.0.0...v1.0.1
[1.0.0]: https://github.com/dry-rb/dry-logger/releases/tag/v1.0.0
