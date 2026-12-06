# Contributing

This project is actively maintained and frequently updated. If you'd like to contribute, you can submit issues or fork this repository.

## Running From Source

This project uses [uv](https://docs.astral.sh/uv/). Use this if you want to modify the tool or run the test suite:

```bash
git clone https://github.com/kckhchen/intaglio.git
cd intaglio
uv sync
```

`uv sync` creates `.venv` with the package (editable) and the dev tools, at the versions pinned in `uv.lock`. Prefix commands with `uv run`, or activate `.venv` yourself.

## Testing

This project uses `pytest` for testing. The tests are in the `tests` folder. After `uv sync`, run all tests with:

```bash
uv run pytest
# or uv run pytest --spec for spec reviews
```

To run a specific test file:

```bash
uv run pytest tests/test_process_images.py
```

To run the same formatting, lint and test checks as CI:

```bash
uv run make check
```

If you add or change a dependency, use `uv add` (or `uv add --dev`) so `uv.lock` stays in sync. CI fails when the lockfile is out of date.
