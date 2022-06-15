# Pattern methods
All patterns share the following methods which can be used to manipulate them and get information from them. Furthermore, most methods return self which allows for easy chaining of methods leading to a clean interface.

### Main methods

<details>
  <summary><code>.play([fadeInTimer])</code></summary>

  Returns: self.  

  | Name      | Datatype    | Description |
  | ----------| ----------- | ----------  |
  | fadeInTimer| real            | Time(in ms) needed for gain to reach 1.            |

Note: `.play()` method cannot be used on sounds which are currently stopping.

</details>



<details>
  <summary><code>.pause([fadeOutTimer])</code></summary>

  Returns: self.  

  | Name      | Datatype    | Description |
  | ----------| ----------- | ----------  |
  | fadeOutTimer| real            | Time(in ms) needed for gain to reach 0 and for the sound to pause            |

Note: `.pause()` method cannot be used on sounds which are currently stopping.

</details>


<details>
  <summary><code>.stop([fadeOutTimer])</code></summary>

  Returns: self.  

  | Name      | Datatype    | Description |
  | ----------| ----------- | ----------  |
  | fadeOutTimer| real            | Time(in ms) needed for gain to reach 0 and for the sound to stop            |

</details>

### Getters

<details>
  <summary><code>.getSoundIndex()</code></summary>

  Returns: real, GM asset index of the sound used by this struct(or in case of multiple sound indexes being used, it returns the currently active one).  

  | Name      | Datatype    | Description |
  | ----------| ----------- | ----------  |
  | None      |             |             |

</details>

<details>
  <summary><code>.isPlaying()</code></summary>

  Returns: bool, whether the sound is currently playing.

  | Name      | Datatype    | Description |
  | ----------| ----------- | ----------  |
  | None      |           |             |

</details>

<details>
  <summary><code>.isPaused()</code></summary>

  Returns: bool, whether the sound is currently paused.

  | Name      | Datatype    | Description |
  | ----------| ----------- | ----------  |
  | None      |           |             |

</details>

<details>
  <summary><code>.getTrackLen()</code></summary>

  Returns: real, the track length(in ms) of the currently playing audio asset.

  | Name      | Datatype    | Description |
  | ----------| ----------- | ----------  |
  | None      |           |             |

</details>

<details>
  <summary><code>.getTrackPos()</code></summary>

  Returns: real, the current track position(in ms) of the currently playing audio asset.

  | Name      | Datatype    | Description |
  | ----------| ----------- | ----------  |
  | None      |           |             |

</details>

<details>
  <summary><code>.getGain()</code></summary>

  Returns: real, the gain of current sound, can be edited with `.setGain()`

  | Index      | Datatype    | Description |
  | ----------| ----------- | ----------  |
  | None      |           |             |

</details>

<details>
  <summary><code>.getPitch()</code></summary>

  Returns: real, the pitch of the sound.

  | Index      | Datatype    | Description |
  | ----------| ----------- | ----------  |
  | None      |           |             |

</details>

<details>
  <summary><code>.getWorldPos()</code></summary>

  Returns: array, the coordinates of the audio emitter playing this audio.

  | Index      | Datatype    | Description |
  | ----------| ----------- | ----------  |
  | [0]      |real          |The x coordinate of the audio emitter            |
  | [1]      |real          |The y coordinate of the audio emitter            |
  | [2]      |real          |The z coordinate of the audio emitter            |

Note: this function will only work if the user has used the `.setEmitterInfo()` method prior to calling this method.

</details>

<details>
  <summary><code>.getFalloff()</code></summary>

  Returns: array, the falloff parameters of the audio emitter playing this sound

  | Index      | Datatype    | Description |
  | ----------| ----------- | ----------  |
  | [0]      |real          |The falloff reference distance            |
  | [1]      |real          |The falloff maximum distance            |
  | [2]      |real          |The falloff factor           |

Note: this function will only work if the user has used `.setEmitterInfo()` prior to calling this method.
</details>

### Setters

<details>
  <summary><code>.setGain(gain)</code></summary>

  Returns: self

  | Name      | Datatype    | Description |
  | ----------| ----------- | ----------  |
  | gain      |real          |The desired gain of the sound, modifies the `baseGain` inside the struct .          |

</details>

<details>
  <summary><code>.setTrackPos(time)</code></summary>

  Returns: self

  | Name      | Datatype    | Description |
  | ----------| ----------- | ----------  |
  | time      |real          |The time(in ms) to set the track position to.            |

</details>

<details>
  <summary><code>.setPitch(pitch)</code></summary>

  Returns: self

  | Name      | Datatype    | Description |
  | ----------| ----------- | ----------  |
  | pitch|real          |The desired pitch of the sound.          |

</details>

<details>
  <summary><code>.setEmitterInfo(x, y, [z], [falloffRefDist], [falloffMaxDist], [falloffFactor])</code></summary>

  Returns: self

  | Name      | Datatype    | Description |
  | ----------| ----------- | ----------  |
  | x      |real          |The x coordinate to set the audio emitter to            |
  | y      |real          |The y coordinate to set the audio emitter to            |
  | z      |real          |Optional, the z coordinate to set the audio emitter to, defaults to 0            | 
  | falloffRefDist      |real          |Optional, the falloff reference distance relative to the listener, defaults to PHONIX_DEFAULT_FALLOFF_REFERENCE          | 
  | falloffMaxDist      |real          |Optional, the maximum falloff distance relative to the listener, defaults to PHONIX_DEFAULT_FALLOFF_MAX           | 
  | falloffFactor      |real          |Optional, the falloff factor, defaults to PHONIX_DEFAULT_FALLOFF_FACTOR            | 

Note: for more information on how falloff works, see [here](https://manual-en.yoyogames.com/#t=GameMaker_Language%2FGML_Reference%2FAsset_Management%2FAudio%2FAudio_Emitters%2Faudio_emitter_falloff.htm&rhsearch=falloff&rhhlterm=falloff)

Note 2: The default falloff parameters can be configured with the following parameters: `PHONIX_DEFAULT_FALLOFF_REFERENCE`, `PHONIX_DEFAULT_FALLOFF_MAX` and `PHONIX_DEFAULT_FALLOFF_FACTOR`, which can be configured in the [`PhonixConfig()`](https://github.com/Andre-404/Phonix/wiki/System#phonixconfig) script.

</details>
