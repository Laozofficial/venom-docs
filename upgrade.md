# Upgrade Guide

- [Upgrading To 0.x From Earlier Builds](#upgrading-to-0-x-from-earlier-builds)
    - [Builds Installed From main](#builds-installed-from-main)
- [Upgrading Within a Line](#upgrading-within-a-line)
    - [Checking Your Versions](#checking-your-versions)
    - [Upgrading the Packages](#upgrading-the-packages)
- [Upgrading to the Next Line](#upgrading-to-the-next-line)

<a name="upgrading-to-0-x-from-earlier-builds"></a>
## Upgrading To 0.x From Earlier Builds

0.0.1 is the first release of Venom, so there is no earlier release to upgrade from and no list of
breaking changes. This page explains how upgrades work, so you know what to expect when the next
releases arrive.

<a name="builds-installed-from-main"></a>
### Builds Installed From main

If you installed Venom from a repository's `main` branch before 0.0.1 existed, move your application
onto the 0.x line. `main` holds the next line and may change in ways that break your app; the `0.x`
branch and its tags never do within the line.

First, make sure your application's `pyproject.toml` asks for the 0.x line. A project created by
`venom new` already does:

```toml
dependencies = ["venom-framework>=0.0.4,<0.1", "venom-orm>=0.0.2,<0.1"]
```

Then reinstall the packages from inside the project's virtual environment:

```shell
pip install --upgrade "venom-framework>=0.0.4,<0.1" "venom-orm>=0.0.2,<0.1"
```

Until the packages are on PyPI, install them from each repository's `0.x` branch instead of `main`:

```shell
pip install "venom-console @ git+https://github.com/Laozofficial/venom-console.git@0.x" \
    "venomorm @ git+https://github.com/Laozofficial/venom-orm.git@0.x" \
    "venom-fang @ git+https://github.com/Laozofficial/venom-fang.git@0.x" \
    "venom-auth @ git+https://github.com/Laozofficial/venom-auth.git@0.x" \
    "venom-validator @ git+https://github.com/Laozofficial/venom-validator.git@0.x" \
    "venom @ git+https://github.com/Laozofficial/venom.git@0.x"
```

Keep the database driver your app uses: write `venom-orm[mysql]`, `venom-orm[mariadb]` or
`venom-orm[pgsql]` instead of `venom-orm` if your project's `pyproject.toml` does.

<a name="upgrading-within-a-line"></a>
## Upgrading Within a Line

Releases inside one line never break your application. Before 1.0, that means every release with
the same second number: 0.0.1, 0.0.2 and 0.0.3 are all interchangeable for your code. See the
[release notes](/docs/{{version}}/releases#versioning-scheme) for the full scheme.

<a name="checking-your-versions"></a>
### Checking Your Versions

The `about` command prints the versions your application is running:

```shell
venom about
```

It shows the Venom and venom-console versions, the Python version, the platform and the Python
executable in use, so you can confirm which virtual environment the command ran from.

<a name="upgrading-the-packages"></a>
### Upgrading the Packages

With the project's virtual environment active, ask pip for the newest release of the line:

```shell
pip install --upgrade "venom-framework>=0.0.4,<0.1" "venom-orm>=0.0.2,<0.1"
```

The constraint keeps pip inside the line. The framework itself depends on `venom-console`,
`venom-fang`, `venom-auth` and `venom-validator` with the same `<0.1` bound, so they are
upgraded within the line too. Run your tests afterwards:

```shell
pytest
```

Fixes reach every supported line, so staying current within your line is always safe and always
recommended.

<a name="upgrading-to-the-next-line"></a>
## Upgrading to the Next Line

Moving to the next line (0.0.x to 0.1, or later 1.x to 2.x) is a deliberate step, as moving from
Laravel 10 to Laravel 11 is. When a new line is released, this page will list every breaking change
with the code to change, ordered by how likely it is to affect you.

The upgrade itself starts in `pyproject.toml`, by widening the constraint to the new line:

```toml
dependencies = ["venom-framework>=0.1,<0.2", "venom-orm>=0.1,<0.2"]
```

Then install, follow the guide for that line and run your tests. The `CHANGELOG.md` of every
repository lists what changed in each release.
