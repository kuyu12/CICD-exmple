# Teaching notes

Teach one lesson at a time. Keep the workflow open beside its application code.

## 1. A command runs

Open `.github/workflows/01-hello.yml`.

Point to `on`, `jobs`, `runs-on`, `steps` and `run`.
After GitHub is connected, run the workflow and find the hello message in the log.

Ask: "Which command did GitHub run?"
Expected answer: `echo`.

## 2. A test protects a PR

Open `02-tests/app.py`, then `02-tests/test_app.py`.
Run `python -m pytest -q` from `02-tests`.

Explain: a test sends a request and compares the response with the expected result.

After GitHub is connected:

1. Create a branch.
2. Change the expected message in one test to a wrong value.
3. Push and open a PR.
4. Show the red test result and its error message.
5. Fix the expected value and push again.
6. Show the green result.

Do not merge the intentionally broken test.
GitHub rules can require the test check before merging.

## 3. The app becomes an image

Open `03-docker/Dockerfile`.
Explain each line using that lesson's README.

Build and run it locally:

```powershell
cd 03-docker
docker build -t cicd-lesson-3 .
docker run --rm -p 8000:8000 cicd-lesson-3
```

Open http://localhost:8000. Stop with Ctrl+C.

Explain the difference:

- Image: the packaged app.
- Container: a running instance of that image.
- Registry: the place that stores images.

After GitHub is connected, run lesson 3 on main and show its package and tag.

## 4. A job receives an Environment secret

Open `.github/workflows/04-environment-secrets.yml`.
Create the `production` Environment and add the fake `DEMO_API_KEY`,
following `04-environment-secrets/README.md`.

Point to `environment: production`, then `secrets.DEMO_API_KEY`, then `env`.
Run the workflow manually and show the success message.
Remove the fake secret and show that another run fails. Add it back.

Explain: selecting the Environment gives the job access to its secrets.
The value stays out of the workflow file and is not printed in the log.

## Finish with the whole story

```text
Code -> Tests -> Docker image -> Registry
GitHub Environment -> Secret -> Job
```
