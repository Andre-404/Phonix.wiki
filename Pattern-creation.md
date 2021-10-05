# Patterns
All of the below function will return a `pattern` struct which can then be used with [`PhonixPlay()`](https://github.com/Andre-404/Phonix/wiki/Audio-management-functions#phonixplaypattern-priority-x-y-z-falloff_ref-falloff_max-falloff_factor) or [`PhonixTransition()`](https://github.com/Andre-404/Phonix/wiki/Audio-management-functions#phonixtransitionsoundid-next_pattern-priority-x-y-z-falloff_ref-falloff_max-falloff_factor) to play sounds

### `PhonixCreateSingle(assetIndex, loop, [fadeIn], [fadeOut], [group])`
  Returns: a pattern struct

  | Name      | Datatype    | Description |
  | ----------| ----------- | ----------  |
  | assetIndex      |gms 2 audio asset             |The audio asset to use                                                  |
  | loop      |bool             |Whether to loop the sound indefinitely                                                     |
  | fadeIn      |real             |Optional, the fade in of the sound(in **milliseconds**, defaults to **0**(no fade in)     |
  | fadeOut      |real             |Optional, the fade out of the sound(in **milliseconds**), defaults to **0**(no fade out) |
  | group      |string  |Optional, the name of the group to add this pattern to                                             |

The single pattern plays a single sound with a optional fade in/out, it can also be looped. If `loop` is set to true, the sound will loop indefinitely until it's stopped by either [`PhonixStop()`](https://github.com/Andre-404/Phonix/wiki/Audio-management-functions#phonixstopindex) or [`PhonixStopNow()`](https://github.com/Andre-404/Phonix/wiki/Audio-management-functions#phonixstopnowindex).

### `PhonixCreateQueue(assetIndexArr, loop, [fadeIn], [fadeOut], [group])`
  Returns: a pattern struct

  | Name      | Datatype    | Description |
  | ----------| ----------- | ----------  |
  | assetIndexArr      |array            |A array of audio asset indexes to use(eg. [Audio1, Audio2])                       |
  | loop      |bool             |Whether to loop the queue when it ends                                                    |
  | fadeIn      |real             |Optional, the fade in of the sound(in **milliseconds**, defaults to **0**(no fade in)     |
  | fadeOut      |real             |Optional, the fade out of the sound(in **milliseconds**), defaults to **0**(no fade out) |
  | group      |string  |Optional, the name of the group to add this pattern to                                             |

The queue pattern will play the sounds in order in the `assetIndexArr` with the optional fade in/out in between, if `loop` is set to `true` when the queue finishes with the last sound in the array, it will loop back to the first sound in the array.

### `PhonixCreateRandom(assetIndexArr, loop, [fadeIn], [fadeOut], [group])`
  Returns: a pattern struct

  | Name      | Datatype    | Description |
  | ----------| ----------- | ----------  |
  | assetIndexArr      |array            |A array of audio asset indexes to use(eg. [Audio1, Audio2])                       |
  | fadeIn      |real             |Optional, the fade in of the sound(in **miliseconds**, defaults to **0**(no fade in)     |
  | fadeOut      |real             |Optional, the fade out of the sound(in **miliseconds**), defaults to **0**(no fade out) |
  | group      |string  |Optional, the name of the group to add this pattern to                                             |

The random pattern will play a single random sound from the given array `assetIndexArr`.

### `PhonixCreateLoop(intro, loop, outro, loop, [fadeIn], [fadeOut], [group])`
  Returns: a pattern struct

  | Name      | Datatype    | Description |
  | ----------| ----------- | ----------  |
  | intro      |gms2 audio asset             |The gms audio asset index to use for the intro    |
  | loop      |gms2 audio asset             |The gms audio asset index to use for the main loop, this part will loop indefinitely until either `PhonixStop()` or `PhonixStopNow()` is called      |
  | outro      |gms2 audio asset            |The gms audio asset index to use for the outro     |
  | fadeIn      |real             |Optional, the fade in of the sound(in **miliseconds**, defaults to **0**(no fade in)     |
  | fadeOut      |real             |Optional, the fade out of the sound(in **miliseconds**), defaults to **0**(no fade out) |
  | group      |string  |Optional, the name of the group to add this pattern to                                             |

The loop pattern first plays the intro, after the intro is done the main part will loop indefinitely, and when [`PhonixStop()`](https://github.com/Andre-404/Phonix/wiki/Audio-management-functions#phonixstopindex) is called, the loop will stop and the outro will be played.
There are a few thing worth nothing about the loop pattern:
Using the function [`PhonixStopNow()`](https://github.com/Andre-404/Phonix/wiki/Audio-management-functions#phonixstopnowindex) will stop the pattern **immediately**, meaning that no outro will be played(or if the function is called while the outro is playing the outro will stop immediately).
There is a single variable that can be changed in the pattern struct, and that is `waitToPlayOutro`.

|Condition | Desc|
| ----------| ----------- |
  | true     | if `PhonixStop()` is called the loop will first reach the end of it's track position before it stops and the outro begins.| 
  | false| if `PhonixStop()` is called the outro will play immediately, regardless of the track position of the loop.|
