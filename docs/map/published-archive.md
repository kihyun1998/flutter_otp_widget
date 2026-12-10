# Published archive

## What it is

The set of files `flutter pub publish` uploads to pub.dev, decided by the
root `.pubignore`, the `.gitignore` files below the root, and pub's own
exclusions.

## Governing decisions

Issue #5: a root `.pubignore` leaves `docs/` and `CLAUDE.md` out of the
package, and `coverage/` with them (maintainer, 2026-11-02, chosen over a
one-line `docs/.pubignore`, which would have kept `CLAUDE.md` in the archive,
and over renaming or moving `docs/`, which breaks the skills that read
`docs/agents/thegraph.md`).

## Design model

- **The root `.pubignore` replaces the root `.gitignore` for pub.** For each
  directory pub uses its `.pubignore` if there is one, else its `.gitignore`
  (dart-lang/pub `lib/src/package.dart`, `listFiles`; same in the pub bundled
  with Dart 3.11.5). So the root `.pubignore` repeats every root
  `.gitignore` pattern. `example/.gitignore` and other lower `.gitignore`
  files still apply.
- **The plural-directory warning only sees published files.** pub's
  `DirectoryValidator` checks the top-level directory of each file in the
  archive, so an excluded `docs/` raises no "rename to doc" warning
  (`lib/src/validator/directory.dart`).
- Hidden files and directories and `pubspec.lock` stay out without a rule;
  the copied lines for them only keep the two lists identical.
- **Publishing runs in `.github/workflows/publish.yml`, and pushing the tag is the publish command.** A pushed `v<version>` tag starts it; the version must equal `pubspec.yaml`'s. It waits for approval in the GitHub environment `pub.dev`, then runs `flutter pub publish --dry-run` and `flutter pub publish --force` on a clean checkout with an OIDC token from `dart-lang/setup-dart`. pub.dev accepts only runs started by a tag push, and only where the package's admin page enables publishing from GitHub Actions for this repository with tag pattern `v{{version}}` and requires that environment (dart.dev/tools/pub/automated-publishing, read 2026-12-10).

## Traps

- **A pattern added to `.gitignore` and not to `.pubignore` ships.** Nothing
  warns. A `.pubignore` holding only `docs/` and `CLAUDE.md` passed the
  dry-run with 0 warnings while shipping an untracked root `build/`; with a
  real `build/` the archive grew from 509 KB to 14 MB (fresh-agent
  measurement, 2026-11-02). Read the dry-run's file list before a release.
- `coverage/` is not in `.gitignore`; before this file it shipped whenever
  `flutter test --coverage` had run (measured 2026-11-02).

- **The publish workflow has not run yet** (added 2026-12-10). dart.dev documents only Dart packages; whether `flutter pub publish` picks up the token `setup-dart` writes shows at the first tagged release, and whether pub.dev's admin page and the `pub.dev` environment are set up shows only on pub.dev and in the repository's settings.
- **Dependabot does not watch the publish workflow's actions.** It has no `github-actions` entry; whether to add one is the maintainer's call (2026-12-10).

## Code

- `.pubignore`
- `.gitignore`, `example/.gitignore`
- `.github/workflows/publish.yml`

## Cross-cutting invariants

**None.**
