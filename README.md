Number Guessing Game Task 2

Initial Branch Structure

main: Stable production branch with the original number guessing game.
dev: Integration branch for combining features.
feature1: Adds quit behavior, improved feedback, and play-again behavior.
feature2: Adds maximum attempts, game-over state, and remaining-attempts display.
feature3: Adds a hint system after several guesses.
hotfix: Fixes the random number helper so the maximum value can be included.

Starting Branch Changes

dev adds a "Good luck!" message.
feature1 adds negative-number quit behavior and replay support.
feature2 adds max-attempt logic.
feature3 adds hints.
hotfix fixes Utils.randomInt.


Merge vs Rebase vs Squash vs Cherry-Pick

A merge combines changes from one branch into another and preserves the branch history. In this task, feature1 used a merge, so the history clearly shows where feature1 was brought together with dev.

A rebase moves a branch’s commits so they are replayed on top of another branch. In this task, feature2 was rebased onto dev, which made the history cleaner and more linear.

A squash combines several commits into one commit. In this task, feature3 originally had four messy commits, but they were squashed into one clean commit: "Add hint system to show proximity after 3 attempts."

A cherry-pick applies one specific commit from another branch without merging the entire branch. In this task, the hotfix commit was cherry-picked onto main, then main was merged back into dev.

Feature Branch History Observations

feature1 kept more visible branch history because it was merged. This made it easier to see where the branch came from.

feature2 had a cleaner history after rebasing because its commits were replayed on top of dev.

feature3 had the cleanest feature history because its four small commits were squashed into one meaningful commit before being added to dev.

When I Would Use Each Strategy

I would use merge when I want to preserve the full branch history.

I would use rebase when I am working alone on a feature branch and want a cleaner linear history.

I would use squash when a branch has many small or messy commits that should become one clear commit before merging.

I would use cherry-pick when I only need one specific fix from another branch, such as an urgent production hotfix.