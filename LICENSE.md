# Licence requirements: plugin-platform-mariadb

## This repository's code

Everything in this repository is Liminal's own code, released under the **BSD Zero Clause License (0BSD)**. The full
text is in [LICENSE](LICENSE). You may use, copy, modify and distribute it for any purpose, with or without a fee, and
nothing is asked of you in return: no notice to keep, no credit to give, no conditions. It comes with no warranty.

The copyright holder (the Liminal authors, pcxmac-dev) may release *future* versions under a stricter licence if that is
ever needed. Every version already released stays 0BSD: a copy you have under 0BSD stays yours under 0BSD.
Contributions from outside are accepted only under 0BSD terms that keep that freedom: by offering one, you license it
under 0BSD, so it can go on with the code whatever licence a later version takes.

## Third-party parts in this repository

None. Every file here is Liminal's own.

## Dependencies (installed, not included)

None of these is in this repository: pip installs them when the plugin is installed. Versions marked "here" are the ones installed in Liminal's environment on 2026-12-03, where each licence was read from the package's metadata.

- **liminal-libs** (>=1.90.0): Liminal's own library (pcxmac-dev/liminal-libs), 0BSD under the same decision (D21). It brings its own dependencies and a few third-party files, listed in its own LICENSE.md. Among them is **certifi** (through requests), whose CA bundle is MPL-2.0: see below.
- **PyMySQL** (>=1.1; 1.2.4 here): MIT. A pure-Python driver, imported only when a server is asked. No MariaDB client library (Connector/C or Connector/Python, which are LGPL) is used.

All of these are notice-only: installing and using them asks nothing of you. Whoever redistributes them (in
a frozen executable, an installer or an image) keeps their licence and notice files with them. None of the packages
this repository declares is copyleft. One package that comes in through liminal-libs is not purely notice-only:
**certifi** (MPL-2.0, a file-level copyleft). Unchanged, it only needs its notice kept; a changed copy of its files
would have to be offered under MPL-2.0.

Tests only (the `dev` extra, never part of the installed plugin): pytest (MIT, 9.2.0 here).

CI only: `.github/workflows/ci.yml` runs GitHub's `actions/checkout` and `actions/setup-python` on GitHub's runners. Nothing of them is in this repository or in the installed plugin.

## Software and services it drives

These are separate programs, images and services. The user installs them, or the user's own container engine
pulls them through the container plug-in the user picked, and the user accepts their terms. Liminal does not ship,
bundle, link or re-publish any of them, so their licences put no duty on Liminal or on anyone who copies this
repository. Duties such as a GPL source offer fall on whoever redistributes those programs or images.

- **MariaDB Server or MySQL Server** (any version the user points at): **GPL-2.0** (MariaDB's licence page is linked in `apis.py`). The plugin never starts, installs or ships a server; it talks to one that already runs over the MySQL wire protocol. Talking to a GPL server over its protocol does not bring its licence onto Liminal.

Nothing of theirs is copied into this repository.

Liminal's master licence summary: https://github.com/pcxmac-dev/liminal/blob/main/LICENSES.md
