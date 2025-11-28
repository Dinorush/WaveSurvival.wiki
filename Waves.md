Determines which spawns are used during a wave and the order in which they appear.

- Type: object

## Fields

<details>
  <summary><b>Spawns</b></summary>
A list of spawn data objects. Spawns occur in the order they appear. This system allows you to mix randomized enemy spawns with specific enemy spawns.

- Type: [Spawn ID | Spawn Object](https://github.com/Dinorush/WaveSurvival/wiki/Spawns)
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