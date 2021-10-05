# Audio Management

### `PhonixPlay(pattern, priority, [x], [y], [z], [falloff_ref], [falloff_max], [falloff_factor])`
  Returns: a [sound player struct](https://github.com/Andre-404/Phonix/wiki/Sound-player-struct#sound-player-methods).

  | Name      | Datatype    | Description |
  | ----------| ----------- | ----------  |
  | pattern      |[pattern](https://github.com/Andre-404/Phonix/wiki/Pattern-creation#patterns)|The pattern to play                    |
  | priority      |integer             |The priority of the sound you wish to play                                                   |
  | x      |real             |Optional, the x coordinate of the audio emitter, defaults to **0**    |
  | y      |real             |Optional, the y coordinate of the audio emitter, defaults to **0** |
  | z      |real  |Optional, the z coordinate of the audio emitter, defaults to **0**      |
  | falloff_ref      |real             |Optional, the falloff reference distance of the audio emitter, defaults to `PHONIX_DEFAULT_FALLOFF_REFERENCE`     |
  | falloff_max      |real             |Optional, the falloff maximum distance of the audio emitter, defaults to `PHONIX_DEFAULT_FALLOFF_MAX` |
  | falloff_factor      |real  |Optional, the falloff factor of the audio emitter, defaults to `PHONIX_DEFAULT_FALLOFF_FACTOR`                         |

Note: you can also provide a gms2 audio asset index instead of a pattern and a `single` pattern will be generated automatically and played.


### `PhonixTransition(soundID, next_pattern, priority, [x], [y], [z], [falloff_ref], [falloff_max], [falloff_factor])`
  Returns: a [sound player struct](https://github.com/Andre-404/Phonix/wiki/Sound-player-struct#sound-player-methods).

  | Name      | Datatype    | Description |
  | ----------| ----------- | ----------  |
  | soundID| [sound player struct](https://github.com/Andre-404/Phonix/wiki/Sound-player-struct#sound-player-methods) | The sound player struct you wish to stop  |
  | nextPattern      |[pattern](https://github.com/Andre-404/Phonix/wiki/Pattern-creation#patterns)|The pattern to play after `soundID` has stopped                    |
  | priority      |integer             |The priority of the sound you wish to play                                                   |
  | x      |real             |Optional, the x coordinate of the audio emitter, defaults to **0**    |
  | y      |real             |Optional, the y coordinate of the audio emitter, defaults to **0** |
  | z      |real  |Optional, the z coordinate of the audio emitter, defaults to **0**      |
  | falloff_ref      |real             |Optional, the falloff reference distance of the audio emitter, defaults to `PHONIX_DEFAULT_FALLOFF_REFERENCE`     |
  | falloff_max      |real             |Optional, the falloff maximum distance of the audio emitter, defaults to `PHONIX_DEFAULT_FALLOFF_MAX` |
  | falloff_factor      |real  |Optional, the falloff factor of the audio emitter, defaults to `PHONIX_DEFAULT_FALLOFF_FACTOR`                         |


### `PhonixStop(index)`
  Returns: N/A

  | Name      | Datatype    | Description |
  | ----------| ----------- | ----------  |
  | index      |Either a [sound player struct](https://github.com/Andre-404/Phonix/wiki/Sound-player-struct#sound-player-methods) or a string of a group name     |What to stop                   |

This will stop the provided sound(if a sound player struct is provided), if a group name is provided it will stop all sounds inside that group, if there is a fade out built into the sound player, the fade out will begin.

Note: Once this function is called, the provided sound/sounds **can't** be unstopped, and when the stopping is done, it will be marked as finished and you won't be able to interact with it anymore.

### `PhonixStopNow(index)`
  Returns: N/A

  | Name      | Datatype    | Description |
  | ----------| ----------- | ----------  |
  | index      |Either a [sound player struct](https://github.com/Andre-404/Phonix/wiki/Sound-player-struct#sound-player-methods) or a string of a group name     |What to stop                   |

This will stop the provided sound(if a sound player struct is provided), if a group name is provided it will stop all sounds inside that group, this function will stop the sound immediately when called.

Note: Once this function is called, the provided sound/sounds **can't** be unstopped, and when the stopping is done, it will be marked as finished and you won't be able to interact with it anymore.

### `PhonixPause(index)`
  Returns: N/A

  | Name      | Datatype    | Description |
  | ----------| ----------- | ----------  |
  | index      |Either a [sound player struct](https://github.com/Andre-404/Phonix/wiki/Sound-player-struct#sound-player-methods) or a string of a group name     |What to pause                   |

This will pause the provided sound(if a sound player struct is provided), if a group name is provided it will pause all sounds inside that group, this function will first fade the sound/sounds and then stop them.

Note: The sound can be stopped even while it's pausing/paused.

### `PhonixResume(index)`
  Returns: N/A

  | Name      | Datatype    | Description |
  | ----------| ----------- | ----------  |
  | index      |Either a [sound player struct](https://github.com/Andre-404/Phonix/wiki/Sound-player-struct#sound-player-methods) or a string of a group name     |What to resume                   |

This will resume the provided sound(if a sound player struct is provided), if a group name is provided it will resume all sounds inside that group, this function will first fade the sound/sounds and then stop them.

Note: The sound can be stopped even while it's resuming.

### `PhonixSetFade(pattern, fadeIn, fadeOut)`
  Returns: N/A

  | Name      | Datatype    | Description |
  | ----------| ----------- | ----------  |
  | pattern      |[pattern](https://github.com/Andre-404/Phonix/wiki/Pattern-creation#patterns)     |The pattern whose fade values you want to change|
  | fadeIn| real | fade in time(in **milliseconds**)  |
  | fadeOut| real | fade out time(in **milliseconds**)  |

Sets the fade in/out time for a pattern.




