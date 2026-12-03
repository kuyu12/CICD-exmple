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

## 4. The image runs on another computer

Prepare the server using `04-deploy/README.md`.
Run lesson 4 manually, on main.

Point to each command: pull, remove, run, check.
Open the server URL. Show that the app runs on the server after Actions finishes.

If the last step is skipped, explain that the server is not connected yet.
If it fails, read that step's log; a successful build alone does not prove deployment.

## Finish with the whole story

```text
Code -> Tests -> Docker image -> Registry -> Server
```
