# Sound player methods
When either `PhonixPlay()` or `PhonixTransitio()` functions are used, they will return a sound player struct, below are the available public methods of that struct:

Note: **No method** outside of `.IsFinished()` will work if the sound is marked a **finished**.

### Getters

<details>
  <summary><code>.IsFinished()</code></summary>

  Returns: bool, whether the sound is marked as `finished`, meaning that it's safe to discard a reference to this struct.  

  | Name      | Datatype    | Description |
  | ----------| ----------- | ----------  |
  | None      |           |             |

</details>

<details>
  <summary><code>.IsStopping()</code></summary>

  Returns: bool, whether the sound is marked as currently stopping.

  | Name      | Datatype    | Description |
  | ----------| ----------- | ----------  |
  | None      |           |             |

Once a sound enters the `stopping` state, it **cannot** be canceled, and when done will be marked as finished.

Note: a sound can't be both `stopping` and `finished` at the same time.

</details>

<details>
  <summary><code>.Is3D()</code></summary>

  Returns: bool, whether the sound is marked as 3D, meaning that 3D functions will work on it.

  | Name      | Datatype    | Description |
  | ----------| ----------- | ----------  |
  | None      |           |             |

</details>

<details>
  <summary><code>.IsPaused()</code></summary>

  Returns: bool, whether the sound is marked as paused, meaning it's currently not playing.

  | Name      | Datatype    | Description |
  | ----------| ----------- | ----------  |
  | None      |           |             |

</details>

<details>
  <summary><code>.GetLength()</code></summary>

  Returns: real, the track length(in seconds) of the currently playing audio asset.

  | Name      | Datatype    | Description |
  | ----------| ----------- | ----------  |
  | None      |           |             |

</details>

<details>
  <summary><code>.GetTrackPosition()</code></summary>

  Returns: real, the current track position(in seconds) of the currently playing audio asset.

  | Name      | Datatype    | Description |
  | ----------| ----------- | ----------  |
  | None      |           |             |

</details>

<details>
  <summary><code>.GetPosition()</code></summary>

  Returns: array, the coordinates of the audio emitter playing this audio.

  | Index      | Datatype    | Description |
  | ----------| ----------- | ----------  |
  | [0]      |real          |The x coordinate of the audio emitter            |
  | [1]      |real          |The y coordinate of the audio emitter            |
  | [2]      |real          |The z coordinate of the audio emitter            |

Note: this function will only work if the sound is marked as 3D.

</details>

<details>
  <summary><code>.GetGain()</code></summary>

  Returns: real, the gain of current sound, can be edited with `.SetGain()`

  | Index      | Datatype    | Description |
  | ----------| ----------- | ----------  |
  | None      |           |             |

</details>

<details>
  <summary><code>.GetOutputGain()</code></summary>

  Returns: real, the gain of the sound after the fade, group gain and master gain have been applied to it.

  | Index      | Datatype    | Description |
  | ----------| ----------- | ----------  |
  | None      |           |             |

 Note: the output gain is calculated this way: `base gain` * `fade in/out` * `group gain`(if its being applied) * `master gain` * `audio asset gain`.
</details>

<details>
  <summary><code>.GetPitch()</code></summary>

  Returns: real, the pitch of the sound.

  | Index      | Datatype    | Description |
  | ----------| ----------- | ----------  |
  | None      |           |             |

</details>



<details>
  <summary><code>.GetSoundIndex()</code></summary>

  Returns: integer, the unique sound index of the currently playing sound.

  | Index      | Datatype    | Description |
  | ----------| ----------- | ----------  |
  | None      |           |             |

</details>

<details>
  <summary><code>.GetAssetIndex()</code></summary>

  Returns: integer, asset index of the currently playing sound.

  | Index      | Datatype    | Description |
  | ----------| ----------- | ----------  |
  | None      |           |             |

</details>

<details>
  <summary><code>.Getfalloff()</code></summary>

  Returns: array, the falloff parameters of the audio emitter playing this sound

  | Index      | Datatype    | Description |
  | ----------| ----------- | ----------  |
  | [0]      |real          |The falloff reference distance            |
  | [1]      |real          |The falloff maximum distance            |
  | [2]      |real          |The falloff factor           |

The default falloff parameters can be configured with the following parameters: `PHONIX_DEFAULT_FALLOFF_REFERENCE`, `PHONIX_DEFAULT_FALLOFF_MAX` and `PHONIX_DEFAULT_FALLOFF_FACTOR`, which can be configured in the [`PhonixConfig()`](https://github.com/Andre-404/Phonix/wiki/System#phonixconfig) script.

Note: this function will only work if the sound is marked as 3D.
</details>

### Setters

<details>
  <summary><code>.SetTrackPosition(time)</code></summary>

  Returns: N/A

  | Name      | Datatype    | Description |
  | ----------| ----------- | ----------  |
  | time      |real          |The time(in seconds) to set the track position to            |

</details>

<details>
  <summary><code>.SetPosition(x, y, [z])</code></summary>

  Returns: N/A

  | Name      | Datatype    | Description |
  | ----------| ----------- | ----------  |
  | x      |real          |The x coordinate to set the audio emitter to            |
  | y      |real          |The y coordinate to set the audio emitter to            |
  | z      |real          |Optional, the z coordinate to set the audio emitter to, defaults to 0            | 

Note: this function will only work if the sound is marked as 3D.

</details>

<details>
  <summary><code>.SetFalloff(falloff_ref, falloff_max, falloff_factor)</code></summary>

  Returns: N/A

  | Name      | Datatype    | Description |
  | ----------| ----------- | ----------  |
  | falloff_ref      |real          |The falloff reference distance of the emitter           |
  | falloff_max      |real          |The falloff maximum distance of the emitter            |
  | falloff_factor      |real          |The falloff factor of the emitter            | 

Note: this function will only work if the sound is marked as 3D.

</details>

<details>
  <summary><code>.SetGainTarget(gainTarget, gainRate, [applyGroupGain])</code></summary>

  Returns: N/A

  | Name      | Datatype    | Description |
  | ----------| ----------- | ----------  |
  | gainTarget      |real          |The desired gain of the sound, modifies the `base gain` inside the struct           |
  | gainRate      |real          |The maximum permitted gain change per frame            |
  | applyGroupGain      |bool          |Optional, whether to apply group gain(if the sound is part of any group), defaults to `true`| 

Sets the target for gain, it will tween towards the `gainTarget` at a maximum value of `gainRate` every frame.

Note: The gain of the sound is calculated like this: `base gain` * `fade in/out` * `group gain`(if its being applied) * `master gain` * `audio asset gain`.

</details>

<details>
  <summary><code>.SetGain(gain)</code></summary>

  Returns: N/A

  | Name      | Datatype    | Description |
  | ----------| ----------- | ----------  |
  | gain      |real          |The desired gain of the sound, modifies the `base gain` inside the struct           |

Unlike `.SetGainTarget()`, this function will immediately set the gain of the sound.

</details>

<details>
  <summary><code>.SetPitchTarget(pitchTarget, pitchRate)</code></summary>

  Returns: N/A

  | Name      | Datatype    | Description |
  | ----------| ----------- | ----------  |
  | pitchTarget      |real          |The desired pitch of the sound, modifies the `pitch` inside the struct           |
  | pitchRate     |real          |The maximum permitted gain change per frame            |

Sets the target for pitch, it will tween towards the `pitchTarget` at a maximum value of `pitchRate` every frame.

</details>

<details>
  <summary><code>.SetPitch(pitch)</code></summary>

  Returns: N/A

  | Name      | Datatype    | Description |
  | ----------| ----------- | ----------  |
  | pitch      |real          |The desired pitch of the sound, modifies the `pitch` inside the struct           |

Unlike `.SetPitchTarget()`, this function will immediately set the pitch of the sound.

</details>