Used by [Waves](https://github.com/Dinorush/WaveSurvival/wiki/Waves). Determines how many and which enemies to spawn. As a shorthand, an enemy ID can be used instead of an object to represent one specific enemy spawn.

- Type: Enemy ID | object

## Fields

<details>
  <summary><b>Enemies</b></summary>
The list of enemies to randomly spawn from (with replacement). If Count is 0, one of each is spawned regardless of weight/cost.

- Type: [Enemies List](https://github.com/Dinorush/WaveSurvival/wiki/Enemies)
</details>

<details>
  <summary><b>Count</b></summary>
The number of enemies to randomly spawn using the Enemies list. If 0, spawns one of each enemy in the list, regardless of weight/cost.

- Type: int
- Default: 0
</details>

<details>
  <summary><b>SpawnRate</b></summary>
How many enemies are spawned per second.

- Type: float
- Default: 20
</details>

<details>
  <summary><b>SpawnInterval</b></summary>
The amount of spawns (including cost) allowed for an interval. Used by other interval fields.

- Type: int
- Default: 0
</details>

<details>
  <summary><b>SpawnDelayOnInterval</b></summary>
Delay in seconds that this and future spawns are paused for once the SpawnInterval is reached.

- Type: float
- Default: 0
</details>

<details>
  <summary><b>RandomDirectionChanceOnInterval</b></summary>
The chance to randomize which spawn location this and future spawns will use once the SpawnInterval is reached.

- Type: float
- Default: 0
</details>

<details>
  <summary><b>SubWaveMaxCount</b></summary>
Prevents this and future spawns from occurring until fewer than this many enemies are alive in the wave. Ignored if 0.

- Type: int
- Default: 0
</details>

<details>
  <summary><b>SubWaveDelay</b></summary>
Prevents this and future spawns from occurring until this many seconds have passed since the previous spawn.

- Type: float
- Default: 0
</details>

<details>
  <summary><b>RandomDirectionChance</b></summary>
The chance to randomize which spawn location this and future spawns will use. The first spawn of a wave is always randomized.

- Type: float
- Default: 0
</details>

<details>
  <summary><b>EventsOnSubWaveStart</b></summary>
A list of warden objective events to execute when this spawn occurs.

- Type: List[WardenObjectiveEvent]
</details>

<details>
  <summary><b>SubWaveScreamSize</b></summary>
Size of the scream sound to play when this spawn occurs.

- Values: Small, Medium, Big
- Default: Small
</details>

<details>
  <summary><b>SubWaveScreamType</b></summary>
The type of scream sound to play when this spawn occurs.

- Values: Striker, Shooter, Birther, Shadow, Tank, Flyer, Immortal, Bullrush, Pouncer, Striker_Berserk, Shooter_Spread, None
- Default: None
</details>

<details>
  <summary><b>SpawnLocations</b></summary>
A list of spawn locations that determine where enemies for this wave spawn, overriding the Main SpawnPath and Event SpawnLocations. Spawns randomly pick from the list.

- Type: List[Path Element]
- Path Element Format: ZoneIndex | [ZoneIndex, AreaIndex] | [ZoneIndex, AreaIndex, Layer]
  - A lone ZoneIndex or an AreaIndex of -1 uses the last area in the zone.
- Examples
  - [0, 1, 2, 3, 4]: Randomly spawn in the last areas of zone 0, 1, 2, 3, or 4.
  - [0, [1, 1], [3, 0], [0, 1, 2]]: Randomly spawn in the last area of zone 0, the second area of zone 1, the first area of zone 3, or the second area of Secondary zone 0.
</details>

<details>
  <summary><b>SpawnDistance</b></summary>
Distance in rooms away that waves try to spawn at, starting from SpawnPath. Overrides Main and Event SpawnDistance if not null. Specifically, waves pick a spawn point based on SpawnPath or SpawnLocation, then move closer if the room distance is above this number.

- Type: int | null
- Default: null
</details>

<details>
  <summary><b>HideFromTotalCount</b></summary>
Hides this spawn from the total enemy count until its enemies actually spawn.

- Type: bool
- Default: false
</details>