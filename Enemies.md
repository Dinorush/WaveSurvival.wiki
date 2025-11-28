Used by [Spawns](https://github.com/Dinorush/WaveSurvival/wiki/Spawns). A list of enemies to pull from. Each entry can additionally be given a weight that determines how likely it is to spawn and a cost that determines how many spawns it consumes.

- Type: List[Enemy ID | [Enemy ID, Weight] | [Enemy ID, Weight, Cost]]
  - Enemy ID: int
  - Weight: float
  - Cost: int
- Defaults
  - Weight: 1
  - Cost: 1
- Examples
  - [1, 2, 3]: Spawns any of enemy IDs 1, 2, 3.
  - [1, [2, 0.5], [3, 0.1]]: Same as above, but 2 is less likely and 3 is much less likely.
  - [1, [2, 0.5, 2], [3, 0.1, 5]]: Same as above, but 2 consumes two spawns and 3 consumes five spawns.