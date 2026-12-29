# Plan: Ruby 4.0 to 4.1.0

Status: accepted (2026-12-29)
Delivery: autonomous
Codex: no
Reference: ~/.agents/campaigns/ruby-4-1/reference-plan.md @ defbf5f75c26
Deviations: none

## Problem

Personal repositories pin Ruby 4.0.9 or 4.0.10. Ruby 4.1.0 is installed under `rv` (`~/.local/share/rv/rubies/ruby-4.1.0`). The goal is one Ruby version everywhere, including the dotfiles default (`ruby/.ruby-version`).

## Repositories (19)

Wave 1, 13 repositories: `ambx2mqtt`, `appkit`, `bomb3d`, `campfire`, `ddicompendium`, `dm-adventure-book`, `journal_administration`, `keyboardio2mqtt`, `koillection-mcp`, `rubocop-eirvandelden`, `solunized`, `sticker-app`, `dotfiles`.

Wave 2, 6 repositories, dispatched after their other campaign branches merge: `clocky`, `fizzy`, `happiness` (red-main fixes), `cityofbrass`, `rubocop-dragonruby`, `mvpa.css` (release campaigns). If a branch stays open, the worker rebases onto `main` once it merges. A repository that still waits when Etienne asks stays `queued`, and the other repositories ship without it. One failed repository never holds back the others. At most 10 repositories hold a worker at once.

## Change per repository

1. Set `.ruby-version` to `4.1.0`, in the file's existing format (`4.1.0` or `ruby-4.1.0`). In `cityofbrass` also set each `engines/*/.ruby-version`.
2. Set every other literal Ruby 4.0 pin to 4.1.0: `ruby "4.0.x"` in a Gemfile, `required_ruby_version` in a gemspec, `.tool-versions`, `bomb3d/.rubocop.yml` `TargetRubyVersion`, `dotfiles/test/rv_ci_fallback_test.rb`. Leave `rubocop-dragonruby` data and tests that name mruby alone. After the edit, no file may name a different Ruby than `.ruby-version`.
3. Dockerfiles and workflows (rule 13, see Decision): set `RUBY_VERSION` in each Dockerfile to 4.1.0 (`campfire`, `cityofbrass`, `clocky`, `fizzy` with its `saas` Dockerfiles and `saas/hotcell/bin/build`, `happiness`, `journal_administration`, `koillection-mcp`, `sticker-app`). Check that the `ruby:4.1.0` base image exists before the edit. Set any Ruby version in `.github/workflows`, including `ruby/setup-ruby` pins and matrix entries. No deploy runs; the next deploy ships the new image and Etienne decides when.
4. Run `bi` with Ruby 4.1.0 to refresh the lockfile. Never run `bundle update`. A gem that fails to build or resolve on 4.1.0, or a RuboCop that rejects `TargetRubyVersion: 4.1`, is a blocker: the worker sends `Question:` and never bumps a dependency.
5. Run the test suite with `RUBYOPT=-W:deprecated`, then RuboCop, Brakeman and Bundler Audit where the repository has them, on 4.1.0. Read the Ruby 4.1 NEWS for removed or changed APIs.
6. Fix 4.1 incompatibilities in production code only. Never skip a test or add a linter disable comment.
7. Never push to an upstream remote. `fizzy` rebases its own fork only.

## Proof

- CI is green on each PR, and the job log shows Ruby 4.1.0 (the worker records the version from the log).
- `rv`-run `ruby -v` in each worktree prints 4.1.0.
- Evidence is recorded with `delivery-evidence`.

## Decision

Etienne approves or declines edits to Dockerfiles and workflows for this campaign. If declined, step 3 is dropped and those repositories change `.ruby-version` and pins only.

## Repository facts

- Current Ruby: `.ruby-version` holds `4.0.10`. The `Gemfile` reads it with `ruby file: ".ruby-version"`, so it holds no literal pin. No gemspec, `.tool-versions`, Dockerfile or `TargetRubyVersion` pin exists.
- Tests: `ruby test/generate_themes_test.rb`, `ruby test/preview_palette_test.rb` and `ruby test/sign_firefox_test.rb` (Minitest, no `bundle exec`).
- Lint: `bin/rubocop` (`rubocop-eirvandelden`, installed with `bi`). The repository has no Brakeman or Bundler Audit setup.
- Generated output: after the change, run `ruby generate_themes.rb` and check that `git diff` shows no change in `docs/`.
- CI: one workflow, `.github/workflows/ci.yml`, with the jobs `test`, `generated_files_current` and `lint`. Each job sets Ruby with `spinel-coop/setup-rv` and `ruby-version: current`, which follows `.ruby-version`. No workflow names a literal Ruby version, so only `.ruby-version` changes.

## Critique

### Round 1 (Sonnet)

- The plan lists the repositories and the waves → fixed (the Repositories section)
- Dockerfile and workflow edits are one Decision, answered before accepted → fixed (the Decision section)
- Step 3 checks the base image and says no deploy runs → fixed (step 3)
- Step 2 covers Gemfile, gemspec and .tool-versions pins → fixed (step 2)
- Step 4 makes a RuboCop that rejects 4.1 a blocker → fixed (step 4)
- Step 3 covers workflows under the Decision → fixed (step 3)
- Proof reads the CI log → fixed (the Proof section)
- Step 4 forbids bumps and asks instead → fixed (step 4)
- Step 5 adds deprecation warnings and the NEWS file → fixed (step 5)
- Wave 2 states the fallback and the cap → fixed (the Repositories section)
- Step 2 forbids a version mismatch → fixed (step 2)
- Step 7 forbids pushing to upstream → fixed (step 7)
- One failed repository never holds back the others → fixed (the Repositories section)
