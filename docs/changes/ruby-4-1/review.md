# Review: ruby-4-1

## Round 1 (2026-12-29, Opus)

Scope: `git diff origin/main...HEAD` (d4937a3, 5b57640); no uncommitted changes. The repository has no REVIEW.md or REVIEW.local.md, so the passes follow the playbook, AGENTS.md and plan.md.

### Verification

- `rv run ruby -v` prints `ruby 4.1.0 (2026-12-25 revision 149c31e378)`.
- With `RUBYOPT=-W:deprecated` under 4.1.0: `test/generate_themes_test.rb` 101 runs, 0 failures; `test/preview_palette_test.rb` 3 runs, 0 failures; `test/sign_firefox_test.rb` 17 runs, 0 failures. No deprecation warnings.
- `rv run ruby generate_themes.rb` exits 0 and leaves `git status` clean, so `docs/` stays in sync.
- `rv run bin/rubocop`: 7 files inspected, no offenses.
- No file outside `docs/changes` names Ruby 4.0; `Gemfile` reads `.ruby-version`; `ci.yml` uses `ruby-version: current`.

### Bugs

None. `.ruby-version` and `Gemfile.lock` (`RUBY VERSION ruby 4.1.0`, `BUNDLED WITH 4.1.4`) agree. The bundler 4.1.4 checksum change comes from `bi` on 4.1.0, which step 4 allows; no gem version changed.

### Security

None. No dependency changed version, no secret or workflow file changed.

### Compliance

None. The branch matches plan steps 1, 2 and 4; steps 3 and 6 need no change here, as Repository facts says. Each commit holds one logical change. Proof items (CI log, `delivery-evidence`) belong to delivery, not to this review.

### Design

None.

Note: the pane's shell `PATH` resolves `ruby` to 4.0.10, so a bare `bin/rubocop` fails on the 4.1.4 bundler lock. That is local environment, not this branch; run commands through `rv run`.

Open findings: 0.
