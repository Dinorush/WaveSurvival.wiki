Objectives files can contain a single objective object or a list of objective objects. The template file only generates with a single objective object.

## Fields

<details>
  <summary><b>Level</b></summary>
The level this objective applies to.

- Accepted Formats
  - Main Level Layout ID (int)
  - "TierIndex", e.g. "A1" or "E2"
</details>

<details>
  <summary><b>DimensionIndex</b></summary>
The dimension this objective applies to.

- Type: eDimensionIndex
- Default: "Reality"/0
</details>

<details>
  <summary><b>StartWave</b></summary>
Which wave to start at. Primarily for developers to speed up testing.

- Type: int
- Default: 1
</details>

<details>
  <summary><b>StartDelay</b></summary>
The amount of time in seconds before the first wave spawns. If 0, requires the host to start it manually.

- Type: float
- Default: 60
</details>

<details>
  <summary><b>StartEvent</b></summary>
Which warden objective event type triggers this wave objective (it need not exist). If "None"/0, starts immediately when entering the dimension.

- Type: eWardenObjectiveEventType
- Default: "None"/0
</details>

<details>
  <summary><b>StopEvent</b></summary>
Which warden objective event type stops this wave objective (it need not exist). Does not despawn enemies or trigger any warden events the skipped waves would have ran.

- Type: eWardenObjectiveEventType
- Default: "None"/0
</details>

<details>
  <summary><b>CompleteHeader</b></summary>
The text to display when the waves are complete.

- Type: string | int (TextDataBlock ID)
- Default: "\<u>All Waves Complete\</u>"
</details>

<details>
  <summary><b>SpawnPaths</b></summary>
A list of spawn paths that determine where enemies spawn. Enemies randomly pick from the last opened spawn location of every path. Spawn paths are sequential and only move one location at most when a door is opened.

- Path Element Format: ZoneIndex | [ZoneIndex, AreaIndex] | [ZoneIndex, AreaIndex, Layer]
  - A lone ZoneIndex or an AreaIndex of -1 uses the last area in the zone.
- Examples
  - [0, 1, 2, 3, 4]: Spawn in zone index 0 at its last area, then 1, 2, 3, and end at 4.
  - [0, [1, 1], [3, 0], [0, 1, 2]]: Spawn in the last area of zone 0, then the second area of zone 1, then the first area of zone 3, then end at the second area of in overload.

- Type: eWardenObjectiveEventType
- Default: "None"/0
</details>

<details>
  <summary><b>SpawnPaths</b></summary>
A list of spawn paths that determine where enemies spawn. Enemies randomly pick from the last opened spawn location of every path. Spawn paths are sequential and only move one location at most when a door is opened.

- Type: List[List[Path Element]]
- Path Element Format: ZoneIndex | [ZoneIndex, AreaIndex] | [ZoneIndex, AreaIndex, Layer]
  - A lone ZoneIndex or an AreaIndex of -1 uses the last area in the zone.
- Examples
  - [0, 1, 2, 3, 4]: Spawn in zone index 0 at its last area, then 1, 2, 3, and end at 4.
  - [0, [1, 1], [3, 0], [0, 1, 2]]: Spawn in the last area of zone 0, then the second area of zone 1, then the first area of zone 3, then end at the second area of in overload.

- Type: eWardenObjectiveEventType
- Default: "None"/0
</details>

<details>
  <summary><b>WaveSequences</b></summary>
A list of sequence objects that specify which waves to spawn and the events tied to each one. Waves occur in the order they appear. This system allows you to randomize the order of specific sets of waves.

- Type: List[WaveSequence (object)]
</details>

### WaveSequence Fields

<details>
  <summary><b>Waves</b></summary>
The wave to use, by ID. Alternatively accepts a list of waves, from which the waves are randomly chosen without replacement. The number of waves picked is determined by EventData; if the list runs out of options, it is refilled.

- Type: Wave ID | List[Wave ID | [Wave ID, Weight]]
  - Wave ID: int
  - Weight: float
- Examples
  - "Wave One": Only chooses "Wave One"
  - ["Wave One", "Wave One Alt"]: Picks randomly between the two waves.
  - ["Wave One", ["Secret Wave", 0.01]]: Picks randomly between "Wave One" and "Secret Wave", but "Secret Wave" has a much lower chance to be picked.
</details>

<details>
  <summary><b>EventData</b></summary>
A single object or a list of objects that defines events and timers for the wave(s). The number of EventData objects determines the number of waves pulled from Waves. Event datas are used in the order that they appear.

- Type: EventData (object) | List[EventData]
</details>

### EventData Fields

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