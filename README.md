# Git Undo Mistake Demo
I intentionally made a wrong commit and undid it using `git revert`.



I used revert over reset because:

`git revert` is safe for shared branches because it does not rewrite history.
It creates a new commit that reverses the changes, making the mistake traceable.