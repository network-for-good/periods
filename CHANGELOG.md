# Changelog

All notable changes to periods are documented here, one entry per release. A release is cut by bumping
`lib/periods/version.rb` in a pull request; merging it to `main` publishes the gem and tags `v<version>`
(see "CI and Releasing" in the README).

## [0.3.0] - Unreleased

### Changed
- NFG-4794: Rails 8.1 support. The gemspec now depends on `rails >= 7.2, < 8.2` (was `~> 7.2`), so the
  gem is dual-compatible until every consumer is on Rails 8.1. The default `Gemfile` resolves Rails 8.1.
- CI runs the suite on Rails 8.1 and on Rails 7.2 (`gemfiles/rails_7_2.gemfile`) as `test (rails-8.1)` and
  `test (rails-7.2)`. An aggregate `test` job keeps the required status check name, and still gates the
  publish workflow.

### Added
- `gemfiles/rails_7_2.gemfile` for the Rails 7.2 leg, and a "Rails compatibility" section in the README.
- `bin/publish_gem`, a break-glass local publish script (the normal path is the publish workflow).
- This changelog.

No library code changed: `Periods::Calculator` behaves exactly as in 0.2.0.
