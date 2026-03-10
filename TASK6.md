### Task 6: Rebase and Sync

- Problem: The `feature/login` branch was behind `main`.
- Action taken: I rebased `feature/login` onto the latest `main` using:

```bash
git checkout feature/login
git rebase main