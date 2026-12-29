# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this is

`Task::Date::Holidays` is a CPAN "Task" distribution: it has no runtime code, only dependencies on the `Date::Holidays::*` modules (and `Date::Japanese::Holiday`). Listing a module does not mean it is compatible with the `Date::Holidays` API; it may only be under consideration.

The tests are the substantive part. They check how each listed module behaves through the `Date::Holidays` wrapper.

## Commands

```sh
# Install dependencies (some need the GMP and MPFR C libraries)
cpanm --installdeps .

# Run the tests, as CI does
perl Makefile.PL && make test

# Run the tests directly
prove -l t/runtests.t

# Run a single test method
TEST_METHOD=test_dk prove -l t/runtests.t

# Build and test the distribution, including the author and release tests from dist.ini
dzil build
dzil test

# Linters run by CI on Markdown files (markdownlint skips this one, pyspelling checks it)
markdownlint -c .markdownlint.json .
pyspelling -c .spellcheck.yaml
```

Add unknown but correct words to `.wordlist.txt`.

## Generated files

`dzil build` produces these, and both are committed. Change the source instead:

| File | Source |
| --- | --- |
| `README.md` | POD in `lib/Task/Date/Holidays.pm` (the badges are in its `=begin markdown` block) |
| `Makefile.PL` | `cpanfile` (prerequisites) and `dist.ini` (metadata) |

CI runs the committed `Makefile.PL`, but installs dependencies from `cpanfile`. A `cpanfile` change reaches `Makefile.PL` only after `dzil build`.

The version is `$VERSION` in `lib/Task/Date/Holidays.pm`. The POD SYNOPSIS repeats it in the tarball name.

## Adding or changing a listed module

1. `cpanfile`: the requirement
2. `lib/Task/Date/Holidays.pm`: the `=head1 CONTENTS` list
3. `t/Test/Class/Date/Holidays.pm`: a `test_<code>` method
4. `Changes`: an entry under `HEAD` (its format is checked by a release test)
5. `dzil build` to regenerate `README.md` and `Makefile.PL`

## Test conventions

`t/runtests.t` only loads `Test::Class::Date::Holidays`, where all tests live.

- Each method declares its test count, `sub test_xx : Test(N)`, and wraps its body in a `SKIP` block that skips when the module is not installed. The `skip` count must equal `N`, or the plan breaks on machines without that module.
- A missing module therefore skips silently. Check the skip messages before concluding that a module was tested.
- `Date::Holidays` itself is not skippable: without it the `startup` method fails the whole run.
- Modules differ in what they implement. The tests record this with `ok(! ...->can('holidays'))` and `dies_ok`, so a failure after an upstream release may mean the module gained a feature.
