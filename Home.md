# Phonix wiki

***


### System
* [`PhonixConfig()`](https://github.com/Andre-404/Phonix/wiki/System#phonixconfig)
* [`PhonixTick()`](https://github.com/Andre-404/Phonix/wiki/System#phonixtick)
* [`PhonixCreateListener(x, y)`](https://github.com/Andre-404/Phonix/wiki/System#phonixcreatelistenerx-y)
* [`PhonixSetMasterGain(gain)`](https://github.com/Andre-404/Phonix/wiki/System#phonixsetmastergaingain)
* [`PhonixGetMasterGain()`](https://github.com/Andre-404/Phonix/wiki/System#phonixgetmastergain)


### Group Managment
* [`PhonixCreateGroup(group_name, gain)`](https://github.com/Andre-404/Phonix/wiki/Group-functions#phonixcreategroupgroupname-gain)
* [`PhonixSetGroupGain(group_name, gain)`](https://github.com/Andre-404/Phonix/wiki/Group-functions#phonixsetgroupgaingroupname-gain)
* [`PhonixGetGroupGain(group_name)`](https://github.com/Andre-404/Phonix/wiki/Group-functions#phonixgetgroupgaingroupname)

### Audio Mangemnt
* `PhonixPlay(pattern, priority, [x], [y], [z], [falloff_ref], [falloff_max], [falloff_factor])`
* `PhonixStop(index)`
* `PhonixStopNow(index)`
* `PhonixPause(index)`
* `PhonixUnpause(index)`
* `PhonixTransition(soundId, next_pattern, priority, [x], [y], [z], [falloff_ref], [falloff_max], [falloff_factor])`
* `PhonixSetFade(pattern, fadeIn, fadeOut)`

### Patterns
* `PhonixCreateSingle(asset_index, loop, [fadeIn], [fadeOut], [group])`
* `PhonixCreateQueue(asset_index_arr, loop, [fadeIn], [fadeOut], [group])`
* `PhonixCreateRandom(asset_index_arr, [fadeIn], [fadeOut], [group])`

### Misc
* [`PhonixValueIsValid(value)`](https://github.com/Andre-404/Phonix/wiki/Miscellaneous#phonixvalueisvalidvalue)