# RC-SANDBOX-LFS

Release staging for [LockFileSemaphore](https://github.com/Marcin-kowalczyk-polenergia/LockFileSemaphore). For installation and bug reports, use the [upstream project](https://github.com/Marcin-kowalczyk-polenergia/LockFileSemaphore).

## Source

The package and tests are based on [`66fc7846e299`](https://github.com/Marcin-kowalczyk-polenergia/LockFileSemaphore/tree/66fc7846e2997b82be166b2a1cf15c477aa813790083187df4f53c612eb40be4).
Refreshes are reviewed on a separate branch. Version numbers, release notes and tags belong to this sandbox.

## What runs here

Release Please opens a release PR. After checks pass and a maintainer merges it,
the workflow creates a GitHub release, rebuilds the tagged source and verifies the wheel and source archive.
The final job reports SHA-256 checksums. These workflows do not publish packages to PyPI.

## Maintenance

Keep the release workflows, version history and credentials local to this repository.
Review source and build changes before merging a refresh. Use a `fix:` PR title to rehearse a patch release.
