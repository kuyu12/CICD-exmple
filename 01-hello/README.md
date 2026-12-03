# 01 - Hello Actions

**Goal:** see a command run on GitHub's computer.

Open [01-hello.yml](../.github/workflows/01-hello.yml).

1. `on` says when the workflow starts.
2. `jobs` lists the work.
3. `runs-on: ubuntu-latest` selects GitHub's Linux computer.
4. `steps` lists commands in order.
5. `run` executes the echo command.

After connecting the repository to GitHub, make a push or select
**Actions -> 01 - Hello Actions -> Run workflow**.

Expected log:

```text
Hello from GitHub Actions!
```

Teaching sentence: "When an event happens, GitHub runs our commands."

Next: [02 - Run tests](../02-tests/README.md).





