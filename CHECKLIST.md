# GitHub live check

Use this after the repository is connected.

- [ ] Push main with all four workflow files.
- [ ] Lesson 1 prints its hello message.
- [ ] Lesson 2 passes its three tests.
- [ ] A PR with an intentionally wrong expected value fails the test check.
- [ ] A new commit fixing that value turns the PR check green.
- [ ] Lesson 3 passes tests and publishes the lesson-3 image to GHCR.
- [ ] Create the production Environment.
- [ ] Add the fake DEMO_API_KEY under its Environment secrets.
- [ ] Push 04-environment-secrets.yml.
- [ ] Run lesson 4 manually on main.
- [ ] Confirm the success message appears without revealing the secret.
- [ ] Remove the fake secret and confirm the next run fails.
- [ ] Add it back and confirm the workflow passes.

GitHub Actions, package publication and Environment secrets are checked live here.
Local checks are recorded separately in VALIDATION.md.
