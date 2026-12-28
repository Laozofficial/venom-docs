# Upgrade Guide

- [Upgrading Automatically](#upgrading-automatically)
    - [The upgrade Command](#the-upgrade-command)
    - [What an Upgrade Changes](#what-an-upgrade-changes)
    - [Reading the Report](#reading-the-report)
    - [Options](#options)
    - [As a Pull Request](#as-a-pull-request)
- [Upgrading To 1.0 From 0.x](#upgrading-to-1-0)
    - [Updating the Packages](#updating-the-packages-to-1-0)
    - [Coming From an Early 0.0 Release](#coming-from-an-early-0-0-release)
    - [Packages of Your Own](#packages-of-your-own)
- [Upgrading Within a Line](#upgrading-within-a-line)
    - [Checking Your Versions](#checking-your-versions)
    - [Upgrading the Packages](#upgrading-the-packages)
- [Upgrading to the Next Line](#upgrading-to-the-next-line)

<a name="upgrading-automatically"></a>
## Upgrading Automatically

The `venom-upgrade` package moves an application to the newest release in one run: the packages it
asks for, the code and templates a release changed, and the files `venom new` wrote. It is the
recommended way to upgrade. The rest of this page describes the same steps done by hand.

Every breaking change in Venom ships with a rule in `venom-upgrade` that rewrites the code that
depended on the old behaviour, so an application can be carried across it.

<a name="the-upgrade-command"></a>
### The upgrade Command

Install the package in your project's virtual environment, look at what would change, then change it:

```shell
pip install "venom-upgrade>=1.0,<2"
venom upgrade --dry-run
venom upgrade
```

Then install the new versions and run your tests:

```shell
pip install -e .
pytest
```

Commit your work before you upgrade, so the upgrade is one change you can read with `git diff` and
undo with `git checkout .`.

The upgrade never imports or runs your application. It needs nothing but Python, so it also works on
a project whose packages are missing or broken. When `venom` itself will not start, use the standalone
command from outside the application:

```shell
venom-upgrade path/to/app
```

<a name="what-an-upgrade-changes"></a>
### What an Upgrade Changes

| Kind | What it does |
| --- | --- |
| `dependencies` | Raises every Venom package in `pyproject.toml` and `requirements*.txt` to the newest release of its line. Extras such as `venom-orm[mysql]` and environment markers are kept. |
| `code` | Rewrites Python code for the changes releases made: renamed imports, methods and options. Only the characters that must change are changed; formatting and comments stay. |
| `templates` | Renames and rewrites templates, for example `.fang.php` files to `.fang.html`. |
| `skeleton` | Keeps the files `venom new` wrote in step with what a new application gets: `config/`, `bootstrap/`, `public/index.py`, the ignore files, `package.json`, `vite.config.js`, and new keys in `.env.example`. |
| `standards` | Moves code to the way Venom writes it today, for example `Route.view()` for a route that only shows a view. |

For a framework file there are three cases:

- You never edited it: it is replaced with the file a new application gets.
- You edited it and Venom changed it too: both sets of changes are kept, merged the way git merges
  two branches.
- Both changed the same lines: the file is left as it is, and the report tells you to compare it by hand.

Files you are expected to rewrite, such as your routes, views, models and tests, are never replaced,
and a file you deleted is never brought back. Your `.env` is never read or changed.

<a name="reading-the-report"></a>
### Reading the Report

The command prints every file it changed and why, then the checks it ran:

```text
Shop: 0.0.2 -> Venom 1.0.0

Venom packages are updated to the newest release
  changed  pyproject.toml
           venom-framework>=0.0.2,<0.1 is now venom-framework>=1.0.0,<2

Templates are named .fang.html [breaking change]
  renamed  resources/views/about.fang.php -> resources/views/about.fang.html
           renamed, so Fang finds it

ok      Every Python file still compiles
ok      pyproject.toml is valid
ok      No merge conflict was left in a file

2 files changed.
```

A line marked `REVIEW` is something the upgrade would not guess at: read the note and decide
yourself. The command exits with `1` when a check fails, so it can stop a script.

<a name="options"></a>
### Options

| Option | What it does |
| --- | --- |
| `--dry-run` | Show what would change. Nothing is written. |
| `--to=1.0.0` | Stop at an earlier framework release. |
| `--only=dependencies` | Run only some kinds, or single rules by id, separated by commas. |
| `--skip=standards` | Leave out some kinds, or single rules by id. |
| `--diff` | Print the change to every file. |
| `--test` | Run the application's tests after the upgrade. |
| `--report=upgrade.md` | Write the report as Markdown. |
| `--offline` | Do not ask PyPI for the newest releases; use the ones the package knows. |

`venom-upgrade --list` shows every rule with its id and the release it belongs to.

<a name="as-a-pull-request"></a>
### As a Pull Request

You can also upgrade without installing anything: upload your project as a zip at
[venom.twelveai.app/upgrade](https://venom.twelveai.app/upgrade) and download the upgraded project with
its report. Your code is read and edited as text; it is never run on Venom's servers, and the upload is
deleted after 24 hours.

To get the upgrade as a pull request on GitHub, run it from your own machine or CI with a token that
may write to the repository. It pushes one branch, `venom-upgrade/<release>`, and opens a pull request
whose description is the report, with a checklist of anything left for a person:

```shell
GITHUB_TOKEN=... venom-upgrade --repository=acme/shop
```

Running it again for the same release updates the open pull request instead of opening a second.

<a name="upgrading-to-1-0"></a>
## Upgrading To 1.0 From 0.x

Estimated time: 5 minutes from 0.0.31.

pip does not move an application to 1.0 by itself, because the `<0.1` in its `pyproject.toml` keeps it on
the 0.x line. Move it with `venom-upgrade`, as [above](#upgrading-automatically), or by hand with the
steps below.

<a name="updating-the-packages-to-1-0"></a>
### Updating the Packages

Ask for the 1.x line in `pyproject.toml`, keeping any extra such as `[mysql]`:

```toml
dependencies = ["venom-framework>=1.0,<2", "venom-orm>=1.0,<2"]
```

Change every other Venom package you list the same way. venom-ai is the exception: leave it as it is.
All of them have to move together, since a 0.x package and a 1.x package do not install side by side. Then
install and run your tests:

```shell
pip install --upgrade -e .
pytest
```

<!-- breaking-changes -->
<a name="coming-from-an-early-0-0-release"></a>
### Coming From an Early 0.0 Release

An application older than 0.0.31 also gets the changes made since. `venom-upgrade` handles the first two
for you:

- **Before 0.0.3:** templates named `.fang.php` are now `.fang.html`.
- **0.0.21 and 0.0.22:** the `...Async` methods lost their suffix: `await User.findAsync(1)` is `await User.find(1)`.
- **Before 0.0.26:** read [upgrading to 0.0.26](/docs/{{version}}/releases#upgrading-to-0-0-26), the security release.
- **Before 0.0.31:** tables whose key was set with `.primary()` on a column have no key yet. See
  [venom-orm 0.0.14](/docs/{{version}}/package-releases#venom-orm-0-0-14) for the migration that adds it.

<a name="packages-of-your-own"></a>
### Packages of Your Own

A package that asks for `venom-framework>=0.0.5,<0.1` cannot be installed next to Venom 1.0. Run its tests on
1.0, widen the range to `venom-framework>=0.0.31,<2`, and release it.

<a name="upgrading-within-a-line"></a>
## Upgrading Within a Line

Releases inside one line never break your application: any 1.x release can replace any older one. See the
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
pip install --upgrade "venom-framework>=1.0,<2" "venom-orm>=1.0,<2"
```

The constraint keeps pip inside the line. The framework itself depends on `venom-console`,
`venom-fang`, `venom-auth` and `venom-validator` with the same `<2` bound, so they are
upgraded within the line too. Run your tests afterwards:

```shell
pytest
```

Fixes reach every supported line, so staying current within your line is always safe and always
recommended.

<a name="upgrading-to-the-next-line"></a>
## Upgrading to the Next Line

Moving to the next line (1.x to 2.x) is a deliberate step, as moving from
Laravel 10 to Laravel 11 is. When a new line is released, this page will list every breaking change
with the code to change, ordered by how likely it is to affect you.

The upgrade itself starts in `pyproject.toml`, by widening the constraint to the new line:

```toml
dependencies = ["venom-framework>=2.0,<3", "venom-orm>=2.0,<3"]
```

Then install, follow the guide for that line and run your tests. The `CHANGELOG.md` of every
repository lists what changed in each release.
