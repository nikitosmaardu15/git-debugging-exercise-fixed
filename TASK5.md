### Task 5: Remove Leaked Secrets

- Problem: API key was hardcoded in `secrets.txt`.
- Action taken: Removed the key from the file and added a placeholder comment.
- Preventive measure: Added `secrets.txt` to `.gitignore`.
- Production approach:
    1. Rotate the leaked key immediately.
    2. Remove it from Git history with `git filter-repo` or similar tools.
    3. Use environment variables or secret managers instead of committing keys.