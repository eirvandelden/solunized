# Delivery account: ruby-4-1

## Delivered

- `.ruby-version` is `4.1.0`.
- `Gemfile.lock` is refreshed with `bi` on Ruby 4.1.0: `RUBY VERSION` 4.1.0, bundler 4.1.4. No gem version changed.
- No other Ruby pin exists: no Dockerfile, gemspec, `.tool-versions`, or literal workflow version. CI follows `.ruby-version`.

## Evidence

- Tests on Ruby 4.1.0 with `RUBYOPT=-W:deprecated`: `generate_themes` 101 runs, `preview_palette` 3 runs, `sign_firefox` 17 runs; 0 failures, no deprecation warnings.
- `bin/rubocop`: no offenses.
- `ruby generate_themes.rb` leaves no diff in `docs/`.

## Review

Round 1 (Opus): no findings, 0 open.

## Limitations

- The repository has no Brakeman or Bundler Audit setup.
