# Engineering Challenges

## 1. Timing rules as pure logic

**Problem:** a timing game is only fair if the rules are exact and repeatable.

**Approach:** cooker state, readings, difficulty, spawning and scoring are plain Dart, separate from the Flame rendering.

**Trade-off:** rendering has to translate logic events into effects.

**Outcome:** rules are unit tested without a running game.

## 2. Screens verified by rendered references

**Problem:** a game with many screens and languages breaks layouts easily.

**Approach:** golden tests render key screens and compare them with stored references.

**Trade-off:** references must be updated deliberately after design changes.

**Outcome:** visual regressions show up in the test run.

## 3. Tuning without shipping

**Problem:** difficulty often needs adjustment after people play.

**Approach:** game tuning is kept in one place and remote configuration is wired in.

**Trade-off:** defaults must stay playable offline.

**Outcome:** balance can be changed without restructuring the game.
