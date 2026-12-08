# Contributing to Undenia

Thank you for helping make AI agents accountable. Each repository has its own
guide with its build and test commands; the main one is
[`undenia/CONTRIBUTING.md`](https://github.com/undenia/undenia/blob/main/CONTRIBUTING.md).

These rules apply everywhere in the organization:

- **Sign off every commit** under the [Developer Certificate of Origin](https://developercertificate.org/):
  `git commit -s`. The sign-off must match the commit author. A check rejects
  pull requests with unsigned commits. There is no CLA.
- **One logical change per pull request**, with tests, using the pull request
  template. Link the issue it closes.
- **Commit messages** in English, imperative mood, prefixed with the component:
  `sensor/linux: capture renameat2 events`, `docs: explain offline verification`.
- **License**: contributions are accepted under the Apache License 2.0. New
  source files start with an `SPDX-License-Identifier: Apache-2.0` header.
- **No secrets**: never commit a key, token, password or personal data, not even
  in tests. Secret scanning runs on every pull request.
- **Dependencies** must be maintained and under a license compatible with
  Apache-2.0 (Apache-2.0, MIT, BSD, ISC, Unicode, Zlib, MPL-2.0 unmodified).
- **Security issues** are reported privately: see [SECURITY.md](SECURITY.md).
- Follow the [Code of Conduct](CODE_OF_CONDUCT.md).
