Used in [Main](https://github.com/Dinorush/WaveSurvival/wiki/Main) for a wave. Determines the timer for the wave on start/end, warden events to run on start/end, and supplies to grant on end.

## Fields

<details>
  <summary><b>EventsOnWaveStart</b></summary>
A list of warden objective events to execute when the wave starts.

- Type: List[WardenObjectiveEvent]
</details>

<details>
  <summary><b>EventsOnWaveEnd</b></summary>
A list of warden objective events to execute when the wave ends.

- Type: List[WardenObjectiveEvent]
</details>

<details>
  <summary><b>SpawnLocations</b></summary>
A list of spawn locations that determine where enemies for this wave spawn, overriding the Main SpawnPath. Spawns randomly pick from the list.

- Type: List[Path Element]
- Path Element Format: ZoneIndex | [ZoneIndex, AreaIndex] | [ZoneIndex, AreaIndex, Layer]
  - A lone ZoneIndex or an AreaIndex of -1 uses the last area in the zone.
- Examples
  - [0, 1, 2, 3, 4]: Randomly spawn in the last areas of zone 0, 1, 2, 3, or 4.
  - [0, [1, 1], [3, 0], [0, 1, 2]]: Randomly spawn in the last area of zone 0, the second area of zone 1, the first area of zone 3, or the second area of Secondary zone 0.
</details>

<details>
  <summary><b>SpawnDistance</b></summary>
Distance in rooms away that waves try to spawn at, starting from SpawnPath. Overrides Main SpawnDistance if not null. Specifically, waves pick a spawn point based on SpawnPath or SpawnLocation, then move closer if the room distance is above this number.

- Type: int | null
- Default: null
</details>

<details>
  <summary><b>TimeToNextOnStart</b></summary>
Time in seconds until the next wave is forcibly started. If 0, the next wave will never be forced. This wave will not execute EventsOnWaveEnd until all its enemy spawns are killed.

- Type: float
- Default: 0
</details>

<details>
  <summary><b>TimeToNextOnEnd</b></summary>
Time in seconds until the next wave is forcibly started after this wave ends. If 0, the next wave will never be forced. This time can never exceed the time left over from TimeToNextOnStart, if also used.

- Type: float
- Default: 60
</details>

<details>
  <summary><b>EndOnAllWavesEnd</b></summary>
Prevents this wave from ending until all previous waves have ended. Useful for boss waves to force the players to clean up all remaining enemies.

- Type: bool
- Default: false
</details>

<details>
  <summary><b>HealthGainOnEnd</b></summary>
Heals all players by this fraction of their health when the wave ends (e.g. 0.2 = 20% heal).

- Type: float
- Default: 0
</details>

<details>
  <summary><b>MainAmmoGainOnEnd</b></summary>
Refills all players' main weapon ammo by this fraction of their reserves, using ammo pack values (e.g. 0.2 = 1 ammopack use).

- Type: float
- Default: 0
</details>

<details>
  <summary><b>SpecialAmmoGainOnEnd</b></summary>
Refills all players' special weapon ammo by this fraction of their reserves, using ammo pack values (e.g. 0.2 = 1 ammopack use).

- Type: float
- Default: 0
</details>

<details>
  <summary><b>ToolAmmoGainOnEnd</b></summary>
Refills all players' tool ammo by this fraction of their reserves, using tool pack values (e.g. 0.2 = 1 tool pack use).

- Type: float
- Default: 0
</details>