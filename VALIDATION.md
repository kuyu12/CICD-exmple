# Local validation

Checked on December 3, 2026.

| Check | Result |
|---|---|
| Lesson 2 tests | 3 passed |
| Lesson 3 tests | 3 passed |
| Lesson 4 tests | 3 passed |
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
No push, GitHub Actions run, GHCR publication or remote deployment has been completed.
Use CHECKLIST.md for those live checks after write access is available.
