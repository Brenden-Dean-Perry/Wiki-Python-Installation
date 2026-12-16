# Python packaging in depth: build, verify, publish, and install

A package that installs cleanly can still be impossible to import. `pip install` only confirms that an archive unpacked; it never checks that the files inside are arranged so Python can find them. Most packaging failures are name or layout mistakes that pass installation silently, which is why the habit that saves the most time is inspecting the built artifact instead of trusting a successful install.

This is the in-depth companion to [Create and install a custom Python package](CustomPythonPackages.md): start there for a minimal working example, then use this page when you build, inspect, publish, or debug a package. Install packages into a [virtual environment](Venv.md) rather than shared or system Python.

Throughout, `my-package` stands for the distribution (install) name and `my_package` for the import name. Commands are PowerShell. On macOS and Linux, swap `\` for `/` in paths and use `rm -rf` in place of `Remove-Item`.

## The three names

One project carries three names that look alike and aren't interchangeable. Confusing them causes most "it installed but won't import" problems.

| Name | Example | Where it appears |
| --- | --- | --- |
| Distribution name | `my-package` | `[project] name`, `pip install`, `pip show`, `importlib.metadata.version()`, the PyPI URL |
| Import name | `my_package` | the directory holding `__init__.py`, every `import` statement |
| Wheel filename | `my_package-1.0.0-py3-none-any.whl` | the file in `dist/`, the uploaded release asset |

Warnings:

- Hyphens are legal in a distribution name and illegal in an import name, because `-` is the minus operator. A source directory named `my-package` builds and installs without complaint, and can never be imported.
- The wheel filename replaces runs of `-` and `.` with `_`, so it resembles the import name by coincidence. Don't read the import name off the wheel.
- pip normalizes distribution names, so `My_Package`, `my.package` and `my-package` all mean the same project. Tools may echo a different spelling than you typed.
- Nothing requires the two names to resemble each other: `pillow` imports as `PIL`, `beautifulsoup4` as `bs4`, `scikit-learn` as `sklearn`, `pyyaml` as `yaml`. One distribution can also ship several import packages, or none at all.
- To find the import name of something installed, read the top-level entries in `pip show -f my-package`, or map every import name to its distribution with `importlib.metadata.packages_distributions()`.

## Layout: what ships is not what you see

The installed tree is what matters, and it rarely mirrors your repository. A build backend copies one package directory into `site-packages`; everything above that directory disappears. The question to ask of any layout is which directory becomes the top level after installation.

The two standard layouts both install `my_package/` and differ only in where it sits in the repo.

```text
# src layout (recommended)        # flat layout
myproject/                        myproject/
├── pyproject.toml                ├── pyproject.toml
├── src/                          └── my_package/
│   └── my_package/                   ├── __init__.py
│       ├── __init__.py                └── core.py
│       └── core.py
└── tests/
```

Prefer `src`. Under a flat layout the package directory also sits in the working directory, so `import my_package` from the project root finds the source tree whether or not the install worked. Tests then pass against code that was never packaged, and the breakage surfaces only on someone else's machine. A `src` layout makes that impossible: nothing is importable until it is installed.

After installing, the tree should look like this, with the code one level down and metadata beside it:

```text
site-packages/
├── my_package/
│   ├── __init__.py
│   └── core.py
└── my_package-1.0.0.dist-info/
```

Warnings:

- Under a `src` layout the *contents* of `src/` become the top level. Modules dropped directly into `src/` install loose into `site-packages`, where they are importable only by their own bare names and can collide with unrelated projects.
- The package directory name is the import name, so it must be a valid Python identifier: letters, digits and underscores, never hyphens, never leading with a digit.
- A directory without `__init__.py` is an implicit namespace package. It can install and import, but setuptools' default discovery skips it, which is a common cause of a wheel containing no code. Add `__init__.py` unless you deliberately want a namespace package.
- A single file such as `my_module.py` is a module, not a package. That is a fine shape for a small project, but it is configured through `py-modules` rather than package discovery.
- Keep tests outside the package directory unless you mean to ship them. Everything inside it lands on every user's machine.

Expose the public API in `__init__.py` with relative imports, so callers don't depend on the internal module layout:

```python
# src/my_package/__init__.py
from .core import version

__all__ = ["version"]
```

## Configuring the build

`pyproject.toml` has two halves. `[build-system]` names the backend that turns source into a wheel, and `[project]` holds standardized metadata every backend reads the same way. Package discovery, meaning how the backend decides which directories to ship, is backend-specific and lives under `[tool.<backend>]`.

That split is the trap: a discovery snippet copied from a project built with a different backend is silently ignored, and the build then succeeds with the wrong files, or with none.

| Backend | `build-backend` | Where discovery is configured |
| --- | --- | --- |
| setuptools | `setuptools.build_meta` | `[tool.setuptools.packages.find]` |
| hatchling | `hatchling.build` | `[tool.hatch.build.targets.wheel]` |
| flit-core | `flit_core.buildapi` | `[tool.flit.module]`, inferred from the project name by default |
| poetry-core | `poetry.core.masonry.api` | `packages` under `[tool.poetry]` |

A complete setuptools configuration for the `src` layout above:

```toml
[build-system]
requires = ["setuptools>=77"]
build-backend = "setuptools.build_meta"

[project]
name = "my-package"
version = "1.0.0"
description = "One line about the package"
readme = "README.md"
requires-python = ">=3.9"
license = "MIT"
authors = [{ name = "Your Name", email = "you@example.com" }]
dependencies = ["requests>=2.31"]

[project.urls]
Homepage = "https://github.com/you/my-package"

[tool.setuptools.packages.find]
where = ["src"]
```

The same layout under hatchling needs only this:

```toml
[build-system]
requires = ["hatchling"]
build-backend = "hatchling.build"

[tool.hatch.build.targets.wheel]
packages = ["src/my_package"]
```

Warnings:

- Discovery settings take import names and directory paths. The hyphenated distribution name belongs only in `[project] name`.
- setuptools auto-discovers a clean `src` layout without any `find` section, but backs off as soon as the layout is ambiguous, for example when several candidate directories sit in `src/`. When it backs off it may ship nothing rather than fail. Being explicit costs one line.
- Metadata keys are versioned by PEP, and older backends ignore or reject newer ones. The SPDX string `license = "MIT"` needs setuptools 77 or newer; before that it was `license = { text = "MIT" }`. Pin the floor in `requires` so a build fails loudly instead of emitting wrong metadata.
- `requires` lists what is needed to *build*. Runtime dependencies belong in `[project] dependencies`. Listing `wheel` there is obsolete with modern setuptools.
- Don't mix `[tool.poetry]` metadata with `[project]`. Keep one source of truth.
- Consider single-sourcing the version so it can't drift between files: `dynamic = ["version"]` with `[tool.setuptools.dynamic] version = {attr = "my_package.__version__"}`, or derive it from git tags with `setuptools-scm`.
- Placeholder metadata ships. Author, email, URLs and description appear on PyPI and in `pip show`, so replace them before the first release.

## Build and verify before you publish

Treat the wheel as the deliverable and open it every time. A build almost never fails on a layout mistake; it succeeds and produces a working archive that contains the wrong thing.

```powershell
python -m pip install --upgrade build
python -m build                                             # writes an sdist and a wheel to dist/
python -m zipfile -l dist\my_package-1.0.0-py3-none-any.whl
```

A correct wheel lists the code under the package directory:

```text
my_package/__init__.py
my_package/core.py
my_package-1.0.0.dist-info/METADATA
my_package-1.0.0.dist-info/WHEEL
my_package-1.0.0.dist-info/RECORD
```

How to read the listing:

| What you see | What it means |
| --- | --- |
| Bare `__init__.py` or module files at the top level | Code sat directly in `src/` and will install loose |
| A top-level directory containing hyphens or dots | Installs fine, can never be imported |
| Only `.dist-info` entries | Discovery found no package: check the backend config and `__init__.py` |
| Files you never meant to ship: tests, `.env`, fixtures | Over-broad discovery, or a stale `build/` directory |
| A `py3-none-any` tag on a project with C extensions | Nothing was compiled |

A correct wheel can still accompany a broken sdist, usually because non-Python files were never included, so check the metadata and the source archive too:

```powershell
python -m pip install --upgrade twine
twine check dist/*
tar -tzf dist\my_package-1.0.0.tar.gz
```

Smoke-test the artifact in a throwaway environment, and do it from a directory other than the project root. Importing from the root can pick up the source tree instead of the install, which hides the exact failure this check exists to catch.

```powershell
python -m venv .check
.check\Scripts\Activate.ps1
pip install dist\my_package-1.0.0-py3-none-any.whl
cd ..
python -c "import my_package; print(my_package.__file__)"
```

The printed path must be inside `site-packages`. If it points back into your repo, you tested the source, not the package.

Warnings:

- Delete `build/`, `dist/` and `*.egg-info` after any layout or configuration change. Stale directories are reused and faithfully reproduce the old, broken shape.
- A version number can never be reused on PyPI, and re-uploading is not possible. Verify before uploading, not after.

## Installing from any source

pip takes a package from many places, and the choice decides whether it can ever upgrade itself. For the minimal `git+https` quickstart with a worked example, see [Create and install a custom Python package](CustomPythonPackages.md).

| Source | Command | Can pip find newer versions? |
| --- | --- | --- |
| PyPI | `pip install my-package` | Yes |
| TestPyPI | `pip install --index-url https://test.pypi.org/simple/ my-package` | Yes, on that index |
| Local wheel or sdist | `pip install dist\my_package-1.0.0-py3-none-any.whl` | No |
| Local project | `pip install .` | No |
| Local project, editable | `pip install -e .` | Not applicable: it imports your working tree |
| Git repository | `pip install git+https://host/you/repo.git@v1.0.0` | Only by changing the ref |
| Direct URL or release asset | `pip install https://host/path/my_package-1.0.0-py3-none-any.whl` | No |
| Private index | `pip install --index-url https://private/simple/ my-package` | Yes |

Warnings:

- A direct URL pins you to one file forever. pip has no way to learn that a newer version exists, so every update means editing the URL by hand. Anything consumed by more than one person belongs on an index.
- Every forge serves web pages and file downloads from different paths. On GitHub, `/releases/tag/<tag>` renders a page while `/releases/download/<tag>/<file>` serves the file, and only the second works with pip. Copy the link from the asset instead of typing it.
- An artifact exists only where you uploaded it. Building a wheel locally does not attach it to a release.
- Filenames and tags are case-sensitive parts of a URL.
- Installing from a URL or a git ref records that origin in the installed metadata, so a later `pip install --upgrade my-package` against an index may not behave as you expect. Uninstall first when switching sources.

### Installing from a GitHub release

A release attaches built files to a tag, so the download URL is the one under `/releases/download/`, not the release page. For a specific version, install the asset directly:

```powershell
pip install https://github.com/you/my-package/releases/download/v1.0.0/my_package-1.0.0-py3-none-any.whl
```

There is no stable URL that always points at the *latest* wheel, because the version is part of the filename and changes with every release. To install the newest one, ask the API for the latest release and read the wheel's URL from it:

```powershell
$release = Invoke-RestMethod https://api.github.com/repos/you/my-package/releases/latest
$wheel = ($release.assets | Where-Object name -like "*.whl").browser_download_url
pip install $wheel
```

This installs whatever is latest *at that moment*; it does not let pip discover future versions. `pip install --upgrade` only tracks new releases against an index (PyPI or a private index), so publish there as well when consumers need real upgrades. See the sources table above.

## Private sources and authentication

A file that is missing and a file you aren't allowed to see look identical from outside. GitHub, GitLab and Azure DevOps all return **404** rather than 403 for private resources, so that the existence of a private repository isn't leaked. A 404 therefore means "absent or forbidden", and the first diagnostic is to repeat the request with no credentials.

```powershell
# 404 anonymously but fine in a signed-in browser means it is an access problem
curl.exe -I https://host/path/to/asset
```

Once you know it is access, the options differ in how much machinery they need:

| Approach | When it fits |
| --- | --- |
| Make the repository public | Demos, open source, anything with no secrets |
| `pip install git+https://...` | Credentials already configured for git |
| Token plus API download | CI, or a wheel attached to a private release |
| Private index: Artifactory, CodeArtifact, devpi, a GitLab registry | Teams. The only option that restores plain `pip install my-package` and real upgrades |

The token shape, using GitHub as the example, since the plain browser download URL usually won't accept one:

```powershell
$auth = @{ Authorization = "Bearer $env:GH_TOKEN" }
# 1. find the numeric asset id in the release JSON
Invoke-RestMethod -Headers $auth https://api.github.com/repos/you/my-package/releases/tags/v1.0.0
# 2. download that asset, asking for the bytes rather than the JSON
Invoke-WebRequest -Headers ($auth + @{ Accept = "application/octet-stream" }) -OutFile my_package-1.0.0-py3-none-any.whl https://api.github.com/repos/you/my-package/releases/assets/ASSET_ID
pip install .\my_package-1.0.0-py3-none-any.whl
```

For the *latest* private release, use the same two steps against `releases/latest` instead of a specific tag: `Invoke-RestMethod -Headers $auth https://api.github.com/repos/you/my-package/releases/latest`, then download the asset by its id as above.

To install directly from a private repository rather than a release asset, pass the token to the `git+https` clone. Read it from an environment variable so it never lands in a script or a requirements file:

```powershell
pip install "git+https://$env:GH_TOKEN@github.com/you/my-package.git@v1.0.0"
```

Even here the token is visible to process listings and may be written to pip's logs, so prefer a git credential helper or pip's keyring support for anything beyond a one-off install; see the warnings below.

Warnings:

- Give a token the narrowest scope that works, normally read-only access to one repository's contents.
- Keep tokens out of URLs. A token embedded in an index URL or a requirements file leaks into logs, shell history and lockfiles. Use environment variables, pip's keyring support, or a credential helper.
- `--extra-index-url` searches your private index *and* PyPI, then installs the highest version found anywhere. If someone publishes your internal name publicly with a higher version, pip takes theirs. This is dependency confusion. Prefer a single `--index-url` pointing at an index that proxies upstream.
- CI runners have no browser, so an interactive sign-in that works on your machine will hang there.

If your organization requires a proxy or internal index for all installs, see [Install packages behind a corporate proxy](Proxy.md) and use only the configuration your IT team provides.

## Updating, versions and caching

You never need to uninstall first: installing a newer version replaces the old one. What catches people is that pip decides whether there is anything to do by comparing *version numbers*, so a reinstall can report success and change nothing at all.

- `pip install --upgrade` is a no-op when the installed version already satisfies the requirement. Re-uploading a wheel under the same number doesn't change that.
- pip caches downloaded and locally built wheels by version, so the same number can be served from cache even from a brand-new URL.
- The lesson: bump the version for every build you intend to share, including throwaway ones. Version numbers are free; silent staleness costs an hour of debugging.

When the version genuinely can't change, override both mechanisms explicitly:

```powershell
pip install --force-reinstall --no-cache-dir <source>
pip cache remove my_package       # or pip cache purge
```

For your own code, install it editable once and stop reinstalling altogether:

```powershell
pip install -e .
```

Source edits then take effect at the next interpreter start. Reinstall only when something outside the Python source changes: dependencies, entry points, the package layout, or compiled extensions.

Warnings:

- Version comparison follows PEP 440, not alphabetical order. `1.10` is newer than `1.9`, and `1.0.0rc1` is older than `1.0.0`. Pre-releases are skipped entirely unless you pass `--pre`.
- An upgrade against an index will not pick up a version you only built locally, and a local install will not be replaced by an index version with a lower number.
- On Windows, a directory in `site-packages` beginning with `~` is debris from an interrupted install and can shadow the real package. Delete it.
- An editable install and a normal install of the same distribution can coexist after a failed uninstall. If imports behave oddly, run `pip uninstall` repeatedly until it reports nothing left to remove.

## Troubleshooting by symptom

| Symptom | Likely cause | Fix |
| --- | --- | --- |
| `No module named build` (or `twine`, `pytest`) | The tool isn't installed for the interpreter you invoked | `python -m pip install --upgrade build` |
| `ModuleNotFoundError` immediately after a successful install | Import name differs from the distribution name, or the wheel's layout is wrong | Inspect the wheel; read the top-level names from `pip show -f` |
| `pip show -f` lists bare modules at the top of `site-packages` | Code sat directly in `src/` | Move it into a package directory, rebuild, reinstall |
| The installed directory contains hyphens or dots | Not a valid identifier | Rename to underscores, bump the version, rebuild |
| The wheel contains only `.dist-info` | Discovery found no package | Configure discovery explicitly, add `__init__.py`, delete `build/` and `*.egg-info` |
| `SyntaxError` on the import line | Hyphen or leading digit in the name being imported | Import the underscored package name |
| `ImportError: cannot import name X` | The name isn't re-exported | Import it in `__init__.py`, or import the submodule directly |
| Imports work in the project root and nowhere else | You were importing the source tree, not the install | Adopt a `src` layout and test from a different directory |
| Works in the terminal, fails in the editor or notebook | A different interpreter is selected there | Compare `sys.executable`; select the venv interpreter |
| Reinstall succeeds but nothing changes | Same version number, or a cached wheel | Bump the version, or `--force-reinstall --no-cache-dir` |
| 404 from a release or repository URL | Private repo, draft release, missing asset, page URL instead of download URL, or a typo | Request it anonymously to confirm; use the download path; make it public or authenticate |
| `error: externally-managed-environment` | A system Python that refuses global installs | Create and activate a virtual environment |
| `Defaulting to user installation because normal site-packages is not writeable` | You are not in the environment you think you're in | Activate the venv, then check `pip -V` |
| Data files missing at runtime, only after install | Non-Python files were never packaged | Declare package data, then read them with `importlib.resources` |
| A console script isn't found after install | Entry points changed without a reinstall, or the scripts directory isn't on `PATH` | Reinstall, then check the environment's `Scripts` or `bin` directory |

## Which Python, and what did it install?

A large share of import failures are environment failures: the install landed in one interpreter and the import came from another. Establish these facts before theorising about layout. For creating and activating the environment itself, see [Create a virtual environment with `venv`](Venv.md).

```powershell
# 1. Which interpreter, and does pip belong to it?
python -c "import sys; print(sys.executable)"
python -m pip -V

# 2. Is the distribution present in THIS environment?
python -m pip list

# 3. Can Python find the import name? None means no such module.
python -c "import importlib.util as u; print(u.find_spec('my_package'))"

# 4. What did the install actually place on disk?
python -m pip show -f my-package

# 5. Where is the module loaded from?
python -c "import my_package; print(my_package.__file__)"

# 6. Which directories are searched, in order?
python -c "import sys; print(*sys.path, sep='\n')"
```

Reading the results:

| Observation | Conclusion |
| --- | --- |
| `sys.executable` and `pip -V` name different environments | pip is installing elsewhere; call it as `python -m pip` |
| `find_spec` returns `None` while `pip list` shows the package | It installed, but under a different import name or a broken layout |
| `__file__` points into your repo instead of `site-packages` | You are importing the source tree, so the install is still untested |
| `sys.path` starts with the project root or an empty string | The current directory is shadowing installed packages |
| `pip show -f` lists files you didn't expect | The wheel's contents are wrong; go back and inspect the archive |

Habits that prevent the whole class of problem:

- Always call pip as `python -m pip`. It then cannot target an interpreter other than the one you meant.
- One virtual environment per project, activated before anything else. `where python` on Windows, or `which -a python` elsewhere, shows when several are in play.
- Run tests from outside the package directory so that an import failure is visible rather than masked.
- Re-run the single command that matters instead of reading back through a long terminal. Truncated or scrolled output is itself a common source of wrong diagnoses.

## Release checklist

- [ ] Code sits in a package directory whose name is a valid Python identifier, and that directory contains `__init__.py`.
- [ ] Discovery is configured for the backend actually named in `[build-system]`.
- [ ] `[project]` metadata is real: description, author, URLs, `requires-python`, license. No placeholders.
- [ ] Version bumped, and defined in exactly one place.
- [ ] `build/`, `dist/` and `*.egg-info` deleted before building.
- [ ] `python -m build` produced both an sdist and a wheel.
- [ ] Wheel inspected: code under the package directory, and nothing shipped that shouldn't be.
- [ ] `twine check dist/*` passes.
- [ ] Installed into a clean environment and imported from a different working directory.
- [ ] Non-Python data files are present after install, if the package needs them.
- [ ] Tag matches the released version.
- [ ] The artifact is uploaded where consumers will look, not just built locally.
- [ ] The install path tested the way a consumer experiences it: anonymously, or with the token or index they will use.
- [ ] README install instructions match the source actually published to.
- [ ] `dist/`, `build/`, `.venv/` and `*.egg-info/` are in `.gitignore`.
