# Release torchft

This process publishes the stable `torchft` package to [PyPI](https://pypi.org/project/torchft/) and creates a matching GitHub release. Nightly releases use the `torchft-nightly` package.

## Access

The releaser needs:

1. Owner or maintainer access to the `torchft` PyPI project.
2. A local project-scoped PyPI token available to Twine.
3. Permission to create tags and releases in `meta-pytorch/torchft`.

Never reuse the nightly token for stable releases or print a token in shell history or logs.

## Prepare

1. Confirm `main` is current and required CI is green.
2. Choose the next [PEP 440](https://packaging.python.org/en/latest/specifications/version-specifiers/) version. Use semantic versioning: patch for compatible fixes, minor for new or breaking pre-1.0 behavior, and major after 1.0.
3. Update the version in `Cargo.toml`.
4. Match torch's Python support. torchft must ship a wheel for every CPython version that the latest stable torch release ships wheels for, and must not drop a version that an older supported torch release still covers. List torch's versions with:

   ```bash
   curl -s https://pypi.org/pypi/torch/json | jq -r '.info.requires_python, (.urls[].filename | capture("-(?<t>cp3[0-9]+)-").t)' | sort -uV
   ```

   Keep `requires-python` in `pyproject.toml`, the build loop below and `.github/workflows/nightly.yaml` in sync with that list. New Python versions need a `pyo3` release that supports them; bump `pyo3` in `Cargo.toml` if the wheel build fails with "newer than PyO3's maximum supported version".
5. Write release notes for breaking changes since the last tag (removed APIs, lighthouse/manager compatibility, dropped Python versions, renamed log fields). `--generate-notes` lists only PR titles.
6. Open and merge a release PR. Its test plan must include unit tests, Rust tests, lint, package build, and `twine check`.

Before merging, verify locally:

```bash
uv venv --python 3.12 --managed-python
uv pip install -e '.[dev]'
uv run pytest -v --reruns 3 --reruns-delay 5
cargo test -v
cargo +nightly fmt --check
docker build --progress=plain -t torchft-maturin .
docker run --rm -v "$(pwd):/io" -t torchft-maturin build --release --out dist --interpreter 3.12
uvx --python 3.13 --from twine twine check --strict dist/*
```

## Build

After the release PR is on `main`, use a clean checkout of that commit:

```bash
VERSION=0.3.0  # release version
git switch main
git pull --ff-only
test "$(sed -n 's/^version = "\([^"]*\)"/\1/p' Cargo.toml | head -1)" = "$VERSION"
test -z "$(git status --porcelain)"
test ! -e dist
docker build --progress=plain -t torchft-maturin .
docker run --rm -v "$(pwd):/io" -t torchft-maturin sdist --out dist
for python in 3.10 3.11 3.12 3.13 3.14 3.15; do
  docker run --rm -v "$(pwd):/io" -t torchft-maturin build --release --out dist --interpreter "$python"
done
uvx --python 3.13 --from twine twine check --strict dist/*
```

Inspect filenames and metadata before the irreversible upload:

```bash
ls -lh dist/
unzip -p "dist/torchft-${VERSION}-cp312-"*.whl "torchft-${VERSION}.dist-info/METADATA" | sed -n '1,40p'
```

## Publish

```bash
git tag -a "v$VERSION" -m "torchft $VERSION"
git push origin "v$VERSION"
uvx --python 3.13 --from twine twine upload --skip-existing dist/*
gh release create "v$VERSION" dist/* --repo meta-pytorch/torchft --notes-file release-notes.md --generate-notes --verify-tag --title "torchft $VERSION"
```

`release-notes.md` holds the breaking-change notes from Prepare; `gh` puts it above the generated notes. `--skip-existing` makes an upload retry safe after a partial failure. Never reuse a version for changed files.

## Verify

1. Check the [PyPI release](https://pypi.org/project/torchft/) and [GitHub releases](https://github.com/meta-pytorch/torchft/releases).
2. Install from PyPI in a clean environment:

   ```bash
   VERSION=0.3.0  # release version
   uv venv /tmp/torchft-release-check --python 3.12 --managed-python
   uv pip install --python /tmp/torchft-release-check/bin/python "torchft==$VERSION"
   uv run --no-project --python /tmp/torchft-release-check/bin/python python -c 'import torchft; print(torchft.__file__)'
   ```

3. Run `torchft_lighthouse --help` from that environment. Repeat steps 2–3 with the oldest and newest supported Python.
4. Confirm the release notes and attached files match the PyPI version.

## Bad release

PyPI files and versions are immutable. Do not overwrite them. Yank a broken release in PyPI, fix forward with a new patch version, and mark the GitHub release as withdrawn. Rotate `PYPI_TOKEN` immediately if it may have leaked.
