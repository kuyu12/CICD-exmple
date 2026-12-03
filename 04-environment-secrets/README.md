# 04 - Environment secrets

**Goal:** give a workflow a secret from a specific GitHub Environment.

Open [04-environment-secrets.yml](../.github/workflows/04-environment-secrets.yml).
This example reads one secret and checks that it exists.

## 1. Create the Environment

Open the [repository settings](https://github.com/kuyu12/CICD-exmple/settings/environments):

1. Select **Settings -> Environments**.
2. Select **New environment**.
3. Enter `production`.
4. Select **Configure environment**.

## 2. Add an Environment secret

Inside `production`:

1. Under **Environment secrets**, select **Add environment secret**.
2. Name it `DEMO_API_KEY`.
3. For this lesson, use the fake value `classroom-demo-key`.
4. Save it.

Create it inside the Environment. Leave any repository secret named
`DEMO_API_KEY` unset for this exercise, so the example clearly demonstrates
an Environment secret.

## 3. Read the important lines

```yaml
environment: production
```

This job uses the `production` Environment and can access its secrets.
The Environment is selected on the **job**, not on an individual step.

```yaml
env:
  API_KEY: ${{ secrets.DEMO_API_KEY }}
```

GitHub reads `DEMO_API_KEY` and passes it to the step as an environment
variable named `API_KEY`.

The two uses of "environment" are different:

| Setting | Meaning |
|---|---|
| `environment: production` | Select a GitHub Environment |
| `env: API_KEY: ...` | Give a variable to the running command |

The shell checks whether `API_KEY` is empty. It prints a success message
only when the value is present. The secret value itself is never printed.
This lesson checks secret availability; it does not call an external API.

## 4. Run it

After pushing the new workflow to GitHub:

1. Open **Actions -> 04 - Environment secrets**.
2. Select **Run workflow**.
3. Select `main` and start it.
4. Open the **Read a secret from production** step.

Expected output:

```text
The environment secret is available.
```

## 5. Show a failure

Remove the fake Environment secret and run the workflow again.
It fails with:

```text
Missing DEMO_API_KEY. Add it to the production environment.
```

Add it back and run again. The workflow passes.
If it still passes after removing the Environment secret, check whether
a repository or organization secret with the same name is available.

## Optional: approve a job before it starts

In the `production` Environment, add a **Required reviewer**.
The job then waits for approval before it can access the secret.
The repository owner configures this setting.

Teaching sentence: "The job selects an Environment, and GitHub gives it
the secrets saved in that Environment."

Official reference: [GitHub Environments](https://docs.github.com/en/actions/how-tos/deploy/configure-and-manage-deployments/manage-environments).
