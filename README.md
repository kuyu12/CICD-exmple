# CI/CD Step by Step

Four small GitHub Actions lessons: commands, tests, Docker and Environment secrets.

GitHub repository: [kuyu12/CICD-exmple](https://github.com/kuyu12/CICD-exmple).

| Lesson | What it teaches | Start here |
|---|---|---|
| 01 | Run a command | [Hello Actions](01-hello/README.md) |
| 02 | Run Python tests on every PR | [Tests](02-tests/README.md) |
| 03 | Test, build Docker, save to GHCR | [Docker](03-docker/README.md) |
| 04 | Read an Environment secret | [Environment secrets](04-environment-secrets/README.md) |

## Where are the workflows?

```text
.github/workflows/
  01-hello.yml
  02-tests.yml
  03-docker.yml
  04-environment-secrets.yml
```

All four files stay at the repository root, inside `.github/workflows`.
GitHub reads workflows from this location, not from the lesson folders.

Lessons 2 and 3 each contain the same tiny app with three tests.
Run tests from the lesson folder. Lesson 4 demonstrates secrets directly.

## When do they run?

| Workflow | Push | PR | Manual |
|---|---|---|---|
| 01 - Hello | Every branch | Every PR | Yes |
| 02 - Tests | Every branch | Every PR | Yes |
| 03 - Docker | main | No | Yes, on main |
| 04 - Environment secrets | No | No | Yes |

Lesson 2 checks the app in `02-tests`.
Lesson 3 tests its app before building its image.
All workflows are independent, so a push to main starts lessons 1, 2 and 3.
Lesson 4 is manual to let you create its Environment secret first.

## Teach it in order

1. "GitHub can run a command for us."
2. "Now the command checks our code."
3. "Now we package the working app and store it."
4. "Now we give a job a secret from its GitHub Environment."

Use [TEACHING.md](TEACHING.md) for the live lesson.

## Run on GitHub

This folder is a local Git repository.
Its `origin` points to `https://github.com/kuyu12/CICD-exmple.git`.
When an account with write access is connected, push from this folder:

```powershell
git push -u origin main
```

You need write access and permission to add workflow files.
Then open **Actions** and follow [CHECKLIST.md](CHECKLIST.md).

Official references:
[GitHub Actions events](https://docs.github.com/en/actions/reference/workflows-and-actions/events-that-trigger-workflows),
[Docker publishing](https://docs.github.com/en/actions/tutorials/publish-packages/publish-docker-images),
[FastAPI testing](https://fastapi.tiangolo.com/tutorial/testing/).
