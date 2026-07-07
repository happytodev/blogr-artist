# Blogr Artist AGENTS.md

## ⚠️ Issue creation — MANDATORY

**Every bug fix or new feature MUST trigger a GitHub issue before any code
is written or proposed.** This ensures traceability.

- User says "there is a bug" → create issue with `--label bug`
- User says "I need a feature" → create issue with `--label feature`
- The issue is created via `gh issue create` immediately upon understanding the need
- The issue MUST be closed when the work is merged into `main` — the PR description MUST include `Closes #<issue_number>` to auto-close on merge
- Skipping this is a process error

## ⚠️ Commit policy — ZERO TOLERANCE

**NEVER commit, amend, tag, or push unless the user explicitly loads the
`release-manager` skill and requests a release.** All commits must go
through the `release-manager` workflow. Violating this rule is a process error.

## ⚠️ TDD requirement — ZERO TOLERANCE

**Every bug fix and every feature addition MUST be driven by tests written
first (TDD).** Run the test to confirm it fails before implementing, then run
it again to confirm it passes after.

### Naming convention

- **Bug regression tests**: `regression_<issue_number>_<description>`
- **Feature tests**: `feature_<description>`

### RED phase (mandatory before any implementation)

1. Write the test that proves the bug exists or validates the expected behavior
2. Run `vendor/bin/pest --filter <test_name>` — confirm it **fails** (RED)
3. This proves the test detects the problem

### GREEN phase

1. Implement the fix or feature
2. Run `vendor/bin/pest --filter <test_name>` — confirm it **passes** (GREEN)
3. **Anti-false-positive gate**: Comment out the new implementation code and re-run the test — it must fail again

## Project

FilamentPHP v4 plugin package (`happytodev/blogr-artist`) — an artist portfolio
system with galleries, commissions, and online store for Blogr CMS.

## Resources

| File | Content |
|------|---------|
| [README.md](README.md) | Installation, prerequisites |
| [harness-state-report.md](.opencode/skills/harness-state-report.md) | Quality harness report |

## Stack

- PHP 8.3+, Laravel 12.x, FilamentPHP v4, Pest PHP 4.0
- Testbench 10.x, in-memory SQLite
- Spatie Package Tools, Spatie Eloquent Sortable

## Commands

```bash
vendor/bin/pest --no-coverage       # Run all tests
vendor/bin/pest tests/Feature/SpecificTest.php
php -l src/SomeFile.php             # Syntax check before commit
```

## Code conventions

- **Translation-First**: main tables hold non-translatable fields; translation tables hold title, slug, content, SEO, photos
- **Feature tests** must declare `uses()` individually (Pest.php only covers base TestCase)
- **All new code** must include tests covering the new behavior
- **Artwork category**: use `category_id` foreign key on `artworks` table (BelongsTo), not the translation pivot
- **Tags**: use `relatedTags()` BelongsToMany via `artwork_translation_tag` pivot table

## Filament v4 gotchas

- **Table actions**: Use `Filament\Actions\Action` (NOT `Filament\Tables\Actions`)
- **Livewire 419**: ALL Filament page components MUST be registered in `registerLivewireComponents()`
  in `packageBooted()`. Currently registered: `ArtistSettings`, `ListArtworks`, `CreateArtwork`, `EditArtwork`.

## Release

See `.opencode/skills/release-manager/SKILL.md`. Uses `gh release create`.
