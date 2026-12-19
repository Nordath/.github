<a name="readme-top"></a>

<br />
<div align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/nordath-icon-white.png">
    <img src="assets/nordath-icon-black.png" alt=".github" width="140">
  </picture>
  <h3 align="center">.github</h3>
  <p align="center">Organisation profile and community files for Nordath.</p>
</div>

## Table of Contents
- [About](#about)
- [Usage](#usage)
- [License](#license)

## About

The organisation profile and the community files shared by every Nordath repository: the profile shown at https://github.com/Nordath
(`profile/README.md`), the security policy, and the reusable workflow that checks commit messages (`.github/workflows/commit-lint.yml`).

## Usage

- `.githooks/commit-msg` is the canonical commit-message hook; every repo carries an identical copy (checked by `scripts/verify.sh` in nordath-dev).
- A repo calls the shared check with `uses: Nordath/.github/.github/workflows/commit-lint.yml@main`.
- Commits, branches and releases follow the standards in nordath-dev (`docs/STANDARDS.md`).

## License

This repository is free software under the [GNU General Public License v3.0](LICENSE).

<p align="right">(<a href="#readme-top">back to top</a>)</p>
