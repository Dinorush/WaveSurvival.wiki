Wave files contain a dictionary/object where the keys represent IDs for the wave data objects.

## Fields

<details>
  <summary><b>Spawns</b></summary>
A list of spawn data objects that determine how many and which enemies to spawn. Spawns occur in the order they appear. This system allows you to mix randomized enemy spawns with specific enemy spawns.

As a shorthand, an enemy ID can be used instead of a spawn data object to represent one specific enemy spawn.

See Spawn Fields for details.

- Type: List[Enemy ID | Spawn (object)]
</details>

<details>
  <summary><b>WaveHeader</b></summary>
The text to display when the wave is ongoing. Use [WAVE] to autofill the current wave number.

- Type: string | int (TextDataBlock ID)
- Default: "\<u>Current Wave\</u>\n\<color=orange>[WAVE]\</color>"
</details>

<details>
  <summary><b>ScreamSize</b></summary>
Size of the scream sound to play when the wave starts.

- Values: Small, Medium, Big
- Default: Small
</details>

<details>
  <summary><b>ScreamType</b></summary>
The type of scream sound to play when the wave starts.

- Values: Striker, Shooter, Birther, Shadow, Tank, Flyer, Immortal, Bullrush, Pouncer, Striker_Berserk, Shooter_Spread, None
- Default: Striker
</details>

### Spawn Fields

<details>
  <summary><b>Enemies</b></summary>
A list of enemies to randomly spawn from (with replacement). If Count is 0, one of each is spawned regardless of weight. Cost determines how many spawns the enemy consumes from the total Count when chosen.

- Type: List[Enemy ID | [Enemy ID, Weight] | [Enemy ID, Weight, Cost]]
  - Enemy ID: int
  - Weight: float
  - Cost: int
- Defaults
  - Weight: 1
  - Cost: 1
- Examples
  - [1, 2, 3]: Spawns any of enemy IDs 1, 2, 3
  - [1, [2, 0.5], [3, 0.1]]: Same as above, but 2 is less likely and 3 is much less likely.
  - [1, [2, 0.5, 2], [3, 0.1, 5]]: Same as above, but 2 consumes two spawns and 3 consumes five spawns.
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
  <summary><b>SubWaveMaxCount</b></summary>
Prevents this and future spawns from occurring until this many enemies are alive in the wave. Ignored if 0.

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
The chance to randomize which spawn location this and future spawns will use. *Note: The first spawn is always randomized.*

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