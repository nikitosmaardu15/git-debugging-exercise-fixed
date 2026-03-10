I used `git revert <commit>` to undo the commit that introduced incorrect content in `todo.txt`.
This creates a new commit that safely reverses the changes without rewriting the public history,
which is important because other developers might have already pulled the incorrect commit.

I did not use `git reset` because it would rewrite history and could cause problems for anyone else
working with this branch.