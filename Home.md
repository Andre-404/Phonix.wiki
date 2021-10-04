# Phonix wiki

***


### System
* [`PhonixConfig()`](https://github.com/Andre-404/Phonix/wiki/System#phonixconfig)
* [`PhonixTick()`](https://github.com/Andre-404/Phonix/wiki/System#phonixtick)
* [`PhonixCreateListener(x, y)`](https://github.com/Andre-404/Phonix/wiki/System#phonixcreatelistenerx-y)
* [`PhonixSetMasterGain(gain)`](https://github.com/Andre-404/Phonix/wiki/System#phonixsetmastergaingain)
* [`PhonixGetMasterGain()`](https://github.com/Andre-404/Phonix/wiki/System#phonixgetmastergain)


### Group Managment
* [`PhonixCreateGroup(groupName, gain)`](https://github.com/Andre-404/Phonix/wiki/Group-functions#phonixcreategroupgroupname-gain)
* [`PhonixSetGroupGain(groupName, gain)`](https://github.com/Andre-404/Phonix/wiki/Group-functions#phonixsetgroupgaingroupname-gain)
* [`PhonixGetGroupGain(groupName)`](https://github.com/Andre-404/Phonix/wiki/Group-functions#phonixgetgroupgaingroupname)

### Audio Mangemnt
* `PhonixPlay(pattern, priority, [x], [y], [z], [falloff_ref], [falloff_max], [falloff_factor])`
* `PhonixStop(index)`
* `PhonixStopNow(index)`
* `PhonixPause(index)`
* `PhonixUnpause(index)`
* `PhonixTransition(soundId, nextPattern, priority, [x], [y], [z], [falloff_ref], [falloff_max], [falloff_factor])`
* `PhonixSetFade(pattern, fadeIn, fadeOut)`

### Patterns
* `PhonixCreateSingle(assetIndex, loop, [fadeIn], [fadeOut], [group])`
* `PhonixCreateQueue(assetIndexArr, loop, [fadeIn], [fadeOut], [group])`
* `PhonixCreateRandom(assetIndexArr, [fadeIn], [fadeOut], [group])`

### Misc
* `PhonixValueIsValid(value)`