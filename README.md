# maigretPP · Maigret mirror/fork

English · [简体中文](README.zh-CN.md)

This repository is a code mirror/fork of [Maigret](https://github.com/soxoj/maigret), an open-source framework that examines publicly visible account-name matches. It retains the upstream Python package, documentation sources, and MIT license. A username match is a lead, not evidence of a person's identity or account ownership.

## Appropriate scope and limitations

Use source inspection or synthetic/local fixtures for review. Any legitimate account review must concern your own accounts or an explicitly authorized case with an appropriate legal basis. Respect website terms, privacy, access controls, and rate limits. Minimize information collected and never contact, expose, track, or assemble profiles of uninvolved people. Do not submit private data to third-party services.

The repository does not establish independently maintained PyPI releases, independently operated online services, or verified access to any particular site. Matches may be false positives; missing results are not proof of absence. Upstream site and service availability can change.

## First maintenance check (no personal data or network investigation)

1. Open [pyproject.toml](pyproject.toml). The manifest specifies Python 3.10+, Poetry packaging, and an upstream command entry point.
2. Inspect [maigret/](maigret/) and [tests/](tests/) to understand source organization and test scope. Review local fixtures rather than supplying a real account name.
3. Review [CONTRIBUTING.md](CONTRIBUTING.md), [CODE_OF_CONDUCT.md](CODE_OF_CONDUCT.md), and [CHANGELOG.md](CHANGELOG.md) before contributing.
4. If testing is needed, use a controlled offline environment and synthetic records only. The expected result is understanding package structure and limitations, not collecting a person's dossier. This documentation update did not execute the package or query any service.

## Repository map

| Path | Purpose |
| --- | --- |
| [pyproject.toml](pyproject.toml) | Python package metadata and dependency declarations |
| [maigret/](maigret/) | Upstream package source |
| [tests/](tests/) | Upstream test source |
| [docs/source/development.rst](docs/source/development.rst) | Upstream development notes |
| [CONTRIBUTING.md](CONTRIBUTING.md) | Contribution information |
| [CODE_OF_CONDUCT.md](CODE_OF_CONDUCT.md) | Community standards |
| [CHANGELOG.md](CHANGELOG.md) | Historical changes |
| [LICENSE](LICENSE) | Original MIT license and attribution |

## Credits and license

Original project: [soxoj/maigret](https://github.com/soxoj/maigret). This fork preserves upstream authorship and [MIT license](LICENSE). The historical upstream reference remains available from its authors and repository history; this local README intentionally does not replicate operational procedures for invasive profiling or access-control evasion.
