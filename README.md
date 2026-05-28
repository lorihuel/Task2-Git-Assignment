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