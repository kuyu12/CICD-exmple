# 03 - Build and save a Docker image

**Goal:** package the app and save the package in GitHub.

Open [03-docker.yml](../.github/workflows/03-docker.yml) and [Dockerfile](Dockerfile).

This uses the same small app and tests as lesson 2. They are copied here so
you can run this lesson on its own.

The workflow tests this folder, then adds:

1. `docker/login-action`: sign in to GitHub Container Registry (GHCR).
2. `docker build`: create the image using the Dockerfile.
3. `docker push`: save the image in GHCR.

For this repository, the image is named `ghcr.io/kuyu12/cicd-exmple:lesson-3`.
The workflow gets the repository name from GitHub automatically.
The `tr` command changes letters to lowercase because Docker image names need lowercase.
`GITHUB_TOKEN` is provided by GitHub; you do not create that secret.

## Read the Dockerfile

- `FROM`: start with Python installed.
- `LABEL`: link the image to this GitHub repository.
- `WORKDIR`: choose the folder inside the image.
- `COPY`: copy a file into the image.
- `RUN`: install the app's dependencies during the build.
- `EXPOSE`: document the app's port.
- `CMD`: start the app when the container runs.

## Run locally

From this folder:

```powershell
docker build -t cicd-lesson-3 .
docker run --rm -p 8000:8000 cicd-lesson-3
```

Open http://localhost:8000. Stop with Ctrl+C.
Docker Desktop must be running in Linux containers mode.

After connecting GitHub, push to main or run this workflow manually on main.
Look for the image under your GitHub account's **Packages**.
Its tag is `lesson-3`; another successful run replaces that tag.

Teaching sentence: "Build creates the package. Push stores it in the registry."

## If docker push says denied

The workflow already requests `packages: write`. A successful login does not prove
that the workflow can publish a particular package.

If the package already exists, open your GitHub profile -> Packages -> cicd-exmple
-> Package settings -> Manage Actions access. Add `kuyu12/CICD-exmple` with Write access,
or check that it already has Write access. Then rerun the failed job.

The Dockerfile's source label links a newly published image to this repository.
An existing package may still require the access change above.
Making a package public controls who can read it; it does not grant write access.

Reference: [GitHub Container Registry permissions](https://docs.github.com/en/packages/working-with-a-github-packages-registry/working-with-the-container-registry).

Next: [04 - Deploy](../04-deploy/README.md).
