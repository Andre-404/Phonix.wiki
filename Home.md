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
* [`PhonixPlay(pattern, priority, [x], [y], [z], [falloff_ref], [falloff_max], [falloff_factor])`](https://github.com/Andre-404/Phonix/wiki/Audio-management-functions#phonixplaypattern-priority-x-y-z-falloff_ref-falloff_max-falloff_factor)
* [`PhonixTransition(soundId, next_pattern, priority, [x], [y], [z], [falloff_ref], [falloff_max], [falloff_factor])`](https://github.com/Andre-404/Phonix/wiki/Audio-management-functions#phonixtransitionsoundid-next_pattern-priority-x-y-z-falloff_ref-falloff_max-falloff_factor)
* [`PhonixStop(index)`](https://github.com/Andre-404/Phonix/wiki/Audio-management-functions#phonixstopindex)
* [`PhonixStopNow(index)`](https://github.com/Andre-404/Phonix/wiki/Audio-management-functions#phonixstopnowindex)
* [`PhonixPause(index)`](https://github.com/Andre-404/Phonix/wiki/Audio-management-functions#phonixpauseindex)
* [`PhonixResume(index)`](https://github.com/Andre-404/Phonix/wiki/Audio-management-functions#phonixresumeindex)
* [`PhonixSetFade(pattern, fadeIn, fadeOut)`](https://github.com/Andre-404/Phonix/wiki/Audio-management-functions#phonixsetfadepattern-fadein-fadeout)

### Patterns
* [`PhonixCreateSingle(assetIndex, loop, [fadeIn], [fadeOut], [group])`](https://github.com/Andre-404/Phonix/wiki/Pattern-creation#phonixcreatesingleassetindex-loop-fadein-fadeout-group)
* [`PhonixCreateQueue(assetIndexArr, loop, [fadeIn], [fadeOut], [group])`](https://github.com/Andre-404/Phonix/wiki/Pattern-creation#phonixcreatequeueassetindexarr-loop-fadein-fadeout-group)
* [`PhonixCreateRandom(assetIndexArr, [fadeIn], [fadeOut], [group])`](https://github.com/Andre-404/Phonix/wiki/Pattern-creation#phonixcreaterandomassetindexarr-loop-fadein-fadeout-group)
* [`PhonixCreateLoop(intro, loop, outro, [fadeIn], [fadeOut], [group])`](https://github.com/Andre-404/Phonix/wiki/Pattern-creation#phonixcreateloopintro-loop-outro-loop-fadein-fadeout-group)

### Misc
* [`PhonixValueIsValid(value)`](https://github.com/Andre-404/Phonix/wiki/Miscellaneous#phonixvalueisvalidvalue)