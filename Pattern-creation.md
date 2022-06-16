# Patterns
All of the below function will return a `pattern` struct which can then be used manipulated using the struct [methods](https://github.com/Andre-404/Phonix/wiki/Pattern-methods#pattern-methods)

### `phonixCreateSingle(assetIndex, [priority], [group])`
  Returns: a pattern struct

  | Name      | Datatype    | Description |
  | ----------| ----------- | ----------  |
  | assetIndex      |gms2 audio asset             |The audio asset to use                                                  |
  | priority      |real             |Optional, the priority of the sound, defaults to 1                                                    |
  | group      |string             |Optional, the name of the group that this sound belongs to, defaults to "master"     |

Plays a single sound without looping

### `phonixCreateRandom(assetIndexArr, [priority], [group])`
  Returns: a pattern struct

  | Name      | Datatype    | Description |
  | ----------| ----------- | ----------  |
  | assetIndexArr      |array             |Array of audio asset indexes to use(eg. [audioIndex1, audioIndex2]).                                |
  | priority      |real             |Optional, the priority of the sound, defaults to 1.                                                    |
  | group      |string             |Optional, the name of the group that this sound belongs to, defaults to "master".     |

The random pattern will play a single random sound from the given array `assetIndexArr`.

### `phonixCreateLoop(assetIndex, introEnd, outroStart, [priority], [group])`
  Returns: a pattern struct

  | Name      | Datatype    | Description |
  | ----------| ----------- | ----------  |
  | assetIndex      |gms2 audio asset              |The audio asset to use.|
  | introEnd      |real             |Optional, the end of the intro segment(in ms), when the track reaches the end(or outroStart) it will loop back to this point, defaults to 0.|
 | outroStart      |real             |Optional, the start of the outro segment(in ms), when stopping the sound, the track position will jump to this point and play until the end, defaults to end of track.|
  | priority      |real             |Optional, the priority of the sound, defaults to 1.|
  | group      |string             |Optional, the name of the group that this sound belongs to, defaults to "master".|

The loop pattern will loop between `introEnd` and `outroStart`, and upon stopping will play from `outroStart` till the end of the track.

Note: when stopping a loop pattern, setting the `fadeOutTimer` to **0** will cause the sound to stop immediately, however if outroStart is defined and `fadeOutTimer` is set to any other value, it will play the entire outro, regardless of the value of `fadeOutTimer`.