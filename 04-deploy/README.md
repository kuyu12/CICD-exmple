# 04 - Deploy to a server

**Goal:** take the image from GitHub and start it on a Linux server.

This is the previous deployment reference. Its workflow has been removed.
The active lesson 4 is [Environment secrets](../04-environment-secrets/README.md).

This starts with the same test, build and push steps as lesson 3.
The last step connects to a server with SSH.

The remote commands are:

1. `docker pull`: download the image.
2. `docker rm -f`: remove the previous app container.
3. `docker run`: start the new app container.
4. `curl`: check that the app answers.

`|| true` allows the first deployment to continue if there is no previous container.
`set -e` stops on other failures.
The image tag includes the commit ID so this run deploys its own version.

## Prepare the server once

Use a Linux x86_64 server with Docker, curl and SSH on port 22.
The SSH user must be able to run `docker ps` without sudo.
GitHub's runner must be able to reach the server.

Create a dedicated SSH key on your computer:

```powershell
ssh-keygen -t ed25519 -f "$env:USERPROFILE\.ssh\cicd-demo"
```

Press Enter for an empty passphrase.
Add the public key from `cicd-demo.pub` to the server user's `~/.ssh/authorized_keys`.
The private key goes into a GitHub secret.

From the server's trusted console, get its host fingerprint:

```bash
ssh-keygen -lf /etc/ssh/ssh_host_ed25519_key.pub
```

Copy the value starting with `SHA256:`.

## Add GitHub settings

Under **Settings -> Secrets and variables -> Actions**, add these repository secrets:

| Secret | Value |
|---|---|
| `SERVER_HOST` | Server IP or hostname |
| `SERVER_USER` | Linux user |
| `SERVER_SSH_KEY` | Full private key, including BEGIN and END lines |
| `SERVER_FINGERPRINT` | Verified `SHA256:...` host fingerprint |

Under **Variables**, set `DEPLOY_ENABLED` to `true`.

The server also needs permission to download the image.
For a public demo, make the package public under its GitHub package settings
after the first build. Alternatively, log in to GHCR once on the server:

```bash
docker login ghcr.io -u YOUR_GITHUB_USERNAME
```

Use a classic token with `read:packages` and package access at the password prompt.

## Run the lesson

1. Select **Actions -> 04 - Deploy to a server -> Run workflow**.
2. Select main.
3. Wait for the last step to finish.
4. Open `http://YOUR_SERVER:8000` if the firewall allows port 8000.

If `DEPLOY_ENABLED` is missing, test/build/push still run, but the server step
shows **Skipped**. This does not count as a successful deployment.
For a private package, complete the server login before enabling deployment.

The previous container is stopped before the new one starts, so there is a short interruption.

Teaching sentence: "Push stores the image. Deploy runs that image on our server."
