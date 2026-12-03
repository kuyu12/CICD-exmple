# Local validation

Checked on December 3, 2026.

| Check | Result |
|---|---|
| Lesson 2 tests | 3 passed |
| Lesson 3 tests | 3 passed |
| Previous deployment app tests | 3 passed |
| Intentionally wrong expected value | Failed as expected: 1 failed, 2 passed |
| All four workflow files | Passed actionlint |
| Lesson 3 Docker build | Passed |
| Lesson 4 Docker build | Passed |
| Home and health requests to both containers | Passed |
| Local Markdown links | Valid |

The tests used a separate Python 3.13 environment.
Docker checks used local Linux containers.

The local repository's origin is:
`https://github.com/kuyu12/CICD-exmple.git`.

GitHub reports read-only access for the connected account, `Feather-Yair-Alon`.
At initial preparation, no push or GitHub run had been completed.
Since then, lessons 1 and 2 passed on GitHub; lesson 3 passed tests and build,
but publication was denied by GHCR in run 47113606790.
Remote deployment has not been verified.

## New lesson 4: Environment secrets

- The new workflow passed actionlint.
- With a local placeholder value, its shell step passed without printing the value.
- With an empty value, the step failed as expected.
- The new lesson's documentation links passed validation.

These local checks do not access GitHub Environment secrets.
The new workflow still needs to be pushed and run with the production Environment.
Use CHECKLIST.md for the live checks.
