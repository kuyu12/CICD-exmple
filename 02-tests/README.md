# 02 - Run tests

**Goal:** check application behavior automatically on every PR.

Open [02-tests.yml](../.github/workflows/02-tests.yml),
[app.py](app.py), and [test_app.py](test_app.py).

The workflow adds four steps to lesson 1:

1. Download the code with `actions/checkout`.
2. Install Python with `actions/setup-python`.
3. Install dependencies with `pip install`.
4. Run the tests with `pytest`.

There are three tests: the home response, the health response and an unknown URL.

## Run locally

From the repository root:

```powershell
cd 02-tests
python -m pip install -r requirements-dev.txt
python -m pytest -q
```

Expected result: `3 passed`.

To start the app: `python -m uvicorn app:app --port 8000`.
Open http://localhost:8000.

## Show a failing PR

After connecting GitHub, create a branch. In `test_app.py`, temporarily change
the expected message to `"This is wrong"`. Push and open a PR.
The test check turns red. Restore `"Hello, CI/CD!"` and push again.
The test check turns green.

Teaching sentence: "A test compares what we expected with what the app returned."

Next: [03 - Docker](../03-docker/README.md).
